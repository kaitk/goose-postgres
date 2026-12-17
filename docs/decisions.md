# Decisions

The record of goose-postgres's design decisions, for contributors and agents: each
dated, with its reason and the trade-off that matters. How the package works, for its
users, is [architecture](architecture.md).

## Settled

- **After goose-sqlite.** SQLite needs no network code; this package waits on outbound
  connections in goose-http (2026-10-19).
- **SCRAM-SHA-256's hashes from goose-hash (2026-10-19).** SHA-256, HMAC, and PBKDF2
  come from that package, which WebSocket and JWT share.
- **The protocol in Goose, not libpq.** The wire protocol is message framing and type
  decoding, the byte work Goose is measured on. libpq does its own socket I/O, and in
  the Goose packages sockets are goose-http's. HttpArena's `async-db` rules also ask for
  an async driver with a pool of `DATABASE_MAX_CONN` connections (256 at `2d85137`,
  2026-10-18), which blocking calls on a lane can't give without a thread per
  connection. The cost is a client to write and keep correct, where libpq is the
  reference (2026-10-19).
- **The protocol without I/O.** As in goose-tls, a connection's state takes the bytes
  the program read and appends the bytes to send. The package opens no socket and
  never blocks, so one protocol serves three callers: goose-http's loop on epoll,
  io_uring, kqueue, and IOCP; the blocking facade below; and the tests, which replay
  bytes recorded from a server. It rejects an API that owns its sockets, which would
  tie the package to one of those (2026-10-19, goose-rest's task 052).
- **A blocking facade over the protocol, for lane jobs.** A use case that runs several
  queries, with business rules between them, runs as one job on a goose-rest lane and
  calls the facade, which sends, waits on the lane's socket, and returns rows, so its
  code reads top to bottom as in Hono, Elysia, or Spring. Its cost stays one job per
  use case, however many queries it runs. The alternative, each query a wait on the
  worker's loop, adds a request state per query to the route, and a repository
  function that runs two queries could no longer be called from a service function.
  A lane runs no event loop, so the facade's socket blocks (2026-10-19, goose-rest's
  task 052).
- **Single queries on the worker's loop.** A route that runs one query, as HttpArena's
  `/async-db` does, sends it on a connection the worker's loop owns and resumes when
  the rows arrive, with no lane between. That is the path HttpArena measures, and a
  lane would add two queue hops to it. The pool sits on goose-http's outbound
  connections (its task 053) (2026-10-19, goose-rest's task 052).
- **Pipelining in the protocol.** A program may queue many queries, each closed by a
  sync or sharing one, before reading any result; the server answers in order. Each
  queued entry (a parse, a query, or a sync) gets a sequence number, and the results
  come back as events carrying it, ending in exactly one of `PARSED`, `DONE`,
  `SUSPENDED`, `ERROR`, `SKIPPED`, or `READY`. After an error the server skips the
  rest of that sync's entries, and the protocol reports each one `SKIPPED`, so a
  caller matches every query to its outcome. The facade builds queries "in parallel"
  on one connection on it, as `Promise.all` does, in one round trip and without a
  connection per query (2026-10-19, goose-rest's task 052).
- **A transaction is a block whose failure path the compiler checks.**
  `pg::transaction(db) { tx => ... }` runs the block between `BEGIN` and `COMMIT`;
  `pg::fail`, and every facade call that fails, does `return e from` the catcher
  inside it, which rolls back and returns the error. A function that calls `pg::fail`
  compiles only where a transaction or `pg::run` encloses its calls: TypeScript
  libraries' convention of the transaction as the last parameter, enforced. It follows
  goose-rest's `rest::route` and `rest::fail` and goose-sqlite's `sqlite::transaction`.
  Goose can't name the block's result type before calling it, so a block that returns
  a value names a fixed-size type at the call, `pg::transaction<Order>(db) { ... }`,
  and one that builds a non-fixed value writes it into the caller's variables; the
  facade's task settles the form (settled below, 2026-11-12). It rejects errors returned by value through each
  repository function, which a caller can forget to check, and the stdlib's
  `exception`, for goose-sqlite's reason: a program's own `try` would catch the
  package's errors at the wrong type (2026-10-19, goose-rest's task 052).
- **The facade's API follows goose-sqlite's; the protocol's doesn't.** `pg::run`,
  `pg::fail`, `pg::transaction`, and the `Error` they carry, but for its code's type
  (below), match goose-sqlite's, so a program's data access reads the same on either
  database. The protocol is events over
  bytes, which SQLite's synchronous calls have no counterpart for (2026-10-19).
- **`pg::transaction(db) { ... }` is goose-sqlite's block: no parameter, one form,
  the errors returned.** It runs `BEGIN`, the block inside a `pg::run`, and `COMMIT`;
  on a failure it runs `ROLLBACK` and returns the error. `pg::fail` leaves the
  innermost `pg::run`, which inside the block is the transaction's, so a route reads
  the same against either database, and a block writes what it reads into the
  caller's variables, as `sqlite::transaction`'s do. A transaction can fail its
  caller (below), so it compiles only inside a `pg::run` or another transaction. This
  settles the open parts of "A transaction is a block whose failure path the compiler
  checks" (2026-10-19), and rejects what task 004 sketched for it: a
  `pg::transaction<T>` form returning the block's value, which needs a fixed-size type
  named at the call ([findings](goose-findings.md#a-blocks-result-cant-be-held-across-a-catcher-without-naming-its-type)),
  a `pg::Tx` parameter that only a transaction hands out, and a `pg::fail` that
  returns from a catcher only `transaction` calls, so that it compiles only inside a
  transaction. Each would make a route differ from its goose-sqlite form, and the
  last would need a second `fail` for code outside a transaction. The cost: a
  repository function that calls `pg::fail` compiles inside a bare `pg::run` too,
  where it fails that run rather than roll anything back (2026-11-12).
- **A transaction inside another is a savepoint, as in goose-sqlite.** The inner
  block runs `SAVEPOINT goose_postgres`, and `RELEASE goose_postgres` on success or
  `ROLLBACK TO` then `RELEASE` on failure, which also takes the transaction out of
  Postgres's failed state, so the outer block goes on. One name serves every depth,
  since `ROLLBACK TO` and `RELEASE` take the most recent savepoint of a name; a
  counter by depth would need a field in `Db` for one feature. When the whole
  transaction has ended inside the inner block, by a `COMMIT` or `ROLLBACK` the block
  ran or a broken connection, the inner `transaction` fails the enclosing block
  rather than return the error, so the outer block never goes on in autocommit. This
  carries out the nesting rule task 004 agreed on 2026-10-19 (2026-11-12).
- **A transaction whose block caught an error that failed it rolls back and returns
  `"25P02"`.** Postgres fails every statement after an error in a transaction, and
  answers `COMMIT` of a failed transaction with the tag `ROLLBACK` and no error, so
  a block that catches an error with a `pg::run` of its own would otherwise be
  reported committed. `transaction` reads the answers the block left unread, then
  checks ReadyForQuery's status, which `Db` already keeps, for `'E'` before it sends
  `COMMIT`. It rejects reading `COMMIT`'s command tag, which `exec` doesn't return
  and which would need a facade call of its own. This differs from goose-sqlite, where
  SQLite undoes only the failed statement and commits the rest (2026-11-12).
- **A connection that breaks while `COMMIT` waits gives `"08007"`.** The server may
  have committed before the connection broke, so `transaction` returns
  `transaction_resolution_unknown`, Postgres's code for that case, rather than the
  transport's error, which would read as a rollback. A connection that breaks before
  `COMMIT` is sent gives its own error: the server rolls back a session that ends in a
  transaction (2026-11-12).
- **`BEGIN` isn't pipelined with the block's first query, and `transaction` takes no
  options.** The block's first query isn't known when `BEGIN` goes out, so pipelining
  it would mean a `BEGIN` queued inside the next facade call, a field in `Db` and code
  on every call's path for one feature. Isolation levels and read-only transactions
  are a `SET TRANSACTION` statement at the start of the block, with no parameter to
  add. Both cost a round trip, which task 003's queries in parallel may revisit
  (2026-11-12).
- **The package is `pg`.** The entry is `pg.goose`, and programs write `pg::`, as task
  052's sketch does (2026-10-19).
- **The extended query protocol only.** Each query is `Bind`, `Describe` of the
  portal, and `Execute`, on a statement that `Parse` prepared, named or unnamed. The
  simple query protocol's `Query` isn't sent: it takes no parameters, and the several
  statements one message may hold can't be matched to entries. `BEGIN` and `COMMIT`
  go through `Parse` like any statement (2026-10-19).
- **Parameters as text, results in text or binary per query.** `Bind` sends every
  parameter in the text format, which the server converts to whatever type it inferred
  for `$n`. A binary parameter must match that type's width exactly, which the caller
  would have to know: in HttpArena's query `LIMIT $3` is `int8` and `price BETWEEN $1`
  is `int4`. The results' format is the caller's choice, one for all of a query's
  columns. Binary decodes integers without parsing; both decode to the same values
  (2026-10-19).
- **Every query describes its portal.** The `RowDescription` it brings gives the
  column types and formats the decoders read, per query, so pipelined queries on
  different statements decode right. It costs the server about 25 bytes per column per
  query; skipping it for a statement whose description the caller holds is the
  pipelining task's (2026-10-19).
- **The caller supplies SCRAM's client nonce.** The package does no I/O and has no
  source of entropy, and a nonce from the caller makes a recorded exchange replayable
  in tests. The cost: a caller that passes predictable bytes weakens SCRAM against an
  active attacker, so the facade and the pool take them from the system, through
  goose-hash's `hash::random_bytes` (2026-10-19).
- **Authentication by SCRAM-SHA-256 or a cleartext password only.** Postgres hashes
  passwords with SCRAM by default since version 14, and HttpArena's Postgres 18
  container authenticates with it. Cleartext serves `password` lines in
  `pg_hba.conf`. MD5, deprecated from Postgres 18, fails with a message, as do
  Kerberos, GSSAPI, SSPI, and `SCRAM-SHA-256-PLUS`, which needs TLS's channel binding.
  The password goes into SCRAM as given, without SASLprep, which changes nothing for
  printable ASCII (2026-10-19). Cleartext is opt-in since 2026-10-19 (below).
- **A cleartext password only when the settings allow it, and never after SCRAM.**
  `Config.allow_cleartext`, `false` by default, decides whether the client answers a
  server's request for the password in cleartext (authentication code 3); without it
  the connection breaks with a reason, as libpq's `require_auth` refuses a method.
  Without TLS, any server or anyone on the path could otherwise ask for the password
  and read it. A request after SCRAM began is refused whatever the setting, since a
  server that proved, or started proving, it knows the password has no reason to ask
  for it again: `Conn` records that SCRAM began. The cost: a `password` line in
  `pg_hba.conf` needs the program to set the field, and a URL can't set it. This
  amends the decision above, which answered every cleartext request (2026-10-19).
- **A login with no password accepted unless `Config.require_auth` refuses it.** A
  server, or anyone posing as one, can send AuthenticationOk without asking for the
  password, as a `trust` line in `pg_hba.conf` does. The client accepts that by
  default, as libpq does, so a `trust` setup keeps working; `require_auth`, a bool,
  fails the connection unless SCRAM completed or the password went in cleartext
  first, which is libpq's `require_auth=!none`. A bool rather than libpq's list of
  methods, since `allow_cleartext` already chooses between the two methods the
  package has. The cost: a URL can't set it, as it can't set `allow_cleartext`
  (2026-12-10).
- **A URL's `sslmode` is read, and TLS modes are refused.** `parse_url` accepts
  `sslmode` `disable`, `allow`, and `prefer`, and none, all of which connect without
  TLS, and fails on `require`, `verify-ca`, and `verify-full`, and on other values;
  the facade's `connect` and `open` then fail with `"08001"` and a message saying TLS
  isn't supported yet. A program that asked for TLS must not get a connection in the
  clear without knowing. The query string's other parameters are still ignored
  (2026-10-19).
- **SCRAM's iteration count is capped at 1,000,000.** The client's PBKDF2 time grows
  with the count the server sends, so a hostile server could stall a connection, or a
  lane, for as long as it likes. Postgres's default is 4096; a count above the cap
  breaks the connection with a reason. The cost: a server set above 1,000,000
  iterations can't be reached (2026-10-19).
- **A cap on a message's size, per connection: `Config.max_message`, 64 MB by
  default.** A server, or anyone between it and a client without TLS, could announce
  a message of nearly 1 GB, Postgres's limit on a field, on every connection, and the
  facade would hold that much input for each: a pool of 256 connections, or many
  lanes, could be made to hold far more than the host has. `step` checks the length in
  a message's head against the cap the connection took from its `Config` at `start`,
  and breaks the connection with a reason before any caller grows a buffer for the
  rest. One check in the protocol layer covers the facade, and any caller that grows
  its input only as `step` reads it. The check sits in `Conn` rather than in the
  facade's `Db`, so callers of the protocol get it too, and in `Config`, since
  `start` resets `Conn`. 64 MB is far above any row a web program reads (HttpArena's
  50 rows are about 8 KB) and a sixteenth of the 1 GB limit; `MAX_MESSAGE` stays the
  most a program may set. The cost: a program that reads larger rows, such as big
  `bytea` values, must raise it (2026-10-23, task 006).
- **A NUL byte in a name or SQL is refused before anything is sent.** The protocol's
  strings end at a NUL, so `x\0options\0-c` as a user would add startup options the
  program never meant. The protocol layer does no I/O and has no error return in its
  writers, so a writer given such a string appends nothing for its message and breaks
  the connection with a reason: `start` for the user or database, `parse` for the
  name or SQL, which returns -1, and `execute` for a `bind` whose names hold one,
  which returns -1 and drops the Bind from `out`. The facade checks first, so its
  connection stays usable: SQL with a NUL fails the call with `"22021"`, Postgres's
  own code for a NUL in text, and settings with one fail `connect` with `"08001"`.
  `parse_url` refuses a `%00` or a raw NUL in any part. It rejects aborting, as
  queuing past `QUEUE` does, since the strings may come from a request, and a bool
  result on each writer, which changes every caller for a case they rarely meet
  (2026-10-19).
- **A message longer than `MAX_MESSAGE` is refused before it is written.** The
  protocol's length fields are 32 bits, so a parameter or SQL of 4 GB or more would
  wrap its message's length, and the server would read the rest of it as messages of
  its own. `parse` checks the length before it writes, `param` before it copies a
  parameter, marking the `Bind` in its length field as `count` does, and `execute`
  checks the whole `Bind`, names included; each refuses as for a NUL, appending
  nothing and breaking the connection, as Postgres ends a session on a message over
  its limit. The facade and the pool send nothing once the connection broke, and
  fail with `"08006"`. It rejects a check in `put32`, which has no error return, and
  aborting, since a parameter may come from a request (2026-10-30, task 008).
- **A statement the server dropped makes the facade forget its statements.** `DISCARD
  ALL` and `DEALLOCATE ALL`, which a program or a pooler in front of the server may
  run, drop the statements the facade prepared, and the next call on one fails with
  `"26000"` (`invalid_sql_statement_name`). On that error the facade forgets them
  all, so the call after prepares again. The call that found out still fails, rather
  than retry: inside a transaction the error has already aborted it, and a retry
  there would fail too. It rejects tracking those commands in the SQL the
  facade sends, which misses them when another client or a pooler runs them
  (2026-10-19).
- **A fixed-size connection state.** `pg::Conn` holds the queue of waiting entries
  (1,024), the current columns (up to 128), and the authentication state inline, so a
  pool keeps its connections in one array of slots. A row with more columns, or more
  entries queued, is a limit for the program to raise, not a reallocation
  (2026-10-19).
- **Tests replay bytes recorded from Postgres 18, the version HttpArena runs.** Each
  test program talks to the server through a small relay: under `test/run_tests.py` it
  replays a capture from `test/data/`, checking each message the client sends against
  the recorded one, and in the live run `scripts/relay.py` connects it to a Postgres in
  Docker and can record a new capture. The relay is test-only Python, because Goose has
  no sockets outside goose-http and the package keeps none (2026-10-19).
- **The facade runs over a transport the caller supplies.** `pg::Db<T>` holds a
  transport of any fixed-size type `T`, and the facade calls three functions on it by
  name: `pg::send(t, bytes) -> bool`, which sends all of `bytes`;
  `pg::receive(t, into) -> bool`, which waits and appends at least one byte; and
  `pg::close(t)`. `false` means the connection is gone, and the facade turns it into an
  error through `pg::run`. Goose checks a generic body per instantiation and resolves
  its names where it is defined, so the overloads for `T` are declared into namespace
  `pg` (`fn pg::send(t: Socket&, ...)`) by whoever provides `T`, as goose-http's loop
  reaches TLS through overloads that its module `http.tls` adds. The package keeps no
  socket and imports no goose-http; the tests' transport replays captures and runs live
  through the relay (`test/lib/wire/wire.goose`), and a faked server tests the
  failures (`test/lib/fake/fake.goose`). goose-http's blocking socket plugs in with three one-line
  overloads, in an optional module of this package that imports goose-http, as
  `http.tls` does goose-tls, so only programs that import that module declare
  goose-http (agreed 2026-10-19, over the adapter in goose-http or in each program).
  It rejects a socket opened
  by the facade, which would make the package depend on goose-http before goose-http's
  task 053 settles that socket, and function values the caller passes, which Goose
  can't store in `Db` (spec §7.6). The cost: a transport's overloads live in another
  package's namespace, and a type without them fails to compile where the facade
  calls them, with "no matching overload for call to send" (2026-10-19).
- **An error's code is the SQLSTATE, as text.** `pg::Error` is `{ code: u8[..5],
  message: u8[] }`, goose-sqlite's two fields, with the code as Postgres sends it,
  such as `"23505"`. SQLSTATEs have letters (`"28P01"`, `"P0001"`, `"XX000"`), so an
  integer would need an encoding a program decodes before comparing against
  Postgres's documentation, and the code would print as a number nobody can look up.
  Constants name the codes a program tests for (`pg::UNIQUE_VIOLATION`), and
  `pg::class(code)` gives the class, `"23"`, as `sqlite::primary` gives SQLite's
  primary code. The facade's own errors take SQLSTATEs too: `pg::fail(message)`
  raises `"P0001"`, Postgres's `raise_exception`; a transport that fails, or a server
  that breaks the protocol, `"08006"`; a call on a connection that broke or isn't
  open, `"08003"`; a server that ends the connection with an error, its own code. The
  cost: comparing codes compares five bytes, not one integer, and `Error.code` has
  another type than goose-sqlite's, so code that tests codes differs between the two
  databases (2026-10-19; kept as text, agreed 2026-10-19).
- **A query hands each row to a block.** `pg::query(db, sql, params...) { r => ... }`
  calls the block with a `pg::Row` for each row as it arrives, and returns the count.
  A row is a view into the connection's input, valid inside the block, so a large
  result is never held whole, and the block copies what it keeps into the caller's
  variables, as goose-sqlite's `step` loop does. Goose itself rejects a facade call on
  the same connection inside the block ("it shrinks db while db is still used"),
  since the next call reuses the bytes the row views. It rejects collecting rows into
  an array the facade returns, which would allocate every row, and an iterator the
  caller steps, which Goose's lack of stored function values and of references held
  across calls makes awkward (2026-10-19).
- **Parameters are a query's trailing arguments, up to eight, or a `pg::Params`
  list.** Each is bytes, an integer, a bool, or `pg::NULL`, sent in the text format as
  the protocol's `param` sends it. Goose has neither variadic functions nor defaults
  for untyped parameters, so `query` and `exec` have an overload per count from 0 to
  8, the shorthand. For more, or for a list built in a loop, `var p = pg::Params
  { .. }; pg::param(p, v); ... pg::query(db, sql, p) { r => ... }`, and
  `pg::exec(db, sql, p)`, take up to 65535 parameters, Postgres's limit (agreed
  2026-10-19). `Params` is `{ count, bytes: u8[>..] }`: each parameter is kept
  already encoded as `Bind` writes it, its 32-bit length and its text, in the one
  resizable field a struct may have, so a call copies the list into its `Bind` in
  one append, and a list costs one buffer however many it holds. The same `param`
  overload that adds a value to a `Bind` takes a `Params`, so no `query` overload is
  added for it. It rejects an array of tagged values, one element per parameter,
  which an ADT array would store with a tag and a variable-size payload each and
  encode again at every call (2026-10-19).
- **More than 65535 parameters fail the query, not the program.** The count can't
  fit `Bind`'s 16-bit field. A list may be built from a request, so a parameter past
  65535 no longer aborts, as it did (2026-10-19): `count` marks the `Bind` in its
  length field, which holds 0 until `end` writes it, and `execute` drops a marked
  `Bind` and returns -1 with the connection usable, since the entries before it,
  such as its statement's `Parse`, may already be queued. The facade and the pool
  send those with the sync, and fail the query with `"54023"` (`too_many_arguments`)
  once the server has answered them, so the statement a `Parse` prepared is kept.
  A `Params` past 65535 counts its parameters without keeping their bytes. The
  cost: a round trip for a query that never runs (2026-10-30, task 008).
- **Statements are prepared once per connection, by name.** The first time a
  connection runs a SQL text, the facade sends `Parse` with the name `gp<k>`, in the
  same write as the query, and keeps the text once the server answers `PARSED`; later
  runs send only `Bind` and `Execute`. A parse that fails isn't kept. `Db` keeps up to
  `STATEMENTS` (64) names and `STATEMENT_TEXT` (16 KB) of SQL inline, since a struct
  has one resizable field and the input is it; past either, a query parses as the
  unnamed statement each time, which costs a parse but stays correct. Prepared
  statements outlive a rolled-back transaction in Postgres, so a savepoint's
  `ROLLBACK TO` loses none of them. A connection made again forgets them
  (2026-10-19).
- **The facade asks for rows in the text format.** Every type then reads as
  `pg::text`, including those the decoders don't know yet (`numeric`, dates, `uuid`),
  where binary would give bytes a program would have to decode. Binary saves parsing
  integers; the pool, which HttpArena measures, chooses its own format. Text stays
  until a measurement on the facade shows binary matters (agreed 2026-10-19).
- **A failed call leaves the connection ready for the next.** A server's error is
  held until the sync's `READY`, then fails the call, so the next call starts on an
  idle connection. A failure that leaves a call early, from the row block or from a
  transaction's catcher, leaves answers unread, and the next call reads and drops
  them before it sends. A transport that fails, a FATAL error, or a protocol break
  marks the connection broken: every later call fails with `"08003"` until
  `pg::connect` runs on a new transport. `pg::close` sends `Terminate` and closes the
  transport, and never fails, so it runs after any error (2026-10-19).
- **goose-http's outbound socket serves both the facade and the pool.** goose-http's
  task 053 answered what a lane gets (2026-10-19): blocking calls, each with a time
  limit in milliseconds (-1 for none), that report failure by their result rather
  than abort. `http::connect(host, port, ms) -> Socket, Error` opens the connection,
  `http::send_all(s, data, ms) -> Error` sends all of `data`, `http::recv(s, buf, ms)
  -> i64` waits for bytes and returns how many it put into `buf`, 0 once the server
  closed, `-ETIMEDOUT`, or `-code`, and `http::hangup(s&)` closes it. A host is
  `localhost`, an IP address, or `unix:PATH` for a Unix socket. `http::Socket` is a
  fixed-size handle, `{ fd }`, so `Db` holds it by value, and the facade's three
  overloads map onto `send_all`, `recv`, and `hangup`. `recv` fills a slice, not a
  growing buffer, so the overload grows the input before it reads. Task 005's pool
  uses the same socket on the worker's loop, without blocking: `http::connect_start`,
  `http::wait_socket` until the socket is readable or writable, then the
  non-blocking `http::recv(s, buf)` and `http::send(s, data)`. goose-http runs that
  half on `serve_epoll` only; `serve`'s loops fail `wait_socket` with `ENOSYS`
  (since 2026-10-22, `serve`'s io_uring loop waits on sockets too: see the pool's
  loops below).
- **A lane opens its connection with `pg::open`, in module `pg.socket`.** The module
  `socket.goose` declares `pg::Socket`, `{ s: http::Socket, ms }`, with the three
  overloads, and `pg::open(db, cfg or url, ms)`, which closes `db` when it is open,
  connects the socket, and runs `pg::connect`:
  `var db = pg::Db { t: pg::Socket { .. }, .. }; pg::run() { pg::open(db, cfg, 5000);
  ... }`. A connect that fails fails `open` through `pg::run`, with
  `"08001"` and goose-http's call and error, so the program learns why, where a
  transport that couldn't connect would fail the first send with only "sending to the
  server failed". The one call also makes a broken connection again. `ms` limits each
  wait, the connect, every send, and every receive, so a query that runs longer than
  `ms` before its first byte arrives breaks the connection; `-1` waits without limit.
  A host that starts with `/` is a directory holding the server's Unix socket,
  `.s.PGSQL.<port>`, as in libpq, which `open` passes to goose-http as `unix:PATH`.
  It rejects `pg::socket(cfg, ms) -> Socket`, built in `Db`'s initializer outside
  `pg::run`, which can't fail with a reason and leaves the reconnect to the program
  (2026-10-19).
- **A pool per worker, sized by the program, opened as requests need it.** goose-http
  wakes the exchange that waits on a socket on the worker that armed it, so each
  worker keeps a `pg::Pool` of its own, built in the worker before it serves:
  HttpArena's `DATABASE_MAX_CONN` divided by the workers, at least one each. A
  connection opens when a request finds none idle and the pool isn't at its size, on
  the loop (`connect_start`, SCRAM, then the query), so a program starts without the
  server and nothing waits for 256 logins at startup. The cost is goose-http's
  (2026-10-19): an idle connection on one worker can't serve another's request, and
  SCRAM's PBKDF2, 4096 iterations at Postgres's default, runs on the worker's
  thread once per connection (2026-10-23, task 005). A connection's slot, with its
  64 KiB input, is added the first time a request finds none idle or free, not when
  the pool is built: built up front, each slot and the copies Goose makes while
  building it touched four 64 KiB data-stack regions in every worker, also in a
  program that never queries. HttpArena's entry at 64 workers (Tiamat, WSL2 kernel
  6.18, 6 runs each) fell from 73 to 57 MiB idle, from 187 to 177 MiB at its
  static-h2 peak, and from 287 to 269 MiB at its async peak with 32,000 connections,
  at the same rate. The cost is a slot added on the request path, once per slot
  (2026-12-17).
- **A request with no idle connection waits in a queue, and isn't pipelined onto a
  busy one.** The pool keeps a ring of the waiting exchanges' mail addresses
  (`POOL_WAITERS`, 1,024, per worker); a request that ends hands its connection to
  the first that still waits, by mail from the worker to its own box, and one that
  no longer waits is skipped. Pipelining would keep a busy connection's next query
  queued at the server, but a Postgres backend runs one query at a time, so it saves
  only the gap between one answer's ReadyForQuery and the next query, a mail and a
  send, against HttpArena's sequential scan of 100,000 rows. It would also cost
  more: only one exchange can wait on a socket, so the one reading would have to
  hand each later answer, or the turn to read, to the exchange it belongs to, with a
  queue of exchanges per connection. It rejects a retry on a short timer too, which
  wakes requests that still can't run. The cost: a request waits for a whole
  query's turn, and one mail per hand-over (2026-10-23, task 005).
- **A connection belongs to the exchange whose address it holds, while that
  exchange waits.** Each connection records its owner's mail address. A request
  that finds none idle takes, before it queues, one whose owner no longer waits
  (`http::mail_live` false), and reads and drops the answers to the queries sent
  before its own, by their entry numbers, so the connection and its session are
  kept. So the pool needs no call when an exchange ends without its answer: Plod,
  for one, gives such a route neither its `TIMEOUT` nor `CLOSED`. A program that
  does pass them on gives the connection back at once: at `CLOSED`, as it is; at
  `TIMEOUT`, closed, since a server that didn't answer in time may not answer.
  It rejects a release the program must call, which a program that misses an event
  would leak a connection by, for good (2026-10-23, task 005).
- **The pool reads a query's whole answer before the first row goes to the
  block.** Each connection has a buffer of `POOL_INPUT` (64 KB), inline in its slot,
  and the block runs for every row in the call that finds the answer's
  ReadyForQuery there, so a route writes its rows straight into its response and
  answers in that call, with no request state per row and no response held open
  across calls. HttpArena's 50 rows are about 8 KB. An answer longer than the buffer
  fails the request and closes the connection, and a pooled connection's
  `max_message` is at most `POOL_INPUT - 1`. Larger results belong on a lane, with
  the facade, which reads row by row (2026-10-23, task 005).
- **A pool failure is the route's to answer.** `pg::query` on a pool returns
  `pg::FAILS`, with the SQLSTATE in the request's `Ticket` and the reason in the
  pool, when the server can't be reached, refuses or ends the session, breaks the
  protocol, or answers with an error, and HttpArena's route answers
  `{"items":[],"count":0}`. A connection that failed is closed, and the next
  request to take it connects again. Before it sends, a request reads what an idle
  connection holds, so one the server ended while it was idle, as after a restart,
  is opened again for that request rather than failing it (2026-10-23, task 005).
  That read stays, though under load it finds nothing every time: skipping it on a
  connection used moments ago would fail a query on a connection the server closed
  meanwhile, at its answer, rather than open it again first (2026-12-12).
  Reading an answer stops at a recv whose bytes end with a ReadyForQuery, where
  Postgres flushes, rather than at the recv that finds nothing more: what comes
  later stays in the socket, and `wait_socket`'s level-triggered wait wakes for it.
  Row bytes that only look like a ReadyForQuery cost one wait more, since the
  answer is still checked whole (2026-12-12).
- **Statements are kept per pool and prepared per connection.** The pool keeps
  each SQL text once, as the facade does, up to `STATEMENTS` (64) and
  `STATEMENT_TEXT`; a connection marks which it has prepared in a 64-bit mask, and
  sends `Parse` with the first query that uses one there, in the same write. The
  mark is set when the Parse is sent, so a query queued behind it binds the name;
  a Parse that fails clears it. Results come in the text format, as the facade's
  do: a JSON answer copies integers and `jsonb` as their text (2026-10-23, task
  005). A Parse that fails with `"42P05"` (`duplicate_prepared_statement`) leaves
  the mark set, since the connection has the statement. A request that goes before
  its Parse fails leaves that mark set, and the next query on it fails with
  `"26000"`, which clears them all; each statement the connection still has then
  fails once with `"42P05"`, not on every run (2026-10-30, task 008).
- **The pool runs on `serve_epoll`'s loop and on `serve`'s on io_uring.**
  goose-http waits on sockets there since 2026-10-22 (its task 053), which amends
  the decision above that put the pool on `serve_epoll` only. On `serve`'s emulated
  ring and on IOCP, `wait_socket` fails with `ENOSYS`, and every pooled query fails
  with that reason. The module is `pg.pool`, beside `pg.socket`, which it imports
  for the server's address (2026-10-23, task 005).
