# 002 — flock is per-fd, cross-process, and NON-COUNTED

> v1.12.0 "P2 concurrent readers". *What can't I derive from the code alone?*
> Patra's reader/writer arbitration rests on three `flock` semantics that are
> not visible in the call sites — and one of them (non-counted) is a footgun.

Patra's cross-handle / cross-process reader-writer arbiter is the per-fd
advisory `flock` syscall, wrapped in `src/file.cyr:120-129`:

- `patra_lock_sh(fd)` → `LOCK_SH` (shared / read)
- `patra_lock_ex(fd)` → `LOCK_EX` (exclusive / write)
- `patra_unlock(fd)` → `LOCK_UN`

Readers take `LOCK_SH` for the whole SELECT (`_patra_query_exec`,
`src/lib.cyr:1289`); writers take `LOCK_EX` (every `_exec_*` choke point).

## Three non-obvious properties

**(1) Conflicts span open-descriptions and processes.** `flock` locks
conflict across *different fds / open-file-descriptions on the same file*
and across processes — not just within one fd. So a writer's `LOCK_EX`
blocks until **any** reader's `LOCK_SH` releases, even on a different handle
or a different process. This is exactly what makes the connection-per-thread
model safe: each thread owns its own fd, and flock — not an in-process
mutex — arbitrates reader-vs-writer on the file (see ADR 0002).

**(2) flock is NON-COUNTED.** A nested `LOCK_SH`/`LOCK_EX` on the same fd is
a no-op, and a **single** `LOCK_UN` fully releases regardless of how many
times the lock was "taken". There is no re-entrancy depth counter. The
footgun: any wrapper that grabs `LOCK_SH` while an outer lock is already
held on that fd, then later calls `LOCK_UN`, **silently drops the outer
lock** — the file is now unlocked even though the outer caller believes it
still holds it. Any new lock-taking code path must respect this: do not
assume nesting bookkeeping exists.

**(3) Reader-vs-writer mutual exclusion is the cache's coherence boundary.**
Because `LOCK_SH` and `LOCK_EX` are mutually exclusive, a reader holding
`LOCK_SH` for its entire query **excludes any committing writer** for that
whole span. Consequence for the shared page cache (note 003): the cache only
needs to be coherent *across the lock boundary* — never concurrent with a
live same-file writer. The only contention that remains on the cache mutex
is reader-vs-reader.

## The result-read gap — CLOSED in v1.12.8

*(Historical — as written at v1.12.0:)* Post-query `patra_result_read_bytes` /
`patra_result_read_text` walked the BYTES/TEXT chain with **no lock
held** — they ran *after* the query's `LOCK_SH` was released by
`_patra_query_exec`. So the property-(3) exclusion did **not** cover the
lazy materialization of BYTES/TEXT result values.

**Update 2026-07-03 (v1.12.8, annotated 2026-07-16):** the gap is closed.
`_rs_materialize` (`src/lib.cyr`) snapshots every BYTES/TEXT cell of the final
result set into an owned heap buffer **while the shared flock is still held**;
the flock is now held through ORDER BY / LIMIT / projection and released only
at return. `read_bytes` / `read_text` are pure memcpys from the snapshot — no
chain walk escapes the lock window anymore. See note 003's matching update and
CHANGELOG [1.12.8].


## Transactions depend on this property — and were broken by it (v1.13.3)

Property (1) — one `LOCK_UN` releases the lock no matter how many times it was
taken — is exactly what made explicit transactions unsafe until v1.13.3.

`patra_begin` took `LOCK_EX` and set `DB_TX`, but `DB_TX` was read **only** in
`patra_begin` / `patra_commit` / `patra_rollback`. Every `_exec_*` and the query
path ran its own unconditional `patra_unlock(fd)` on the way out, so the *first*
statement inside a transaction released the transaction's lock outright. Worse,
`_patra_query_exec` took `patra_lock_sh` — inside a transaction that is an
EX→SH **downgrade** before the release, briefly publishing a shared lock other
readers could join.

Measured from a second open file description (which contends exactly as a second
process does):

| point | before v1.13.3 | after |
|---|---|---|
| after `patra_begin` | EXCLUSIVE | EXCLUSIVE |
| after 1st statement in txn | **FREE** | EXCLUSIVE |
| after `SELECT` in txn | **FREE** | EXCLUSIVE |
| after `patra_commit` | FREE | FREE |

From the first statement until commit, another process could take `LOCK_EX` and
write the same file — and a later `patra_rollback` would restore before-images
over its committed pages via raw `sys_write`.

**Fix**: statements defer to the transaction. `_tx_unlock` / `_tx_lock_sh`
no-op while `DB_TX` is set, so commit/rollback own the lock end to end. The
`patra_lock_ex` sites are deliberately left alone — re-acquiring a held
exclusive lock is a harmless no-op under property (1), and leaving them keeps
statements correct even if the `DB_TX` bookkeeping were ever wrong.

This defect was written down as an action in the 2026-04-21 audit (§3.5) and
never dispositioned or run; running it four months later is what found it.

## Waiting for it, and the statement mutex (v1.17.5)

An autocommit write holds the process-wide statement mutex (`_patra_mtx`) and
takes `LOCK_EX`. A transaction holds `LOCK_EX` and takes the mutex, when its
thread runs an autocommit statement on *another* database. Those are opposite
orders, so **a thread that holds the mutex never waits for a file lock**.
`_stmt_flock` (`src/lib.cyr`) asks with `LOCK_NB`; when another descriptor has the
lock it lets the mutex go, waits, and takes it again. Until 1.17.5 it waited with
the mutex held: a program with a transaction open on A, another thread waiting to
write A, and a log written to B from inside the transaction, stopped for good.
(1.14.0 had seen to the statements of the handle in the transaction, which take
no mutex.)

Property (2) is why that needs a second mutex. While a statement waits with the
statement mutex let go, a second thread's statement **on the same handle** would
take the lock with it — one descriptor, one lock — and its `LOCK_UN` would leave
the first writing without one. `DB_MTX`, a cell in the handle, is held by an
autocommit write from end to end, before anything else, so one statement at a
time has the use of a handle's lock. The order is `DB_MTX`, the file's lock, the
statement mutex.

Whether there is a mutex to let go is asked of the thread (`TLS_STMTMTX`), not of
`DB_TX`. A caller who runs statements beside another thread's transaction on the
same handle has to serialize them itself (the note on `_patra_mtx` in
`src/lib.cyr`). One that does not, and whose statement begins inside the
transaction and reaches the file after its end, has taken no mutex: letting it go
would release another thread's, and taking it back would leave it taken, with
every autocommit write in the process waiting for it.

agnos keeps the plain wait: it runs one thread, and its `flock` does not say why a
lock was refused, so "somebody has it" cannot be told from "no lock to be had".
