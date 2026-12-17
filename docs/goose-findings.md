# Goose findings

Gaps, bugs, and surprises in the pinned Goose compiler and stdlib, found while building
this package. Each entry has a minimal program that shows it, the Goose commit it was
found on, the workaround used here, and whether it has been reported upstream.

The entries come in two parts: [bugs](#bugs), where Goose does something wrong or other
than its spec says, then [feature requests](#feature-requests), for what it lacks. Each
part runs from the least work a fix is expected to take to the most, so the cheap fixes
come first. The order is an estimate from reading the compiler. Place a new entry where
its expected work puts it, and delete an entry once the pin has its fix: git keeps it.

## Bugs

None yet.

## Feature requests

### A block's result can't be held across a catcher without naming its type

Found on `3ee3871` (`v2026.2`), task 004. Status: open; not reported

A function that runs a block inside a catcher, so that a `return ... from` the catcher
can leave it, must keep the block's value in a variable declared outside the catcher.
Goose gives no way to declare that variable at the block's result type: a `let`
without an initializer needs a type, and there is no `typeof`. The caller must name
the type, and `default<T>()` limits it to a fixed-size one.

    struct Error { code: i64 }
    fn attempt<F>() -> Error[] { F(); return []; }

    fn guarded<F>() {
        let r;                                 // error: a declaration without an
        let failed = attempt() { r = F(); };   // initializer needs a type
        return r, failed;
    }

    fn guarded_as<T, F>() -> T, Error[] {      // compiles: the caller names T
        var r = default<T>();                  // and T must be fixed-size
        let failed = attempt() { r = F(); };
        return r, failed;
    }

Expected: a way to name a function value's result type, such as `result<F>` or a
`let r: typeof(F())`, or a `let` without an initializer whose type the first
assignment gives, so that `let v, err = guarded() { ... value };` works for any type,
non-fixed ones built in the caller's destination.

Workaround: `pg::transaction` returns only the errors, and its block writes what it
reads into the caller's variables, as goose-sqlite's does (task 004, 2026-11-12).

### A large fixed value pushed onto an array is built through copies, each on a stack of its own

Found on `052dc6f` (`v2026.6`). Status: open; not reported

`a.push(S { .. })` with a fixed struct over 4 KiB builds the struct's default array in
a temporary on one data stack, the struct in a second, copies it to a third, and then
copies that into the array's own stack. Every stack keeps its pages once its top drops,
so a 64 KiB struct leaves four 64 KiB regions touched, 272 kB of RSS where 68 would do,
plus each region's page tables (8 KiB each at the default reservation). A pool of one
slot of `input: u8[65536]` built in each of 64 workers cost Plod's HttpArena entry
16 MiB, whether or not it ever queried (Tiamat, WSL2 kernel 6.18, 2026-12-17).

    import std;
    import os;

    // A field of /proc/self/status, in kB.
    fn status_kb(field: const u8[:]) -> i64 {
        var text: u8[>..] = [];
        guard read_file("/proc/self/status", text) else { return -1; }
        var at = find(text, field);
        var n: i64 = 0;
        for c in text[at + field.len..] {
            if c >= '0' && c <= '9' { n = n * 10 + (c - '0'); }
            else if n > 0 { break; }
        }
        return n;
    }

    struct Inner { a: i64 = 0 }
    struct Slot { n: i64 = 0, c: Inner, input: u8[65536] }
    struct Pool { size: i64 = 0, slots: Slot[>..] }

    fn pool(size: i64) -> Pool {
        var p = Pool { size: size, .. };
        for i in size { p.slots.push(Slot { c: Inner { .. }, .. }); }
        return p;
    }

    fn main() {
        let before = status_kb("VmRSS:");
        var p = pool(1);
        print("one 64 KiB slot: VmRSS ", status_kb("VmRSS:") - before, " kB more, ", p.slots.len, " slot");
    }

Built with `goose build --cc gcc`, it prints 272 kB. Expected: the struct built in the
array's new element, which touches only its 68 kB.

Workaround: `pg::pool` adds a slot when a request first needs one, so only a worker
that queries pays for it ([decision](decisions.md#settled), 2026-12-17).
