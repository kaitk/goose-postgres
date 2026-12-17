# Architecture

How goose-postgres works, for its users. The decisions behind it, each with its reason
and what it rejected, are in [decisions](decisions.md).

## Layers

The package is PostgreSQL's frontend/backend protocol, version 3.0, in Goose, with no
I/O: a connection's state, `pg::Conn`, appends the messages to send to a buffer the
caller owns, and reads the server's messages from bytes the caller received. The
caller owns the socket, so the same protocol runs under goose-http's event loop, under
a blocking socket, or under a test that replays recorded bytes.

Two layers go on top of it:

- **A blocking facade, for lane jobs** ([below](#the-facade)). A Plod use case
  that runs several queries runs as one job on a lane and calls `pg::query`,
  `pg::exec`, `pg::run`, `pg::fail`, and `pg::transaction`, as goose-sqlite's API
  does, so its code reads top to bottom. It sends and waits on a transport:
  goose-http's blocking socket, through the module `pg.socket`, or one the caller
  supplies. Queries "in parallel", pipelined on one connection, are still to come.
- **A pool on the worker's loop** ([below](#the-pool)), through the module
  `pg.pool`. A route that runs one query, as HttpArena's `/async-db` does, sends it
  on a connection of its worker's pool and waits on the socket on goose-http's loop,
  then writes the rows into its answer in the call that finds them all.

## The API

All of it is in namespace `pg`: `pg.goose` holds the connection, the messages the
client writes, and `step`; `scram.goose` the authentication; `decode.goose` the
readers of rows; `url.goose` the settings; `facade.goose` the blocking facade. The
module `socket.goose`, which a program imports as `pg.socket`, is the facade over
goose-http's socket, and `pool.goose`, `pg.pool`, the pool on goose-http's loop; they
are the only parts that need goose-http.

### Settings

- `pg::Config`: `host`, `port` (5432), `user`, `password`, and `database`, each a
  fixed-size field, `allow_cleartext` (`false`), whether the server may ask for
  the password in cleartext, `require_auth` (`false`), whether the server must ask
  for the password ([Authentication](#authentication)), and `max_message`
  (`DEFAULT_MAX_MESSAGE`, 64 MB), the longest message the connection accepts
  ([Limits](#limits)). The host and port are for the caller's socket. The connection zeroes its own copy of the password
  once used; the `Config` still holds it, and clearing that is the caller's.
- `pg::parse_url(url) -> Config, bool`: reads
  `postgres://user:password@host:port/database?sslmode=mode` or `postgresql://...`,
  percent-decoding each part but the host, which may be an IPv6 address in brackets.
  The host defaults to `localhost`, the port to 5432, and the database to the user's
  name. `false` for anything else, a part longer than the field (255 bytes for the
  host and password, 63 for the user and database, Postgres's limit on a name), or a
  part with a NUL byte, `%00` or raw.
- `sslmode` may be `disable`, `allow`, or `prefer`, or absent, which all connect
  without TLS. `require`, `verify-ca`, `verify-full`, and any other value make
  `parse_url` return `false`, and the facade's `connect` and `open` fail with
  `"08001"` and a message saying TLS isn't supported yet. The query string's other
  parameters, such as `application_name` or `connect_timeout`, are ignored.
  `pg::url_settings(url) -> Config, const u8[:]` gives the reason a URL can't be used,
  or `""`.

### A connection

- `pg::Conn { .. }`: a fixed-size value, so a pool keeps its connections in an array.
- `pg::start(c, out, cfg, nonce)`: starts `c` over and appends the startup message to
  `out`: protocol 3.0, the user, the database, and `client_encoding` `UTF8`, so every
  text arrives as UTF-8. It keeps the password until authentication uses it. `nonce`
  is SCRAM's client nonce: at least 18 bytes from a secure random source, new for each
  connection, such as goose-hash's `hash::random_bytes`, which `pg::connect` uses;
  the protocol layer has no source of its own. A user or database with a NUL byte
  breaks `c` with a reason and leaves `out` unchanged ([Strings](#strings)).
- `pg::step(c, input, out) -> i64, const u8[:]`: reads the server's messages from the
  front of `input`, appends any reply authentication needs to `out`, and returns at the
  next event with the body of the message it came from, a slice of `input`. `c.used`
  is how much of `input` it consumed: pass the rest next time. It consumes what it can
  without an event, such as ParameterStatus and the authentication exchange, and
  returns `WANT_INPUT` when no whole message is left, with `c.need` the size of the
  next message, so the caller knows how much to read.
- `pg::ready(c)`: whether `c` is authenticated and hasn't failed.
- `pg::room(c)`: how many more entries may be queued.
- `c.status`: ReadyForQuery's transaction status, `'I'` idle, `'T'` in a transaction,
  `'E'` in a failed one. `c.pid` and `c.secret`: the backend's key, for a cancel
  request. `c.reason`: why `c` failed.

A caller's loop, with its own socket:

```goose
var c = pg::Conn { .. };
var out: u8[>..] = [];
var input: u8[>..] = [];
pg::start(c, out, cfg, nonce);
send(out); out.clear();
var at = 0;
loop {
    let e, body = pg::step(c, input[at..], out);
    at += c.used;
    if out.len > 0 { send(out); out.clear(); }
    if e == pg::WANT_INPUT { receive(input); continue; }   // the program's own I/O
    if e == pg::READY { break; }
    if e == pg::FAILED { print(c.reason, ": ", pg::field(body, 'M')); return; }
}
```

### Entries

A query is queued as entries, and the server answers them in order. Each function that
queues one returns its number, counted from 0 on each connection:

- `pg::parse(c, out, name, sql) -> i64`: prepares `sql` as the statement `name`, or
  as the unnamed statement for `""`, which the next `parse` of `""` replaces. The server
  infers the parameters' types. Its event is `PARSED`.
- `pg::bind(out, statement, portal = "") -> Bind`: starts a query on `statement`.
  Then, in order, each parameter, in the text format:
  `pg::param(out, b, v)` takes bytes as they are, an `i64` in decimal, or a `bool` as
  `t` or `f`, and `pg::param_null(out, b)` a NULL. The server converts each to the type
  it inferred for `$n`.
- `pg::execute(c, out, b, format = TEXT, max_rows = 0) -> i64`: ends the query with
  its results' format, `pg::TEXT` or `pg::BINARY` for all its columns, describes its
  portal, and executes it for at most `max_rows` rows, 0 for all. Its events: `COLUMNS`
  for a query that returns rows, a `ROW` per row, then `DONE`, or `SUSPENDED` at
  `max_rows`. A `Bind` given more than 65535 parameters, Postgres's limit, is
  dropped from `out`, with -1, and `c` goes on: the entries queued before it, such as
  its statement's `Parse`, are still to be sent.
- `pg::sync(c, out) -> i64`: ends the entries since the last sync. Those run in one
  implicit transaction, unless a `BEGIN` among them opened one, and the server sends
  nothing for them until it gets the sync or a flush. Its event is `READY`.
- `pg::terminate(out)`: ends the session; close the socket after sending it.

`QUEUE` (1,024) entries may wait at once; queuing more aborts the program, so a caller
that pipelines without bound checks `pg::room`. The writers append to `out` and send
nothing, so any number of queries, each with its sync or several to one, go out in one
write.

#### Strings

The protocol's strings end at a NUL byte, so a name or SQL holding one would end early
and let the rest pass as the message's next fields. A writer given one appends nothing
for its message and breaks `c`, with `c.reason` saying why: `parse` returns -1 for a
name or SQL with a NUL, and `execute` returns -1, and drops the `Bind` and its
parameters from `out`, for a `bind` whose statement or portal name has one. Don't send
`out` after either. Parameters are sent with their length, so they may hold any byte.

A message's length is a 32-bit field, so one longer than `MAX_MESSAGE` (1 GB),
Postgres's limit, is refused the same way, before its length could wrap: `parse`
before it writes, and `execute` for a `Bind` that its names or parameters take past
it, whose parameters `param` stops copying once they would.

### Events

`step` returns these, and `c.seq` is the number of the entry each belongs to:

| Event | Message | Body |
|---|---|---|
| `WANT_INPUT` | none | empty |
| `READY` | ReadyForQuery: a sync's answers are all in, or startup is done (`c.seq` -1) | the status byte |
| `PARSED` | ParseComplete | empty |
| `COLUMNS` | RowDescription | the columns, for `pg::column_name` |
| `ROW` | DataRow | the row, for the readers below |
| `DONE` | CommandComplete, or EmptyQueryResponse for an empty query | the command tag, such as `SELECT 5`, NUL-terminated |
| `SUSPENDED` | PortalSuspended | empty |
| `ERROR` | ErrorResponse | its fields, for `pg::field` |
| `SKIPPED` | none: the server skipped the entry after an earlier error | empty |
| `NOTICE` | NoticeResponse: `c.seq` is the entry it arrived during | its fields |
| `FAILED` | the connection can't go on | a server's ErrorResponse, or empty |

Every parse and query ends in exactly one of `PARSED`, `DONE`, `SUSPENDED`, `ERROR`,
or `SKIPPED`, and every sync in `READY`, in the order they were queued, so a caller
matches each to its outcome by number. After an error, the server skips the rest of
that sync's entries, and `step` reports each one `SKIPPED` before the sync's `READY`;
the entries after the sync run. An error the server raises at a sync itself, such as a
deferred constraint's at the implicit transaction's commit, comes as `ERROR` with the
sync's number, before its `READY`. NotificationResponse, ParameterStatus, and
NegotiateProtocolVersion are consumed without an event, except a ParameterStatus that
reports `client_encoding` as anything but `UTF8`, as `SET client_encoding` makes the
server send, which fails the connection: the readers take every text as UTF-8.

`FAILED` means the connection is done: authentication failed or was refused, the
server sent a FATAL error, it changed `client_encoding`, or it broke the protocol, as
with a message that doesn't fit the entry waiting, a length out of range, or one over
`Config.max_message`. Every later `step` returns `FAILED` too. Close the socket.

### Reading rows

After `COLUMNS`, the readers know each column's type and format; after `ROW`, where
each field is in its body:

- `pg::column_count(c)`, `pg::column_type(c, i) -> u32` (an OID, such as
  `pg::OID_INT4`), `pg::column_format(c, i)`, and `pg::column_name(body, i)` from
  `COLUMNS`'s body.
- `pg::columns_are(c, [pg::OID_INT4, pg::OID_TEXT, ...])`: whether the columns have
  exactly these types, a check to make once at `COLUMNS`, so that its rows decode
  without one.
- `pg::field_count(c)` and `pg::is_null(c, i)`.
- `pg::int(c, row, i) -> i64`: an `int2`, `int4`, or `int8`, in either format.
- `pg::boolean(c, row, i) -> bool`: a `bool`, in either format.
- `pg::text(c, row, i) -> const u8[:]`: a `text`, `varchar`, `bpchar`, `name`,
  `json`, or `jsonb`, in either format. Binary `jsonb`'s version byte is dropped, so
  `jsonb` gives its JSON text either way, as Postgres formats it.
- `pg::bytes(c, row, i) -> const u8[:]`: a field as the server sent it, for any other
  type.

A NULL reads as 0, false, or empty, and so does a field `i` outside the last `ROW`,
below 0 or from `pg::field_count(c)` on, which `pg::is_null` reports as NULL; a column
outside the last `COLUMNS` has type 0 and format `TEXT`. `int` gives 0 for text that
isn't an integer;
`columns_are` is the check against reading a column as the wrong type. The slices
point into the row's body, which is in the caller's input: read them before reusing
it.

- `pg::field(body, code) -> const u8[:]`: a field of an ErrorResponse's or
  NoticeResponse's body: `'C'` the SQLSTATE code, `'M'` the message, `'V'` the
  severity, `'D'` the detail. Empty when it has none.
- `pg::rows(tag) -> i64`: the count in `DONE`'s tag: 5 for `SELECT 5` or `INSERT 0 5`.

## The facade

The facade runs the protocol for a thread that runs no event loop, such as a
Plod lane: each call writes its entries, sends them, waits for the answers, and
returns. A call that fails leaves through `return ... from pg::run`, so every call
that can fail runs inside a `pg::run`, or the program doesn't compile.

```goose
var db = pg::Db { t: pg::Socket { .. }, .. };   // goose-http's socket, below
var names: u8[>..] = [];
let failed = pg::run() {
    pg::open(db, cfg, 5000);                     // connects, then logs in
    pg::query(db, "SELECT id, name FROM items WHERE price < $1", 50) { r =>
        format(names, pg::int(r, 0), " ", pg::text(r, 1), "\n");
    };
    let n = pg::exec(db, "UPDATE items SET quantity = quantity - $1 WHERE id = $2", 1, 7);
};
for e in failed { print(e.code, ": ", e.message); }
pg::close(db);
```

### goose-http's socket

A program on a lane imports the module `pg.socket`, and declares goose-http in its root
file, at the tag `socket.goose` names ([development](development.md#the-goose-http-pin)).

```goose
import pg from "github.com/kaitk/goose-postgres@<tag>";
import http from "github.com/kaitk/goose-http@v0.8.2";
import pg.socket;
```

A program that imports `pg` without `pg.socket` needs no goose-http, and one that
imports `pg.socket` without declaring goose-http fails to compile with "pg needs the
package http".

- `pg::Socket`: goose-http's `http::Socket` and `ms`, the limit in milliseconds on each
  wait. Build it empty, `pg::Socket { .. }`, in `pg::Db { t: pg::Socket { .. }, .. }`.
- `pg::open(db, cfg, ms)`, or `pg::open(db, url, ms)`: closes `db` if it is open,
  connects to the `Config`'s host and port within `ms` (-1: no limit), and runs
  `pg::connect`. A connect that fails fails with `"08001"` and the reason, such as
  `can't connect to 127.0.0.1 port 5432: connect ECONNREFUSED`. Call it again to
  connect again after the connection broke.
- The host is a name, which goose-http resolves with the system's resolver, outside
  `ms`, or an IP address; a name with no address fails with `resolve ENOENT`. A host
  that starts with `/` is the directory of the
  server's Unix socket, `.s.PGSQL.<port>`, as in libpq, such as
  `/var/run/postgresql`, on Linux and macOS. `pg::parse_url` doesn't decode a host, so
  set `cfg.host` to the directory.
- `ms` bounds each send and each receive as well as the connect: a query whose first
  result takes longer than `ms` fails with `"08006"` and breaks the connection. Pass
  -1 for a lane that runs long queries.
- Keep one `Db` per connection, and don't copy a `Db` or a `pg::Socket`: a copy keeps
  the socket's fd number after the original closes, and the OS may give that number
  to the next connection the process opens.

### The transport

The facade sends and receives through a value of the caller's, `db.t`, of any
fixed-size type `T`, such as `pg::Socket`. It calls three functions on it, which
whoever provides `T` declares into namespace `pg`:

```goose
fn pg::send(t: T&, bytes: const u8[:]) -> bool    // sends all of bytes; false if it can't
fn pg::receive(t: T&, into: u8[>..]&) -> bool     // waits for at least one byte and
                                                  // appends what arrived; false when
                                                  // the connection closed or failed
fn pg::close(t: T&)                               // closes it; never fails
```

The caller opens its transport to the `Config`'s host and port before
`pg::connect`, and the transport's own timeouts bound each wait. `pg.socket` declares
the three for `pg::Socket`. The tests have two more: `test/lib/wire/wire.goose`
replays captures and runs live through the relay, and `test/lib/fake/fake.goose` fakes a server in the
program.

### Calls

- `pg::Db<T>`: a connection: the transport `t`, the protocol's `Conn` as `c`, the
  statements prepared on it, and the bytes received, which end it, so a struct that
  holds a `Db` holds it last. Build it with `pg::Db { t: transport, .. }`.
- `pg::connect(db, cfg)`, or `pg::connect(db, url)`: starts the session,
  authenticates, and returns when the server is ready. SCRAM's nonce is 18 bytes from
  goose-hash's `hash::random_bytes`. `pg::connect(db, cfg, nonce)` takes the nonce
  given, for a test that replays a recorded session. A connection made again forgets
  its statements.
- `pg::query(db, sql, p1, ..., p8) { r => ... } -> i64`: runs `sql` with up to eight
  parameters, for `$1` to `$8`, calls the block with each row, and returns the
  count. A parameter is bytes, an integer, a bool, or `pg::NULL`, each sent as text,
  which the server converts to the type it inferred for its `$n`.
- `pg::exec(db, sql, p1, ..., p8) -> i64`: runs `sql` as `query` does, drops any rows,
  and returns the count in its command tag: the rows an `INSERT`, `UPDATE`, or
  `DELETE` changed, or a `SELECT` returned; 0 for a command without one, such as
  `CREATE TABLE`.
- `pg::close(db)`: sends `Terminate`, when the session is open, and closes the
  transport. It never fails, so it runs anywhere, after an error too.
- `pg::in_transaction(db) -> bool`: whether the last call left the connection in a
  transaction, failed or not, from ReadyForQuery's status.
- `pg::run() { ... } -> pg::Error[]`: runs the block, and returns an empty array, or
  the error a call inside it failed with. The innermost `run` catches.
- `pg::fail(message)` and `pg::fail(code, message)`: leave the innermost `run` with
  the program's own error, `pg::RAISE_EXCEPTION` (`"P0001"`) or `code`.
- `pg::transaction(db) { ... } -> pg::Error[]`: runs the block in a transaction
  ([Transactions](#transactions)).

For more than eight parameters, or a list built in a loop, a `pg::Params` holds them:

```goose
var p = pg::Params { .. };
for id in ids { pg::param(p, id); }       // bytes, an integer, a bool, or pg::NULL
pg::query(db, sql, p) { r => ... };       // or pg::exec(db, sql, p)
```

A query takes up to 65535, Postgres's limit, and fails with `"54023"` given more.
`p.count` is how many were added. Each is kept encoded, as `Bind` sends it, so a call
copies the list in one append.

### Rows

A query's block gets a `pg::Row`, a view into the connection's input, valid only
inside the block: copy what is kept. Its fields read as the protocol's readers do,
by their column's type, in the text format:

- `pg::int(r, i)`, `pg::boolean(r, i)`, `pg::text(r, i)`, `pg::bytes(r, i)`, and
  `pg::is_null(r, i)`;
- `pg::field_count(r)` and `pg::column_type(r, i)`.

`pg::text` reads any type, such as `numeric` or a date, as Postgres formats it. A
facade call on the same connection inside the block doesn't compile: Goose reports
"it shrinks db while db is still used", since the call reuses the bytes the row
views. Read the rows into variables, then run the next query.

### Statements

The first time a connection runs a SQL text, the facade prepares it as a named
statement, `gp<k>`, in the same round trip as the query; later runs send only its
parameters. A text that fails to parse isn't kept. A `Db` keeps up to `STATEMENTS`
(64) statements and `STATEMENT_TEXT` (16 KB) of their SQL; past either, a query
parses as the unnamed statement each time it runs. A schema change can make a kept
statement fail with `"0A000"` ("cached plan must not change result type"); connect
again to drop them. `DISCARD ALL` and `DEALLOCATE ALL`, run by the program or by a
pooler in front of the server, drop them on the server: the next call on one fails
with `"26000"`, and the facade then forgets them all, so the calls after it prepare
them again.

### Errors

`pg::Error` is `{ code: u8[..5], message: u8[] }`: a SQLSTATE and a message.

| Code | Constant | When |
|---|---|---|
| the server's | | The server's error for the statement, such as `"23505"` for a duplicate key, or the one it ended the connection with, such as `"28P01"` for a wrong password |
| `"P0001"` | `pg::RAISE_EXCEPTION` | `pg::fail(message)`: the program's own |
| `"08006"` | `pg::CONNECTION_FAILURE` | The transport failed, the server broke the protocol, or a message longer than `MAX_MESSAGE` was refused before it was sent; the message says which |
| `"08003"` | `pg::CONNECTION_DOES_NOT_EXIST` | A call on a connection that isn't open, or broke earlier |
| `"08001"` | `pg::SQLCLIENT_UNABLE_TO_ESTABLISH_SQLCONNECTION` | `pg::connect` or `pg::open` with a URL that isn't a `postgres://` one, one whose `sslmode` needs TLS, settings with a NUL byte, or a socket that can't connect |
| `"22021"` | `pg::CHARACTER_NOT_IN_REPERTOIRE` | SQL with a NUL byte, refused before it is sent; the connection goes on |
| `"26000"` | `pg::INVALID_SQL_STATEMENT_NAME` | The server's, for a prepared statement it dropped ([Statements](#statements)) |
| `"54023"` | | More than 65535 parameters, Postgres's limit; the `Bind` isn't sent, and the connection goes on |
| `"25P02"` | `pg::IN_FAILED_SQL_TRANSACTION` | The server's, for a statement in a failed transaction, and `pg::transaction`'s, for a block that caught an error that failed its transaction ([Transactions](#transactions)) |
| `"08007"` | `pg::TRANSACTION_RESOLUTION_UNKNOWN` | The connection broke while `pg::transaction`'s `COMMIT` waited for its answer: the transaction may or may not have committed |

Constants name other codes a program tests for, each by its condition's name in
Postgres's error codes appendix: `pg::UNIQUE_VIOLATION`, `pg::FOREIGN_KEY_VIOLATION`,
`pg::NOT_NULL_VIOLATION`, `pg::CHECK_VIOLATION`, `pg::SERIALIZATION_FAILURE`, and
`pg::DEADLOCK_DETECTED`. `pg::class(code)` gives
a code's class, such as `"23"` for every integrity constraint violation.

A server's error fails the call once the server is ready again, so the connection
goes on. A call that leaves early, because its row block failed, leaves answers
unread, and the next call reads and drops them first. After the transport fails, the
server sends a FATAL error, or it breaks the protocol, every call fails with
`"08003"` until `pg::connect` runs again on a new transport.

### Transactions

`pg::transaction(db) { ... }` runs `BEGIN`, the block, and `COMMIT`. When a call in
the block fails, the block calls `pg::fail`, at any depth, or the `COMMIT` fails, it
rolls back and returns the error; otherwise it returns an empty array. It must be
called inside a `pg::run` or another transaction, as the calls in its block are:
nested, it can fail the enclosing block (below). It reads as goose-sqlite's
`sqlite::transaction` does, so a use case's data access is written the same way
against either database. The block writes what it reads into the caller's variables:

```goose
var order = 0;
let failed = pg::run() {
    let errs = pg::transaction(db) {
        pg::query(db, "INSERT INTO orders (item) VALUES ($1) RETURNING id", item) { r =>
            order = pg::int(r, 0);
        };
        reserve(db, item);           // a function that may pg::fail
    };
    for e in errs { print("not ordered: ", e.code, " ", e.message); }
};
```

A function that calls `pg::fail` keeps an untyped parameter, `fn reserve(db, item)`
or a generic one, as any function that can fail does: a fully typed one is checked as
if called outside `pg::run`.

**Never `return` out of a transaction's block,** nor leave it by any other way than
its end, a call that fails, or `pg::fail`. A block's `return` returns from the
function around the block, past the `COMMIT` and the `ROLLBACK` both, and Goose has no
way to run them on the way out (goose-sqlite's
[finding](https://github.com/kaitk/goose-sqlite/blob/main/docs/goose-findings.md#a-function-that-takes-a-block-cant-run-cleanup-when-the-block-returns-out)).
The connection then stays in the transaction: every later `transaction` on it is a
savepoint inside that one, and nothing commits until the program ends it with
`pg::exec(db, "COMMIT")` or `"ROLLBACK"`. To leave early, set a variable and let the
block end, or call `pg::fail`, which rolls back.

After an error inside a transaction, Postgres fails every statement but a rollback
with `"25P02"`, and `COMMIT` of the failed transaction rolls it back and succeeds,
with the command tag `ROLLBACK`. So an error the block catches itself, with a
`pg::run` of its own, fails the whole transaction: the block's other work isn't
committed around it, as goose-sqlite's is. `transaction` checks before `COMMIT`, and
for such a block runs `ROLLBACK` and returns `"25P02"` (`pg::IN_FAILED_SQL_TRANSACTION`)
rather than report a commit that didn't happen. A block that means to try a statement
and go on puts it in a nested `transaction`, whose failure rolls back only to its
savepoint.

When the connection breaks while `COMMIT` waits for its answer, the server may have
committed or not, and `transaction` returns `"08007"`
(`pg::TRANSACTION_RESOLUTION_UNKNOWN`). A connection that breaks earlier, in the
block, gives the block's error: the server rolls back a transaction whose session
ends, and the `ROLLBACK`, which fails on the broken connection, is skipped.

A transaction inside another, whether `transaction` or `pg::exec(db, "BEGIN")` began
the outer one, is a savepoint: `SAVEPOINT goose_postgres`, the block, and `RELEASE
goose_postgres`, which keeps the inner block's changes for the outer `COMMIT`. When
the inner block or its `RELEASE` fails, `ROLLBACK TO goose_postgres` and `RELEASE
goose_postgres` undo only the inner block's changes and take the transaction out of
its failed state, the inner `transaction` returns the error, and the outer
transaction goes on. When the outer one then fails, it undoes the inner changes too.
Transactions nest to any depth, each undoing only its own. A `RELEASE` after an error
the inner block caught itself fails with `"25P02"`, so that block rolls back to its
savepoint, and the outer one goes on.

When the whole transaction has ended inside a nested block, because the block ran
`COMMIT` or `ROLLBACK` itself or the connection broke, the inner `transaction`
doesn't return the error: it fails the enclosing block with it, as a call that fails
does, so the outer block stops at the inner call rather than go on outside any
transaction, where each later statement would commit on its own. The outer
`transaction` returns the error, with nothing left to roll back. The error goes to
the innermost `run` around the inner call, which is the outer transaction's unless
the program wraps the inner call in a `run` of its own.

`BEGIN` and `SAVEPOINT` each take a round trip of their own before the block's first
query, and a rollback inside a savepoint two. The transaction runs at the server's
default isolation level, `READ COMMITTED` unless the server is set otherwise; an
outermost block that needs another runs `SET TRANSACTION ISOLATION LEVEL ...` as its
first statement.

What `transaction` doesn't guard against:

- **A savepoint of the program's own named `goose_postgres` meets the package's.**
  `ROLLBACK TO` and `RELEASE` take the most recent savepoint of a name, so with the
  program's open inside a nested `transaction`, the package rolls back only to the
  program's savepoint and releases that one, leaving its own open. Name your
  savepoints anything else.
- **A `return` out of the block**, above.

## The pool

The module `pool.goose`, which a program imports as `pg.pool`, runs single queries on
goose-http's loop: `serve_epoll`'s, or `serve`'s on io_uring, with
`Config.mail_slots` and `Config.max_waiting` set, since the pool waits as `later`
does. The root file declares goose-hash and goose-http, as for `pg.socket`. Each
worker keeps a `pg::Pool` of its own, built in the worker before it serves, and each
request a `pg::Ticket` in its state. The route calls `pg::query` at its request and
again at each of its later events, and the call does what the event allows:

```goose
import http from "github.com/kaitk/goose-http@v0.8.2";
import pg.pool;

fn handle(ev: http::Event, st: St&, out: http::Reply, db: pg::Pool&) {
    var body: u8[>..] = [];
    let n = pg::query(db, st.ticket, out, ev.kind, ev.data, 5000, SQL, st.lo, st.hi) { r =>
        format(body, pg::text(r, 0), "\n");       // every row, in this one call
    };
    if n == pg::WAITS { return; }                 // the exchange waits; called again
    if n == pg::FAILS { http::respond(out, 503, "text/plain", db.reason); return; }
    http::respond(out, 200, "text/plain", body);
}

thread_fn worker(cfg: http::Config, db_cfg: pg::Config, per_worker: i64) {
    var db = pg::pool(db_cfg, per_worker);        // DATABASE_MAX_CONN / workers
    let e = http::serve_epoll(cfg, St { .. }) { ev, st, out => handle(ev, st, out, db); };
    pg::close(db);
}
```

- `pg::pool(cfg, size) -> Pool`: `size` connections, at least one, none open yet.
  Each connection's slot and its 64 KiB input are taken when a request first needs
  one, so a worker that never queries holds none. Keep it last in the worker's state:
  its connections end it.
- `pg::Ticket { .. }`: a request's place with the pool, in the request's state, which
  goose-http starts afresh for each request. `t.code` holds a failure's SQLSTATE.
- `pg::query(pool, t, out, kind, data, ms, sql, p1, ..., p8) { r => ... } -> i64`:
  `kind` and `data` are the event's, `http::Event.kind` and `.data`. Parameters are
  as the facade's, up to eight. It returns `pg::WAITS` while the exchange waits for a
  connection or the server, the count of rows once the block has seen each of them,
  or `pg::FAILS`, with `t.code` and `pool.reason` saying why. Each wait lasts at most
  `ms`. At `TIMEOUT` or `CLOSED` it gives the connection back and returns `FAILS`.
- `pg::close(pool)`: ends the sessions and closes the sockets, once the loop has
  returned.

What a call does, by the request's place:

- **A connection.** It takes an idle open connection; or, below the pool's size, one
  to open, and connects to the `Config`'s host and port (`localhost`, an IP address,
  or a Unix socket's directory; goose-http's loop resolves no names), authenticates,
  and sends the query, a wait on the socket for each step; or one whose owner no
  longer waits. Otherwise it waits in the worker's queue, up to `POOL_WAITERS`
  requests, past which it fails with `"53300"`.
- **The query.** The first time a connection runs a SQL text, the query's `Parse`
  goes with it, as the statement `gp<k>`, and later runs bind the name. Rows come in
  the text format.
- **The answer.** It reads into the connection's buffer of `POOL_INPUT` bytes until
  the answer's ReadyForQuery is there, then calls the block with every row, gives
  the connection to the first request in the queue, by mail to its exchange, and
  returns. An answer longer than the buffer fails with `"08006"`, and the connection
  is closed.
- **A failure.** A connect refused, a server that refuses or ends the session, or
  one that breaks the protocol fails the request with the server's SQLSTATE, or
  `"08001"` or `"08006"`, and closes the connection; the next request to take it
  connects again. A server's error for the query fails it with the server's code,
  and the connection goes on. A connection the server ended while it was idle, as
  after a restart, is opened again for the next request rather than failing it.
- **An exchange that ends early.** A program that calls `pg::query` at `TIMEOUT` and
  `CLOSED` gives the connection back then: closed after a `TIMEOUT`, as it is after
  `CLOSED`. One that doesn't, as a Plod route can't yet, leaves it to the next
  request that finds none idle, which drops the answer to the query before its own.

## Authentication

The server chooses, and `step` answers:

- **SCRAM-SHA-256** (RFC 5802, RFC 7677), Postgres's default. The client sends its
  nonce with an empty user name, as libpq does, since the server takes the startup
  message's, and no channel binding (`n,,`). It derives the keys with goose-hash's
  PBKDF2 and HMAC-SHA-256 from the server's salt and iteration count, sends its proof,
  and checks the server's signature with a constant-time compare before it accepts
  AuthenticationOk. A server that skips that step, offers only
  `SCRAM-SHA-256-PLUS`, sends a nonce that doesn't extend the client's, or marks an
  extension mandatory (`m=`) fails the connection, as does an iteration count above `MAX_ITERATIONS` (1,000,000; Postgres's
  default is 4096), which would let a hostile server stall the client in PBKDF2. The
  password is used as given, without SASLprep, which changes nothing for printable
  ASCII.
- **A cleartext password**, for a `password` line in `pg_hba.conf`, only when
  `Config.allow_cleartext` is set. Without TLS it crosses the network as it is, so
  by default the client refuses the request and fails the connection, as libpq's
  `require_auth` can. A request after SCRAM began is refused whatever the setting.
- **None**, for a `trust` line: AuthenticationOk with no request before it. The
  client accepts it, as libpq does by default, unless `Config.require_auth` is set,
  which fails the connection, as libpq's `require_auth=!none` does.

MD5, Kerberos, GSSAPI, and SSPI fail the connection with a message saying so. The
password's bytes in `c` are zeroed once the server accepts it, or when the connection
fails; the `Config` the caller passed still holds it.

## Limits

- `MAX_COLUMNS` (128) columns per row: a RowDescription or DataRow with more fails the
  connection.
- `Config.max_message` per message, by the length its head gives: `DEFAULT_MAX_MESSAGE`
  (64 MB) unless the program sets it, up to `MAX_MESSAGE` (1 GB), Postgres's own limit
  on a field. `step` checks it as soon as a message's 5-byte head has arrived, and a
  longer message fails the connection with "a message is longer than
  Config.max_message", so neither the caller nor the facade grows its input for it.
  Raise it for a program that reads larger rows, such as big `bytea` or `text`
  values.
- `MAX_MESSAGE` per message the client writes: a longer one fails the connection
  with "a message is longer than MAX_MESSAGE" before any of it is sent
  ([Strings](#strings)).
- `MAX_ITERATIONS` (1,000,000) SCRAM iterations.
- `QUEUE` (1,024) entries waiting at once.
- `POOL_INPUT` (64 KB) per pooled query's answer, and so `POOL_INPUT - 1` per message
  on a pooled connection, or `Config.max_message` if lower.
- `POOL_WAITERS` (1,024) requests waiting for a connection, per worker.

## Not yet

- Queries in parallel on the facade, as [Layers](#layers) says.
- Host names for the pool, which goose-http's loop doesn't resolve.
- A Unix socket's directory in a `postgres://` URL.
- TLS: the package speaks to the server in the clear, so it suits a server on the same
  host or a private network. A URL whose `sslmode` asks for TLS is refused.
- Binary parameters, and readers for other types: floats, `numeric`, dates and times,
  `uuid`, and arrays. `pg::bytes` gives their raw bytes.
- Closing a prepared statement, cancel requests, COPY, and `LISTEN`.
