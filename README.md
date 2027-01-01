# Patra

> **Patra** (Sanskrit: पत्र — document, record, leaf) — Structured storage and SQL queries for Cyrius. The sovereign database.

## What It Does

- **SQL subset** — CREATE TABLE, CREATE INDEX, ALTER TABLE (ADD / DROP COLUMN + RENAMEs), DROP TABLE, INSERT (with `OR IGNORE`), SELECT (*, column list, aggregates), WHERE (including LIKE), UPDATE, DELETE, ORDER BY, LIMIT, VACUUM
- **Aggregates** — COUNT(*), and SUM, MIN, MAX over INT columns, with WHERE support
- **B-tree storage** — pages in a single `.patra` file, crash-safe with WAL + flock on Linux; a process that dies mid-transaction is recovered before the next statement on any other handle (since 1.16.0; other targets: [SECURITY.md](SECURITY.md#supported-deployments))
- **Indexes** — B-tree indexes on INT *and* STR columns (STR keys via djb2-64 hash + verify-on-hit): one primary index per table, plus up to seven named ones (`CREATE INDEX name ON t (col)`, since 1.17.0); `ORDER BY <indexed INT column> … LIMIT n` walks the index and stops at the limit
- **Indexes are used for** `=`, ranges and `OR` lists of `=` in `SELECT`, and since 1.17.1 in `UPDATE`, `DELETE` and the aggregates too
- **Transactions** — BEGIN/COMMIT/ROLLBACK with write-ahead logging
- **Durability modes** — per-write fsync (default) or opt-in group-commit / batched fsync (`patra_set_sync_mode`)
- **Prepared statements + bind params** — `?` placeholders with `patra_prepare` / `patra_bind_*`; parse-once, dispatch-many
- **Concurrent readers** — `SELECT`s run in parallel (connection-per-thread, lock-free reads; since 1.12.0); writes stay single-writer. **a handle belongs to one thread** (corrected in 1.14.0 — see the Thread-safety note under Usage)
- **Zero dependencies** — pure Cyrius, no libsqlite3, no FFI
- **File locking** — `flock` for concurrent process access
- **Private files** — a new database is created `0600` and its WAL takes the database's mode on Linux (`0600` elsewhere); every descriptor patra opens is close-on-exec on Linux and macOS, so a program the host `exec`s inherits neither (since 1.17.0; an existing database keeps its mode; a `fork`ed child still shares them until it execs)
- **JSON Lines mode** — append-only log with structured queries (libro integration)

## Design Principles

- **Own the stack** — no C database underneath. Cyrius reads and writes the file format directly.
- **Small** — target compiled size: 5-10KB. The database engine smaller than most database *clients*.
- **Enough SQL** — not a full RDBMS. The subset that AGNOS services actually need: audit trails, config storage, agent state, knowledge indexes.
- **flock concurrency** — advisory file locking. Multiple processes can read and write one file on Linux and macOS; see [SECURITY.md](SECURITY.md#supported-deployments) for the caveats.
- **Fixed-size pages** — 4KB pages, B-tree index, sequential scan fallback for small tables.

## Architecture

```
patra/
  src/
    lib.cyr       — public API
    sql.cyr       — SQL parser (CREATE, INSERT, SELECT, UPDATE, DELETE)
    table.cyr     — table metadata, schema, column types
    btree.cyr     — B-tree index (insert, search, delete, iterate)
    page.cyr      — 4KB page layout, read/write, free list
    pcache.cyr    — opt-in shared page cache (default off)
    file.cyr      — .patra file format, header, flock locking
    where.cyr     — WHERE clause evaluation (=, !=, <, >, <=, >=, LIKE, AND, OR)
    row.cyr       — row encoding/decoding (fixed-width fields + chain refs)
    bytes.cyr     — variable-length chain storage (TEXT + BYTES) across overflow pages
    wal.cyr       — write-ahead logging, crash recovery
    jsonl.cyr     — JSON Lines append-only mode (libro compatibility)
```

## File Format

```
.patra file:
  [0-63]     Header: magic "PTRA", version, page_count, free_list_head, table_count
  [64-4095]  Table directory (schemas)
  [4096+]    4KB data/index pages
```

## Usage

```cyrius
include "patra/src/lib.cyr"

patra_init();                              # once, before use (and before threads)
var db = patra_open("events.patra");

# Create + insert
patra_exec(db, "CREATE TABLE events (id INT, ts INT, source STR, action STR)");
patra_exec(db, "INSERT INTO events VALUES (1, 1712345678, 'daimon', 'start')");

# Query — returns a result set; read with the patra_result_* accessors, then free
var result = patra_query(db, "SELECT * FROM events WHERE source = 'daimon'");
patra_result_free(result);

patra_close(db);
```

`patra_init()` is required, not optional. Without it `patra_open` returns `0` and
logs `patra: patra_init() has not run` (since 1.16.1; it used to die with SIGSEGV on
Linux, macOS and Windows). `patra_init` returns `PATRA_OK`, or `PATRA_ERR_IO` if an
allocation it needs is refused, or if the program's other libraries have left it fewer
than 13 of the 112 thread-local slots a process can claim (since 1.17.7; it used to
crash, or to use a word that was not its own). patra claims 14 and can do without the
last. A library that wraps patra can ask first:
`patra_initialized()` returns `1` once `patra_init` has succeeded. It is
process-wide, so it cannot vouch for a thread that has no TLS block (see the
*Concurrent readers* note below).

**A program that resets its heap (1.17.6)** calls `patra_init` once, like any other.
patra keeps nothing on `alloc()`'s heap, so `alloc_reset()` and an allocation scope
(`alloc_push`) leave it working, and leave the memory they give back alone: until
1.17.6 the next statement never returned, or patra wrote into the program's data.
Handles, prepared statements, result sets and an open transaction stay good across a
reset. Two things are the program's: **close a handle before losing its pointer**
(nothing can close the database afterwards, and a transaction left open on it holds the
file's lock, so the next statement on another handle waits for good), and bind text
again, since `patra_bind_text` stores the pointer it is given.

**Failures are reported (1.16.2).** A failed `fdatasync` is `PATRA_ERR_IO` from the
statement, `patra_flush`, `patra_set_sync_mode` or `patra_close`, and stays so for
that handle's flush and close until the database is reopened (Linux reports a
writeback error once, then lets a retried sync succeed over the lost writes). An
autocommit statement that fails this way **has been applied** but is not known to
be durable — do not blindly retry an `INSERT`. A `patra_commit` that cannot be made
whole and durable — a write it could not log, or a failed sync — is rolled back and
returns `PATRA_ERR_FULL` / `PATRA_ERR_IO`: treat a failed commit as rolled back.
`BEGIN` syncs pending BATCH writes first. A header
that fails verification fails the statement (`PATRA_ERR_PAGE`; a query returns
`0`). The 0 that a failed `patra_open` or `patra_query` returns is safe to pass
on: handle calls return `PATRA_ERR_IO`, and `patra_result_*` accessors return 0,
or -1 where -1 already meant "not that type", for a 0 result set or a row or
column outside it. A statement whose memory is refused fails (`PATRA_ERR_IO`; a
query returns `0`, never a partial answer) and leaves the file whole; outside a
transaction a multi-row `UPDATE` / `DELETE` keeps the rows it reached, and inside
one a statement that fails after writing makes `COMMIT` roll back. An `ALTER`
happens whole or not at all, and a page that cannot be read fails its statement
(1.17.1).

**One statement per call (1.17.1).** A statement ends at its last clause or a `;`,
and anything after it is `PATRA_ERR_SYNTAX`: `DELETE FROM t WEHRE id = 2` used to
empty the table, and `VALUES (1), (2)` to store one row. A `STR` value holds at
most 255 bytes (`PATRA_ERR_ROWSZ`) and no NUL (`PATRA_ERR_PARAM`); use `TEXT` or
`BYTES` for anything else. A prepared statement takes at most 32 placeholders.

**If a process dies** inside a transaction, the next statement on any handle undoes
it. Outside one there is no undo: an autocommit statement killed part-way leaves
the rows it had reached, findable by every index, and running it again completes
it. (Since 1.17.5. From 1.17.1 to 1.17.4 the next `INSERT` or `UPDATE` could cost an
index a row; `CREATE INDEX ON t (col)`, or an `ALTER TABLE` that adds or drops a
column, builds one again.)

**The optimized build (1.17.10).** patra is source that your program compiles, so the switch is your program's own:
`cyrius build --release` (or `CYRIUS_RELEASE=1`, or `release = true` under `[build]`; cyrius 6.8.8 or newer) optimizes
patra together with the rest of the program, on x86_64 Linux, Intel macOS and agnos, and gives the plain build on every
other target. On Linux patra then does the same work in 38 to 72 % of the plain build's instructions
([each benchmark in both builds](docs/development/BENCHMARKS.md#the-table)).

### Dependencies

**Patra has no external dependencies.** As of **v1.13.0** `cyrius.cyml` carries
zero `[deps.*]` blocks — everything patra needs, including
[sakshi](https://github.com/MacCracken/sakshi) (structured logging, called from
`sakshi_error` — the fold's entire sakshi surface since v1.13.10 removed the
`sakshi_set_level` call from `patra_init`), is folded into the cyrius stdlib and comes
from the version-pinned snapshot.

```toml
[deps.patra]
git = "https://github.com/MacCracken/patra.git"
tag = "1.17.10"
```

> ⚠ **If you are carrying a `[deps.sakshi]` block "required alongside patra",
> DELETE IT.** This README used to instruct exactly that, at `tag = "2.4.2"`, on
> the premise that "cyrius does not resolve transitive deps". **That premise is
> false and the instruction was harmful.** `cyrius deps` overlays a git dep's
> resolution *on top of* the `lib sync --full` snapshot, recursing through
> sibling manifests, on **every `cyrius build`** — so a pin at 2.4.2 does not
> merely fail to help, it **downgrades** `lib/sakshi.cyr` from whatever the
> toolchain folds (2.4.10 under cyrius 6.5.19) to 2.4.2, silently. The only
> signal is an unnamed "1 bundled lib(s) differ" shadow warning, and
> `cyrius deps --verify` cannot catch it because the lock is written *from disk*
> and records the downgraded file's hash.
>
> Patra is itself folded into the stdlib, so this affected consumers several
> levels away — measured as
> `agnosai -> bote -> [deps.libro] -> [deps.patra] -> [deps.sakshi] 2.4.2`.

patra's threading primitives, clock and CSPRNG come from the cyrius stdlib. A
consumer vendoring `dist/patra.cyr` by hand should declare the same leaves in its
own `[deps].stdlib` (`chrono` and `random` since 1.15.0), so that `cyrius deps`
vendors and locks them. The bundle carries its own `include "lib/…"` lines,
which resolve from the pinned toolchain, so a leaf left undeclared still builds.
It is just missing from your lock:

```toml
[deps]
stdlib = ["syscalls", "string", "alloc", "freelist", "io", "fmt", "str", "vec", "atomic", "sync", "thread_local", "chrono", "random", "sakshi"]
```

The bundle's sidecar, **`dist/patra.deps`, lists the same 14 leaves**, `sakshi`
included, and CI fails the build if its count and `[deps].stdlib`'s ever
disagree.

> ⚠ This paragraph asserted the opposite ("`dist/patra.deps` does not list
> `sakshi`") from v1.13.2 until v1.13.12, and used it as the premise for a
> clean-room-build argument. The sidecar *did* omit `sakshi` from ≤1.12.11
> through 1.13.1 — a `cyrius distlib` parser bug, fixed upstream in cyrius
> 6.5.28 — and the doc was never corrected once it stopped being true.

**Thread-safety**: **give each reading thread its own handle** (`patra_open`).
Concurrent `SELECT`s on one shared handle are *not* safe: see the ⚠ note under
*Concurrent readers* below. Auto-commit *writes* on a shared handle are
serialized across threads (and tested); explicit `patra_begin … patra_commit`
spans are *not*, so keep a transaction on one thread. Two transactions on two
databases, each on its own thread, run independently (since 1.16.2; before, their
B-tree inserts could destroy each other's indexes). Across **processes** the span is protected: since v1.13.3 statements
defer to the transaction's exclusive `flock` rather than releasing it, so a
transaction holds its lock from `BEGIN` to `COMMIT`/`ROLLBACK`.

**Concurrent readers (v1.12.0)**: `SELECT`s run in parallel — `patra_query` /
`patra_query_prepared` no longer serialize on the statement lock; writes stay
exclusive (single-writer). For read parallelism, use **connection-per-thread**:
each worker thread opens its own handle (`patra_open`) over the same file. The
per-fd `flock` (shared for readers, exclusive for writers) arbitrates across
handles and processes, and the OS page cache serves shared pages from RAM.
`patra_init()` is still called once on the main thread before spawning workers
(it installs that thread's TLS block); worker threads spawned via the cyrius
`thread` module inherit one automatically, but a foreign (non-cyrius) thread must
call `thread_local_init()` once before its first patra call.

**Threads that come and go (1.17.4)**: patra keeps a page slab and a parse scratch for
each thread that has called it, about 37 KB after one `INSERT`, and nothing runs at a
thread's end to free them. A thread that will end calls `patra_thread_release()` last;
without it that memory stays allocated for the life of the process. It returns
`PATRA_OK`, does nothing on a thread that has nothing, and leaves handles, prepared
statements, result sets and an open transaction usable, from that thread too: its next
statement sets the scratch up again. A fixed pool of threads does not need it.

> ⚠ **Corrected in 1.14.0.** The feature list above used to say "a shared
> handle is also safe across threads (since 1.11.0)", which contradicted this
> section two screens below it and ADR-0002. **It is not safe.** Since 1.12.0
> the read path is lock-free by design, so concurrent `SELECT`s on ONE handle
> race the per-handle header buffer (`DB_HDR`, rewritten by `_pc_refresh` on
> every locked op) and the shared file-offset that `_pt_seek` + `sys_read`
> depend on. The observable results are wrong rows, phantom values, and hangs —
> not a slowdown. The claim was true for 1.11.x, when every statement was
> serialized on the process mutex, and was never revised when 1.12.0 removed
> that serialization from reads.
>
> **Open one handle per reading thread.** That is the documented model
> (connection-per-thread), and it is what the benchmarks and the concurrent-read
> tests measure. The suite also drives auto-commit *writes* from four threads on
> one shared handle (`test_concurrency`), which the statement mutex serializes;
> it is *reads* on a shared handle that are unsupported. A future release may
> add `SYS_PREAD64`-based positional I/O,
> which would remove the fd-offset half of the problem, but the header buffer
> would still need its own fix.

**Opt-in page cache** (`patra_cache_enable(on)`, process-global, **default OFF**):
an in-process shared page cache. It is redundant with the OS page cache for
RAM-resident data and its global lock re-serializes the concurrent readers, so it
is a **net loss on warm workloads** — enable it only for cold / slow-disk
read-heavy workloads where avoiding real I/O outweighs the lock cost. Call it after
`patra_init()`: before, `patra_cache_enable(1)` returns `PATRA_ERR_IO` and leaves
the cache off.

**BYTES/TEXT result reads under concurrent writers**: safe — result sets are
true snapshots as of v1.12.8. Every `BYTES` / `TEXT` cell is materialized into
an owned buffer *while the query still holds its shared flock*;
`patra_result_read_bytes` / `patra_result_read_text` are pure copies from that
snapshot, unaffected by any writer that later updates or deletes the rows.
(Buffers are freed by `patra_result_free`.) A cell whose chain is malformed keeps
its row's length and reads as `PATRA_ERR_PAGE`, with nothing written (1.16.5; it
read as an empty value from 1.12.8). A cell whose ref names more bytes than the
file can hold has no valid length — `patra_result_get_bytes_len` /
`_get_text_len` answer -1 — and reads as `PATRA_ERR_PAGE` too (1.16.5; it read as
an empty value from 1.14.0); so does a cell whose ref names a negative length,
which `patra_insert_row` stored before 1.16.6 (1.16.6; the getters answered the
stored value).

## Consumers

| Project | Usage |
|---------|-------|
| **libro** | Audit chain storage — hash-linked event log |
| **daimon** | Agent state persistence |
| **vidya** | Knowledge index (topic → location) |
| **agnoshi** | Command history, preferences |
| **mela** | Marketplace listings |
| **hoosh** | Model registry, token budgets |
| **sit** | git-format object store (`hash STR` + `content BYTES`) |
| **argonaut** | audit-record persistence via libro's `patrastore_append` |
| **agnostic** | users, API keys, crew outcomes and the crew listing (named index on `submitted`, 1.17.0) |
| **majra** | durable job queue (`patra_begin` … `patra_commit` per enqueue) |

## SQL Supported

```sql
CREATE TABLE name (col1, col2, ...)
CREATE TABLE name (id INT AUTOINCREMENT, col2, ...)
DROP TABLE name
CREATE INDEX ON name (col)
CREATE INDEX index_name ON name (col)
INSERT INTO name VALUES (val1, val2, ...)
INSERT INTO name (col1, col2) VALUES (val1, val2)
INSERT OR IGNORE INTO name VALUES (val1, val2, ...)
SELECT * FROM name
SELECT col1, col2 FROM name
SELECT * FROM name WHERE col = val
SELECT * FROM name WHERE col > val AND col2 = val2
SELECT COUNT(*) FROM name
SELECT SUM(col) FROM name WHERE col > val
SELECT MIN(col) FROM name
SELECT MAX(col) FROM name WHERE col = val OR col = val2
SELECT * FROM name ORDER BY col1 DESC, col2 ASC
SELECT * FROM name LIMIT n
UPDATE name SET col = val WHERE col2 = val2
DELETE FROM name WHERE col = val
SELECT * FROM name WHERE str_col LIKE 'a%_b'
VACUUM name
ALTER TABLE name ADD COLUMN col INT
ALTER TABLE name DROP COLUMN col
ALTER TABLE name RENAME TO new_name
ALTER TABLE name RENAME COLUMN old TO new
CREATE TABLE objects (hash STR, content BYTES)
CREATE TABLE notes (id INT AUTOINCREMENT, body TEXT)
```

Column types are `INT` (i64), `STR` (256-byte fixed), `TEXT` (variable-length text), and `BYTES` (variable-length binary; `BLOB` accepted as alias). No floating point. `TEXT` and `BYTES` share the same chain-page storage (the row holds a 16-byte ref; the payload spills across pages) and neither is comparable in `WHERE` or indexable. They differ at the SQL surface: `TEXT` is written from a string literal in `INSERT`/`UPDATE` and read via `patra_result_get_text_len` / `patra_result_read_text`; `BYTES` is binary and write/read only via the `patra_insert_row` / `patra_result_read_bytes` programmatic API. (Mirrors SQLite's TEXT vs BLOB.) `patra_insert_row` refuses a negative length, a length with a `0` address, and a `STR` holding a NUL with `PATRA_ERR_PARAM`, writing nothing (1.16.6 for `BYTES` / `TEXT`, 1.17.1 for the rest). For idempotent BYTES writes, `patra_insert_row_or_ignore` (same arguments as `patra_insert_row`) skips a row whose indexed key already exists — `patra_rows_affected(db)` then reads `0` (ignored) or `1` (inserted), the same split as SQL `INSERT OR IGNORE`. It probes the key *before* allocating the content chain, so a duplicate costs one index probe and no chain work; it needs an index on the conflict column (no index ⇒ always inserts).

**Errors, not quiet answers (1.16.0).** `LIMIT 0` returns no rows (it returned
every row). `SUM` / `MIN` / `MAX` take an `INT` column; any other column fails
the query. `ORDER BY` must name a column of the table, and not a `TEXT` / `BYTES`
one: an unknown name used to return the rows unsorted, and a chain column sorted
by where its payload sat on disk. Table and column names are at most 31 bytes; a
`CREATE TABLE` or `ALTER TABLE` that defines a longer one returns
`PATRA_ERR_SYNTAX` (the name used to be cut to 31 bytes, leaving a table no
statement could reach). A failed query returns `0`.

**One primary index, and named ones beside it (1.17.0).** `CREATE INDEX ON t (col)`
sets the table's *primary* index, as it always has: `CREATE TABLE` gives the first
`INT` column one, a second unnamed `CREATE INDEX` replaces it, and `INSERT OR
IGNORE` / `patra_insert_row_or_ignore` probe it for a conflict. `CREATE INDEX name
ON t (col)` adds a *named* index beside it — up to seven a table, names unique
within the table and at most 31 bytes, on an `INT` or `STR` column — and every
write keeps it. A name already there is `PATRA_ERR_EXISTS` (no rebuild, so it can
be issued on every start); an eighth is `PATRA_ERR_FULL`. A `WHERE` lookup uses a
named index when the primary does not serve it, and `SELECT … ORDER BY col …
LIMIT n` on an indexed `INT` column walks that index newest- or oldest-first and
stops once it has `n` rows (ties included), instead of reading and sorting every
match. Conditions on that column joined by `AND` bound the walk (1.17.8): the next
page below a cursor, `WHERE col < ? ORDER BY col DESC LIMIT n`, starts at the
cursor and costs about the same anywhere in the table. A walk that has read half as many
pages as a scan would, plus 32, gives up, and the query scans: another condition
that few of the walked rows meet costs that, and so do many deleted rows between
the bound and the first live one (their entries stay until `VACUUM`). Rows tied on
every `ORDER BY` column come back in index order when the walk answers, which can
differ from a scan's — end the `ORDER BY` with a unique column where the order
of ties matters. ⚠ **A file in which a named index has been created is format version 2**, and
stays so after the index's table or column is dropped; a patra before 1.17.0
refuses to open it ("invalid magic") rather than write rows the index never hears
of. A file no named index was ever created in is unchanged. There is no `DROP INDEX`; a
named index goes with its column (`ALTER TABLE … DROP COLUMN`) or its table.

**A STR literal longer than a STR holds is refused (1.17.0).** A `WHERE` comparison
(`=`, `!=`, `<`, `>`, `<=`, `>=`) of a `STR` column with a literal over 255 bytes is
`PATRA_ERR_ROWSZ` (a failed query for `SELECT`), as `INSERT` and `UPDATE … SET`
refuse the same value; it was compared as its 255-byte prefix. `LIKE` takes a
pattern of any length.

**`CREATE TABLE` needs a column, and distinct names (1.16.2).** `CREATE TABLE t ()`
is `PATRA_ERR_SYNTAX` — it used to succeed and leave a file that would not open
again — and a repeated column name is `PATRA_ERR_EXISTS`.

**`PATRA_ERR_EXISTS` does not depend on how full the file is (1.16.1).** A file
holds at most 63 tables and a table at most 32 columns. `CREATE TABLE` of a table
that exists, and `ALTER TABLE … ADD COLUMN` of a column that exists, return
`PATRA_ERR_EXISTS` at any count; `PATRA_ERR_FULL` / `PATRA_ERR_COLCOUNT` mean a
*new* name did not fit. Before 1.16.1 the cap was checked first, so at the cap an
existing name got the cap's error — which breaks "create if missing" code that
reads `PATRA_ERR_EXISTS` as "already there".

An `INSERT` may name its columns — `INSERT INTO t (b, a) VALUES (...)` — to bind values by name in any order; columns left unnamed take their zero/empty default. Without a column list, values are positional in `CREATE TABLE` order.

An INT column may be declared `AUTOINCREMENT` (one per table). When an `INSERT` omits that column or supplies `0`, patra assigns the next id (current `max + 1`, starting at `1`); an explicit non-zero value is honored. Deleting the highest row lets its id be reused. A column that holds the largest i64 has no next id: the `INSERT` is `PATRA_ERR_FULL` (1.17.1; the id wrapped negative). `SUM` past an i64 fails the query likewise.

**Bind parameters** — to store values that may contain quotes (free text) or to avoid building SQL strings, use `?` placeholders with `patra_prepare` + `patra_bind_int` / `patra_bind_text`:

```cyrius
var st = patra_prepare(db, "INSERT INTO notes (body) VALUES (?)");
patra_bind_text(st, 0, body_ptr, body_len);   # 0-based, in ? order
patra_exec_prepared(db, st);
patra_finalize(st);
```

`?` works in `INSERT` values, `WHERE` values, and `UPDATE … SET` values. Bound values are written/compared as bytes and never reparsed as SQL, so quotes and other metacharacters can't escape — this is the safe way to store arbitrary free text (a string literal would truncate or inject at the first `'`). Bind buffers must stay valid until the prepared statement runs; a statement containing `?` can't be passed to `patra_exec` / `patra_query` directly (it returns `PATRA_ERR_PARAM`). A `patra_bind_text` length of 0 binds an empty value; a negative one is refused with `PATRA_ERR_PARAM` and stores nothing, so the placeholder keeps what it held (v1.16.6).

**Write readback** — after a write, two accessors report what it did (mirroring `sqlite3_last_insert_rowid` / `sqlite3_changes`):

- `patra_last_insert_id(db)` — the `AUTOINCREMENT` id (auto-assigned or explicit) of the most recent successful `INSERT` on the handle. `0` if no INSERT has succeeded yet or the table has no `AUTOINCREMENT` column. An ignored `INSERT OR IGNORE` does not advance it, and `UPDATE` / `DELETE` leave it untouched — so an insert-then-return handler can `INSERT` then echo the created row's id without a racy `SELECT MAX(id)`.
- `patra_rows_affected(db)` — rows matched by the most recent `INSERT` / `UPDATE` / `DELETE`: `1` for a successful INSERT, `0` for an ignored `INSERT OR IGNORE`, and the WHERE-matched count for `UPDATE` / `DELETE` (so a `PUT` / `DELETE` can tell "updated" from "nothing there").

Both read handle-local state set at exec time and are unaffected by `SELECT` / DDL; a null handle returns `0`.

**Atomic readback (concurrent writers)** — `patra_last_insert_id` / `patra_rows_affected` read handle-local fields in a *separate* call from the write. When a worker pool shares one handle for *writes* (safe for auto-commit writes; not for concurrent reads, see *Thread-safety*), a concurrent write can land between the two and overwrite the field, so the readback can return another worker's value. For that model, use the atomic variants, which capture the value inside the same statement-mutex critical section as the write:

- `patra_insert_returning(db, stmt, out_id)` — run a prepared `INSERT` and write its assigned id to `out_id` (a writable i64 cell; pass `0` to ignore). Returns the exec status. Equivalent to `patra_exec_prepared` + `patra_last_insert_id`, but race-free across concurrent writers; only meaningful on an `AUTOINCREMENT` target.
- `patra_exec_returning(db, stmt, out_affected)` — run a prepared `INSERT` / `UPDATE` / `DELETE` and write its affected-row count to `out_affected`. The race-free pairing of `patra_rows_affected`.

On a non-`PATRA_OK` status both write `0` to the out-param.

## Build

```
cyrius build
```

## License

GPL-3.0-only

## Project

Part of [AGNOS](https://agnosticos.org) — the AI-native operating system.
