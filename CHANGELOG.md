# Changelog

All notable changes to Patra will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.17.10] - 2027-01-01 — cyrius 6.8.8

The cyrius pin moves to 6.8.8, and patra does the same work in about 58 % of the instructions it took; in a program that is
built with cyrius's new `--release`, in about 33 %. Nothing else changes for a program that uses patra: no call, answer, SQL
or file format did, and no line of patra's code. `dist/patra.cyr` differs from 1.17.9's in its version line and in one
comment.

### Performance

- **Every benchmark takes fewer instructions**, all of it cyrius's doing. Per operation, user space, x86_64 Linux: 1.17.9 by
  cyrius 6.8.6, this release by 6.8.8, and this release in the optimized build. The host was shared, so the instructions are
  the figure to compare; a time is the best of 30 runs. All 47 rows are in
  [`BENCHMARKS.md`](docs/development/BENCHMARKS.md#the-table).

  | Benchmark | instructions, 1.17.9 | 1.17.10 | optimized | time, 1.17.9 | 1.17.10 | optimized |
  |---|---:|---:|---:|---:|---:|---:|
  | `parse_select` | 11,202 | 5,718 | 3,189 | 375 ns | 229 ns | 193 ns |
  | `insert_1k` | 30,765 | 18,414 | 11,171 | 3.82 µs | 3.48 µs | 3.29 µs |
  | `insert_1k_prepared` | 25,738 | 13,846 | 7,667 | 3.62 µs | 3.23 µs | 2.95 µs |
  | `insert_2k_in_txn` | 25,408 | 15,172 | 9,247 | 11.4 µs | 11.1 µs | 10.9 µs |
  | `select_point_10k` | 24,585 | 15,542 | 9,961 | 2.52 µs | 2.27 µs | 2.10 µs |
  | `update_point_10k` | 24,778 | 15,814 | 10,025 | 2.91 µs | 2.64 µs | 2.49 µs |
  | `select_1k` | 827,302 | 383,084 | 172,012 | 63.1 µs | 51.1 µs | 43.5 µs |
  | `select_where_1k` | 1,025,972 | 509,112 | 239,939 | 74.6 µs | 59.3 µs | 50.0 µs |
  | `order_by_200` | 213,107 | 127,469 | 76,045 | 9.02 µs | 5.58 µs | 4.23 µs |
  | `read_scan_4t_par` | 422,799 | 196,985 | 89,474 | 9.81 µs | 6.49 µs | 5.74 µs |
  | `read_scan_4t_cached` | 782,635 | 345,700 | 145,138 | 21.0 µs | 8.53 µs | 6.05 µs |
  | `listing_10k_limit51_scope_idx` | 98,972,145 | 48,625,565 | 25,083,631 | 4.41 ms | 2.82 ms | 2.23 ms |
  | `listing_10k_limit51_named_idx` | 422,676 | 251,811 | 148,962 | 35.0 µs | 29.7 µs | 26.9 µs |
  | `jsonl_read_1k` | 498,316 | 315,979 | 150,699 | 15.1 µs | 11.3 µs | 5.77 µs |
  | `bytes_read_2kb` | 5,231 | 2,201 | 844 | 150 ns | 73 ns | 37 ns |
  | `btree_search_1k` | 2,218 | 1,635 | 1,172 | 398 ns | 385 ns | 355 ns |

  Over all 47 a plain build takes 42 to 74 % of 1.17.9's instructions, an optimized one 16 to 53 %. An `INSERT` spends most
  of its time in the kernel, so its time moves less than a scan's.

### Added

- **How to get patra optimized** (README): it is your program's own switch. `cyrius build --release` optimizes patra
  together with the program, on x86_64 Linux, Intel macOS and agnos; other targets get the plain build.
- **CI runs the tests in both builds.** A new step runs the suite, three more test files, the nine fuzz harnesses, libro and
  vidya with `CYRIUS_RELEASE=1`, and the steps for the bundle alone and the agnos arms do so themselves. The sweeps that
  kill a process at each page write, refuse a write or tear a WAL are in those files. The new step fails with a toolchain
  that does not know the switch.

### Changed

- cyrius pin 6.8.6 → **6.8.8**. `cyrius.lock` holds the same 36 files, and twelve of them changed; the folded sakshi is 2.7.4
  (was 2.7.3). Nothing that 6.8.7 and 6.8.8 refuse is in patra's source, tests and harnesses. Eight of its functions end
  without a `return` and give 0 since 6.8.7; nothing in patra reads what they give.
- The demo is 158,160 B without its dead code and 282,816 B with it (was 186,832 and 327,872), and 117,200 B and 196,800 B
  in the optimized build.
- `_pt_zero` and `_pt_copy`, patra's own way to clear and copy a page, were measured against the stdlib's again and stay: 4 KB
  cleared in 2,471 instructions to `memset`'s 5,684, copied in 4,009 to `memcpy`'s 6,709.

Gates, all on 6.8.8, plain and optimized: 2,787 / 2,787 · `patra_slots` 8 / 8 · `patra_reset` 41 / 41 · `patra_uninit`
24 / 24 · raw-include 6 / 6 · the agnos arms 16 / 16 · 9 / 9 fuzz · libro 15 / 15 · vidya 19 / 19; fmt + lint 0-warn. Beyond
them, by hand:

- **A killed writer, across the builds.** A process that moves amounts between 200 accounts in transactions was killed with
  `SIGKILL` at a random moment and the file opened by another process, 60 times for each pair of plain and optimized. After
  each of the 240 kills the sum was right, the log held whole transactions, and both indexes found every row.
- **The same answers.** `fuzz_kill` with 119 other seeds in each of its four modes, 23,800 steps, reads the same rows after
  each step in both builds.
- **The same file.** A database of 3.4 MB written by 1.17.9, by this release and by its optimized build is the same bytes
  but for the eight of its random id.

The five test files, the fuzz harnesses, libro, vidya and the demo also ran under `qemu-aarch64` and `qemu-riscv64`, with the
same counts. The test files build for Windows and both macOS targets, and the demo for those and agnos, without a warning, and
with `CYRIUS_RELEASE=1` too. Nothing was run on other hardware for this release, and an optimized build has run on x86_64
Linux only.

## [1.17.9] - 2026-12-29 — cyrius 6.8.6

The cyrius pin moves to 6.8.6. Nothing changes for a program that uses patra: no source line, call, SQL or file format did,
and `dist/patra.cyr` differs from 1.17.8's in its version line only.

### Changed

- cyrius pin 6.8.5 → **6.8.6**. `cyrius.lock` holds the same 36 files; the seven syscall files changed, the folded sakshi is
  still 2.7.3. Demo 186,832 B without its dead code and 327,872 B with it, the same as built by 6.8.5. From 6.8.6 on a build
  leaves dead code out by default, so the second number needs `CYRIUS_DCE=0`.

Gates, all on 6.8.6: 2,787 / 2,787 · `patra_slots` 8 / 8 · `patra_reset` 41 / 41 · `patra_uninit` 24 / 24 · raw-include
6 / 6 · the agnos arms 16 / 16 · 9 / 9 fuzz · libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. The five test files, the fuzz
harnesses, libro and vidya under `qemu-aarch64` and `qemu-riscv64`: the same counts. The test files build for Windows and
both macOS targets, and the demo for Windows and agnos, without a warning. Nothing was run on other hardware for this release.

## [1.17.8] - 2026-12-28 — `ORDER BY … LIMIT` starts its walk at the `WHERE`'s bound; cyrius 6.8.5

The next page below a cursor, `WHERE seq < ? ORDER BY seq DESC LIMIT n` on an indexed `INT` column, costs about the same
anywhere in a table. No call, SQL or file format changes: a consumer re-vendors, and that is all, unless an
`ORDER BY … LIMIT` of its own leaves ties (*Changed*, the first point). Asked for by yeo-cy-test (request 2026-12-25).

### Performance

- **An ordered page away from the end of the table read every row before it.** `ORDER BY c … LIMIT n` walks `c`'s index and
  stops at its `n`-th row (1.17.0). The walk began at the end of the index, and the `WHERE` turned down each row before the
  cursor. After half as many pages as a scan reads, plus 32, it gave up; then the query read the table and sorted every
  match. It begins at the first entry the `WHERE` leaves `c` now, and ends with the last one, in both directions.
  Conditions on `c` itself bound it when they are joined by `AND`; with an `OR` it goes through the whole index, as before.
- **The walk stops at a deleted row's entry, too.** Entries of deleted rows stay until `VACUUM`. With its rows found, the
  walk passed over them until it met a live row. An `INSERT` into an `AUTOINCREMENT` table takes its id from the same walk.

Pages read, and instructions of one query (x86_64, user space), 1.17.7 and 1.17.8 both built by cyrius 6.8.5:

| Query | pages, 1.17.7 | 1.17.8 | instructions, 1.17.7 | 1.17.8 | |
|---|---:|---:|---:|---:|---:|
| 200 of 40,000 rows, `seq < 20001`, descending | 4,354 | 74 | 139,758,090 | 662,564 | 211× |
| the same at the newest rows, `seq < 40001` | 76 | 76 | 659,490 | 666,043 | +1 % |
| 51 of a listing of 10,000 wide rows, half way down | 3,902 | 153 | 56,214,703 | 517,975 | 109× |
| 1,500 rows, the 7,999 after the last one deleted | 1,269 | 289 | | | |
| an `INSERT` that takes its id, all of 20,000 rows deleted but the newest | 72 | 10 | | | |

The third row is a new benchmark, `listing_10k_limit51_half_way`. The fourth is 545 pages when the walk begins at the bound
and still passes over deleted rows. In the 40,000 rows a page of 200 takes 74 to 78 page reads wherever it is. Of 11,500
random queries none read more pages than on 1.17.7. That is not a rule: a table of fewer than about 60 data pages can read
up to about 30 pages more, where the walk answers now and gave up before (13 of another 13,440 queries). Nothing was timed:
the machine was shared.

What still ends in a scan, as `README.md` says now: another condition that few of the walked rows meet, and many deleted
rows between the bound and the first live one.

### Changed

- **Rows tied on every `ORDER BY` column can come back in another order, and `LIMIT` can then keep others of them.** Such
  rows come in the index's order when the walk answers and in the table's when a scan does (since 1.17.0). The walk answers
  more queries now. A query whose `ORDER BY` ends with a unique column gives the rows it gave, in the order it gave them.
- cyrius pin 6.8.2 → **6.8.5**. No source line changed for the move, and 1.17.7 passes all of its suites on it.
  `cyrius.lock` holds 36 files (`lib/overflow.cyr` is new in the closure, 27 of the other 35 changed); the folded sakshi is
  still 2.7.3.
- `dist/patra.cyr` is 11,670 lines, 503,090 B (was 11,635 and 501,063), with the same 14 sidecar leaves. Demo 186,832 B
  DCE-on, 327,872 B DCE-off, the same as 1.17.7 built by 6.8.5; 6.8.2 built that to 186,736 and 319,552.

Rows: 48 in two new groups of `tests/tcyr/patra.tcyr`. `test_ordered_walk_starts_at_the_bound` counts the pages a query
reads. `test_ordered_walk_from_a_bound_matches_a_scan` runs each query on a table with an index on the column and on a twin
without one: ties at the bound and at the limit, bounds that meet, cross and leave nothing, both ends of i64, and 1,000
random queries, 500 of them after rows are deleted and moved. On 1.17.7 16 of the 48 fail. Sixteen faults planted one at a
time in the walk, its range and its two callers each fail a row of the suite, the start at the index's end among them.

Gates, all on 6.8.5: 2,787 / 2,787 · `patra_slots` 8 / 8 · `patra_reset` 41 / 41 · `patra_uninit` 24 / 24 · raw-include
6 / 6 · the agnos arms 16 / 16 · 9 / 9 fuzz · libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. The five test files under
`qemu-aarch64` and `qemu-riscv64` and on hardware, aarch64 (pi) and riscv64 (rv): the same counts; on pi the suite's scratch
files were in memory, not on its card. The fuzz harnesses, libro and vidya pass under both emulators too. On macOS, both
architectures (ecb, ach), 2,465 / 2,465, and the other four the same. On Windows (cass) 2,456 / 2,456, `patra_slots`
136 / 136, `patra_reset` 402 / 402, 24 / 24 and 6 / 6.

## [1.17.7] - 2026-12-24 — patra_init refuses when too few thread-local slots are left for it; cyrius 6.8.2

A process has 112 thread-local slots that libraries claim (`thread_local_alloc`), and nothing gives one back. patra claims
14. No call, SQL or file format changes: a consumer re-vendors, and that is all. A program whose other libraries leave
patra 13 or more sees no difference.

### Fixed

- **With 12 or fewer slots left, patra read and wrote a word that was not its own.** `thread_local_alloc()` answers -1 when
  none is left. patra tested that for the last of its 14 only, and used the others as they came: slot -1 is the word before
  the thread's block. On Linux `patra_init` crashed with none or one left. Elsewhere, and with a few more, it answered
  `PATRA_OK`, and patra kept several values in that one word: a crash at a later call, or whatever it held read as patra's.
  From cyrius 6.8.3 on the stdlib ends the whole program for such a slot, with exit code 70.
  `patra_init` now claims its slots first of all, and when it did not get the 13 it needs it says so in the log
  (`patra: patra_init failed: too few thread-local slots left`), answers `PATRA_ERR_IO`, and leaves `patra_initialized()` at
  0. `patra_open` refuses from then on, and the program goes on. Such a call has not touched the thread's block: what the
  program's other libraries keep in their slots is as they left it. Slots are claimed once in a process, so a second
  `patra_init` is refused too. Without the 14th patra works as before.
- **`patra_thread_release()` does nothing until a `patra_init` has had its slots and its block.** It is the one public call
  that reads a slot without a handle.

### Changed

- cyrius pin 6.8.0 → **6.8.2**. No source line changed for the move. `cyrius.lock` holds 35 files
  (`lib/syscalls_riscv64_linux.cyr` is new in the closure, 23 of the other 34 changed); the folded sakshi is 2.7.3 (was
  2.7.1).
- `dist/patra.cyr` is 11,635 lines, 501,063 B (was 11,618 and 500,021), with the same 14 sidecar leaves. Demo 186,736 B
  DCE-on, 319,552 B DCE-off; 1.17.6 built by 6.8.2 is 186,672 and 319,488, as it was by 6.8.0. The benchmarks were not
  compared: the machine was shared.

Rows: a new `tests/tcyr/patra_slots.tcyr`, 8 assertions, with a CI step of its own: a process a row, with 0, 1, 5, 12, 13
and 14 slots left, with 5 left and a value of the program's own in the thread's block, and with the block refused once. On
1.17.6 the five with too few left fail on Linux and macOS, and on Windows, where the rows share a process, the first of them
ends it. The one with the block refused passes there: it is for the new order, in which `patra_thread_release` crashes if it
asks what it asked before. Asking for the 12th slot or the 14th in place of the 13th fails a row, and so, on Linux, does
claiming after the block is installed. The eight pass against the `lib/` of cyrius 6.8.3 as it stood on this day, too, where
four of them end 1.17.6 with exit code 70.

Gates, all on 6.8.2: 2,739 / 2,739 · `patra_slots` 8 / 8 · `patra_reset` 41 / 41 · `patra_uninit` 24 / 24 · raw-include
6 / 6 · the agnos arms 16 / 16 · 9 / 9 fuzz · libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. The five test files under
`qemu-aarch64` and on hardware, aarch64 (pi) and, new here, riscv64 (rv): the same counts. On pi the suite's scratch files
were in memory, not on its card, which syncs too slowly. On macOS, both architectures (ecb, ach), 2,417 / 2,417, and the
other four the same. On Windows (cass) 2,408 / 2,408, `patra_slots` 136 / 136 and `patra_reset` 402 / 402 (no fork there, so
every row counts in one process), 24 / 24 and 6 / 6. Fuzz, libro and vidya were run on Linux x86_64 only.

## [1.17.6] - 2026-12-23 — patra goes on after `alloc_reset()`, and leaves the program's memory alone

`alloc_reset()` gives a program every byte `alloc()` ever handed out, and the reset of an allocation scope (`alloc_push`)
gives it what was taken in the scope. patra kept fourteen pointers into that heap in its globals. No call, SQL or file
format changes: a consumer re-vendors, and that is all. A program that never resets its heap sees no difference but the
memory (*Changed*).

### Fixed

- **After `alloc_reset()` the next statement never returned.** patra's three mutexes were cells on `alloc()`'s heap; the
  program's next bytes there read as a lock somebody held. It was so with `patra_init` called again, too, which made two
  of the three anew. They are words of patra's own data now.
- **The program's data was written into the database.** A file grows by a page of zeros that `patra_init` set aside; after
  a reset that page was the program's, and so were its bytes in the file.
- **patra wrote into the program's data.** A statement short of memory freed a page, or walked an index, in pages
  reserved for that; an open wrote its descriptor into a table; both were the program's by then.
- **With the page cache on (`patra_cache_enable(1)`), the first page read after a reset crashed**: the addresses of the
  cache's pages were the program's bytes.
- **The same out of an allocation scope** that was open when `patra_init`, the first `patra_open` or the first
  `patra_cache_enable(1)` ran.
- **`patra_init` called again put a free lock in the place of one another thread held**, the allocator's or the
  statements'. It leaves them as they are now. A fork child's call still frees them.
- **`patra_init` called again lost about 46 KB at each call on Linux**: it installed a new TLS block, and the page slab
  and parse scratch the old one named went with it. Until the program starts a thread it goes on with the block it has.
- **Two threads whose first `patra_open` came at the same moment could leave one handle without the page cache for good**:
  each built the table that names a descriptor's database, and the later one's took the place of the earlier's. Its reads
  went to the file and its writes emptied the cache; no answer was wrong. One thread builds it, with the cache's mutex held.

### Changed

- **Nothing patra keeps is on `alloc()`'s heap.** `patra_init` took 53,272 bytes of it, the first open 8,192 and the first
  `patra_cache_enable(1)` 4,218,880, all of which counted in `alloc_used()`. They are freelist blocks now, one each. A
  hundred rounds of a database and an `alloc_reset()` leave the process's mappings and its size where they were.
- **What a reset leaves the program to do** (README, architecture note 007): close a handle before losing its pointer,
  and bind text again. A handle, a prepared statement, a result set and an open transaction are good across a reset, but
  a handle whose pointer was in the heap that went cannot be closed any more, and a transaction left open on it keeps
  the file's lock.
- patra claims one thread-local slot more, 14 of the 112.
- cyrius pin 6.8.0, unchanged. `dist/patra.cyr` is 11,618 lines, 500,021 B (was 11,542 and 496,188), with the same 14
  sidecar leaves. Demo 186,672 B DCE-on (the same), 319,488 B DCE-off (was 319,480). The benchmarks were not timed: the
  machine was shared.

Rows: a new `tests/tcyr/patra_reset.tcyr`, 41 assertions, with a CI step of its own: a process a row, each run across
`alloc_reset()` and out of a scope, with 6 MB of the program's data planted over what was given back and compared
afterwards. On 1.17.5 40 of the 41 fail. Each of the nine kept blocks put back by itself fails its own row.
Reported from cyrius (`2026-12-22-four-folds-keep-alloc-memory-across-alloc-reset`); its program ends now.

Gates, all on 6.8.0: 2,739 / 2,739 · `patra_reset` 41 / 41 · `patra_uninit` 24 / 24 · raw-include 6 / 6 · the agnos arms
16 / 16 · 9 / 9 fuzz · libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. aarch64 under `qemu-aarch64` and on hardware
(pi) 2,739 / 2,739, 41 / 41 and 24 / 24; macOS on hardware, both architectures (ecb, ach), 2,417 / 2,417, 41 / 41 and
24 / 24; Windows on hardware (cass) 2,408 / 2,408, 402 / 402 (no fork there, so every row counts in one process) and
24 / 24. Fuzz, libro and vidya pass on each but pi, where they were not run.

## [1.17.5] - 2026-12-22 — rows, tables and threads a killed or waiting statement could cost

The whole of `src/` read again after 1.17.4, and every defect it turned up fixed. None came with 1.17.4 or with cyrius
6.8.0; the first is 1.17.1's. No call, SQL or file format changes: a consumer re-vendors, and that is all.

**If a process was ever killed inside an autocommit statement, or a write failed in one, under 1.17.1 to 1.17.4**, an
index can lack an entry for a row (first item below), and this release does not find that out. `CREATE INDEX ON t (col)`
builds the unnamed index again; an `ALTER TABLE … ADD COLUMN` or `DROP COLUMN` builds every index of the table. Otherwise
there is nothing to do.

### Fixed

- **A row vanished from every index lookup, silently and for good, after a kill and one ordinary `INSERT`.** A `DELETE`
  killed after its data page leaves the rows that moved down a slot with entries naming the old one. The next row to take
  that slot, under the key of the row that had moved, found an equal entry there and made none (since 1.17.1), so one
  entry stood for two rows: `SELECT … WHERE state = 7` gave one row of two, `COUNT(*)` counted one, and neither a reopen
  nor `VACUUM` helped. An `UPDATE` to such a key did the same. An index now has an entry for each row whatever is there
  already, a delete takes out one of several equal ones, and a statement that fails takes back only what it made. Two
  equal entries make lookups of that key read the table: slower, and right.
- **`UPDATE` and `DELETE` by an index could miss a row and answer `PATRA_OK`.** They went by the page an index entry
  names. In a transaction a `DELETE` that empties a page fills it from the next one and frees that; an entry that a
  killed statement had left naming the wrong slot was not moved with its row, and once the freed page was the table's
  again the statement looked there and found nothing. They check the rows now, as `SELECT` does. `INSERT OR IGNORE` on a
  `STR` index could store a duplicate through the same kind of entry.
- **`ORDER BY <indexed column> … LIMIT n` returned a row twice, or left one out,** where two entries lead to one row: 300
  rows for 200 stored. It reads the table instead.
- **`ALTER TABLE` could answer `PATRA_OK` and lose the whole table.** A statement killed after it took a page off the free
  list leaves the list on disk starting with a page in use. Freeing another page, then that one, closed the list into a
  cycle, and a statement that takes several pages before it writes them — `ALTER`, `CREATE TABLE`, an index split — was
  given one page twice. A page is only ever linked to a free one now, and a file whose list is a cycle already is safe:
  the list is given up when a page comes round.
- **A program could stop for good with two databases and two threads.** An autocommit write waited for its file's lock
  with the process-wide statement mutex held. With a transaction open on A, a second thread waiting to write A, and an
  autocommit write or `patra_prepare` on *any other* database from inside the transaction, neither thread went on.
  (1.14.0 had fixed it for the transaction's own handle.) A writer no longer holds that mutex while it waits, so one
  waiting for a busy database holds up no writer of another; `patra_prepare` takes no lock at all.
- **With the page cache on (`patra_cache_enable(1)`), a statement killed in another process left this one serving the old
  pages, and its next write put them back.** Rows that had been deleted returned, some with `TEXT` that no longer read. An
  autocommit statement now moves the file's commit generation before its first page instead of after its last.
- **`jsonl_append` to a pipe on an Intel Mac, or to a console on Windows, answered `PATRA_ERR_IO` for a record it had
  written.** Both refuse the flush with an answer patra did not know. An fd that has no position has nothing to flush, on
  every target. Seen before and after on both machines.

### Security

For a `.patra` file made by someone else (`SECURITY.md`, *Threat model*); an ordinary file never has any of these.

- **A 24 KB file could make a `SELECT` take 2 GB of memory.** A `TEXT` / `BYTES` length was bounded by the page count in
  the same file's header. It is held to the pages the file has, and reads as length -1, `PATRA_ERR_PAGE`, past them.
- **A chain that comes back on itself read as `PATRA_OK`**, one page repeated, when its pages filled the length exactly.
  It is `PATRA_ERR_PAGE`.
- **An index entry that names page 0 made `UPDATE` and `DELETE` miss its row** and answer `PATRA_OK`: no page was read for
  it, and it was tested on what a recycled buffer held. The statement reads the table.
- **A `STR` slot with no NUL was read on into the next column, the next row or past the page buffer** by `LIKE`, `<`, `>`
  and `ORDER BY`, and a column's name with none ran on into the next in `patra_result_col_name`. Both end at their slot.

### Changed

- **Cost.** An autocommit statement that changes a page makes two more system calls, an `lseek` and an 8-byte `write` (an
  `INSERT` 19, was 17); a `SELECT`, a statement that changes nothing and a transaction make none. A statement that frees
  pages reads one page more. Instructions a statement on a 400-row table, 1.17.4 and this, counted under qemu-user:
  `INSERT` in autocommit 25,150 and 25,524, point `SELECT` 20,552 and 20,506, `UPDATE` by its key 41,761 and 42,316,
  `DELETE` by its key 84,688 and 87,297, an ordered `LIMIT 51` 170,625 and 175,844, a `LIKE` over every row 383,217 and
  374,966. The benchmarks were not timed: the machine was shared.
- cyrius pin 6.8.0, unchanged. `dist/patra.cyr` is 11,542 lines, 496,188 B (was 11,215 and 480,431), with the same 14
  sidecar leaves. Demo 186,672 B DCE-on (was 182,544), 319,480 B DCE-off (was 315,352).
- The db handle is 104 bytes (was 96): a mutex of its own, so that one autocommit write at a time uses its lock. A thread
  that has taken a page off the free list keeps 264 bytes more, which `patra_thread_release()` gives back with the rest.
- Comments and the roadmap: `memset` / `memcpy` have gone a word at a time since cyrius 6.7.19 (patra's own pair still
  takes fewer instructions, and stays), and patra no longer needs `ENOTSUP` from the stdlib.

Rows: `tests/tcyr/patra.tcyr` +205, eight new groups and a pipe's rows in an old one, each with rows red on 1.17.4; 40
mutants, 39 killed, the other a bound on how far a comparison reads that changes no answer. New harness
`fuzz/fuzz_kill.fcyr`: random statements, a third of them killed or refused part-way, checked against a plain scan.
1.17.4 fails its five runs that kill; by hand, at 1,000 statements each, 1.17.4 fails 65 runs of 90 and this none of 410.

Gates, all on 6.8.0: 2,739 / 2,739 · `patra_uninit` 24 / 24 · raw-include 6 / 6 · the agnos arms 16 / 16 · 9 / 9 fuzz ·
libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. aarch64 under `qemu-aarch64` and on hardware (pi) 2,739 / 2,739 and
24 / 24; macOS on hardware, both architectures (ecb, ach), 2,417 / 2,417 and 24 / 24; the Windows build under wine and on
hardware (cass) 2,408 / 2,408 and 24 / 24. Fuzz, libro and vidya pass on each.

## [1.17.4] - 2026-12-21 — a thread can give back what patra keeps for it; cyrius 6.8.0

### Added

- **`patra_thread_release()`**: a thread that has called patra calls it last, before it ends, and patra keeps nothing for
  it. Each thread's page slab and SQL parse scratch were set up on its first statement and never freed, and the stdlib
  runs nothing at a thread's end, so every thread that ran one `INSERT` left about 37 KB resident for the life of the
  process. agnostic 0.4.6 runs a crew's tasks on threads of their own, and moved its journal writes to one long-lived
  thread to avoid it. The filed repro, 100 threads with one `INSERT` each: 610 live blocks and 3,744 KiB kept without
  the call, 0 blocks and 8 KiB with it, and 0 KiB for the next 100.
  It returns `PATRA_OK`, does nothing on a thread that has nothing, and leaves handles, prepared statements, result sets
  and an open transaction usable; that thread's next statement sets the scratch up again. A fixed pool of threads does
  not need it, and a program that does not call it behaves as before.
  Issue [`2026-12-21-agnostic-thread-keeps-slab-and-scratch-after-exit.md`](docs/development/issues/archive/2026-12-21-agnostic-thread-keeps-slab-and-scratch-after-exit.md).

### Changed

- The page slab's array comes from the freelist (`_pt_alloc`). It was `alloc()`'d: 256 B a thread on the bump heap, which
  has no free. A refused one is handled as before.
- cyrius pin 6.7.21 → **6.8.0**. No source line changed for the move: 1.17.3 passed every gate on 6.8.0 before this
  release's first change. `cyrius.lock` holds 34 files (`lib/fatal.cyr` is new in the closure, 27 of the other 33
  changed); the folded sakshi is 2.7.1 still. Demo 182,544 B DCE-on (was 178,448), all of it the toolchain's: 1.17.3
  built by 6.8.0 is the same size. DCE-off 315,352 B (was 302,960).
- No existing call and nothing in the file format changes. No benchmark moves: all 46 rows are within 5 % of
  before (minimum of four runs each, held to one group of cores).

### Investigated

- **agnostic's resident set growing by a different amount each run under 1.17.3 is not patra's.** It is the kernel's
  transparent huge pages: one 2 MiB step inside the load test's window reads as 466 B a crew, and 1.16.6 varies the same
  way (938 to 1,444 B in four runs; 1.17.3, 448 to 1,449). With huge pages off for the server both read about 715 B at
  the median of 16 runs, and patra's own live memory moves by at most 7 KiB over 4,500 crews.
  Issue [`2026-12-21-agnostic-resident-growth-varies-under-1.17.3.md`](docs/development/issues/archive/2026-12-21-agnostic-resident-growth-varies-under-1.17.3.md).

Rows: `tests/tcyr/patra.tcyr` +32. `test_thread_release_keeps_nothing` and `test_thread_release_then_anything` go red
under seven mutants of the change; `test_pool_retention_bounded` holds a pool thread to 10 pages over agnostic's
statement mix. The refused-allocation sweep of a new thread reaches the slab's array through the seam, where it used
`ALLOC_MAX`.

Gates, all on 6.8.0: 2,534 / 2,534 · `patra_uninit` 24 / 24 · raw-include 6 / 6 · the agnos arms 16 / 16 · 8 / 8 fuzz ·
libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. aarch64 under `qemu-aarch64` 2,534 / 2,534 and 24 / 24; the Windows
build under wine 2,366 / 2,366 and 24 / 24; fuzz, libro and vidya pass on each. Not run on hardware other than x86_64.

## [1.17.3] - 2026-12-18 — on agnos, a flush of an fd that is no file is no failure

### Fixed

- **`jsonl_append` to the console, a pipe or a socket answers `PATRA_OK` on agnos 1.57.18 or later, built by cyrius
  6.7.22 or later.** There `xfsync` is fsync#115 of the one fd, and answers a bare -1 for a failed flush and for an fd
  that is no file alike; before, it was sync#12, always 0. `_pt_fdatasync`'s agnos arm read every negative answer as a
  failed flush, so the append answered `PATRA_ERR_IO` for a record it had written. On a negative answer it now asks the
  fd's kind (`sys_fd_kind`) and answers 0 for a kind that is known and is not `FDK_FILE`. A file's failed flush, and an
  fd whose kind the kernel does not know, stay errors. A regular file was never affected. Found by cyrius 6.7.22's
  agnos lane. Shown against that stdlib under its scripted fake agnos kernel, the console / a file / a file whose flush
  fails: 1.17.2 answers 1 0 1, this 0 0 1. It has not run on a live agnos.
  patra has no other sync with this shape: every one goes through `_pt_fdatasync`, and the rest are of a database, its
  WAL or a directory. No other target changes: the x86_64 and Windows builds of the demo and the suite are
  byte-identical with and without the change.
  Rows: `tests/agnos_flush.cyr`, 16 / 16, a new CI step. It compiles the real `src/` with its agnos arms over the Linux
  stdlib, the file answering for agnos's flush and fd kinds; with the fix reverted 5 rows fail. The same step
  cross-builds the demo for agnos, where a name the pinned stdlib lacks is a compile error.

### Changed

- cyrius pin 6.7.18 → **6.7.21**. `sys_fd_kind` and `FDK_FILE` are in it; nothing here needs 6.7.22. No source line
  changed for the move. `cyrius.lock` holds 33 files (`lib/alloc_scope.cyr` is new in the closure, 28 of the other 32
  changed); the folded sakshi is 2.7.1 (was 2.5.10). Demo 178,448 B DCE-on / 302,960 B DCE-off (was 249,720 / 384,888 on
  6.7.18).
- The public API and the file format are unchanged.

Gates, all on 6.7.21: 2,502 / 2,502 · `patra_uninit` 24 / 24 · raw-include 6 / 6 · the agnos arms 16 / 16 · 8 / 8 fuzz ·
libro 15 / 15 · vidya 19 / 19 · fmt + lint 0-warn. aarch64 under `qemu-aarch64` 2,502 / 2,502 and 24 / 24; the Windows
build 2,334 / 2,334 and 24 / 24 under wine and on Windows hardware (cass); fuzz, libro and vidya pass on each.

## [1.17.2] - 2026-12-12 — `jsonl_read` asks for at most 1 GiB per read

### Fixed

- **`jsonl_read` reads a file over 2 GiB on macOS and Windows.** It handed the whole remainder to one `read`. macOS
  refuses a count over INT_MAX (EINVAL) and Windows' ReadFile takes a 32-bit count, so a 2^32 request wrapped to 0:
  the read failed or moved nothing, and the result was 0 (a failed read) or empty. Each request is now
  `_pt_rw_chunk(n)`, at most 1 GiB, as cyrius's `lib/io.cyr` does since 6.7.19 (`_io_rw_chunk`). Found by cyrius
  6.7.19's iotls lane (cyrius `docs/development/issues/2026-12-11-fold-io-loops-pass-one-request-over-int-max.md`).
  Rows: `tests/tcyr/patra.tcyr` +5 (0, 4096, exactly 1 GiB, INT_MAX + 1, 2^32), red with the cap removed; 2,502 / 2,502.

### Changed

- Nothing else: the public API, the file format and the pin (cyrius 6.7.18) are unchanged.

## [1.17.1] - 2026-12-11 — a deep audit: a rolled-back INSERT's page, a mistyped WHERE, a kill between two writes; UPDATE and DELETE use the indexes; byte loops gone

Patch release. A P(-1) sweep over all twelve modules: every line of `src/` read, each suspicion reproduced on
1.17.0 before it was touched, each fix landed with a test that fails without it. It closes bhava's issue, both
open sit requests, and ten items of the roadmap. Three independent reviewers then attacked the result, each on its
own copy, and found five more defects, most of them in this release's own changes (the order in which an autocommit
statement writes, once UPDATE and DELETE trust an index; the B-tree split, since rebuilt as one write). All five are
fixed, and the reviewers' fuzzers pass on the final code.

Gates: **2,497 assertions** (was 2,224) · `patra_uninit` 24 / 24 · raw-include 6 / 6 · 8 / 8 fuzz (`fuzz_btree`
gains random damage to a two-level tree, which 1.17.0 fails) · 46 benchmarks · libro 15 / 15 · vidya 19 / 19 · fmt +
lint 0-warn. aarch64 under `qemu-aarch64` 2,497 / 2,497, 24 / 24, 8 / 8 fuzz; the Windows build under wine
2,329 / 2,329 and 24 / 24 (its Linux-only rows compile out); the library cross-builds for agnos and both macOS
targets. `src/` is 11,096 lines (was 11,148). cyrius pin unchanged at **6.7.18**; demo **249,720 B** DCE-on /
384,888 B DCE-off (was 232,768 / 372,032).

1.17.0 and 1.17.1 can take turns on one file: 32 files, each handed between the two 14 times at random, 400 random
statements a turn over three indexes, each answer checked against an unindexed twin table, and 87 turns ended by a
kill inside a transaction that the next version recovered — no disagreement.

### Breaking

- **Anything after the end of a statement is `PATRA_ERR_SYNTAX`**; one or more `;` may end it. Whatever followed
  the last clause used to be dropped and the rest run: `DELETE FROM t WEHRE id = 2` was `DELETE FROM t`, emptied the
  table and answered `PATRA_OK`; `INSERT … VALUES (1), (2)` stored one row; `DELETE … LIMIT 1` deleted every match;
  `SELECT * FROM a, b` read `a`; of two statements in one string the first ran. *Migration*: send one statement
  per call. No statement in the 16 sibling projects that use patra changes its answer (333 checked).
- **A `STR` value holding a NUL is `PATRA_ERR_PARAM`** — prepared `INSERT`, `UPDATE SET`, a `WHERE` value (a
  `SELECT` returns 0), `patra_insert_row`. It was stored whole and compared up to the NUL, so its own bytes did not
  find it and its prefix did. `LIKE` patterns, `TEXT` and `BYTES` are unaffected; SQL text cannot carry a NUL.
  *Migration*: use `TEXT` or `BYTES`. (issue 2026-12-09, from bhava)
- **`SUM` past an i64 fails the query** (0); it wrapped. A sum that only passes out of range and back is right.
- **An `AUTOINCREMENT` column holding the largest i64 refuses the next `INSERT`** with `PATRA_ERR_FULL`; the id
  wrapped to the most negative one.
- **`patra_prepare` refuses a statement with more than 32 placeholders**, what a handle can bind (see *Security*).
- **ALTER ADD / DROP COLUMN needs room in the file for a second copy of the table** while it runs; the old pages
  are free afterwards and the next ALTER reuses them.
- **A statement whose lock cannot be had fails** (`PATRA_ERR_IO`, a query 0) on Linux, macOS and Windows; it went
  ahead without one. agnos is unchanged.

### Fixed — rows lost, or in the wrong table

- **An `INSERT` after a `ROLLBACK` could be lost, or written into another table's page.** The handle remembers each
  table's last page, stamped with a commit generation. A rollback rewinds the generation and gave the page back,
  and kept the memory: once later statements brought the number back up, the next `INSERT` into that table went
  to a page that was now free, or another table's schema page, and answered `PATRA_OK`.
- **`COMMIT` could answer `PATRA_OK` and be undone by the next statement.** The result of removing the WAL was
  discarded. In a directory made read-only after `BEGIN`, the WAL stayed, the next statement on any handle took it
  for a crashed transaction's, and replayed it. A WAL that cannot be removed is now emptied, and if that fails too
  the commit fails (`_wal_retire`).
- **`DROP COLUMN` left the `AUTOINCREMENT` marker where it was.** With the marked column gone, or one before it, the
  marker named a neighbour: an `INSERT` wrote the next id into the front of a `STR`, or over a `TEXT` value's page
  number, whose row then named another row's text and freed it when deleted.
- **A WAL record cut short by a full disk lost the ones after it.** The file offset was left inside it, later
  records were written out of step, and the rollback the transaction was bound for stopped there. Each record now
  goes to its own offset, and a rollback that restores fewer pages than were logged says so.
- **`ALTER ADD` / `DROP COLUMN` that failed part-way lost the rows it had not reached.** It read the table into
  memory, freed its pages and inserted the rows again over them. It now builds the whole new table beside the old
  one — pages, every index, schema page — and switches with one write of the header, in autocommit too
  (architecture note 005). It also needs two pages of memory where it needed a copy of the table.
- **A process killed inside an autocommit statement** could leave an index missing other rows' entries (a B-tree
  split wrote the left half back over the node before the parent knew of the right), two indexes or tables sharing
  pages (a page was linked before the header counted it, and was given out again), or a dropped table's directory
  entry naming free pages. A split is now one write to the tree, its halves on new pages; the page count reaches
  the file before anything names the page; `DROP TABLE` leaves the directory first; and each statement writes a
  page, its index entries and its header in an order that leaves every row findable. Running the same statement
  again completes it. `test_killed_autocommit_statements` kills 15 statements before each of their page writes.
- **A page that could not be read was taken for the one read before it.** `pg_alloc` recycles buffers uncleared, and
  the result was discarded at some twenty sites: a `SELECT` returned rows twice, an `UPDATE` wrote them over the
  unreadable page, `DROP TABLE` followed them into another table — each answering success. All of it now goes
  through one checked walk (architecture note 006), and the failure is reported. (roadmap, 1.17.0 review)
- **An index root moves to a new page no more** when it splits, so the schema page is not rewritten for it; when
  that second write failed, half the index was lost. (roadmap, 1.17.0 review)
- **Two processes opening a missing database at the same time**: one of them could be refused (57 of 1,600 opens in
  an 8-process test). A new database's directory entry is also synced, as a WAL's has been since 1.14.0.
- **The opt-in page cache served stale pages** when two databases were open and another process wrote one of them:
  the cache had one generation for all of them. It has one per database now. A copy of a database, which carries
  the original's id, no longer shares its pages. (roadmap)

### Fixed — wrong answers and failures

- A WAL that is there but cannot be opened (its owner's mode, no descriptors left, an I/O error) fails the statement;
  it was taken for no WAL, and the dead transaction's pages were read, and written over.
- `patra_rollback` answers `PATRA_OK` when it has restored everything, a transaction that held a refused write
  included; it answered `PATRA_ERR_FULL`. (roadmap)
- A lookup whose index cannot be read, or does not agree with the rows, scans the table. A bad index page silently
  left its rows out.
- `patra_insert_row` refuses a negative `STR` length (it stored an empty value); it and `patra_bind_text` a length
  with a 0 address. `patra_exec(db, 0)`, `patra_query(db, 0)` and `patra_open(0)` fail instead of faulting.
- A lock wait cut short by a signal is resumed; the statement went ahead without the lock.
- **JSONL**: `jsonl_get_*` finds a key only where a key is — `{"who": "role", "n": 7, "role": 5}` answered 7 for
  `role`, so a value chose which field was read — and not in a nested object; a string runs past its escaped quotes;
  9223372036854775808 is refused (it came back as the most negative i64). An append after one that was cut short
  starts a new line instead of joining it. A read that fails returns 0 rather than lines of heap. `jsonl_count`
  counts what `jsonl_read` returns. `jsonl_lines_*` accept 0 and an index out of range.
- A `BEGIN` that fails leaves no empty WAL behind. A WAL slot keeps no memory between transactions. (issue
  2026-12-09, from bhava)

### Security

- **A negative key count in a B-tree page was written through.** Every reader clamped the count from above; from a
  damaged or crafted file a negative one made an `INSERT` store its key far before the buffer — a crash, or a heap
  write at a chosen offset. Nodes are now read through one function that checks type, count and owner.
- **A crafted index root could have `DROP TABLE` free another table's pages**, and a tree naming one page twice put
  it on the free list twice, or kept the walk going 64¹⁰ times inside the lock. A free-list link out of range
  reached the header, and the file could not be opened again.
- **`patra_bind_*` could write past the end of a prepared statement**: 34 placeholders fit the parser (an `UPDATE`'s
  SET list needs no commas), and the handle has room for 32.

### Performance

By instructions retired (user space, `perf_event_open`), 1.17.0 → 1.17.1 on the same toolchain; the host was shared,
so wall clock is given where a disk matters. Most of it is `_pt_zero` / `_pt_copy`: the stdlib's `memset` / `memcpy`
are byte loops, one 4 KB clear costing 110,000 instructions. Keywords are matched by length, and `WHERE` columns
resolved once per statement instead of once per row.

| | 1.17.0 | 1.17.1 | |
|---|---:|---:|---:|
| SQL `INSERT` (INT, STR) | 203,361 | 43,822 | 4.6× |
| `INSERT` in a transaction, two STR and an index | 308,010 | 56,539 | 5.4× |
| `AUTOINCREMENT` `INSERT`, 1,000 to 2,000 rows | 282,363 | 50,576 | 5.6× |
| `patra_insert_row`, 10 KB of BYTES | 1,073,338 | 72,954 | 14.7× |
| point `SELECT` by index | 193,559 | 37,881 | 5.1× |
| `SELECT *`, 1,000 rows | 15,896,428 | 1,108,065 | 14.3× |
| `SELECT` filtered on an unindexed column, 1,000 rows | 10,405,490 | 333,535 | 31× |
| `ORDER BY`, 1,000 rows | 46,594,708 | 7,402,850 | 6.3× |
| `SELECT * … LIMIT 1`, 1,000 rows | 15,906,296 | 28,183 | 564× |
| `COUNT(*) WHERE id = 5`, 1,000 rows | 998,163 | 37,096 | 27× |
| `DELETE` by an indexed STR, 400 to 800 rows | 1,612,987 | 190,050 | 8.5× |
| `UPDATE` by an indexed STR, 400 to 800 rows | 2,478,416 | 118,986 | 21× |
| tokenize + parse | 262,401 | 34,479 | 7.6× |

- **`UPDATE` and `DELETE` look their rows up through the indexes** — one `=`, a range, or an `OR` of `=` — and visit
  only those pages ([ADR-0007](docs/adr/0007-data-page-owner.md)). sit's table on ext4, inserts and statements in one
  transaction: 4,000 deletes by path 3,636 → 296 ms, 4,000 updates 5,497 → 183 ms; the cost per statement no longer grows
  with the table. (request 2026-10-30, from sit 1.13.0)
- **A page a transaction adds is not logged**, so a large `INSERT` transaction syncs its WAL a few times instead of
  once per page (1,000 rows: 169 → 3). 10,000 rows into sit's table on ext4: 3,534 → 201 ms. `COMMIT` syncs the database
  once, not twice. The set of logged pages is a hash set. (request 2026-10-30, from sit 1.13.0)
- `COUNT`, `SUM`, `MIN`, `MAX` use an index; `LIMIT` without `ORDER BY` stops at its last row; the next
  `AUTOINCREMENT` id comes from the index instead of a scan of the table; an equality on one index is preferred to a
  range on another; a result buffer is no longer cleared first. (roadmap ×4)
- An `UPDATE` or `DELETE` that matches nothing writes and syncs nothing.
- In the 46 benchmarks (best of 12 interleaved runs), 43 are level or faster, a 1,000-row `SELECT` 3.8× and a
  transaction's `INSERT` 4.6×. `jsonl_append_1k` is **slower**, 2.8 → 3.2 µs: it checks for a torn last line, one more
  system call. `jsonl_read_1k` is 55.0 → 57.6 µs. `delete_50` is level. Table:
  [BENCHMARKS.md](docs/development/BENCHMARKS.md).

### Changed

- A data page records its table, and a B-tree node its tree, in the upper half of its type word, which earlier
  versions do not read. A table written by an older patra uses the index for `UPDATE` / `DELETE` once its pages have
  been written once.
- `INSERT` and `patra_insert_row` share one path (`_row_insert`), as do the two ALTERs (`_alter_rebuild`) and the
  nine loops over a table's pages (`_dp_step`). The 440-line query function is a dozen short ones.
- Removed, internal: `tbl_scan`, `tbl_drop`, `tbl_unappend`, `_bt_push_up`, `_max_int_col`, `_stmt_unlock`.

## [1.17.0] - 2026-12-07 — every open issue closed: named indexes and an ordered index walk, failed page writes reported, private files, cyrius 6.7.18

Minor release: the cyrius **6.7.18** pin, and all seven open consumer-filed issues — two from sit
1.12.2, one from majra 2.12.3, four from agnostic. One of them needed a feature (a second index on a
table, which agnostic's newest-first listing could not be served without); the rest are defects. Each
fix landed with a regression test that fails without it, and every fix was mutation-verified.

Gates: **2,224 assertions** (was 2,075) · `patra_uninit.tcyr` **24 / 24** (was 18) · raw-include 6 / 6 · 8 / 8
fuzz (`fuzz_sql` and `fuzz_stmtseq` gain the named form and the ordered walk) · **46** benchmarks
(was 43) · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · no raw syscalls or numeric open flags · no
bare `/tmp` literal · `dist/` in sync, sidecar 14 == 14 declared · vet 0 untrusted / deny 0 violations. The
library cross-builds clean for aarch64, agnos, Windows and both macOS targets, and the suite built for Windows
passes **2,108 / 2,108 under wine**, the no-`patra_init` test 24 / 24 (its Linux-only rows compile out). On aarch64 under `qemu-aarch64`: 2,224 / 2,224, `patra_uninit` 24 / 24, 8 / 8 fuzz, 3 / 3 programs.

**Toolchain: cyrius 6.7.10 → 6.7.18.** `lib/` re-synced (`cyrius deps`: 23 of the 32 locked files
changed; `deps --verify` 32 / 32), sakshi 2.5.9 → **2.5.10**. On its own the bump is source-change-free
and green — 1.16.6's 2,075 / 2,075, 8 / 8 fuzz, libro and vidya, run before any fix — and it makes the
demo **64,104 B smaller** DCE-on (272,008 → 207,904; DCE-off 411,272 → 351,264). This release's code
adds 24,864 DCE-on and 20,768 DCE-off: **232,768 B** DCE-on / **372,032 B** DCE-off (DCE-on, the text crossed a 4 KB
boundary and moved the RW segment out one page — `readelf -l`).

### Breaking

- **A new database is created `0600`** (it was `0644`). A consumer that shares a database file with
  other users must now `chmod` it after the first `patra_open`; its WAL follows (below). An existing
  file keeps its mode.
- **A `STR` literal over 255 bytes compared with a `STR` column is refused**: `UPDATE` / `DELETE`
  return `PATRA_ERR_ROWSZ`, a `SELECT` fails (0). It used to be compared as its 255-byte prefix; `=`
  matched nothing, `<` / `>` answered for the longer literal. `LIKE` is unchanged.
- **A file in which a named index has been created is header version 2**, and patra before 1.17.0
  refuses it ("invalid magic"). Only `CREATE INDEX name ON …` writes version 2, and nothing writes 1
  back — dropping the indexed table or column leaves the file version 2. A file no named index was ever
  created in stays version 1 and opens in 1.16.x.

- **Rows equal on every `ORDER BY` column can come back in a different order under `LIMIT`.** When
  the first `ORDER BY` column is an indexed `INT` column — the auto-index on a table's first `INT`
  column counts — `ORDER BY … LIMIT n` now walks that index (*Added*), and rows tied on every ORDER BY
  column reach the stable sort in index order (newest-first among duplicates) where a scan gave them
  oldest-first; the plan can also differ between two runs of one query. Order among full ties was never
  specified. Every consumer query in the tree that sorts with a LIMIT ends its ORDER BY with a unique
  column.

**Migration:** end an `ORDER BY … LIMIT` with a unique column where the order of ties matters; chmod a database meant to be shared; validate a STR value's length before querying
with it (or read `PATRA_ERR_ROWSZ` / a failed query as "no such value"); do not create a named index
in a file an older patra must still open. Unnamed `CREATE INDEX`, `INSERT OR IGNORE` and every other
statement keep their meaning.

### Added

- **Named indexes — `CREATE INDEX name ON t (col)`** ([issue 2026-11-06](docs/development/issues/archive/2026-11-06-agnostic-listing-newest-rows-reads-every-row.md),
  agnostic, *Medium*; [ADR-0006](docs/adr/0006-named-indexes-beside-the-primary.md)). A table had one
  index, so agnostic's crew listing — `WHERE scope = ? ORDER BY submitted DESC, crew_id DESC LIMIT n`,
  with the index on `scope` — read and sorted the whole scope on every page (55–64 ms at 10,000 rows,
  under the store lock every other reader waits on). The unnamed `CREATE INDEX ON t (col)` keeps its
  meaning: it sets the table's **primary** index, which the first-INT-column auto-index also sets, a
  second unnamed one replaces, and OR IGNORE probes — sit's object dedup depends on exactly that, so
  making it add would have broken sit. The standard named form **adds** an index beside it: up to
  seven a table, names unique within the table (31 bytes), on an `INT` or `STR` column; a live name
  again is `PATRA_ERR_EXISTS` without a rebuild (so it can be issued on every start), an eighth
  `PATRA_ERR_FULL`. Every write maintains every index: INSERT and `patra_insert_row` (a named index
  that refuses the row takes back the entries the others made, and the row goes, as for the
  primary), UPDATE (every changed key goes in before any old one comes out; a refusal takes the new
  ones back and restores the row), DELETE (tombstone and repoint), ALTER ADD / DROP COLUMN (rebuilt
  over the new rows; dropping an indexed column takes its named indexes out; one that cannot be rebuilt
  keeps its entry, unused, and `CREATE INDEX` of its name builds it again), DROP TABLE and VACUUM. A
  `WHERE` lookup uses a named index when the primary does not serve it. Entries live in a range of
  the schema page nothing used (3592–3935), zero on every schema page ever written, so an older table
  reads as having none. The version-2 header is committed (and synced, BATCH mode too) **before** the
  schema page names the index, so no failure or crash leaves a version-1 file holding one — the first
  cut wrote it after, which the release review caught. A file stays version 2 after its named indexes
  are dropped.
- **Ordered index walk for `ORDER BY … LIMIT`** (`_ord_plan`, `src/lib.cyr`). When the first `ORDER
  BY` column is an indexed `INT` column (primary or named) and the query has a `LIMIT n`, the index is
  walked in the ORDER BY's direction, each row tested against the WHERE, until `n` rows matched and
  the key moves past the last match's — rows tied with it are taken too, so the sort over every
  ORDER BY column and the LIMIT that follow give exactly what sorting all matches would. It is planned
  only when the equality / range lookup declines — no condition on an indexed column, 1,024 refs or
  more, or 128 or more covering half the table — so a lookup that narrows the rows is kept; and it
  gives up — the query scans — after reading half the pages a scan would plus 32, index nodes
  included, so a WHERE the walked rows rarely match costs at most about half a scan more. agnostic adds `CREATE INDEX <name> ON
  agnostic_crew_index (submitted)` and keeps its scope index. The walk trusts nothing it can check:
  a row whose column does not hold the key its entry is filed under — an autocommit UPDATE or DELETE
  whose page write failed after its index changes — makes it give up for the scan (found by the
  release review; `test_walk_checks_keys_and_version_first`, 8, also asserts the version order below —
  mutation-verified both ways). **Not done:** the top-k heap the filing mentions — after the walk the sort is over
  about `n` rows.
- **Test-only read and write fault seams** (`_pt_read_fail_*`, `_pt_write_fail_*`, `src/file.cyr`;
  [architecture note 004](docs/architecture/004-test-fault-seams.md)) behind the WAL's before-image
  read and `page_write`'s write, the twins of the sync and allocation seams.

### Fixed

- **A failed before-image read was logged as a zero page** ([issue 2026-10-31](docs/development/issues/archive/2026-10-31-wal-before-image-read-error-logged-as-zeros.md),
  majra 2.12.3, *Medium*). `_wal_log_page_inner` folded `nr < 0` into the past-end-of-file case, so a
  page whose read failed (EIO; EFAULT from qemu-user's `page_check_range` race, where majra found it by
  reading the fold) was logged as zeros with a valid hash, and a rollback or crash recovery wrote zeros
  over the live page — over the header, a file that would not open. A failed read now returns
  `PATRA_ERR_IO`: the transaction is marked, the page is not modified, COMMIT rolls back. A short read
  is still a page past the old end of file and logs zeros. **Test:** `test_before_image_read_failure_refused`
  (22): the data page's read failing leaves the file byte-for-byte unchanged; COMMIT after it is
  `PATRA_ERR_IO` with the file as before BEGIN; the header's read failing, then a rollback or a crash
  (a forked child exiting mid-transaction, the next open replaying its WAL), leaves a file that opens
  with its rows; a transaction that grew the file still rolls back. Mutation: the old line back fails
  17 rows.
- **An INSERT whose page write failed reported success — and about twenty other callers discarded
  `page_write`'s result too** ([issue 2026-11-05](docs/development/issues/archive/2026-11-05-agnostic-insert-ignores-page-write-result.md),
  agnostic, *Medium*). `tbl_insert` discarded all three results, so a full disk or an I/O error lost a
  row the caller was told was stored, and `_exec_insert` committed a header counting it and indexed a
  ref to a slot that held nothing (agnostic's audit trail then read as altered at the next start). As
  asked, every caller was checked:
  - **No write statement reports success over a failed page write.** `page_write` records the
    statement's first failure in a per-thread slot (`_pt_wfail_*`; ADR-0005 — no process global on a
    writer path); `_stmt_tx_mark` clears it and `_stmt_tx_check` turns a `PATRA_OK` over one into the
    error, in all six write entry points. Inside a transaction that marks it for COMMIT to roll back.
  - **Where a failed write left damage, the order is fixed:** `tbl_insert` writes a new tail page
    *before* linking it (the old order, failing in between, left the chain naming a free-list node,
    which every scan read as a data page — its `FP_NEXT` as a row count); both B-tree splits write the
    new right half before truncating the old node (a failed second write left a leaf cut to 32 keys, or
    a parent to 31, with the rest in no node); `tbl_delete` frees an emptied page only after its
    predecessor is relinked; `tbl_update` and `tbl_delete` free a row's old TEXT / BYTES chains only
    after the page that stops naming them is written, and UPDATE gives the new ones back if that write
    fails (they were freed first, so a failed write left rows naming free-list nodes, reused by the
    next allocation once autocommit committed the header); ALTER ADD / DROP COLUMN write the new data
    root and the new schema before freeing anything (a failed root write re-inserted every row onto a
    free-list node; a failed last write — the schema — left every rebuilt row in a layout the schema did
    not describe, the whole table garbage); CREATE TABLE gives its pages back; an abandoned index tree
    is freed only once the schema stops naming it.
  - **A failure that left the in-memory free list moved commits the header** (`_db_hdr_commit_moved`)
    in INSERT, `patra_insert_row`, CREATE TABLE and ALTER's early aborts, which otherwise give their
    pages back and return: while writes fail, giving back fails too.
  **Test:** `test_statements_report_failed_writes` (12) fails every page write of the twelve statement
  scenarios of the allocation sweep — one forked child per write, from the k-th on and only the k-th,
  in autocommit and in a transaction. A statement whose write failed must fail; in a transaction
  COMMIT must refuse and leave the database exactly as before BEGIN, every table reading whole; outside
  one the file must reopen with a well-formed free list and every TEXT / BYTES value readable. With only
  `tbl_insert` fixed, **1,727 children** failed: unreported failures in every write path, COMMITs that
  succeeded over one (CREATE TABLE), on-disk free lists naming written pages (INSERT), and unreadable
  TEXT (UPDATE, ALTER). After: none. The allocation sweep still passes over the reworked failure paths.
  Mutation-verified one fix at a time against the sweep: the tail page linked before it is written (a
  chain naming a free-list node), UPDATE's old chains freed before the page write (33 children),
  DELETE's chains freed although the write failed (3), ALTER's schema written only at the end (184), and
  the statement-level record removed (312 unreported failures). The release review then found the
  record's first cut cleared it before checking for a 0 handle, so a write call on the 0 handle a
  process without `patra_init` gets from `patra_open` died with SIGSEGV instead of answering
  `PATRA_ERR_IO`; fixed, and `patra_uninit.tcyr` now calls all six write entry points that way
  (crashed before the fix, 24 / 24 after).
  Outside a transaction a write failing part-way through a multi-page statement is still not undone
  (there is no journal) — it is reported, and leaves a consistent free list and readable values.
- **An over-length STR query literal was cut to its prefix** ([issue 2026-11-05](docs/development/issues/archive/2026-11-05-agnostic-over-length-query-literal-clamped.md),
  agnostic, *Low*). See *Breaking*. Reading the paths found where the clamp gave a **wrong answer**:
  `patra_insert_row_or_ignore` laid an over-length STR key into its probe cut to 255 bytes, so a
  stored row equal to the prefix matched and the call answered `PATRA_OK` as a duplicate where
  `patra_insert_row` answered `PATRA_ERR_ROWSZ`. Both now refuse it before the probe, as SQL `INSERT`
  refuses it before its own. **Test:** `test_overlong_str_literal_refused` (15); mutation: the WHERE
  check removed fails 6 rows, the insert_row check removed returns the old `PATRA_OK`.
- **`patra_open` kept its WAL path on the bump heap** ([issue 2026-10-20](docs/development/issues/archive/2026-10-20-patra-open-keeps-its-wal-path.md),
  sit 1.12.2, *Low*; the 2026-08-18 review's S3). Each open kept the path plus 5 bytes for the life of
  the process — unbounded in sit's store-cycling server. It is `_pt_alloc`'d, and freed by
  `patra_close` and by every failed open. **Test:** `test_open_close_keeps_nothing` (14): 100 rounds of
  open + close keep 0 bump bytes (11,200 before) and carve nothing from the freelist's arena, and 100
  opens refused for a corrupt header carve nothing either. Mutation-verified three ways.

### Security

- **Database and WAL files were created `0644`** ([issue 2026-11-05](docs/development/issues/archive/2026-11-05-agnostic-files-created-world-readable.md),
  agnostic 0.2.2's audit, *Low*) — readable by every user on the host; agnostic keeps Argon2 hashes in
  one. A new database is `0600`. A WAL is created `0600` and then, on Linux, given exactly its
  database's permission bits before a byte is written (`_pt_match_mode`: `fstat` + `fchmod`), so it is
  readable by exactly who can read the database — a group-shared database keeps a WAL its group can
  recover — and `0600` elsewhere or if either call fails. `jsonl_open` keeps `0644`: a JSONL file is an
  export its caller names. **Test:** `test_files_created_owner_only` (9, Linux); mutation-verified.
- **patra's descriptors were not close-on-exec** ([issue 2026-10-20](docs/development/issues/archive/2026-10-20-patra-descriptors-not-close-on-exec.md),
  sit 1.12.2, *Low*). A program the host ran — sit's `ssh` transport and `owl` — held the database, and
  its WAL, open read-write for as long as it ran. Every open passes `_pt_cloexec()`: the stdlib's
  `O_CLOEXEC` on Linux and macOS, 0 on Windows (handles are not inherited) and agnos (no such bit).
  **Test:** `test_descriptors_close_on_exec` (11, Linux): an exec'd `/bin/sh` holds neither the database
  nor the WAL, with the premise checked that it does see an inherited descriptor; mutation: 5 rows fail.

### Found by the release review — pre-existing, not fixed

- **Read-modify-write paths discard `page_read`'s result** (*Medium*): `tbl_insert`'s tail read and
  tail walk, `tbl_update`'s and `tbl_delete`'s page reads and DELETE's relink read, `tbl_drop`'s chain
  walk, `_bt_push_up`'s parent read and `_bt_leaf_compact`. `page_read` leaves the buffer as it was
  on a failed read, and `pg_alloc` recycles slab buffers without zeroing, so a read that fails (EIO;
  qemu-user's EFAULT — the trigger of majra's before-image filing) leaves another page's bytes in the
  buffer, which the statement then modifies and writes over a live page, or follows as a `DP_NEXT`
  (DROP can free another table's pages). The statement answers `PATRA_OK`: 1.17.0's rule covers failed
  writes, not failed reads. Fix: `page_read_checked` and fail the statement, with a page-read seam and a
  sweep like the write sweep. Recorded in the roadmap.

### Performance

Instructions retired per operation (`perf_event_open`, user space; the machine was at load 25–30
from other sessions, so wall-clock rows below are inflated several-fold against `BENCHMARKS.md` and
are read as ratios only). 1.16.6 → 1.17.0, both built by cyrius 6.7.18:

| Operation | 1.16.6 | 1.17.0 | Δ |
|---|---:|---:|---:|
| prepared INSERT, autocommit | 101,367 | 101,930 | +563 (+0.56 %) |
| prepared INSERT, in a transaction | 137,979 | 138,529 | +550 (+0.40 %) |
| prepared point SELECT | 79,970 | 80,367 | +397 (+0.50 %) |
| prepared point UPDATE (scans 3,000 rows) | 2,398,540 | 2,400,819 | +2,279 (+0.10 %) |
| agnostic's listing, 10,000 rows, index on scope | — | 1,045,501,307 | the 1.16.6 path |
| the same with a named index on `submitted` | — | **3,412,559** | **306× fewer** |

A named `INT` index costs 15,804 instructions per INSERT (117,734 with one). The first cut of the
split reorder cost 3,400 per INSERT: rebuilding the left half after a second `memset` of the page —
the stdlib `memset` is a byte loop — so the left half is now laid over the right in the zeroed buffer
(the roadmap records the `memset` cost, not filed). New benchmarks: `insert_1k_named_idx`,
`listing_10k_limit51_scope_idx` (262 ms under that load) and `listing_10k_limit51_named_idx`
(**1.39 ms**, min 0.67 ms).

## [1.16.6] - 2026-10-19 — a negative BYTES / TEXT length: `patra_insert_row` and `patra_bind_text` refuse it, and a stored one reads as length -1, `PATRA_ERR_PAGE`

Patch release: cyrius issue `2026-10-18-patra-negative-bytes-ref-length-answered-raw` (cyrius
`docs/development/issues/`; recorded in 1.16.5's *Found* section, which named only the getters — the cyrius 6.7.15
libfix3 lane's review then found that the public insert stores such a length too). Both answers are the cyrius
maintainer's decisions at the cyrius 6.7.16 open (2026-10-19): the insert is **refused with a parameter error**, and a
stored negative length reads as **length -1, read refused**. The release review then found `patra_bind_text` storing a
negative length for a prepared statement; at the cyrius 6.7.16 fold wave (2026-10-19) the maintainer extended the
insert's decision to it: **refused with `PATRA_ERR_PARAM`, nothing stored**. **`dist/patra.cyr` changes in
`_patra_insert_row_impl`, `_rs_materialize` and `patra_bind_text`**, and in the doc comments of `patra_insert_row`,
`patra_insert_row_or_ignore`, `patra_bind_text` and the four BYTES / TEXT result accessors (and its `# Version:`
line).

Gates: **2,075 assertions** on Linux (was 1,752: +87 `test_negative_length_insert_refused`, +100
`test_negative_ref_length_read_refused`, +136 `test_negative_bind_text_refused`) · `patra_uninit.tcyr` 18 / 18 ·
raw-include 6 / 6 · 8 / 8 fuzz · 43 benchmarks · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · no raw syscalls · no
bare `/tmp` literal · `dist/` in sync, sidecar 14 == 14 declared — run by the repo's own CI steps in an isolated copy
under the pinned 6.7.10. On aarch64 under `qemu-aarch64`: 2,075 / 2,075, `patra_uninit` 18 / 18. **Not re-run on
macOS, Windows or aarch64 hardware for this patch** (1.16.5's runs there stand; the three changes are
target-independent comparisons).

**Toolchain: the pin stays at cyrius 6.7.10.** Demo binary unchanged: 272,008 B DCE-on, 411,272 B DCE-off.

### Fixed

- **`patra_insert_row` stored a negative BYTES / TEXT length and answered `PATRA_OK`.** `_patra_insert_row_impl` (and
  so `patra_insert_row_or_ignore`, the same impl) took a negative `blens[i]` for a BYTES / TEXT column:
  `_bytes_write_chain` writes nothing for a length ≤ 0 and answers 0, 1.16.2's refused-chain check runs only for a
  length > 0, and `row_write_bytes_ref` stored the negative length — so `SELECT` returned a cell whose getter read
  the stored value (-5 in the issue) and whose read answered `PATRA_ERR_PAGE` (since 1.16.5), where the insert's doc
  names `blens[i]` "empty if 0" and no negative. The type-match loop, which runs before anything is written, now
  refuses a negative BYTES / TEXT length with **`PATRA_ERR_PARAM`** (11, patra's answer for a bad caller parameter):
  no chain and no row are written. Under OR IGNORE the length is checked before the key probe, so a duplicate key
  with a negative length is `PATRA_ERR_PARAM`, not ignored. A refusal writes nothing, so it does not fail an open
  transaction. **Migration:** a caller that passed a negative length (it got a cell no read could return) now gets
  `PATRA_ERR_PARAM` and no row; a caller passing 0 for an empty value is unchanged. New
  `test_negative_length_insert_refused` (+87: the cyrius issue's reproduction for BYTES and TEXT, through both verbs,
  lengths -5, -1 and i64 min — `PATRA_ERR_PARAM` and no row, the table then taking a value and an empty one; a
  5,000-byte value in one column beside a negative length in the other, either order, both verbs, leaving the header's
  page count and free-list head unchanged; OR IGNORE on a duplicate and a fresh key; a refusal inside `BEGIN` /
  `COMMIT`); with the fix reverted, 55 fail (59 at `4e5b5bf`, before the read fix answered -1 for the written row's
  getter); with the refusal moved after the first chain is written (and given back), 5.
- **A stored negative BYTES / TEXT length was answered by the getters as itself.** `_rs_materialize` bounded a ref's
  length from above only (`HDR_PGCOUNT * BY_DATA_MAX`, 1.14.0; -1 past it since 1.16.5), so a negative one — written
  by `patra_insert_row` before this release, or a damaged file — kept its value: `patra_result_get_bytes_len` /
  `_get_text_len` returned it (-5), where their doc names -1 as the only no-length answer. The bound is now
  `len < 0 || len > maxlen`: such a cell **has no valid length, -1**, and the reads answer **`PATRA_ERR_PAGE`** with
  nothing written, the same as a ref longer than the file (1.16.5). A stored -1 reads as before. Nothing is allocated
  for the ref. New `test_negative_ref_length_read_refused` (+100: the cyrius issue's reproduction — a one-row table,
  `BR_LEN` 5,000 → -5 — then a BYTES table (whole; -5; -1; i64 min; -5 on an empty value's ref; empty) and a TEXT
  table (whole; -5; -1; i64 min; empty), each through `SELECT *` and a projection, both getters and both reads); with
  the fix reverted, 11 fail (the getters: -5 and i64 min).
- **`patra_bind_text` stored a negative length, and a prepared statement used it.** The cyrius maintainer's D34 extended
  to the bind (2026-10-19, at the cyrius 6.7.16 fold wave). `patra_bind_text` checked the statement and the index and
  stored `len` unchecked (`BIND_LEN`), and `patra_exec_prepared` / `patra_query_prepared` copied it into the statement:
  on `t (hash STR, content TEXT)` with `INSERT INTO t VALUES (?, ?)`, -5 bound into the TEXT column answered `PATRA_OK`
  from the bind and the exec and wrote the row with the length (the getter -5 on 1.16.5, -1 since the read fix above;
  the read `PATRA_ERR_PAGE` on both); bound into the STR column it wrote an empty string; `UPDATE t SET … = ?` did the
  same to the row; a `WHERE` value bound with -5 matched no row (measured on 1.16.5 and on this release before the fix).
  `patra_bind_text` now refuses a negative length with **`PATRA_ERR_PARAM`** before it stores anything, so the slot
  keeps what it held: a placeholder whose only bind was refused is unbound, as one never bound is — `INT 0`, which a STR
  / TEXT placeholder answers `PATRA_ERR_TYPE` for (`INSERT`, `UPDATE … SET`, `UPDATE` / `DELETE … WHERE`), and
  `SELECT … WHERE` answers no result set — and a refused bind over a valid one leaves the valid one. A length of 0 is an
  empty value, as before. `patra_bind_int`, the only other bind, takes no length. **Migration:** a caller that bound a
  negative length (it got a row no read could return, an emptied STR cell, or a `WHERE` matching nothing) now gets
  `PATRA_ERR_PARAM` from the bind, and the placeholder keeps what it held (unbound: the exec answers `PATRA_ERR_TYPE`);
  a caller binding 0 for an empty value is unchanged. New `test_negative_bind_text_refused` (+136: -5, -1 and i64 min
  into the STR and the TEXT column of a prepared `INSERT` and of an `UPDATE … SET` and into a `SELECT … WHERE` on the
  STR column, and -5 / -1 into an `UPDATE` / `DELETE … WHERE`, each beside a never-bound statement's answer; a valid
  bind after a refusal, a refusal over a valid value and over a `patra_bind_int` INT; length 0 into each); with the fix
  reverted, 68 fail; with the refusal moved after the slot's type is stored, 30; after every store, 44.

## [1.16.5] - 2026-10-18 — the harnesses' fixtures are per-target, and `fuzz_bytes` reaches the chain: a malformed BYTES / TEXT chain or ref reads as `PATRA_ERR_PAGE`

Patch release: cyrius issues `2026-10-17-patra-failed-sync-row-assumes-dev-null-refuses-fsync-on-macos` and
`2026-10-17-patra-other-suites-open-tmp-paths-on-windows` (cyrius `docs/development/issues/`, both recorded in 1.16.4's
*Found* section and measured by the cyrius 6.7.14 stdlib lane; fixed by the cyrius 6.7.15 platform lane), and
`2026-10-18-patra-fuzz-bytes-plants-corruption-at-a-heap-address` (found while fixing them; fixed by the cyrius 6.7.15
libfix lane), and `2026-10-18-patra-oversized-bytes-ref-reads-as-empty-value` (found while fixing that one; fixed by
the cyrius 6.7.15 libfix3 lane, its answer the cyrius maintainer's decision). The repaired `fuzz_bytes` reaches the
BYTES chain for the first time since 1.12.8, and two of its five mutations met read-path defects, fixed here, as is a
third found beside them: **`dist/patra.cyr` changes in `_bytes_read_chain`, `_rs_materialize`,
`patra_result_read_bytes` and `patra_result_read_text`** (and its `# Version:` line).

Gates: **1,752 assertions** on Linux (was 1,645: +9 `test_bytes_chain_overrun_refused`, +23
`test_malformed_chain_read_refused`, +75 `test_oversized_ref_read_refused`) · `patra_uninit.tcyr` 18 / 18 ·
raw-include 6 / 6 · 8 / 8 fuzz, **`fuzz_bytes` now reaching its target** · 43 benchmarks · libro 15/15 · vidya 19/19 ·
fmt + lint 0-warn · no raw syscalls · **no bare `/tmp` literal (new)** · `dist/` in sync, sidecar 14 == 14 declared —
run by the repo's own CI steps in an isolated copy under the pinned 6.7.10. On aarch64: 1,752 / 1,752 under `qemu-aarch64` and on real hardware (pi), every other
harness passing. **On macOS hardware (ecb arm64, ach x86_64): 1,675 / 1,675** (1.16.4: 1,566 / 1,567). **On Windows
hardware (cass): `patra_uninit.tcyr` 18 / 18 (was 15 / 18), `patra_raw_include.tcyr` 6 / 6 (was 0 / 6)**, the suite
1,672 / 1,672, all 8 fuzz harnesses exit 0.

**Toolchain: the pin stays at cyrius 6.7.10.** The macOS, Windows and aarch64 runs were built by cyrius 6.7.15 lane
trees (their `lib/`); nothing here needs a newer cyrius to build.

### Fixed

- **A malformed BYTES / TEXT chain read back as an empty value, `PATRA_OK`** (since 1.12.8). `_rs_materialize`
  snapshots each chain cell under the query's flock; for a chain it could not read (`_bytes_read_chain`
  `PATRA_ERR_PAGE`: a bad `BY_TYPE`, an oversized or negative `BY_LEN`, a `BY_NEXT` out of the file) it zeroed the
  cell's length as well as its pointer, so `patra_result_get_bytes_len` / `_get_text_len` read 0 and
  `patra_result_read_bytes` / `_read_text` answered `PATRA_OK` with nothing written — where both document
  `PATRA_ERR_PAGE` on a malformed chain, and the function's own header says the length is unchanged. The cell now
  keeps the row's length beside the null pointer, so the read answers **`PATRA_ERR_PAGE`**, writing nothing; the query
  still answers and its other cells read as before. A refused buffer still fails the query (`PATRA_ERR_IO`, 1.16.2).
  New `test_malformed_chain_read_refused` (+23: a BYTES and a TEXT table, one row of each corrupted); with the fix
  reverted, 4 fail.
- **A BYTES / TEXT row ref longer than the file read back as an empty value, `PATRA_OK`** (since 1.14.0).
  `_rs_materialize` bounds a ref's length at every page of the file (`HDR_PGCOUNT * BY_DATA_MAX`, 1.14.0's guard on
  the snapshot's heap allocation) and, past it, zeroed the length with the pointer, so `patra_result_get_bytes_len` /
  `_get_text_len` read 0 and `patra_result_read_bytes` / `_read_text` answered `PATRA_OK` with nothing written — the
  shape fixed above for a malformed chain, left for a malformed ref. Such a cell now has **no valid length: the
  getters answer -1** (a caller sizes its buffer from them, and the file cannot hold the length the row names), and
  the reads answer **`PATRA_ERR_PAGE`**, writing nothing. The answer is the cyrius maintainer's decision (cyrius
  6.7.15, 2026-10-18). Both malformed shapes take one path in the reads: a length of 0 is the only empty value, and a
  cell with no snapshot — a malformed chain keeping the row's length, or an oversized ref's -1 — is `PATRA_ERR_PAGE`.
  The bound is unchanged (a ref at it keeps its length, its chain then malformed) and nothing is allocated for the ref.
  A ref whose stored length is negative — below the bound — takes the same read path: it reads `PATRA_ERR_PAGE` too
  (was `PATRA_OK`, nothing written; a stored -1 cannot be told from the marker), and its getter still answers the
  stored value (below, *Found*). New `test_oversized_ref_read_refused` (+75: the cyrius issue's reproduction, then a
  BYTES table — whole, 1,000,000,000 bytes, one byte past the bound, at the bound, empty — and a TEXT table — whole,
  1,000,000,000, empty — each through `SELECT *` and a projection); with the fix reverted, 14 fail; with only the
  reads' check reverted, 7.
- **A chain looping back read as `PATRA_OK` with the wrong bytes.** `_bytes_read_chain` cut a page holding more than the
  ref had left to the bytes left and walked on. The writer's pages sum to the ref's length exactly, so no legitimate
  chain needs that: on a two-page blob (4,072 + 928 bytes) whose head's `BY_NEXT` names the head, the walk read the head
  twice and answered `PATRA_OK` — the head's first bytes where the tail's belong, through the public read too. Such a
  page is now **`PATRA_ERR_PAGE`**; every page adds at least one byte, so this also ends any cycle within the ref's
  length. A ref shorter than its chain (the same check) is refused too, where it was read truncated. New
  `test_bytes_chain_overrun_refused` (+9); with the fix reverted, 2 fail.
- **`fuzz_bytes` corrupted a heap address, not the chain — it had tested nothing since 1.12.8.** It took the chain's
  head page from a query result, whose `BR_PAGE` has held the payload's heap pointer since 1.12.8, so each mutation was
  written at `page_offset(<address>)` (~5.7e17 bytes into a sparse file on Linux) and the run passed on every target.
  On Windows hardware, whose files are not sparse, NTFS zero-filled the gap: on cass one write sat ~17 minutes that
  `taskkill` could not interrupt and left a 50,465,939,456-byte file. The head now comes from the **row's on-disk
  bytes-ref** (the table's data page), and each section proves it reached its target: the head is a `PAGE_BYTES` page
  of the file before anything is written (`page_read_checked`), the mutation reads back after, and the file stays within
  `HDR_PGCOUNT` pages (`page_offset(HDR_PGCOUNT)`) before and after the reads. A baseline section reads the intact blob
  byte for byte; each of the five mutations (`BY_TYPE` = `PAGE_DATA`, `BY_LEN` 999,999,999, `BY_NEXT` = the head,
  `BY_NEXT` 999,999, `BY_LEN` -1) must be refused — the chain walk and `patra_result_read_bytes` `PATRA_ERR_PAGE`, the
  cell keeping the row's length, nothing written. A failure exits with its invariant's id and names it on stderr.
  Measured: on the 1.16.5 release library (`e36f202`) it fails at once (exit 15: the corrupt cell's length read 0);
  re-pointed at the query result's heap pointer (the old source) it fails (exit 7), and the old unguarded mutation
  fails the file-size row (exit 18: 574,752,544,404,873,216 bytes against 24,576).
- **macOS: `patra_hdr_write: a refused sync is an error` failed** on ecb and ach (1,566 / 1,567): the row opens
  `/dev/null` as a device that takes a seek and a write but refuses the sync — Linux's `/dev/null`, whose
  `fdatasync` is EINVAL. macOS's answers 0 (the new premise row, on ecb and ach), so `patra_hdr_write` returned
  `PATRA_OK`. On macOS `test_failed_sync_reported` now asserts that premise (`_pt_fdatasync` of `/dev/null` is 0: +1
  row there) and drives the bare-helper row through the test-only sync seam (`_sync_fail(nul, 0)`, then
  `_sync_ok()`), as the statement rows already were. A pipe is no substitute: macOS refuses its sync (ENOTSUP), but `patra_hdr_write` seeks first and a
  pipe's seek fails, so the row would pass for the wrong reason. Linux and Windows keep the bare row unchanged; on
  macOS the *nothing to sync is fine* row reads a sync that succeeded (its comment now says so).
- **Windows: every harness but `patra.tcyr` opened `/tmp` paths.** 1.16.4's `_scr` (the literal on Linux, macOS and
  agnos; the relative `<name>` on Windows, where `/tmp/<name>` is the drive-rooted `\tmp\<name>` and need not exist)
  moves out of `tests/tcyr/patra.tcyr` into **`tests/scratch_path.cyr`**, a test-only include that needs nothing
  before it, and every other `"/tmp/<name>"` literal goes through it: `patra_uninit.tcyr`, `patra_raw_include.tcyr`
  (which now includes the bundle, `lib/assert.cyr` and the helper — the CI step copies it into its staging dir), the
  six fuzz harnesses that write a file (`fuzz_btree`, `fuzz_bytes`, `fuzz_file`, `fuzz_jsonl`, `fuzz_sql`,
  `fuzz_wal`: 13 literals), `tests/bcyr/patra.bcyr` and `programs/test_libro.cyr` / `test_vidya.cyr` — 20 literals
  beside the suite's 18. On cass 1.16.4's `patra_uninit` failed its `patra_open` (*cannot open or create file*, 15 / 18,
  exit 3) and the raw-include harness every row (0 / 6, exit 6); both pass now. Linux, macOS and agnos open the same
  paths as before.

### Added

- **CI: *Scratch paths go through `_scr`*.** Every `"/tmp/` literal in `src/`, `tests/`, `fuzz/` and `programs/`
  (comments stripped) must be the argument of `_scr`; a bare one fails the job, naming the file and line. A scan that
  finds no `_scr` call at all fails too, so an emptied glob cannot pass. Checked by mutation: one literal unwrapped
  fails it, under `bash -e` and `bash -eo pipefail` alike; 1.16.4's tree fails it on 20 literals.

### Validation — aarch64, macOS and Windows, on real hardware

Every harness built by a cyrius 6.7.15 lane tree (against its `lib/`) and run from a scratch directory:

- **ecb** (macOS 27, arm64) and **ach** (macOS 13, x86_64), alike: the suite **1,675 / 1,675**, `patra_uninit`
  18 / 18, raw-include 6 / 6, 8 / 8 fuzz, libro 15/15, vidya 19/19, the demo and the benchmark exit 0. 1.16.4's suite
  built the same way: 1,566 / 1,567 on both, the macOS row above. `fuzz_bytes` re-pointed at the heap pointer fails
  there too (exit 7).
- **cass** (Windows 11): the suite **1,672 / 1,672**, `patra_uninit` **18 / 18** (1.16.4: 15 / 18, exit 3),
  raw-include **6 / 6** (0 / 6, exit 6), libro 15/15 and vidya 19/19 (1.16.4: both crashed, 0xC0000005), **all 8 fuzz
  harnesses exit 0** (1.16.4: `fuzz_btree` and `fuzz_bytes` crashed, `fuzz_file` / `fuzz_jsonl` exited 10,
  `fuzz_sql` 113, `fuzz_wal` 1 — their `/tmp` paths; `fuzz_pcache` and `fuzz_stmtseq`, which have none, 0), the
  demo and the benchmark exit 0. `fuzz_bytes` ran under a watchdog (a time limit and a 10 MB cap on its file): exit 0,
  its database never past 16 KB when polled, the drive's free space unchanged.
- **pi** (aarch64 Linux): the suite **1,752 / 1,752**, `patra_uninit` 18 / 18, raw-include 6 / 6, 8 / 8 fuzz, libro 15/15,
  vidya 19/19, the demo and the benchmark exit 0.
- Linux x86_64 1,752 / 1,752, aarch64 1,752 / 1,752 under `qemu-aarch64` and the Windows build under wine (1,672 /
  1,672), every other harness passing.

### Found, not fixed — recorded

- **A BYTES / TEXT row ref with a negative stored length answers that length from the getters.**
  `_rs_materialize` bounds a ref's length from above only, so `patra_result_get_bytes_len` / `_get_text_len` return a
  stored -5 as -5, where their documented no-length answer is -1 (the read answers `PATRA_ERR_PAGE`, above). Whether a
  negative length joins the oversized ref's -1 is open. Reported to cyrius (the fold's follow-up).

## [1.16.4] - 2026-10-17 — the suite runs on Windows: per-target scratch paths and the NUL device

Patch release, tests only: cyrius issue `2026-10-16-patra-suite-dev-null-fixture-fails-on-windows` (cyrius
`docs/development/issues/`, found by the cyrius 6.7.13 stdlib lane while running 1.16.3's suite on cass). No source
change: `dist/patra.cyr` differs from 1.16.3's only in its `# Version:` line, so the library's builds are
byte-identical to 1.16.3's on every target.

Gates: **1,645 assertions** on Linux (unchanged; the Windows arm replaces one row there) · `patra_uninit.tcyr` 18 / 18
· raw-include 6 / 6 · 8 / 8 fuzz · 43 benchmarks · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · no raw syscalls ·
`dist/` in sync, sidecar 14 == 14 declared — run by the repo's own CI steps in an isolated copy under the pinned
6.7.10. On aarch64 under `qemu-aarch64`: 1,645 / 1,645. **On Windows hardware (cass): 1,565 / 1,565.**

**Toolchain: the pin stays at cyrius 6.7.10.** The Windows run needs a newer cyrius to pass (below); nothing in the
suite's portability needs one to build.

### Fixed

- **The suite's scratch paths were Linux paths.** Every `"/tmp/<name>"` fixture of `tests/tcyr/patra.tcyr` (18
  literals) goes through `_scr`: the literal on Linux, macOS and agnos, the relative `<name>` on Windows. There
  `/tmp/<name>` is the drive-rooted `\tmp\<name>`, which need not exist: on cass it does not, so 1.16.3's suite
  failed its first `patra_open` and stopped with an access violation (0xC0000005) in *create insert select*. `_scr`
  answers a pointer into the literal and allocates nothing, so the top-level path variables use it before
  `alloc_init`. Linux, macOS and agnos open the same paths as before.
- **`test_failed_sync_reported` opened `/dev/null`.** On Windows it opens `NUL`, which opens, takes a write and a seek,
  and whose flush `FlushFileBuffers` refuses (measured on cass): the `patra_hdr_write` row and the fault-seam rows run
  there as on Linux. The row *jsonl_append: an fd with nothing to sync is fine* cannot: Windows' flush answers -1 for
  `NUL` and for a real failure alike, with no errno to tell them apart. On Windows the row's premise is asserted
  (`xfsync(NUL) < 0`) and the row is skipped with a line that says why. `_pt_sync_nothing_to_sync` gets no Windows
  arm: a read-only handle's flush answers the same -1, so an exemption would excuse a real failure.

### Validation — Windows, on real hardware

- **cass** (Windows 11). The suite built for Windows by the cyrius 6.7.14 release tree (its stdlib lane, against that
  tree's `lib/`): **1,565 / 1,565**, exit 0, the skip line printed. That tree carries the two cyrius fixes the rest
  of 1.16.3's nine failing rows were waiting on: 6.7.13's Windows `xflock` re-lock (a re-taken lock stays held, so
  `test_no_mutex_flock_deadlock` keeps its 60 rows) and 6.7.14's PE seek (a failed seek answers -22 instead of 0, so
  the six crafted-WAL rows see the incomplete restore). 1.16.3's suite built the same way stops at its first open,
  its `/tmp` paths absent on cass.
- Linux x86_64 1,645 / 1,645 and aarch64 1,645 / 1,645 (`qemu-aarch64`), unchanged.

### Found, not fixed — recorded

- **macOS: `patra_hdr_write: a refused sync is an error` fails** on ecb (arm64) and ach (x86_64), 1,566 / 1,567, with
  1.16.3's suite and 1.16.4's alike: macOS syncs `/dev/null` successfully, so the bare-helper row's premise is
  Linux's. Reported to cyrius (the fold's follow-up).
- **Windows: the other harnesses still use `/tmp` paths.** On cass `patra_uninit.tcyr` passes 15 / 18 and
  `patra_raw_include.tcyr` 0 / 6, for the reason fixed above in `patra.tcyr`; the fuzz harnesses, the benchmark and
  the libro / vidya programs carry the same literals. Reported to cyrius.

## [1.16.3] - 2026-10-15 — a contended lock on Windows is read as contended

Patch release, one fix: cyrius issue `2026-10-15-patra-flock-contended-ignores-windows-xflock`
(cyrius `docs/development/issues/`, found by the cyrius 6.7.12 release-docs pass). Since cyrius
6.7.12, `xflock` on Windows is `LockFileEx` / `UnlockFileEx`, and a non-blocking lock that another
handle holds answers -11. `_pt_flock_contended` recognised EAGAIN only on Linux and macOS, so on
Windows a contended `patra_open` took -11 to mean that no lock could be had, and judged the header
there and then, without the lock.

Gates: **1,645 assertions** (was 1,631) · `patra_uninit.tcyr` 18 / 18 · raw-include 6 / 6 · 8 / 8
fuzz · 43 benchmarks · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · no raw syscalls · `dist/`
in sync, sidecar 14 == 14 declared. On aarch64 under `qemu-aarch64`: 1,645 / 1,645, 18 / 18, 8 / 8
fuzz, 3 / 3 programs. aarch64, agnos, Mach-O x86_64 / arm64 and Windows PE cross-builds are
warning-free (Windows also under 6.7.12). The Linux x86_64 and aarch64 builds are **byte-identical
to 1.16.2's**, because the change compiles only on Windows, so the binary (272,008 B DCE-on /
411,272 B DCE-off) and performance are unchanged.

**Toolchain: the pin stays at cyrius 6.7.10.** None of patra's rules ties the pin to a target's
behaviour (it selects CI's toolchain), and nothing here needs 6.7.12 to build or to be correct. A
cyrius before 6.7.12 answers every `xflock` call on Windows with -1, which is not contention, so
patra behaves as before this release. The fix takes effect when a cyrius 6.7.12 or later builds
patra, which the cyrius stdlib fold does.

### Fixed

- **A contended `patra_open` on Windows judged the header without the lock.** `_pt_flock_contended`
  now reads -11 as contended under `#ifdef CYRIUS_TARGET_WIN`. -11 is the answer `xflock`
  documents for a held lock on Windows. It is written as a literal because the Windows stdlib
  declares no errno table: it is the wrapper's contract, not a copied stdlib constant (CLAUDE.md).
  CI's raw-syscall / numeric-flag scan does not flag it. When the lock is contended, the open now
  leaves the header's verdict to its first statement, which recovers and verifies under its own
  lock, as on Linux and macOS. Before this fix, if a writer died leaving an invalid header,
  `patra_open` refused the file, although the recovery that repairs the header was one statement
  away.
- **The comments no longer say that Windows has no flock.** That covered `_pt_flock`,
  `_pt_flock_contended`, `_pt_fdatasync`'s note on crash atomicity, `_pt_recover_held` and
  `patra_open`. They now say what Windows does since cyrius 6.7.12, and what it did before.

### Added

- **`test_contended_open_defers_to_recovery`** (14 assertions on Linux, 13 on Windows):
  - Unit rows for `_pt_flock_contended`: EAGAIN is contended on Linux and macOS, and -11 on
    Windows; -1 and -22 are not contention.
  - Then a test from end to end that needs no fork, so it runs on Windows. A writer dies
    mid-transaction, leaving a header that fails verification beside its WAL (the WAL is
    captured, the close rolls back, and both are put back). Another description holds `LOCK_EX`.
    The target's own non-blocking answer must classify as contended, `patra_open` must return a
    handle and leave the WAL, and the first statement must replay it: one row, the header
    restored, the WAL removed, then a write.
  - Where the host holds no lock between two handles (Windows before cyrius 6.7.12), or cannot
    tell contention from failure (agnos, whose contended answer is -1), the open rows are skipped
    and the test prints a line saying so. Linux asserts that they ran.
  - `_wr_disk_tblcount` moves out of the Linux-only block.
  - Mutation-verified on Linux: without the EAGAIN arm, three rows fail. They are the same three
    that the bug fails on Windows.

### Validation — Windows, on real hardware

- **cass** (Windows 11, build 26200). The suite was built for Windows by cyrius 6.7.12, in a copy
  of this tree with the pin set to 6.7.12 (`cyrius build --win tests/tcyr/patra.tcyr`). Result:
  **1,556 / 1,565**, and all 13 rows of the new test pass, the contended open included. The same
  build of the 1.16.2 sources fails exactly three more rows (1,549 / 1,561): `-11 … is
  contended`, `the target's own answer … reads as contended` and `the contended open defers the
  header's verdict`, which is the bug. The nine rows that fail on both builds are under *Found*.
- **wine** gives the same split (1,558 / 1,565 against 1,551 / 1,561), because wine enforces
  `LockFileEx` between two handles of one process. Built by the pinned 6.7.10, the suite skips the
  open rows and says so.
- **Probes on cass**: a blocking `LOCK_EX` from a second handle waits until the holder unlocks, and
  then returns 0; a non-blocking one returns -11.

### Found on Windows, not fixed — recorded

- **On Windows, a writer on a second handle can run in the middle of a transaction, and its rows
  are lost.** On cass, `test_no_mutex_flock_deadlock` counts 40 of 60 rows. The second handle's
  20 INSERTs return `PATRA_OK` but do not survive.
  - **Cause**, measured by a probe on cass: `_xflock_win` drops a handle's lock before taking it
    again. Every statement inside a transaction re-takes `LOCK_EX` on a handle that already holds
    it (`_db_lock_ex`), which is a no-op under flock. On Windows, a handle waiting for the lock
    takes it in that gap.
  - **Scope:** it does not happen under wine, and sequential writes on two handles are not affected.
    The 1.16.2 sources fail the same row.
  - **Owner:** a defect in the cyrius stdlib (`lib/io.cyr`), reported to cyrius (roadmap *To file
    upstream*).
- **Eight more rows fail on Windows, all with the 1.16.2 sources too:**
  - **Four `incomplete:` rows, plus `wal_recover reports the restore was incomplete` and `WAL
    retained after an incomplete restore`.** A crafted WAL record that names a page past
    `page_offset`'s 2^50 ceiling counts as restored there. `wal_recover` reports the replay done
    and removes the WAL, and statements over it are not refused.
  - **`open /dev/null`:** a Linux path in the test.
  - **`jsonl_append: an fd with nothing to sync is fine`:** a Windows handle whose flush fails has
    no errno to test, as recorded at 1.16.2.

  These are recorded in roadmap *Platforms*.

## [1.16.2] - 2026-10-14 — failures are reported, not taken for success; headers verified on every statement

Patch release: the two follow-ups the 1.16.1 review recorded (a 0 handle, an unverified header
re-read), the two older roadmap items of patra's own (`wal_rollback` giving up a WAL it could not
read, a database without an identity having no crash recovery), and what turned up on the way —
most of it a failed `fdatasync`, a refused allocation or a refused write reported as success,
three ways to lose acknowledged rows, and one statement that made a database unopenable. Two
adversarial reviews of the change found twenty-one more defects in it and around it; eighteen
are fixed here and three recorded below. A sweep of a refused allocation over every allocation of
every statement then closed the item those reviews left open — about 70 unchecked allocations —
and found what lay behind them: failure paths that left the on-disk free list naming a page they
had written, a B-tree split that lost other rows' index entries when refused part-way, and
queries that answered wrongly instead of failing; and, beside it, two transactions on two
databases on two threads destroying each other's indexes. Each fix landed with a regression test
that fails without it.

Gates: **1,631 assertions** (was 1,413) · `patra_uninit.tcyr` 18 / 18 · raw-include 6 / 6 · 8 / 8
fuzz · 43 benchmarks · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · no raw syscalls · a new
dangling-link gate · `dist/` in sync, sidecar **14** leaves == 14 declared. On aarch64 under
`qemu-aarch64`: 1,631 / 1,631, 18 / 18, 8 / 8 fuzz, 3 / 3 programs. Mach-O x86_64 / arm64, agnos and Windows PE compile warning-free; the
Windows open path, the demo and libro / vidya (15/15, 19/19) were run under wine. Binary
**272,008 B** DCE-on / 411,272 B DCE-off (1.16.1: 247,128 / 386,392). Toolchain unchanged
(cyrius 6.7.10).

### Fixed — lost rows and unopenable files

- **`CREATE TABLE t ()` made the database unopenable.** It returned `PATRA_OK` and wrote a
  directory entry with no columns, which `patra_hdr_verify` rejects, so the next `patra_open` of
  the file failed. It is `PATRA_ERR_SYNTAX` now, and `tbl_create` refuses
  `ncols < 1` with `PATRA_ERR_COLCOUNT`. ⚠ A file that already holds such a table still does not
  open (roadmap); nothing in the tree creates one. **Test:** `test_create_column_list_checks` (8).
- **A transaction that could not log a write was committed in part.** `page_write` refuses a page
  whose before-image `wal_log_page` could not log, its callers carry on, and `patra_commit`
  committed the rest — returning `PATRA_ERR_FULL` when the log's list could not grow, and
  `PATRA_OK` after any other logging failure. Every logging failure now marks the transaction,
  and `patra_commit` rolls a marked one back — the refused page was never written, so the
  rollback is exact — returning `PATRA_ERR_FULL` or `PATRA_ERR_IO`. `wal_log_page`'s record
  buffer was unchecked too.
- **`patra_commit` reported a commit whose data had not reached the disk, and deleted its undo
  record.** `wal_commit` ignored a failed sync of the committed pages and unlinked the WAL, and
  `patra_commit` ignored that and its own header write. Now `wal_commit` keeps the WAL, and
  `patra_commit` rolls the transaction back and returns `PATRA_ERR_IO`; if that rollback cannot
  finish, the WAL stays and the next statement on any handle replays it.
- **A row count that drifted low lost rows.** After a power loss in autocommit a data page can
  reach the disk ahead of the header that counts it. `ALTER TABLE … ADD / DROP COLUMN` staged only
  `TBL_NROWS` rows and then freed the chain, so the newest — acknowledged — rows were gone, with
  `PATRA_OK`; `SELECT *` sized its result from the count and returned a short answer while
  `COUNT(*)` walked the chain; and `DELETE` drove the count negative. ALTER now counts the chain,
  a scan whose buffer overflows recounts and scans again (only then), and the count stops at 0.
  **Tests:** `test_row_count_drift_low` (8), `test_row_count_never_negative` (4).
- **`ALTER TABLE … ADD / DROP COLUMN` could commit a table root of 0.** The new root was
  allocated, unchecked, after the old pages — and in DROP the dropped column's TEXT / BYTES chains —
  were freed; a refusal (ENOSPC extending the file) committed `TBL_ROOT` 0 with the rows only in
  memory. Both now allocate the new data and index roots first, in an order where a refusal has
  written nothing, give back what it advanced in the header (inside a transaction COMMIT writes
  that header), and return `PATRA_ERR_FULL` (`PATRA_ERR_IO` for a refused buffer) with the table
  as it was. Their staging buffers, `page_alloc`'s own two (a refused one read as a corrupt free
  list and dropped it, leaking every page on it) and `btree_create`'s were unchecked;
  `btree_create` also ignored its page write. **Test:** `test_alter_survives_refused_allocations`
  (4) refuses each allocation the statement makes in turn, one forked child each, in autocommit
  and inside a transaction: no child crashes, the file always reopens, a success keeps every row,
  a refused COMMIT keeps every row and the old schema, and an abandoned refusal leaks no page.
- **`wal_rollback` gave up a WAL it could not read** (roadmap item since 1.16.0), and recovery
  read the same failure as a refused WAL. A failed read or a refused allocation of the WAL header
  was "bad magic", and `wal_rollback` answers that by unlinking the WAL; a refused record buffer
  ended its restore as a clean end of log, after which the WAL was unlinked too. Now the WAL is
  kept and `PATRA_ERR_IO` returned; both restore loops treat a read error as a failed restore;
  `wal_recover` treats an unreadable header as a failed replay (statement fails, the next
  retries); a sync that fails after a restore is an incomplete restore. A directory, or a FIFO, at
  the WAL path is still no WAL; a FIFO used to hang `patra_open` under `LOCK_EX` (the WAL is now
  opened `O_NONBLOCK`, and `BEGIN` refuses a WAL path it cannot seek). **Test:**
  `test_unreadable_wal_kept` (21).
- **A database without an identity had no crash recovery** (roadmap item since 1.16.0).
  `patra_open` assigns `HDR_DBID` only under a non-blocking `LOCK_EX`, so a file written before
  v1.13.8 and only ever opened under contention kept id 0, and every WAL was bound to 0, which
  `wal_recover` refuses by design. The first writer statement now assigns it under its `LOCK_EX`
  (a `BEGIN` before `wal_start`) and joins the page cache with it. **Test:**
  `test_dbid_assigned_by_first_writer` (13).

### Fixed — failures reported as success

- **A failed `fdatasync` was reported as durability.** `patra_hdr_write`, where every autocommit
  statement in FULL mode ends, ignored it, and **all ten callers of `_db_hdr_commit` discarded its
  status** (inside a transaction that included a failed `wal_log_hdr`). The BATCH auto-flush,
  `patra_flush`, `patra_set_sync_mode` and `patra_close` ignored it too. All report
  `PATRA_ERR_IO` now. ⚠ An autocommit statement that fails this way **has been applied**
  (autocommit has no undo) and is not known to be durable — a caller that retries an `INSERT` on
  that error inserts it twice.
  - **The failure is sticky on the handle** (`DB_SYNC_ERR`): Linux reports a writeback error to a
    file once and marks the failed pages clean, so a retried `fdatasync` returns 0 over the lost
    writes. After a failed sync of acknowledged autocommit writes, `patra_flush`,
    `patra_set_sync_mode` and `patra_close` keep returning `PATRA_ERR_IO` until the database is
    reopened. `BEGIN` syncs BATCH writes acknowledged before it, so a sync failure inside a
    transaction concerns only the transaction, which its rollback covers; and inside a transaction
    the BATCH auto-flush no longer runs (COMMIT syncs). `patra_set_sync_mode` changes the mode even
    when its flush fails, and reports the failure.
  - `jsonl_append` checks the line's write, the newline's and the sync (an fd with nothing to sync
    — a pipe or terminal, EINVAL on Linux — is fine; macOS, see *Not fixed*);
    `jsonl_append_obj(_lens)` returns that status (it returned 0) and checks its buffer.
  - Two syncs stay unchecked on purpose: the WAL fd's in `wal_commit` (each record was synced as it
    was logged) and the directory's in `_pt_sync_dir` (best-effort, documented there).
  **Test:** `test_failed_sync_reported` (52).
- **A header re-read by a statement was never verified.** `patra_hdr_verify` ran only in
  `patra_open` — its comment said "on every patra_hdr_read" — so a table count or directory written
  after the open reached `tbl_find`, `DROP TABLE`'s directory compaction (which faulted on a count
  past 63) and the schema reads as it was, and a failed header read was ignored. `_pc_refresh` now
  returns the failure, and statements act on it **after WAL recovery**, which can repair a header a
  dead writer left; `patra_open` likewise judges the header under its lock after recovery (it
  refused such a file outright; a wrong magic or version still refuses before), and, where no lock
  can be had at all (Windows), judges it unlocked, as before. The statement fails with its lock
  released. Cost: see *Validation*. **Tests:** `test_create_with_corrupt_table_count` (19, was 5)
  and `test_header_judged_after_recovery` (10: a forked writer leaves a bad header plus its WAL; an
  open handle and a fresh `patra_open` both recover).
- **`RENAME COLUMN` and `VACUUM` skipped `_db_hdr_commit`**: no sync in FULL mode, and no
  `HDR_COMMITGEN` bump, so another process's page cache kept the old schema page, resolved the old
  name and wrote that page back on its next `UPDATE`. `RENAME COLUMN` also reported a refused
  schema-page write as done. **Test:** `test_rename_column_and_vacuum_commit` (9).
- **A 0 handle or result set was dereferenced.** `patra_begin`, `patra_commit`, `patra_rollback`,
  `patra_flush`, `patra_set_sync_mode`, `patra_get_sync_mode`, `patra_insert_row` and
  `patra_insert_row_or_ignore` crashed on the 0 a failed `patra_open` returns (`patra_begin(0)`
  exited 139); they return `PATRA_ERR_IO` (`patra_get_sync_mode`: `PATRA_SYNC_FULL`), as
  `patra_exec` always has. Every `patra_result_*` accessor crashed on the 0 a failed query returns
  and read past the buffer for a row or column outside it; they return 0, or -1 where -1 already
  meant "not that type" (`get_str_len`, `get_bytes_len`, `get_text_len`, and `col_type`, where 0
  is `COL_INT`), and `read_bytes` / `read_text` `PATRA_ERR_PARAM`. **Test:**
  `test_zero_handles_and_cells` (38).
- **`CREATE TABLE t (a INT, a INT)` was accepted**, after which `SELECT a` read the second column,
  while `ADD COLUMN` / `RENAME COLUMN` already refused a duplicate. It is `PATRA_ERR_EXISTS`.
- **`patra_open` used its allocations unchecked** (the WAL path, the handle, its header buffer).

### Fixed — a refused allocation anywhere in a statement

Closes the roadmap item opened earlier in this release. Every allocation a statement makes is
checked, and its failure path leaves the database whole.

- **Refusals were stores through 0** on the query path (the aggregate and fill buffers, the plan,
  the result set, the ORDER BY and projection arrays, the projected result), at statement entry (the
  copy of SQL holding `''`, a prepared statement, a thread's first parse scratch and page-slab
  stack), in CREATE TABLE's name and type arrays, AUTOINCREMENT's scan, CREATE INDEX, `patra_open`'s
  three header buffers, the chain readers and writers, the table scans, UPDATE / DELETE / DROP, the
  B-tree walks and JSONL. Each now fails the statement (`PATRA_ERR_IO` or `PATRA_ERR_FULL`) or the
  query (0).
- **Two wrong answers**: an ORDER BY whose sort buffers were refused returned its rows unsorted,
  and a TEXT or BYTES cell whose copy was refused came back empty. The query fails now.
- **A failed statement could leave the free list naming a page it had written.** Every statement
  re-reads the header, so what a failed autocommit statement did to it is dropped — but not the
  pages it wrote, and the next allocation took the next free page out of one of them: a live page
  handed out again, or the rest of the list lost. Every failure path now either commits the header
  or gives each page back, and giving a page back cannot itself be refused (reserved pages,
  claimed by CAS); `page_alloc` also refuses a list head that is not a free page, so such damage
  would leak rather than hand a page out twice
  ([architecture note 005](docs/architecture/005-failed-statement-free-list.md)). The same hole
  needed no refused allocation: **an INSERT refused after binding a TEXT value** (a type mismatch,
  a STR over 255 bytes, an unknown column after it) left that value's pages written and listed.
  **Test:** `test_insert_refusal_gives_text_back` (12).
- **A B-tree split refused part-way lost other rows' index entries.** It allocated each level after
  writing the one below, so a refusal left a half-leaf no parent pointed to. A split now takes its
  buffers and exactly the pages it will use before its first write.
- **INSERT kept a row its index refused**, invisible to every index lookup; the row is taken back
  with its chains and the statement fails. **UPDATE freed a row's old TEXT before writing the new
  value**, unchecked; it now writes new values first, inserts the new index entry before removing
  the old one (a removal cannot be refused), restores the row if the insert is refused, and commits
  the header after a failure. **CREATE INDEX freed the old index before building the new one**; it
  now builds first and keeps the old index if the build fails, and a row the build could not index
  fails it. **ALTER ADD / DROP COLUMN gave a second index entry to the row before one it failed to
  store**, and kept an index its rebuild could not finish; such an index is dropped (scans answer
  correctly; CREATE INDEX rebuilds it). **DELETE** could leave an entry naming a moved or deleted
  row when its index walk was refused; that walk now falls back to reserved pages.
- **Inside a transaction, a statement that failed after writing left part of itself for COMMIT.**
  It now marks the transaction, as a refused before-image does, and COMMIT rolls it back. A
  refusal of the statement itself (`PATRA_ERR_TYPE`, `_NOTFOUND`, …) leaves the transaction
  committable, as before.
- **A database whose creation was refused part-way left an empty file**, and every later open of
  the path failed "cannot read header". The file is removed.
- **Tests:** `test_statements_survive_refused_allocations` (22) refuses each allocation in turn —
  page buffers too — of fourteen statement scenarios (INSERT through a split, `patra_insert_row`
  with BYTES, UPDATE of the indexed key and a TEXT, DELETE, CREATE INDEX new and over an old one,
  DROP TABLE, VACUUM, the query path, prepared statements, RENAME / CREATE / AUTOINCREMENT / `''`,
  ALTER ADD and DROP COLUMN, `patra_open`), JSONL and a new thread's first statements; refused from
  the k-th allocation on and only the k-th, in autocommit and in a transaction; one forked child
  each, 8,246 in all. No child may crash; the file must reopen with a well-formed free list
  (seeded with 60 pages, so the statements allocate from it); every table must read whole, with its
  index compared to its rows directly and its TEXT to what was written; a refused COMMIT must leave
  the database as before BEGIN, and a committed one each statement whole. Five queries are swept
  the same way for a wrong answer. Each fix was mutation-verified — removing it fails the sweep —
  except `tbl_create`'s restore of the header it advanced, which only leaks a page.

### Fixed — two transactions on two databases, on two threads

- **Each destroyed the other's index.** A statement inside a transaction does not take the
  statement mutex (1.14.0, to break a lock-order deadlock), so two threads each in a transaction on
  its own database run statements at once — what the per-database WAL slots exist for
  ([ADR-0004](docs/adr/0004-per-database-wal-and-cache-identity.md)). But a B-tree insert kept its
  path in process globals, as did the last inserted row's ref and the rows-affected count. Measured
  on 1.16.1's code: 4,000 indexed rows each, 82 and 144 index entries left. The split's state now
  lives on `btree_insert`'s stack, and the three results are per thread (three more thread-local
  slots, nine in all). And `patra_begin` claimed a WAL slot with a plain scan-then-store, so two at
  once could take the same slot and one transaction went unlogged; the claim is a CAS, and a
  release frees the slot last. **Test:** `test_concurrent_transactions_two_databases` (3): per
  thread, 1,500 inserts through splits, an UPDATE of the indexed key, a DELETE and 100 small
  UPDATEs, three rounds, each index compared to its rows. Mutation-verified for the split state (the
  test crashes) and the last ref (an index fails); the rows-affected count and the WAL claim are
  windows too narrow for a timing test, fixed by inspection.

### Added

- **Test-only fault seams** in `src/file.cyr`: `_pt_sync_fail_on` / `_fd` / `_skip` make the sync
  of one fd fail, and `_pt_alloc_fail_on` / `_skip` / `_once` make `_pt_alloc` refuse, after a
  countdown. Defaults are 0; nothing outside `tests/` arms them
  ([architecture note 004](docs/architecture/004-test-fault-seams.md)). `_pt_alloc_fail_hits`
  counts refusals, so a sweep knows when it is done, and `_pt_alloc_fail_pages` makes an armed
  seam reach page buffers the slab would otherwise serve.
- **[Architecture note 005](docs/architecture/005-failed-statement-free-list.md)**: what a failed
  statement must leave on disk, the reserved pages, and the split reservation.
- **CI:** no dangling links between the repo's docs (relative links in tracked `.md` files must
  name a file; links that leave the repository are skipped; four historical ones allowlisted, as
  `docs/doc-health.md` records), and `cyrius test --timeout 300`, so a regression that hangs fails
  the job.

### Changed

- **`patra_commit` that cannot make the transaction whole and durable rolls it back** and returns
  `PATRA_ERR_FULL` or `PATRA_ERR_IO`. It used to commit what it had and return `PATRA_ERR_FULL`,
  or report a commit that was not durable. Treat a failed commit as rolled back.
- **Return values that used to be fixed:** `patra_close` returns the rollback's or a sync failure
  (it returned 0); `patra_flush`, `patra_set_sync_mode` and `jsonl_append_obj(_lens)` can return
  `PATRA_ERR_IO`; any statement can return `PATRA_ERR_PAGE` / `PATRA_ERR_MAGIC` for a header that
  fails verification, or `PATRA_ERR_IO` for one it cannot read; `ALTER … ADD / DROP COLUMN` can
  return `PATRA_ERR_FULL` / `PATRA_ERR_IO` with nothing changed.
- **A query refused part-way returns 0.** It could return rows unsorted under ORDER BY, or a TEXT /
  BYTES value empty.
- **Inside a transaction, a statement that fails with `PATRA_ERR_IO`, `_FULL` or `_PAGE` after
  writing makes COMMIT roll back** and return that error.
- **`ALTER … ADD / DROP COLUMN` whose index rebuild is refused drops the index** and fails.
- `jsonl_read` returns 0 and `jsonl_count` -1 when memory is refused.
- `BEGIN` syncs pending BATCH writes first.
- The DB handle is 96 bytes (was 88): `DB_SYNC_ERR`. A WAL slot is 80 bytes (was 72):
  `WS_WRITES`. `patra_init` reserves 48 KB more (two pages for failure paths, one per B-tree level
  for the index walk), and patra claims nine thread-local slots (was six).

### Not fixed — recorded

- **Outside a transaction, `page_write`'s result is still discarded at most call sites.** In
  autocommit `page_write` fails only on a real seek or write error; there is no undo there.
  Roadmap item. (The allocation half of this item is closed above.)
- **Outside a transaction, a multi-row UPDATE or DELETE, or an ALTER, refused part-way keeps what
  it did**: the rows it reached, the rows it re-inserted. The database stays consistent and the
  statement fails, but there is no undo in autocommit; inside a transaction COMMIT now rolls such a
  statement back.
- **Two copies of one database corrupt each other under the opt-in page cache** (`cp` copies
  `HDR_DBID`, the cache's key). Pre-existing; the cache is off by default. Roadmap item.
- **On macOS a JSONL append to a pipe still returns `PATRA_ERR_IO`**: XNU answers ENOTSUP, which
  the stdlib's errno table lacks and patra may not copy in. Written up to file with cyrius.

### Validation

- **The allocation sweep and the writer-state fix, against the committed first half of this
  release**, in user-space instructions per operation (`perf_event_open`, drivers at two sizes
  differenced): an INSERT inside a transaction **+345** (+0.16 %), a TEXT INSERT +31 (0.00 %), an
  indexed point SELECT +361 (+0.20 %), a one-row UPDATE +524 (+0.10 %), and a 1,000-row UPDATE
  setting an INT and a TEXT **−1.35 M (−0.59 %)** — UPDATE now resolves each SET column once per
  statement instead of once per matching row; the tokenizer and parser +18 per statement pair
  (0.00 %). Two costs were found and removed on the way, both by instruction count: a per-row
  failure check in UPDATE's scan (+12,583 per 500-row UPDATE, moved inside the match) and
  `_wal_find` walking all eight slots (it now returns at the first match). Wall clock, four
  interleaved runs each on a quiet host before the last UPDATE change: every row within ±2.5 %
  but `update_where` +7.8 % (the per-row resolve the change above removed) and `jsonl_append_1k`
  +5.7 % (unchanged code). A later run with the host at load 12 moved untouched parser rows by
  +15–20 % on both builds and was discarded.

- **Performance: unchanged within noise.** Six interleaved runs each of 1.16.1 and 1.16.2, medians,
  run from a real-disk directory. Every row is within 4 % but two. `select_idx_eq_unique_500`
  25.8 → 28.1 us (+8.8 %) is code placement: an indexed one-row lookup retires 75 more user-space
  instructions (+0.04 %, counted as below). `insert_2k_in_txn` 90.3 → 108.0 us is the disk: both
  builds are bimodal at about 89 and about 128 us per run (1.16.1 one slow run in six, 1.16.2
  three; the fast runs agree to 0.3 us), and the path issues the same 70 WAL syncs and 2 commit
  syncs in both, counted through the sync seam. `insert_500_sync_full` 1,062 → 1,056 us,
  `select_point_10k` 26.6 → 26.2 us, `update_point_10k` 20.6 → 20.8 us,
  `read_scan_4t_par` 143.1 → 143.1 us.
- **Instruction counts** (`perf_event_open`, 2,000- and 4,000-insert drivers differenced): 240 more
  user-space instructions per INSERT inside a transaction (178,808 → 179,048, +0.13 %), almost all
  of it the header verification on each statement. Counted through the sync seam, 1.16.2 issues
  exactly the syncs 1.16.1 did on the benchmarked paths — one per autocommit INSERT, none per
  INSERT inside a transaction, two per commit.

## [1.16.1] - 2026-10-14 — `patra_open` refuses before `patra_init`; `EXISTS` no longer depends on how full the file is

Patch release: the two bugs libro 2.10.8 filed on 2026-10-14, each with a twin fixed alongside
it, two defects the release's own review found in those fixes, and the cyrius **6.7.10** pin.
Each fix landed with a regression test that fails without it.

Gates: **1,413 assertions** (was 1,389) · new `patra_uninit.tcyr` **18 / 18** (its own process,
own CI step) · raw-include 6 / 6 · 8 / 8 fuzz · 43 benchmarks · libro 15/15 · vidya 19/19 ·
fmt + lint 0-warn · no raw syscalls · `dist/` in sync, sidecar **14** leaves == 14 declared. On
aarch64 under `qemu-aarch64`: 1,413 / 1,413, 18 / 18, 8 / 8 fuzz, 3 / 3 programs. Mach-O x86_64 /
arm64, agnos and Windows PE compile warning-free. Binary **247,128 B** DCE-on / 386,392 B
DCE-off: the pin move alone took 1.16.0 from 247,600 / 382,768 to 247,048 / 382,216, and this
release's code adds 80 B DCE-on. DCE-off its 568 B of text crossed a 4 KB boundary and pushed
the data segment out one page (+4,176 B).

### Fixed

- **`patra_open` died with SIGSEGV when `patra_init` had not run**
  ([issue](docs/development/issues/archive/2026-10-14-patra-open-faults-without-patra-init.md),
  medium, from libro 2.10.8). There were two faults. `pg_alloc` reads the page slab through a TLS
  block, and on x86_64 Linux `%fs` is 0 until `patra_init` installs one. With a block installed
  by hand, `pc_register` then locked `_pc_mtx`, which only `patra_init` creates. The process
  died with no diagnostic and no error return. For a new path the first fault came inside
  `_pt_file_create`, after its `O_CREAT` open and before the header write, so it left a 0-byte
  file that every later open refused as "cannot read header". Now `patra_init` sets
  `_patra_inited` as its last step, and `patra_open` tests that flag before anything else.
  Without it, `patra_open` logs `patra: patra_init() has not run`, returns 0 and creates nothing.
  This fails closed instead of initialising lazily: `patra_init` installs a TLS block on the
  calling thread, which a `thread_create` worker must not do; it replaces two mutexes that another
  thread may hold; and it turns an armed page cache off.
  - **Twin:** `patra_cache_enable(1)` locked the same missing `_pc_mtx`. This one was already on
    record: the 1.13.11 page-cache fix noted it and deliberately left it out
    ([2026-08-30 issue](docs/development/issues/archive/2026-08-30-pcache-publish-before-fill.md)).
    Before `patra_init` it now logs the same line and returns `PATRA_ERR_IO` with the cache off.
    Enabling first and initialising after never worked anyway, because `_pc_init` turns the cache
    off.
  - **Found by this release's review: `patra_init` set the flag even when its own allocations were
    refused.** It ignored `thread_local_init`'s, `mutex_new`'s and `wal_slots_init`'s failures, so
    under a refused allocation `patra_initialized()` said 1 and `patra_open` went on to the same
    two faults (or a statement ran without its lock). `patra_init` now returns `PATRA_ERR_IO` and
    leaves the flag 0 when any of them fails; a refused TLS block returns at once, because
    `_sql_init` would fault without it. It returns `PATRA_OK` on success (it returned nothing
    before).
  - Four places that promised a supported init-less mode now say there is none: the comments on
    `_patra_mtx` and `_pt_alloc_mtx`, the two `wal_slots_init` "consumer that skipped
    patra_init" notes, and ADR-0002's *Consequences*.
  - ⚠ **The flag is process-wide; a TLS block is per thread.** A thread with no block of its own
    (a foreign thread that skipped `thread_local_init()`, or a main thread after `patra_init` ran
    only on a worker) still faults in `patra_open`. Both break the documented contract — call
    `patra_init` on the main thread before spawning workers — and neither is detected.
  - **Test:** `tests/tcyr/patra_uninit.tcyr` (18 assertions). It must run in its own process,
    because `patra.tcyr`'s `main` calls `patra_init`. It goes through four stages: no TLS block;
    a TLS block without `patra_init`; `patra_init` with its allocation refused (`ALLOC_MAX`
    lowered); then `patra_init`, after which the same calls succeed. CI runs it as its own step.
    Mutation-verified: without either refusal it exits 139; without the `thread_local_init`
    check, 3 assertions fail.
- **`CREATE TABLE` of an existing table returned `PATRA_ERR_FULL` in a 63-table file**
  ([issue](docs/development/issues/archive/2026-10-14-create-table-full-masks-exists.md), low,
  from libro 2.10.8). `tbl_create` tested `MAX_TABLES` before `tbl_find`, so the same statement
  answered `PATRA_ERR_EXISTS` below the cap and `PATRA_ERR_FULL` at it. Code that reads EXISTS
  as "already there", such as libro's `patrastore_open`, broke at exactly 63 tables. The cap test
  now follows the name test.
  - **Twin, found while fixing this one:** `ALTER TABLE … ADD COLUMN` tested the 32-column cap
    before the name, so on a full table adding an existing column returned `PATRA_ERR_COLCOUNT`.
    That cap now follows the name test too. No other statement checks a cap before a name.
  - **Found by this release's review: the reorder exposed `CREATE TABLE` to an unverified table
    count.** `tbl_find` looped to `HDR_TBLCOUNT`, which every statement re-reads from disk and
    only `patra_open` verifies. With a count written after the open (another process, corruption),
    `CREATE TABLE` walked past the header page and died with SIGBUS, where 1.16.0's cap-first
    order returned `PATRA_ERR_FULL`. `tbl_find` now scans at most the 63 slots that exist, as
    `_sch_ncols_clamped` bounds a schema page. The same walk faulted in 1.16.0 for any statement
    naming a table that is not in the directory (`INSERT INTO nope` died with SIGBUS, probed);
    it now returns `PATRA_ERR_NOTFOUND`. `DROP TABLE` still faults on such a count, in its
    directory compaction, as it did in 1.16.0. The wider gap — a re-read header is never
    verified — is a roadmap item.
  - **Tests:** `test_create_exists_at_table_cap` (10 assertions),
    `test_add_column_exists_at_column_cap` (9) and `test_create_with_corrupt_table_count` (5).
    With the old order the first two fail 3 and 2 rows (got 3 / 10, expected 4); without the
    clamp the third dies with SIGBUS.

### Added

- `patra_initialized(): i64` returns 1 once `patra_init` has succeeded. It is for a library that
  wraps patra and must refuse before it calls `patra_open`. libro 2.10.8 reads the private
  `_patra_mtx` for this today. It cannot tell whether the calling thread has a TLS block.
- `patra_init` returns `PATRA_OK`, or `PATRA_ERR_IO` when an allocation it needs is refused.

### Changed

- **On agnos and cx, `patra_open` without `patra_init` used to work, and now returns 0.** Those
  targets have a process-global TLS fallback and a no-op `mutex_lock`, so neither fault occurred
  there. Call `patra_init` first, as on every other target.
- Error order at the caps. Through SQL only an existing name changes, at either cap: the parser
  already refuses an over-wide or over-long `CREATE TABLE` before `tbl_create` runs. A direct
  `tbl_create` caller at the table cap now gets `PATRA_ERR_COLCOUNT` / `PATRA_ERR_SYNTAX` for such
  a statement before `PATRA_ERR_FULL`.
- Toolchain pin **6.7.5 → 6.7.10**. It was verified before any source change: 1,389 / 1,389,
  8 / 8 fuzz, libro / vidya green, and `dist/` byte-identical under the 6.7.10 `distlib`. 19 of
  the 32 vendored `lib/` files changed. `cyrius.lock` is regenerated, and `cyrius deps --locked`
  is clean.

### Validation

- **No performance change.** Three interleaved runs were made of each build: 1.16.0 on 6.7.5,
  1.16.0 on 6.7.10, and 1.16.1 on 6.7.10, medians. These runs predate the `tbl_find` clamp,
  which the instruction count below covers.
  - **From a tmpfs directory**, where fdatasync does nothing, so `insert_500_sync_full` and
    `insert_2k_in_txn` from these runs are not comparable with [1.16.0] / [1.15.0]. For the pin
    move, the largest changes are `dedup_select_then_insert_row_500` +6.9 % and
    `select_idx_eq_unique_500` +5.7 %, and both reverse at the next step (−7.0 %, −8.3 %). For the
    code, the one row past 4 % is `insert_2k_in_txn`, 20.8 → 22.3 us (+7.2 %, in all three runs),
    but that path retired **178,787 user-space instructions per INSERT on both trees**
    (`perf_event_open`, 2,000- and 4,000-insert drivers differenced): code placement, consistent
    with the v1.15.0 placement finding in `BENCHMARKS.md`. `select_point_10k` 26.5 → 26.0 us and
    `update_point_10k` 20.6 → 20.6 us.
  - **From a real disk**, for the rows that price fdatasync: `insert_500_sync_full` 915.3 →
    918.3 → 914.7 us, `insert_500_sync_batch` 53.9 → 53.0 → 53.6 us, `insert_2k_in_txn`
    87.9 → 89.0 → 94.7 us (spreads 88.4–96.6 and 89.3–95.5 overlap; same instruction count).
  - **The `tbl_find` clamp** adds 21 instructions per INSERT (178,787 → 178,808, +0.012 %).

## [1.16.0] - 2026-10-08 — WAL recovery before every statement; five silent wrong answers become errors

Minor release: the cyrius **6.7.5** pin, the fix for patra's one open high-severity bug, and
the five wrong answers v1.14.0 deliberately left alone "for an explicit decision to take the
breakage at a minor" — taken here. Each fix landed with a regression test that fails without it.

Gates: **1,389 assertions** (was 1,305) · raw-include 6 / 6 · 8 / 8 fuzz · **43** benchmarks
(was 41) · libro 15/15 · vidya 19/19 · fmt + lint 0-warn · vet 0 untrusted / deny 0 violations ·
no raw syscalls · `dist/` in sync, sidecar **14** leaves == 14 declared. The unit suite, all
8 fuzz harnesses and the 3 programs also pass on aarch64 under `qemu-aarch64` (1,389 / 1,389).
Binary **247,600 B** DCE-on / 382,768 B DCE-off — 1.15.2 on 6.6.18 was 242,600 / 365,480; the
pin move alone made it 243,472 / 378,640, and this release's code adds 4,128 to each.

### Breaking

Five statements that used to succeed with a wrong answer now fail or return the right one. No
consumer in the tree (yukti, libro, vidya, sit, agnostic, daimon, agnoshi, mela, hoosh, argonaut,
vani) uses any of the five shapes: their sources have no `LIMIT`, no `ORDER BY`, no aggregate but
`COUNT(*)`, and no table or column name over 22 bytes.

- **`LIMIT 0` returns no rows.** It returned every row. An aggregate's single row is removed by
  `LIMIT 0` too.
- **`SUM` / `MIN` / `MAX` over a column that is not `INT` fail the query** (it returns 0). They
  returned the first 8 bytes of the field: a `STR`'s leading characters, and for `TEXT` /
  `BYTES` the chain's page number.
- **An identifier over 31 bytes is a syntax error where a statement defines it** — `CREATE
  TABLE`'s table and column names, `ALTER TABLE`'s `ADD COLUMN` / `RENAME TO` / `RENAME COLUMN
  … TO` — returning `PATRA_ERR_SYNTAX`. It was cut to 31 bytes on the way to disk, so the table
  could never be reached by name, each repeat of the `CREATE` took another of the 63 directory
  entries, and two long column names sharing 31 bytes became duplicates. `tbl_create` refuses
  it too. A name that only refers to something is unchanged (it matches nothing).
- **`ORDER BY` a column the table does not have fails the query.** The rows came back unsorted,
  as if the clause were absent, while the projection path refused the same name.
- **`ORDER BY` a `TEXT` / `BYTES` column fails the query.** It sorted by the 16-byte chain
  reference — where the payload sits on disk — not by the payload. `WHERE` and `CREATE INDEX`
  already refused chain columns.

**Migration:** a query that relied on any of these now returns 0 (a failed query) or
`PATRA_ERR_SYNTAX` (a `CREATE` / `ALTER`). Drop `LIMIT 0` where every row was wanted; aggregate
an `INT` column; keep names to 31 bytes; sort by an `INT` or `STR` column. No on-disk format
change: a database written by 1.15.x opens unchanged, and one written by 1.16.0 opens in 1.15.x.

Two internal return values changed, for anyone calling them directly: `wal_recover` returns
`WAL_RECOVER_REFUSED` (2) for a WAL it refuses and leaves on disk (it returned 1, the same as a
replay, now `WAL_RECOVER_DONE`), and `0 - 1` rather than 0 when a scratch allocation is refused;
`patra_cache_enable` can now return `PATRA_ERR_IO`.

### Fixed

- **WAL recovery ran only at `patra_open`** ([the 2026-09-23 issue](docs/development/issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md),
  high). When a process died mid-transaction while another held the database open, the survivor
  read the dead transaction's uncommitted rows, made them permanent with a `BEGIN` of its own
  (`wal_start`'s `O_TRUNC` destroyed the orphaned WAL), or lost its own autocommit write at the
  next open, when the WAL was replayed over it — every call returning `PATRA_OK`. While a
  process holds `LOCK_EX` outside its own transaction, any WAL on disk is an orphan (a live
  transaction holds `LOCK_EX` for its whole span), so now:
  - every statement enters through `_db_lock_ex` / `_db_lock_sh`, which take the lock, replay
    an orphaned WAL, and re-read the header — the twelve write paths and `patra_begin` (before
    `wal_start`) under `LOCK_EX`; a reader probes with the new `wal_exists` and, on finding a
    WAL, converts to `LOCK_EX`, replays, and finishes the query under it;
  - `_pt_recover_held`, shared with `patra_open`, flushes the page cache after a replay and
    moves `HDR_COMMITGEN` past both the restored value and the dead transaction's, so no page
    cache or tail-page cache keeps the dead transaction's pages;
  - the v1.13.8 `HDR_DBID` binding and every refusal are unchanged;
  - a replay that cannot complete fails the statement (`PATRA_ERR_IO`; a query returns 0) and
    keeps the WAL for the next one, and `wal_recover`'s two scratch allocations, which a refusal
    turned into "no WAL" or into an unlink with nothing replayed, now fail the same way;
  - a replay runs only when the flock call returned 0, so Windows (no flock) and an agnos before
    1.57.7 (contended flock did not wait) do not replay a WAL that may belong to a live
    transaction; inside a handle's own transaction nothing is replayed.

  **Test:** `test_wal_recovery_outside_open` (31 assertions) is the issue's reproduction with
  process B a forked child: in all three modes rows 1 and 2 survive and row 99 does not, on A's
  handle and after a fresh open; plus a transaction that must not replay its own WAL, and an
  unappliable WAL that must fail reads, writes and `BEGIN` and stay on disk. Against the 1.15.2
  sources it fails 12 assertions, the issue's three wrong outcomes among them (A counted 2 rows;
  row 99 made permanent; row 2 lost). Mutation-verified: without the statement-side recovery call
  12 fail, without the generation bump 1, without the in-transaction guard 16.

  **Cost:** one failed `open(2)` of `<db>.wal` per locked statement; a replay costs more only
  when there is one. Medians of three runs on the same box (where one clock read costs 1.3 us),
  before → after, tmpfs: `select_point_10k` 22.8 → 25.5 us (+12 %), `update_point_10k`
  18.0 → 20.7 us (+15 %), `insert_1k_prepared` 17.3 → 20.0 us, `dedup_insert_row_or_ignore_500`
  8.9 → 11.2 us (+26 %, the smallest statement in the suite); `insert_1k` 23.9 → 25.0 us,
  `select_1k` 997 → 1,008 us, `read_scan_4t_par` 143.8 → 142.3 us, `insert_2k_in_txn` 104 →
  100 us; the `parse_*` rows within 0.5 %. Making the probe free (a header flag) is in the
  roadmap.
- **The opt-in page cache stored through null when `alloc()` refused it.** `_pc_alloc` checked
  none of its 1,027 allocations (three slot tables, 1,024 page buffers); it now returns
  `PATRA_ERR_IO`, publishes nothing, and `patra_cache_enable` returns the error with the cache
  left off. `_pc_reg_init`, the fd → database-id registry that every `patra_open` fills even with
  the cache off, had the same two unchecked allocations; it now publishes only when both succeed,
  and `pc_register` leaves the fd unregistered, which the cache already treats as safe. **Test:**
  `test_pcache_alloc_refused` lowers `ALLOC_MAX` around one enable and one register (6
  assertions); with the 1.15.2 `pcache.cyr`, or with only the registry half reverted, the suite
  dies there with SIGSEGV.
- **The five wrong answers above** (see *Breaking*), each with its test: `test_limit` +8 and the
  layout invariant +3 (the four `LIMIT 0` cases fail on 1.15.2), `test_aggregates` +9 (six
  refusals fail on 1.15.2), `test_identifier_length` 16 (11 fail on 1.15.2; with only
  `tbl_create`'s guard left, the five `ALTER` ones), `test_order_by_unknown_column` 11 (four
  unknown-column and three chain-column refusals fail on the code before each fix).

### Added

- `wal_exists(wal_path)` — the reader's WAL probe; `enum WalRecover { WAL_RECOVER_NONE;
  WAL_RECOVER_DONE; WAL_RECOVER_REFUSED; }`.
- `PR_HAS_LIMIT` (parse result offset 3352, in the free tail; carried by prepared statements).
- Benchmarks `select_point_10k` and `update_point_10k`: the smallest locked statements, where a
  per-statement cost shows at its largest share (41 → 43).

### Changed

- Toolchain pin **6.6.18 → 6.7.5** (tag `efa15103`); `cyrius deps` re-vendored `lib/` and
  rewrote 16 of the lock's 32 rows; `deps --verify` 32 / 32. The suite was unchanged at the new
  pin (1,305 / 1,305) before any source change.
- `dist/` regenerated by the 6.7.5 `cyrius distlib`: 8,382 lines (its count; 8,438 by `wc -l`),
  `dist/patra.deps` 14 leaves, unchanged.
- Docs: the roadmap refreshed to 1.16.0 — three of the five cyrius requests written up at
  1.15.0 shipped in cyrius 6.6.9 without a filing (Windows `FlushFileBuffers`, Windows
  `O_NOFOLLOW`, `deps` locking every vendored leaf) and kybernet's `fl_alloc` defect was fixed in
  6.6.7; `xfdatasync` and `xflock` on Windows remain. `SECURITY.md`'s WAL, symlink,
  multi-process and targets rows, the README feature list and a new note on the five behaviours,
  and `_pt_fdatasync`'s comment (Windows does flush now) say the same. `state.md`, `doc-health.md`
  (a targeted refresh; the four known-stale docs are still listed there), the `BENCHMARKS.md`
  currency note and architecture note 003 (a replay's cache flush and generation bump) refreshed.

## [1.15.2] - 2026-10-06 — cyrius 6.6.18 pin; dist/ regenerated (option-2 sidecars + requires block)

Patch release for the cyrius 6.6.18 sibling regeneration wave. No `src/` change.

Gates: **1,305 assertions** (unchanged) · raw-include test 6 / 6 · `dist/` regenerated, `distlib --check` current.

### Changed

- Toolchain pin **6.6.9 → 6.6.18** (`cyrius deps` re-vendored `lib/`; `cyrius.lock` re-written, and it now
  also locks `lib/poison.cyr`, which the 6.6.18 snapshot's `alloc` and `freelist` include).
- **`dist/` regenerated by the 6.6.18 `cyrius distlib`.** From 6.6.18 a `.deps` sidecar is exactly the leaves
  the compile-verify fixpoint (six targets) proves the bundle needs, no longer seeded from the whole
  `[deps] stdlib` declaration. **`dist/patra.deps` is unchanged: 14 leaves before → 14 after**, none dropped
  (`syscalls string alloc freelist io fmt str vec atomic sync thread_local chrono random sakshi`) — patra never
  declared `assert` / `bench`, and the fixpoint confirms every declared leaf is used.
- **`dist/patra.cyr` now opens with a compile-verified `# Requires` block** — one `include "lib/<leaf>.cyr"` per
  sidecar leaf — so `include "dist/patra.cyr"` alone compiles. (For patra this was already true by accident of
  layout: `src/lib.cyr`, the last bundled module, kept its own 14 stdlib includes, which landed at the bundle's
  tail and resolved forward. The old bundle compiles alone on x86_64, aarch64, agnos and Windows; the block makes
  it explicit, verified, and first.)

### Added

- **`tests/tcyr/patra_raw_include.tcyr`** — includes only `dist/patra.cyr` + `lib/assert.cyr`, opens a database,
  creates, inserts and queries through the bundle (6 assertions). CI runs it from a staging dir with **no
  `cyrius.cyml`**, because in the repo `cyrius test` auto-prepends the manifest's `[deps] stdlib` and would mask
  a bundle that does not compile alone. It passes against the 1.15.1 bundle too (see above); it guards the
  property from here on.

## [1.15.1] - 2026-09-28 — the CSPRNG-failure fallback separates two processes in one second

Patch release, from cyrius 6.6.10 bite 14 (the hash-seed fallback item, whose patra sibling this is).
Moves the toolchain pin to cyrius **6.6.9**.

Gates: **1,305 assertions** (was 1,301) · 8 / 8 fuzz · fmt + lint 0-warn · no raw syscalls ·
`dist/` regenerated and reproducible.

### Fixed

- **`_pt_rand64` / `_wal_gen_salts`' CSPRNG-failure fallback had ONE-SECOND resolution.** It was
  `clock_epoch_secs() * 2654435761 + counter`, and `_wal_tx_counter` starts at 0 in every process,
  so two processes that fell back in the same second (a restricted container, seccomp, a very old
  kernel) drew the **same** database id and the same WAL salts — the collision the old comment
  admitted. The fallback is now `_pt_time_mix()`: wall-clock nanoseconds XOR the monotonic clock
  times the golden ratio XOR a stack address, plus the counter — the same mix as cyrius 6.6.10's
  `lib/hashseed.cyr`. Both salts come from it (they were `t * k + n` and `t + n * k`). **Proof:**
  `test_time_mix_fallback` forks two children (same counter, same address-space layout) and
  requires different fallback values — restoring the seconds formula turns that row red.
- **`_pt_rand64` handed a refused `_pt_alloc(8)` to `random_bytes`.** Harmless in practice (EFAULT,
  then the fallback by accident), but it is now an explicit branch to the fallback, and the free is
  skipped for a buffer that was never allocated.

### Changed

- Toolchain pin **6.6.6 → 6.6.9**, verified before the source change: 1,301 / 1,301, 8 / 8 fuzz.

## [1.15.0] - 2026-09-23 — no raw syscalls: every kernel touch goes through the stdlib

Closes [`docs/development/issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md`](docs/development/issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md),
filed 2026-09-21 from libro 2.10.3, and moves the toolchain pin to cyrius 6.6.6.

Gates: **1,301 assertions** (was 1,288) · 8 / 8 fuzz · 41 benchmarks · libro
15/15 · vidya 19/19 · fmt + lint 0-warn · vet 0 untrusted / deny 0 violations ·
`dist/` in sync, sidecar **14** leaves == 14 declared · a new **"No raw syscalls
or numeric open flags"** gate. Binary **225,496 B** DCE-on (1.14.3: 225,344) /
340,184 B DCE-off.

⭐ **The whole suite now runs on aarch64.** Under `qemu-aarch64` (user mode, on
the x86_64 verification host): **1,301 / 1,301** assertions, **8 / 8** fuzz
harnesses, **3 / 3** programs, every one built warning-free. Before this release
the unit suite, all three programs and six of the eight fuzz harnesses **did not
compile** for aarch64 (`SYS_UNLINK` does not exist there), so patra's aarch64
support had never been exercised by its own tests.

### Changed — toolchain 6.6.4 → 6.6.6, source-change-free on its own

- Bumped and verified **before** any source change: build, 1,288 / 1,288, 8 / 8
  fuzz, libro, vidya, fmt and lint all green; `dist/` regenerates byte-identical;
  the demo's output is byte-identical. `cyrius deps` re-vendored 14 of the 27
  snapshot files and added two (`alloc_cx.cyr`, `args_agnos.cyr`). The folded
  sakshi is unchanged at **2.5.2**; it already was at 6.6.4, although
  `docs/development/state.md` still said 2.4.12.
- **+136 B DCE-on / +4,232 B DCE-off**, attributable only to the toolchain *as a
  unit*. `cyrius build` re-syncs every declared stdlib leaf into `lib/` from the
  pinned toolchain before it compiles, even with `--no-deps`, so an old `lib/`
  copied into a scratch tree is overwritten and compiler and snapshot cannot be
  separated. Pin dispatch itself works: scratch manifests pinned to 6.6.0, 6.6.2
  and 6.6.6 each run their own compiler, with no drift warning.
- **What 6.6.6 fixes for patra with no patra change** (cyrius CHANGELOG [6.6.6]):
  PE `open` now honours the access mode, `O_TRUNC` and `O_APPEND`. Before, on
  Windows, `jsonl_append` wrote every record at offset 0 over the one before, and
  a rewritten `<db>.wal` kept the old file's tail. ⚠ **Not verified on Windows**;
  the real-hardware check `roadmap.md` asks for is still unrun.
- **The two cross-build warnings carried "open but unfiled" since v1.13.12 are
  gone**, fixed upstream without a filing. `--aarch64` has been warning-free
  since 6.6.4 (`xflock`'s aarch64 spelling, the `raw syscall 32` false
  positive), and `--agnos` since 6.6.6 (`lib/io.cyr` now includes
  `args_agnos.cyr`, the undefined `_agnos_getenv`). Under 6.6.4, and so in
  1.14.3, `--agnos` still emitted that warning. Measured with a count of
  `warning:` occurrences, since the first diagnostic is glued onto the
  `compile …` line.
- **`[deps] stdlib` gains `chrono` and `random`** (12 → 14 leaves), which supply
  `clock_epoch_secs` and `random_bytes`. `dist/patra.deps` lists both, so
  `[deps.patra]` consumers get them from `cyrius deps` with nothing to change. A
  consumer that vendors `dist/patra.cyr` by hand should add both to its own
  `[deps].stdlib`, so `cyrius deps` vendors and locks them. It is not a build
  break: the bundle carries its own `include "lib/…"` lines, which resolve from
  the pinned toolchain, and a consumer still declaring the old 12 leaves builds
  and runs (checked, `patra_open` and a transaction included). DCE-off grows
  **+16,448 B** from the two modules' unused API; the DCE-on build, which is what
  CI and release ship, grows +64 B.
- ⚠ **`cyrius deps` did not lock the two new leaves.** It vendored
  `lib/chrono.cyr` and `lib/random.cyr` but left `cyrius.lock` at 29 entries,
  and `cyrius deps --verify` passed, since it checks only what the lock lists.
  `cyrius deps --relock` (accepted by the CLI, absent from `cyrius help`) wrote
  all 31. The two new hashes match the 6.6.6 toolchain's copies, and the other 29
  entries are unchanged. Anyone adding a stdlib leaf will hit the same thing.

### Changed — every kernel touch goes through a stdlib wrapper

**346 raw `syscall(…)` calls on 345 lines** (the issue's figure counts lines, as
the new gate does): 24 in `src/`, 322 in the harnesses.

| was | now | calls |
|---|---|---:|
| `syscall(228, 0, &ts)` and per-target arms (`_wal_epoch_secs`), plus a separate agnos `syscall(SYS_TIME_UNIX)` arm | `clock_epoch_secs()`; `_wal_epoch_secs` is deleted | 4 |
| `syscall(SYS_GETRANDOM, buf, n, 0)`, with a Windows arm calling `sys_getrandom` | `random_bytes(buf, n)`, one path | 2 |
| `syscall(SYS_LSEEK, …)` | `xlseek(…)` | 5 |
| `syscall(SYS_FLOCK, fd, op)` | `xflock(fd, op)` | 1 |
| `syscall(SYS_FDATASYNC, fd)` | `_pt_fdatasync(fd)`, below | 12 |
| `syscall(SYS_EXIT, n)` | `sys_exit(n)` (still `exit(2)`, as before) | 216 |
| `syscall(SYS_UNLINK, p)` | `xunlink(p)` | 76 |
| `syscall(SYS_CLOSE, fd)` / `syscall(SYS_WRITE, …)` | `sys_close` / `sys_write`, the spelling `src/` already uses | 15 / 6 |
| `syscall(SYS_OPEN, p, 194 \| 578, 420)` | `file_open(p, O_RDWR \| O_CREAT \| O_EXCL`/`O_TRUNC, 420)` | 6 |
| `syscall(88, target, link)` (x86_64 `symlink`; 88 is `utimensat` on aarch64) | `xsymlink(target, link)` | 1 |
| `syscall(SYS_MKDIR, …)` / `syscall(SYS_RMDIR, …)` | `xmkdir` / `xrmdir` | 2 |

- **Five `sys_unlink(path)` calls in `fuzz/fuzz_stmtseq.fcyr` are `xunlink` now.**
  They were stdlib wrappers, not raw syscalls, but agnos's `sys_unlink` takes a
  length, so that harness did not build for agnos. Every harness, the suite,
  the bench and the programs now cross-build for agnos with no warnings, and for
  Windows with only the 5 stdlib-sourced ones.

- **fdatasync goes through one `_pt_fdatasync(fd)`** in `src/file.cyr`:
  `sys_fdatasync` on Linux and macOS, the stdlib's `xfsync` on agnos (a
  whole-filesystem sync, exactly as before) and on Windows (a no-op returning 0;
  see *Fixed*). The stdlib has no `xfdatasync`. Asking for one is option 2 of the
  issue, written up in `roadmap.md` but **not filed**.
- **`src/file.cyr` defines no syscall number, `O_*` or `LOCK_*` value of its
  own.** `enum Sync` (`SYS_FDATASYNC = 12` / `75`), `SYS_FLOCK = 73` and patra's
  copy of `LOCK_SH` / `LOCK_EX` / `LOCK_NB` / `LOCK_UN` are gone; the lock values
  come from `lib/io.cyr`, which defines them on every target. A private copy of a
  stdlib ABI constant is how the WAL followed symlinks on aarch64 until 1.14.3.
- The three open-flag sites in `src/` that still spelled their base flags as
  x86_64 numbers (`_pt_file_create`, `_pt_file_open`, `wal_start`) are symbolic
  now, and `wal_recover`'s implicit read-only open says `O_RDONLY`. On Linux the
  values are identical, measured at runtime on x86_64 and on aarch64 under qemu;
  on macOS they were not (*Fixed*).

### Fixed — Windows: every write inside a transaction failed

fdatasync (x86 number 75) is not a routed PE syscall, so on Windows it returned
-ENOSYS (-38; the compiler's own diagnostic says so). Eleven call sites ignored
the return. `wal_log_page`'s write-ahead check did not, so **the first write
inside any explicit transaction returned `PATRA_ERR_IO`** on Windows.
`_pt_fdatasync` → `xfsync` returns 0 there, so transactions work, `ROLLBACK`
included. **What they do not give on Windows is durability or crash
atomicity, and autocommit never did either.** No flush is wired on PE, so no
patra write there has ever been flushed. And with no `flock`, recovery never
runs on open, so a transaction interrupted by a crash stays partly applied: the
next `BEGIN`'s `O_TRUNC`, which 6.6.6 now honours on PE, discards its WAL. The
alternative was to keep transactions failing until a flush is wired; this
release follows the sweep's recorded design (`xfsync` wherever fdatasync is
missing). `roadmap.md` lists the upstream reroutes that would close both gaps. The Windows cross-build's unrouted-syscall
warnings go **18 → 5**, and a stdlib-only build reproduces all 5, so patra's own
contribution is now **0**.

By inspection plus the compiler's diagnostic. Not run on Windows.

### Fixed — macOS: a new database could not be created, and a WAL was not truncated

`_pt_file_create` passed `194 + O_NOFOLLOW` and `wal_start` `578 + O_NOFOLLOW`,
x86_64 numbers directly under a 1.14.3 comment reading "Never hardcode an O_*
value". On Darwin `O_CREAT` is 0x200, `O_TRUNC` 0x400 and `O_EXCL` 0x800, so 194
decodes to `O_RDWR|O_ASYNC|O_FSYNC` (no create: **`patra_open` of a new path
failed**) and 578 to `O_RDWR|O_ASYNC|O_CREAT` (no truncate: a rewritten WAL kept
the previous file's tail, the same shape as the Windows gap 6.6.6 closed).

By inspection of `lib/syscalls_macos.cyr` and the aarch64 peer's
`CYRIUS_TARGET_MACOS` block. The tree **compiles** for both Mach-O targets
(`CYRIUS_MACHO=1` / `CYRIUS_MACHO_ARM=1`) with no warning the pre-sweep tree
lacked. It has not been run on macOS. There is no Mach-O runner on this host.

### Security — macOS: database identities and WAL salts never came from the CSPRNG

Darwin's getentropy route returns **0** on success. The stdlib's `sys_getrandom`
normalizes that to the byte count; the raw `syscall(SYS_GETRANDOM, …) == n` did
not. So on macOS every `HDR_DBID` and every WAL salt came from the time + counter
fallback, which is predictable. Two processes that each created a database in
the same second, with the same fallback count, got the **same `HDR_DBID`**, which
defeats the 1.13.8 binding of a WAL to its database between them.
`random_bytes` fixes it and loops short reads, which the raw call never did.
Same basis as above: inspection, not a macOS run.

### Added — CI gate "No raw syscalls or numeric open flags"

libro 2.10.3's drop-in, extended with a check for numeric `open(2)` flags passed
to `file_open` / `file_open_r` / `sys_open` / `xopen`, since that is the variant
1.14.3 half-fixed. It rejects a digit anywhere in the flags argument, so
`O_NOFOLLOW + 194` and `(194)` are caught too. Comments are stripped first, so
prose naming a number stays legal. Verified to fail when it should: over the
pre-sweep tree it reports all **345** syscall lines and **14** numeric flags,
and planted variants (`syscall(60, 0)`, `syscall(SYS_GETPID)` with a trailing
comment, `O_NOFOLLOW + 194`, `O_RDWR | 64`, `(194)`, `file_open_r`) are each
named by `file:line`, while the same text inside a comment is not. Passes under
both `bash -e` and `bash -eo pipefail`. Known limits, written into the step: a
call split across lines is not seen, a `#` inside a string literal hides the rest
of its line, and a string literal containing `syscall(` is flagged. The rule is
in CLAUDE.md.

### Tests

**+13 assertions**, in three places.

- **A new group, *seeds and syncs go through the stdlib wrappers (1.15.0)*** (+9).
  Only the fallback advances `_wal_tx_counter`, so an unchanged counter across 16
  `_pt_rand64` calls and a salt draw proves the CSPRNG path ran. The existing
  "distinct identities" test cannot tell: the counter makes two same-process ids
  differ either way. The group also checks that the two salts differ, and that
  `_pt_fdatasync` succeeds on a live fd and **fails** on a closed one and on -1.
  `wal_log_page` reads that sign. The failure assertions are compiled out on agnos
  and Windows, where `xfsync` reports success by design. A check that the
  fallback's clock reads a plausible epoch is a sanity check of `chrono` only:
  the fallback path itself cannot be forced while the CSPRNG works.
- **A new group, *create refuses an existing file; wal_start truncates (1.15.0)***
  (+3). The flags were respelled without changing their Linux values, so nothing
  else in the suite noticed a missing bit: a review mutation dropping `O_TRUNC`
  from `wal_start`, or `O_EXCL` from `_pt_file_create`, passed all 1,298. Now the
  first is caught by a 1 MB junk file planted at `<db>.wal`, which must shrink
  once a transaction starts, and the second by a second create of an existing
  file, which must fail.
- **The symlink test asserts that its symlink was actually planted** (+1).

**Mutation-verified five ways**, each failing on the intended assertion:
- the rand64 draw treated as failed (the Darwin shape);
- the salt draw treated as failed;
- `_pt_fdatasync` swallowing errors;
- `O_TRUNC` dropped;
- `O_EXCL` dropped.

### Performance — flat; one microbenchmark cluster moved, and the parser does identical work

Four interleaved rounds per binary on the verification host, which was shared
with another session's parallel test runs (load average 2.9 – 3.9). Medians of
each run's `avg`; `lib/bench.cyr` was rewritten in 6.6.5 and its `min` / `max`
changed meaning, so only `avg` is compared. Columns are 6.6.4 → 6.6.6 → 1.15.0.
The bench binary predates the three open-flag tests, which live in the unit
suite and cannot affect it.

- **The paths the sweep touched are flat within their spread.**
  `insert_500_sync_full` 941.6 → 923.1 → 949.3 µs (spread 7.3 %),
  `insert_2k_in_txn` 95.6 → 96.4 → 97.8 µs (WAL + fdatasync; 18.5 %),
  `insert_500_sync_batch` 57.5 → 56.9 → 60.3 µs (19.5 %), `jsonl_append_1k`
  2.59 → 2.67 → 2.58 µs. On Linux `_pt_fdatasync` issues the same syscall as
  before, so these could only move through noise.
- **No benchmark moves more than 6.3 % across the toolchain step.** The largest
  are `bytes_read_2kb` +6.3 %, inside its 9.1 % spread, and
  `select_idx_500_vacuumed` −6.0 % (faster), just past its 5.7 %. "Spread" here
  is (max − min) / median of one binary's four round averages, the largest of
  the three binaries.
- **The five `parse_*` benchmarks read +2.4 % to +5.3 %.** An earlier build of
  this same sweep read **+16 % to +22 %** on them, with consistent rounds. The two builds differ only in how the bench harness spells
  close (`file_close` from `lib/io.cyr` versus `sys_close`), which cannot reach
  the parser. So the parser's work was measured directly: a parse-only driver,
  built from the pre- and post-sweep trees at two iteration counts, with
  user-space instructions counted by `perf_event_open`. **The parser retires
  exactly 799,726 instructions per five-parse iteration both before and after
  the sweep**, and minimum cycles per iteration differ by 0.1 % (169,826 vs
  169,652). The movement is code placement: which unrelated functions are live
  ahead of `sql.cyr` in a given binary. The sweep added no parser work. Any
  future edit upstream of `sql.cyr` can move these five by the same amount.

### Documentation

- **README's thread-safety text still contradicted itself.** 1.14.0 corrected the
  feature list and the Usage note, but a paragraph under *Dependencies* still said
  a handle is "safe to share across threads". Separately, the 1.14.0 note called
  connection-per-thread "the only configuration the test suite exercises", which
  is untrue: `test_concurrency` drives auto-commit writes from four threads on one
  shared handle. All three passages now state the actual contract. Concurrent
  `SELECT`s on one handle are unsafe; auto-commit writes on a shared handle are
  serialized and tested. The atomic-readback section is scoped to write-only
  sharing. The 1.14.0 correction note had also lost its leading blank line and
  rendered inline; fixed.
- `docs/development/state.md`, `roadmap.md` and `docs/doc-health.md` were stale
  since v1.14.1: 1.14.2 and 1.14.3 never refreshed them. `state.md` still read
  version 1.14.1, pin 6.6.0 and sakshi 2.4.12, and `roadmap.md` pin 6.6.0. All
  three are refreshed, as is `BENCHMARKS.md`'s currency note (it read v1.13.12
  / 6.6.0 / 40 benchmarks), along with the manifest comment's `file:line` citations
  (`src/file.cyr:206` had been wrong since before 1.14.3 and is now a function
  name).
- **`SECURITY.md` said patra "uses Linux syscall numbers directly"**, down to
  "`O_NOFOLLOW` value `0x20000`". That was untrue for `O_NOFOLLOW` since 1.14.3
  and is now untrue everywhere. The row now states what each target gets. The
  symlink row gains the WAL's `O_NOFOLLOW` opens (1.14.0) and Windows'
  non-enforcement; the WAL row's salt source is `random_bytes`.
- `roadmap.md` said patra "does not use `O_EXCL`", so the Windows
  `CREATE_NEW`-over-a-dangling-symlink case "does not apply". **It does:**
  `_pt_file_create` opens `O_EXCL`. Corrected in its new *Platforms* section,
  which states what patra guarantees on each target, with the Windows gaps
  (no flush, no flock and so no WAL recovery on open, `O_NOFOLLOW` unenforced).

### Found, not fixed

- 🔴 **WAL recovery runs only at `patra_open`**:
  [`docs/development/issues/2026-09-23-wal-recovery-runs-only-at-open.md`](docs/development/issues/2026-09-23-wal-recovery-runs-only-at-open.md).
  This is pre-existing and reproduces identically on 1.14.3. When one process
  dies mid-transaction while another holds the database open, the survivor reads
  the dead transaction's uncommitted rows. If it then begins a transaction, that
  truncates the orphaned WAL and makes those rows permanent. If it writes in
  autocommit instead, the committed row is **lost** at the next open, when the
  WAL is replayed over it. Every call returns `PATRA_OK`. Found by the code
  review of this cut and reproduced with two processes. The fix changes the lock
  protocol and gets its own cut.
- **Filed with agnos**:
  `agnos/docs/development/issues/2026-09-23-flock-never-waits-and-no-caller-spins.md`.
  By design `flock`#59 returns -1 on a contended lock and expects "the ring-3
  caller" to poll-spin, but no ring-3 layer does: cyrius's `xflock` calls it
  once, and patra ignores the result at its 14 `LOCK_EX` and 3 `LOCK_SH` sites.
  So on agnos, locks do not hold between processes that contend. Found by
  reading the kernel, not reproduced. patra does not work around kernel lock
  semantics.
- **`_pc_alloc` never checks `alloc()`** (`src/pcache.cyr`) when it builds the
  opt-in page cache's tables and 1,024 page buffers. A refused mapping is a null
  store, not an error. Pre-existing, behind `patra_cache_enable`, and only under
  memory exhaustion. Recorded in `roadmap.md`.

## [1.14.3] - 2026-09-13

### Fixed

- **The WAL's `O_NOFOLLOW` followed symlinks on aarch64 — and truncated the target.**
  `src/file.cyr` carried `enum OpenFlag { O_NOFOLLOW = 131072; O_DIRECTORY = 65536; }`, the
  x86_64 values; on aarch64 (asm-generic) those bits are O_LARGEFILE and O_DIRECT, so
  `wal_start`'s `O_RDWR|O_CREAT|O_TRUNC|O_NOFOLLOW` open followed a symlink at the WAL path
  and truncated its target (traced at cyrius 6.6.3: "hi" → 0 bytes), and `_pt_sync_dir`'s
  `O_DIRECTORY` open got EINVAL so the directory was never fsynced on that path. The enum
  is gone: `O_NOFOLLOW` / `O_DIRECTORY` are stdlib symbols since cyrius 6.6.4 with each
  peer's own value (Darwin's differ again). `src/jsonl.cyr`'s literal `132162` is spelled
  `O_RDWR | O_CREAT | O_APPEND | O_NOFOLLOW`. Cyrius issue
  `2026-09-12-raw-x86-syscall-numbers-fdlopen-dynlib-aarch64.md`.
- **WAL timestamps used raw `syscall(201, 0)`** — x86_64 time(2); on aarch64 that number is
  LISTEN(2) on fd 0 (every timestamp was -22), on Intel-Mac it was unrouted (SIGSYS). Now
  `_wal_epoch_secs()` (clock_gettime, routed everywhere; whole seconds on Darwin too).

### Changed

- **Toolchain `6.6.2` → `6.6.4`.**

## [1.14.2] - 2026-09-12

### Changed

- **Toolchain `6.6.0` → `6.6.2`.** No source change: this repo was already on the
  value form, so the flip cost it nothing. Re-verified on every surface it ships —
  build, tests, and any bench/fuzz/distlib target, including every
  `[lib.<profile>]` bundle.

## [1.14.1] - 2026-09-07 — the table-open prologue exists once, and reports failure

Closes [`docs/development/issues/archive/2026-09-07-schema-load-prologue-cloned-ten-times.md`](docs/development/issues/archive/2026-09-07-schema-load-prologue-cloned-ten-times.md),
filed during the v1.14.0 P(-1) sweep and deliberately deferred out of it.

Gates: **1,288 assertions** (was 1,260) · 8 / 8 fuzz · 41 benchmarks · libro
15/15 · vidya 19/19 · fmt + lint 0-warn · vet / deny clean. Binary unchanged at
**225,312 B** DCE-on.

### Fixed — a failed schema load is reported instead of silently proceeding

Ten statement paths carried the same six-line prologue — find the table, take
its `TBL_SCHEMA` page number, `pg_alloc` a buffer, read the page — and **all ten
discarded `page_read`'s return**. `pg_alloc` recycles slab pages **without
zeroing**, so a failed read left the previous occupant's bytes in the buffer.
Those buffers hold schema pages, so the most likely stale content was *another
table's schema*, and the statement went on to use it and report `PATRA_OK`.

v1.14.0 mitigated this with `_sch_load`, which zeroed the buffer on failure so
the column loops saw `SCH_NCOLS = 0` and did nothing. That converted a
wrong-table operation into a **silent no-op** — better, but still silent.

The prologue is now one function, `_tbl_open`, which writes the table index, the
schema page number and the loaded page into three caller-owned cells and returns
a status the caller propagates. On any failure it leaves the cells at
`(-1, 0, 0)` and **owns the cleanup**: the schema page is the only thing
allocated at that point in every caller, so the ten new error paths are
uniformly `_tx_unlock(db, fd); return tor;` with nothing to free. That
uniformity is the point — ten hand-tailored early returns in this file is
exactly how a leak gets introduced, which is why v1.14.0 deferred the work
rather than bolting it onto a 23-defect diff.

The one asymmetry is the query path, which returns a **result set**: its failure
value stays `0` rather than the status.

⚠ **This is roughly line-count neutral** — six lines of prologue per site became
six lines of call-and-check. The gain is that the logic exists in one place and
the failure is no longer discarded, not that the file got shorter.

### Fixed — the query path took its column count from a different on-disk copy

`_patra_query_exec` was the only site reading `entry + TBL_NCOLS`; the other nine
read `SCH_NCOLS` off the schema page. So it **sized the row from the table
directory while reading the column entries from the schema page** — two
independent on-disk copies of the same number. They are written in lockstep
(`tbl_create` and both `ALTER` paths update both), so they agree on any healthy
file, but a file where they disagreed gave this path a row size that did not
match the layout it then read with. All ten sites now use the schema page's own
count, which cannot disagree with the entries beside it.

### Cleanup — seven locals the extraction orphaned

Moving `_tbl_entry` and the `TBL_SCHEMA` read inside `_tbl_open` left four
`var entry = _tbl_entry(hdr, idx);` bindings with no reader (`_exec_update`,
`_exec_delete`, `_exec_alter_rename_col`, `_exec_vacuum`) — dead calls, since
`_tbl_entry` is pure pointer arithmetic. Removed. Three `spg` cells are dead in
the same sense but cannot go: they are out-params `_tbl_open` writes through, and
seven of the ten callers do still use `spg` to write the schema page back. Those
three now say so on the line. Cyrius does not warn on unused locals and lint is
0-warn regardless, so nothing would have caught this.

### Tests

`_tbl_open`'s contract is pinned directly — success fills all three cells with
the right values, an unknown table returns `PATRA_ERR_NOTFOUND` with the cells
cleared, and an out-of-range or zero `TBL_SCHEMA` returns `PATRA_ERR_PAGE` with
**nothing handed back**. Propagation is pinned across all ten paths (every
statement kind plus `patra_insert_row` against a missing table, and `SELECT`
returning a null result set).

⚠ **The leak the deferral was about is asserted, not argued.** The page slab is
a stack, so its top is exact accounting: 64 consecutive failed opens must leave
`TLS_SLAB_TOP` exactly where it started, and so must 64 successful opens the
caller frees. Mutation-verified three ways — restoring v1.14.0's
zero-and-continue, dropping the out-cell clearing, and leaking the page on the
failure path each fail the suite.

## [1.14.0] - 2026-09-07 — P(-1) hardening sweep: 23 defects, seven of them silent wrong answers

A **P(-1) scaffold-hardening pass** (CLAUDE.md § Process), run as a 12-lens
adversarial audit with every finding independently refuted by two more
reviewers, then re-verified by hand before any fix. **Every defect below lived
in a tree where all gates passed** — v1.13.12's 1,064 assertions, 8 fuzz
harnesses, lint and vet clean — which is the same result the 2026-08-18 audit
reported, and the reason this pass exists.

**Every fix is mutation-verified**: 16 separate mutations, each confirming the
new test fails when its fix is removed. Two of those mutations exposed a test
that had been passing *vacuously* — see **Fixed — a shipped regression test**.

Gates: **1,260 assertions** (was 1,064) · 8 / 8 fuzz · 41 benchmarks · libro
15/15 · vidya 19/19 · fmt + lint 0-warn · vet / deny clean.

### Breaking

Nothing in the SQL surface or the C-level API signature set changes. Two
behaviours a consumer can observe do change, both because the old behaviour was
to corrupt or destroy data silently:

- **`patra_begin` can now fail.** It returns `PATRA_ERR_IO` when the WAL cannot
  be opened, instead of returning `PATRA_OK` and running the transaction with no
  undo log. **Check its return.** A caller that ignored it was previously
  getting a transaction whose `patra_rollback` restored nothing.
- **`ALTER TABLE … ADD COLUMN` now returns `PATRA_ERR_ROWSZ`** when the widened
  row would not fit a page, instead of destroying every row in the table and
  returning `PATRA_OK`.

`patra_close` on a handle with an open transaction now **rolls it back** rather
than abandoning it. That is a behaviour change, but the previous behaviour leaked
the WAL fd and the lock, so no correct program depended on it.

### Fixed — S0: silent wrong answers reachable from plain SQL

- ⛔ **A B+ tree split whose separator ties the parent's separator orphaned a
  sibling subtree: indexed `SELECT` silently lost rows a full scan still
  found.** `_bt_push_up` re-derived the separator's insert position by searching
  the parent's keys for the first `sep < keys[i]`. When `sep` *equals* the
  separator already immediately right of the split child, the strict `<` skips
  it, so the new key and page were spliced one slot too far right and the
  pre-existing child between them was stranded between two identical
  separators — claiming the empty range `[S,S]` while actually holding keys up
  to the next separator. Nothing is corrupted; the subtree becomes
  **unreachable**: both readers start after the count of separators `< lo`, and
  `_bt_find_leaf` reaches it for no key at all, so `remove_ref` / `update_ref`
  cannot repair or tombstone it either.

  The separator is now placed by the **page number of the child that split**
  (`_bt_child_pos`), which is what it always meant. Reproduced on an
  unmodified tree with 96 rows of ordinary `INSERT`, **no `CREATE INDEX`** —
  `tbl_create` auto-indexes the first INT column — and every statement
  returning `PATRA_OK`: `WHERE id = 200` returned **0** while a scan returned
  **23**. A skewed batch load (groups of 40 rows per key, descending) loses rows
  on multiple keys.

- ⛔ **WAL state was process-global while transactions are per-database.** Two
  databases open in one process shared one WAL: the second `patra_begin`
  overwrote `_wal_fd` / `_wal_db_fd`, orphaning the first transaction's
  before-images, and every later `page_write` from *either* database logged into
  the second's WAL against the second's fd. `patra_rollback(A)` then restored
  **B's** pages into B and returned `PATRA_OK` to A, and `patra_commit` unlinked
  a WAL that was not its own. The state now lives in a table keyed by the
  **database fd** — the key `page_write(fd, …)` already carries, so the ~25 call
  sites that never see the WAL did not have to change.

- ⛔ **The shared page cache was keyed by page number alone**, so two databases
  in one process served each other's pages. Page numbering restarts at 1 in
  every file, so *every* page collided: cross-database disclosure on read, and —
  because `page_write` evicted by the same bare number — a route to writing one
  database's bytes into another on disk. Now keyed on **(database id, page
  number)**, using the `HDR_DBID` that has existed since v1.13.8. The cache is
  off by default, so this bit only consumers who opted in.

- ⛔ **`ALTER TABLE … ADD COLUMN` silently destroyed every row** when the widened
  row exceeded page capacity. `tbl_create` has rejected that geometry since the
  2026-08-18 audit's S0-1; `ALTER` reached it by another road and never checked.
  It staged the rows, freed every data page, then failed every re-insert on the
  geometry check *whose return was discarded* — table empty, statement
  `PATRA_OK`. Now refused **before anything is freed**, and both ALTER paths
  check `tbl_insert`'s return.

- ⛔ **`INSERT OR IGNORE` inserted a duplicate** once a key accumulated more than
  256 index entries. The probe used a fixed 256-ref buffer and could not tell
  "no conflict" from "I stopped early". Lazy delete makes that reachable with
  **one live row**: every delete leaves a tombstone under the key, and only
  `VACUUM` reclaims them, so a delete/re-insert loop on a single key crosses 256
  and silently breaks the guarantee the statement exists to provide. The probe
  now grows until the walk is not truncated (`_idx_probe_refs`,
  `btree_search_t`), and reports `PATRA_ERR_FULL` rather than guessing if it
  cannot decide.

- ⛔ **`patra_insert_row` / `patra_insert_row_or_ignore` never applied
  `AUTOINCREMENT`.** The programmatic path is a clone of `_exec_insert` that was
  written without the autoinc block, so every row landed with `id = 0`. With the
  auto-index on that column all rows share one key — and under `OR IGNORE` every
  row after the first is a "duplicate" and is silently dropped.

- ⛔ **Two handles on one file could deadlock the process permanently.**
  Statement entry points take the process mutex and then block on the file's
  flock; `patra_begin` takes the flock with no mutex. Opposite orders:
  `patra_begin(h1)` holds `LOCK_EX`; `patra_exec(h2)` takes the mutex and blocks
  on the flock; `patra_exec(h1)` blocks on the mutex — forever, with no timeout.
  A statement issued **inside** a transaction no longer takes the statement
  mutex, which removes the cycle. Guarded by a 20-round threaded regression test
  that hangs if the order regresses.

  ⚠ The obvious alternative — hold the mutex for the transaction's span, giving
  one global order — was implemented and **reverted**: it serializes transactions
  across *different* databases, so a single thread opening a transaction on each
  of two files deadlocks itself. The comment in `src/lib.cyr` says so, to stop
  it being re-applied.

### Fixed — Security

- ⛔ **The `.wal` was opened without `O_NOFOLLOW`** — the only one of patra's
  three file paths that was, and the worst to miss, because it is the only one
  opened `O_CREAT | O_TRUNC`. `<db>.wal` is fully predictable, so an attacker
  who can create a name in the database's directory plants a symlink and patra
  truncates and writes WAL bytes through it with the process's privileges.
  **Reproduced**: a 202-byte victim file became 12,368 bytes beginning `PTWA`,
  and the commit path's unlink then removed the *symlink*, leaving the damage in
  place and the evidence gone. The `.patra` and `.jsonl` paths took
  `O_NOFOLLOW` at v1.5.2 for audit 2026-04-21 §2.8; the WAL was overlooked.
  Both WAL opens now carry it.

### Fixed — S1: durability, and malformed-file hardening

- **`patra_begin` discarded `wal_start`'s return.** A WAL that could not be
  opened — symlink refused, `EACCES`, `ENOSPC`, fd exhaustion, read-only fs —
  produced a transaction with no before-images that reported success:
  `wal_log_page` opens `if (_wal_fd < 0) { return PATRA_OK; }`, which is right
  for auto-commit and **fails open** here, so `page_write`'s write-ahead guard
  passed and `patra_rollback` restored nothing while returning `PATRA_OK`.
- **Both WAL restore loops ignored their `sys_write`, then unlinked the WAL.** An
  `ENOSPC` or short write during rollback or recovery left the database
  part-restored and destroyed the only copy of the before-images. Both now track
  failure, **keep the WAL** so the next open retries (replaying a before-image is
  idempotent), and report it.
- **The WAL's directory entry was never made durable.** `fsync` on a file says
  nothing about the entry that names it, so after a power loss the log could be
  absent after the crash it exists for, or present after the commit that
  unlinked it. `_pt_sync_dir` now runs after the create and after every unlink.
- **`DP_NROWS` was trusted unclamped on nine mutation and staging paths.** The
  2026-08-18 clamp landed only on the scan path. Both `ALTER` staging loops
  additionally sized their scratch from `TBL_NROWS` and filled it from the
  `DP_NROWS` chain with neither clamped — the exact shape S0-5 named.
- **The table directory was never validated.** `patra_hdr_verify` now rejects
  `TBL_NCOLS` outside `[1, MAX_COLS]`, `TBL_ROOT` / `TBL_SCHEMA` outside
  `[1, HDR_PGCOUNT)`, and negative `TBL_NROWS` — at most 63 entries, once per
  open. `SCH_NCOLS`, a second independent on-disk copy, is clamped at all nine
  of its reads.
- **Cyclic chains hung the database.** Fourteen `DP_NEXT` walks and both
  `BYTES`/`TEXT` chain walks followed a link read straight off disk with no
  bound, **inside the statement's flock window** — so a crafted file hung every
  other process on that file until it was killed. All are now bounded by the
  file's page count; a zero-length chain chunk is refused outright. The B+ tree
  read walk gains a **node budget**: `BT_MAX_DEPTH` alone is not a bound when a
  corrupt internal node can point at itself 64 ways (64¹⁰ page reads).
- **`_rs_materialize` sized a heap allocation from an unvalidated on-disk
  length**, and did not check the result. Bounded by the file's capacity, and
  both halves of the chain ref are zeroed on rejection so
  `patra_result_read_bytes` cannot copy from a null pointer.
- **`page_free` discarded `page_write`'s failure** and pushed the page onto the
  free list anyway — so `page_alloc` later read `FP_NEXT` out of stale bytes and
  handed out a live data page, or corrupted the list. **`page_alloc`'s 0 failure
  sentinel was unchecked at five sites** in `btree.cyr` and `bytes.cyr`, where
  page 0 is the *header*: every subsequent store wrote structure over it.
- **`ORDER BY` on a column that does not exist indexed the type array with
  `ci == -1`**, reading the 8 bytes before the allocation. The permissive
  behaviour (return unsorted) is unchanged; only the out-of-bounds read is gone.
- **Re-issuing `CREATE INDEX` leaked the entire previous B-tree** — every page,
  unreachable and never freed. The `ALTER` paths already released theirs.
- **`patra_close` abandoned an open transaction**, leaking the WAL fd and the
  lock. It now rolls back.
- **All ten schema-page loads discarded `page_read`'s return**, and `pg_alloc`
  recycles slab pages **without zeroing** — so a failed read left the previous
  occupant's bytes, most plausibly *another table's schema*, and the statement
  used it. `_sch_load` now range-checks and zeroes on failure, which degrades to
  a no-op instead of an operation against the wrong layout.

### Fixed — five regressions this release's own fixes introduced

The hardening diff went through the same adversarial review as the defects it
fixes, and that review found **five defects introduced by the fixes**, one of
them a blocker. They are listed rather than quietly folded in, because "the fix
introduced a worse bug" is the specific risk a sweep this size carries.

- ⛔ **`_pc_evict` failed CLOSED on an unidentified handle** — permanent on-disk
  data loss. Re-keying the cache on `(dbid, page)` gave `get` / `put` / `evict`
  the same "no identity, do nothing" guard. That is right for the first two,
  where the cost is a read that would have happened anyway, and **wrong for
  evict**, which is the invalidate-on-write hook: an unregistered handle
  mutated pages while every *registered* handle kept serving the pre-write bytes,
  and a registered reader's read-modify-write then wrote the stale 4 KB page
  back, destroying the committed change. The generation gate does not catch it —
  `_pc_set_gen` is process-global, so the unregistered writer's own commit
  relabels the cache and the reader finds nothing to flush.

  A handle is unregistered when the registry is full **or when `HDR_DBID` was
  still 0 at open**, which happens on a *contended* first open, because the id is
  assigned inside the `LOCK_EX | LOCK_NB` block a contended open skips. Evict now
  fails **open** — no identity means drop every slot holding that page number,
  and flush — and `patra_open` no longer discards `pc_register`'s return.
  Guarded by `test_pcache_evict_fails_open`, verified to lose the write without
  the fix.

- ⛔ **Both B+ tree split guards abandoned an already-truncated node.** The
  `page_alloc` 0-sentinel checks were added *after* the `page_write` that commits
  the left half, so a full file left the leaf at `BT_NKEYS = 32` and simply
  dropped keys 32..63 — index entries destroyed by the guard meant to protect
  page 0. Both splits now allocate **before** committing anything, so the failure
  path has modified nothing.

- **Three leaks.** The two new `PATRA_ERR_FULL` returns in `_exec_insert`'s
  `OR IGNORE` probe freed the probe cell but not the row buffer, and — worse —
  skipped the TEXT/BYTES chain reclaim the neighbouring `ihit` path does, so an
  undecidable probe orphaned the chain pages the bind loop had already written.
  The B+ tree leaf-split guard leaked its two 520-byte temporaries.

- **The page-cache registry raced and was too small.** It was read and written
  with no mutex while `_pc_dbid` runs on the read path, and 64 entries is low for
  a connection-per-thread consumer. Now under `_pc_mtx`, 256 entries, and
  re-registering an fd updates in place rather than shadowing — `_pc_dbid`
  returns the first match, so a duplicate would hide the newer identity.

### Fixed — a shipped regression test had been passing vacuously

`test_wal_bound_to_database`, added at **v1.13.8** to guard the WAL's
database-identity binding, never exercised it. The test replaced the database
before reopening, so `HDR_DBID` was still 0 when recovery ran and `wal_recover`
refused on its `dbid == 0` branch — not on the mismatch. **Removing the binding
entirely left the test green.** It now creates and closes the second database
first, so its identity is on disk before recovery runs; with the binding
disabled it fails `foreign WAL not replayed (got 30, expected 1)`.

This surfaced only because 1.14.0's `patra_close` change altered the test's
setup. It is the second vacuous-gate finding in two releases.

### Performance

- ⭐ **A transaction no longer fdatasyncs on every statement — 9.6× on a
  2,000-insert transaction.** `_db_hdr_commit` fdatasync'd the database header
  after every statement inside a `BEGIN … COMMIT`, which made a transaction
  *slower than autocommit* — the opposite of the reason to open one. It is
  redundant: `wal_log_hdr` has already made the header's before-image durable
  (that sync stays), so a crash mid-transaction is undone by recovery whatever
  state the header is in, and `patra_commit` ends with a full fdatasync'ing
  `patra_hdr_write`. Measured on a real-disk path, new `insert_2k_in_txn`
  benchmark: **1.054 ms → 109.7 µs per insert**.

- **40 pre-existing benchmarks, one moved more than 6 %**: `insert_1k_prepared`
  15.58 → 16.79 µs (**+7.7 %**), the cost of the new clamps and bounds on the
  insert path. `read_scan_4t_par` initially regressed 7 % from a per-page
  division in the clamp; hoisting it out of the two hot scan loops
  (`_dp_pcap` / `_dp_nrows_cap`) brought it back inside noise. Everything else
  is unchanged. Binary **225,312 B** DCE-on (was 212,744), the cost of the
  added validation.

### Documentation

- **`README.md` promised a shared handle is thread-safe. It is not**, and the
  README contradicted itself two screens later. The claim was true for 1.11.x,
  when every statement serialized on the process mutex; **v1.12.0 made the read
  path lock-free and the claim was never revised**. Concurrent `SELECT`s on one
  handle race the per-handle header buffer and the shared file offset — wrong
  rows, phantom values, hangs. Corrected in the README and in
  `docs/development/state.md`'s thread-safety contract.

### Not changed, deliberately

Behaviour that returns wrong *answers* rather than corrupting *data* was left
alone this cut, to keep the release free of gratuitous consumer breakage:
`LIMIT 0` returns every row rather than none; `SUM` / `MIN` / `MAX` over a
`STR` / `TEXT` / `BYTES` column reinterpret the raw bytes (for chain columns,
an internal page number) instead of erroring; `ORDER BY` on a chain column sorts
by the chain reference; identifiers over 31 bytes truncate rather than being
rejected. Each is real, verified, and recorded in the roadmap with its repro.

## [1.13.12] - 2026-09-07 — cyrius 6.6.0, and `CYRIUS_DCE=1` finally eliminates

Toolchain-pin cut: cyrius **6.5.36 → 6.6.0** — 6.5.37 through 6.6.0, **38
releases**. No patra source
changed. The span carries one headline break that does not reach patra and one
codegen change that does: dead-code elimination now removes bytes instead of
padding them, which **supersedes [ADR-0001](docs/adr/0001-cyrius-5-5-dce-toolchain-limitation.md)**
after three dated re-verifications (6.2.19, 6.4.64, 6.5.27) that each concluded
"still no strip". Also closes the
last open upstream issue, which had been fixed since cyrius 6.5.28 and sat open
through three cuts.

### Changed — cyrius pin 6.5.36 → 6.6.0, source-change-free

Verified rather than assumed, because a *minor* jump is where target codegen drifts:

- **6.6.0's `Result` / `Option` / `Either` value-form arity break does not reach
  patra.** `payload()` and `tagged_new()` are deleted upstream and seven more —
  `result_unwrap`, `result_unwrap_or`, `err_code_of`, `result_print`, `unwrap`,
  `unwrap_or`, `option_print` — gained a tag argument. (Upstream's own headline
  names only five; `result_unwrap_or` and `option_print` are omitted there, but
  6.6.0's `lib/result.cyr` header documents `result_unwrap_or(t, v, fallback)`.) patra has **zero call sites** for any of the 17 affected
  symbols across `src/`, `programs/`, `tests/`, `fuzz/` and `dist/patra.cyr`; it
  uses no `?` propagation and declares no payload-carrying enum (all 40+ enums in
  `src/` are C-style constants). `lib/result.cyr` *is* in the include closure
  transitively via `lib/io.cyr`, but only as a declaration — the six
  Result-returning `io` entry points are all `_r`-suffixed (`file_open_r` …) and
  patra calls none of them. A full `fn`-signature diff of the 27-file closure
  across 6.5.36…6.6.0 finds arity changes in **`lib/result.cyr` only** — of the
  five stdlib files that changed arity in the window (`result.cyr`, `tagged.cyr`,
  `mabda.cyr`, `sigil.cyr`, `vani.cyr`) it is the sole closure member, and
  `lib/tagged.cyr` is not reachable from patra at all. Every other change inside
  the closure is additive and target-gated.
- **The 6.6.0 P0 struct-pointer miscompile never touched patra.** It was live
  6.5.57 → 6.5.73; patra was pinned 6.5.36, *below* the window, so no shipped
  patra binary was built by an affected compiler. The shape is unreachable
  regardless: patra declares no `struct` and no typed `var x: T`.
- **No formatter drift.** All 15 `src/` + `programs/` files pass `cyrfmt --check`
  unchanged — unlike the 6.5.19 bump (reformatted `lib.cyr` / `wal.cyr`) and the
  6.5.29 bump (`btree.cyr` / `table.cyr` / `where.cyr`). `cyrius lint` is 0-warn.
- **`dist/` regenerates byte-identically** apart from the version header.

### Changed — stdlib snapshot re-synced (`cyrius lib sync --full`)

**108 → 109 `.cyr` files** — 37 changed, 1 added (`hashseed.cyr`). The only folded
module patra actually calls moved **sakshi 2.4.11 → 2.4.12** (a
`if (_sk_span_depth < 0)` lower-bound guard in `sakshi_span_enter`, which
otherwise wrote 24 bytes *before* `_sk_span_stack`). Inert for patra: the fold's
entire sakshi surface is one `sakshi_error` in `src/file.cyr`.

### Performance — dead-code elimination now removes bytes (−90,112 B, −29.8 %)

Landed upstream at **cyrius 6.5.72**, inside this cut's span. Measured here on
`programs/demo.cyr` under 6.6.0, both builds from the same tree:

| Build | Size | Compiler note |
|---|---:|---|
| `cyrius build` | **302,856 B** | `428 unreachable fns (92506 bytes — set CYRIUS_DCE=1 to eliminate)` |
| `CYRIUS_DCE=1 cyrius build` | **212,744 B** | `92506 bytes of dead code eliminated` |

**−90,112 B (−29.75 %)**, and the eliminated binary runs correctly (demo, all 8
fuzz harnesses, both integration suites and the benchmark harness are built with
`CYRIUS_DCE=1`). The 2,394 B between the compiler's 92,506 and the observed
90,112 is section/page alignment, not unstripped code.

ADR-0001 asked to be re-filed "if a future cyrius actually shrinks the output".
One has, so it is now marked **Superseded** rather than annotated a sixth time.
⚠ **Attribution caveat, stated because the ADR's own history is a chain of
confident wrong readings**: the 6.5.72 attribution comes from the upstream
CHANGELOG, not from a local A/B. Every `cyrius` entry point on the verification
host dispatches to the installed `cycc` regardless of the manifest pin — pinning
a scratch manifest to 6.5.36 still compiled with 6.6.0 and said so
(`pins 6.5.36 but cycc is 6.6.0 — toolchain drift`) — so an old-vs-new
measurement could not be taken here.

### Fixed — documentation asserting things that are measurably false

None of these are new to this cut; all were found by auditing it.

- **`README.md` and `docs/development/state.md` both claimed `dist/patra.deps`
  does not list `sakshi` ("it never did").** It does, and it has since v1.13.2:
  the sidecar emits **12** leaves and `sakshi` is one of them. The claim was
  load-bearing — it was the premise of the clean-room-build argument for why
  consumers need not declare it.
- **`cyrius.cyml` claimed patra uses "two sakshi symbols".** One, since v1.13.10
  removed the `sakshi_set_level` call from `patra_init`; `src/lib.cyr:150` already
  said so. The remaining `sakshi_set_level` / `sakshi_get_level` calls are
  test-only, exercising that fix.
- **`CLAUDE.md` omitted `src/pcache.cyr`** from both the architecture block and
  the include order — **since v1.12.0, when the module landed: 25 shipped
  releases** — and a reader following that include order would have produced a
  broken bundle. Its "sakshi is the only external dep" line
  has been false since v1.13.0 (zero `[deps.*]` blocks), and its SQL-subset
  contract omitted `TEXT`, `ORDER BY` and `LIMIT`, all of which ship.
- **`.gitignore` described `/lib` as a "Stdlib symlink".** It is a real
  109-file snapshot directory. The distinction became load-bearing at cyrius
  6.5.37, whose write-through guard protects only repos pinned ≥ 6.5.37 — patra
  was at 6.5.36, so a genuine symlink would have been in the unprotected set.
  `/patra` is now ignored too: since cyrius 6.5.49/6.5.51 a bare `cyrius build`
  reads `[build] entry` and drops the `[build] output` binary at the repo root —
  **302,592 B** measured under 6.6.0 (93,696 B with `CYRIUS_DCE=1`).

### Fixed — the CI sidecar gate had the same unanchored-scan defect it guards against

Caught by the gate false-failing during this cut: it derived the declared leaf
count by `sed`-ing from `[deps]` to the next line starting with `[` — which is
**EOF** in this manifest, since `stdlib = [` is not at column 0 — and then
grepping a quoted-token pattern over the entire tail. Any double-quote character in the
comment block below therefore fed that scan — the token it actually matched was
the empty `""` inside a triple quote written in prose, counting as a 13th
declared leaf against 12 emitted, and a plain `"word"` does the same. Now it
reads only the `stdlib = ` line.

That is precisely the shape of the `distlib` bug the gate was written to catch:
an unanchored scan matching comment prose. Mutation-verified both ways — a
quoted word in the comment tail moves the old form 12 → 13 and leaves the
hardened form at 12; removing a real leaf from `stdlib` still moves it 12 → 11,
so the gate has not been made vacuous. `cyrius.cyml` gains a third rule saying
so, and the comment that tripped it was rewritten.

### Closed — `2026-08-18-cyrius-distlib-named-deps-unanchored-scan`

`cyrius distlib`'s `_distlib_named_deps` scanned the manifest for the literal
`[deps.` with no line anchoring, so a bracketed deps header in **comment prose**
registered as a named dep and deleted a real leaf from the sidecar — patra
shipped 11 leaves against 12, missing `sakshi`, from ≤ 1.12.11 through 1.13.1.

**Fixed upstream in cyrius 6.5.28 (2026-08-18)** — the *same day* patra filed
it; the upstream filing landed at 12:24 and the parser fix 14 minutes later.
patra's pin reached 6.5.29 at v1.13.9, so the issue has been stale for **three
shipped cuts** (1.13.9 / 1.13.10 / 1.13.11), each of which bumped the pin without
re-triaging it.

Mutation-verified here under 6.6.0 rather than taken from the upstream CHANGELOG
— the manifest's own two-rule block exists because this was misdiagnosed once
already. Re-introducing the bracketed literal in three comment shapes
(mid-line, comment-begins-with-header, indented) each still emits **12** leaves
with `sakshi` present; a *real* `[deps.sakshi]` header emits **11** without it,
which is correct behaviour and proves the probe discriminates.

The backtick convention in `cyrius.cyml` and the v1.13.7 CI leaf-count gate both
**stay**, with their rationale rewritten from "the tool has this defect" to
"defence in depth". patra's gate asserts **equality** between emitted and
declared leaves; upstream's regression gate is three source axes over the parser
plus a `>= 12` floor on patra's own sidecar that only runs when `~/Repos/patra`
is checked out on the machine. A floor cannot catch declaring 13 and emitting
12 — which is exactly what happened during this cut.

### Verification

`1064 / 1064` assertions · `8 / 8` fuzz harnesses · 40 benchmarks, no regression
(`order_by_200` 43.4 µs vs 45.1 µs at v1.13.9, `delete_50` 127.5 vs 132.7 µs,
`read_scan_4t_par` 141.1 vs 143 µs, `insert_1k` 21.7 µs) · libro **15/15** ·
vidya **19/19** · `dist/` in sync, sidecar 12 leaves == 12 declared.

⚠ **Both cross-builds succeed but neither is warning-free**, contrary to the
claim archived with the 2026-06-18 agnos ABI issue. `--aarch64` emits
`lib/io.cyr:442:31: raw syscall 32 is x86_64 dup` (a false positive — the call
sits inside `#ifdef CYRIUS_ARCH_AARCH64`, where 32 *is* `flock`), and `--agnos`
emits `undefined function '_agnos_getenv'` (defined in `lib/args_agnos.cyr`,
which is not pulled into the closure). Both originate in the cyrius stdlib, not
in patra, and neither is gated by patra's CI, which does not cross-build.

## [1.13.11] - 2026-08-30 — page-cache pool is built before the cache is armed

Closes [`docs/development/issues/archive/2026-08-30-pcache-publish-before-fill.md`](docs/development/issues/archive/2026-08-30-pcache-publish-before-fill.md),
found by a samay v1.0.4 concurrency audit that was scanning the vendored
`cyrius/lib/*.cyr` for a lazy-init pattern it had just hit in `chrono`.

### Fixed — `_pc_alloc` published `_pc_keys` before filling it

`_pc_alloc` guarded on `_pc_keys` and then assigned that same global on its
**first** statement, before allocating `_pc_bufs` and before filling either
table:

```
if (_pc_keys != 0) { return 0; }
_pc_keys = alloc(PC_CAP * 8);      # published
_pc_bufs = alloc(PC_CAP * 8);      # still 0 for anyone who just skipped the guard
while (i < PC_CAP) { ... }         # slots filled only now
```

It also ran **outside** `_pc_mtx`. So two concurrent `patra_cache_enable(1)`
calls could interleave as: thread A publishes `_pc_keys` and starts filling;
thread B sees `_pc_keys != 0`, skips the init, takes the mutex, and sets
`_pc_on = 1` — arming every cache entry point over a pool that is not built.
`_pc_put`'s `load64(_pc_bufs + slot * 8)` then reads through a null base.

Two changes, both in `src/pcache.cyr`:

- **The pool allocation now happens under `_pc_mtx`**, so two enables cannot
  observe each other's partial state.
- **`_pc_alloc` builds into locals and publishes `_pc_keys` last**, after
  `_pc_bufs`. `_pc_keys` is the global its own guard tests, so it has to be the
  last thing to become visible. This keeps the function correct even called
  standalone, which matters on the agnos build where `mutex_lock` is a no-op.

The `DESIGN` note's LOCK-ORDER paragraph is updated: the cache still allocates
nothing at **runtime** and still never nests with the freelist mutex, but the
one-time pool allocation now nests `_pc_mtx` → the bump allocator's spinlock.
That is safe — nothing takes those two in the opposite order, because the
allocator never calls into patra.

**Reproduction: not achieved.** ~1,600 runs across four harness shapes
(simultaneous barrier release, dedicated observer thread, and staggered arrival
at 50/200/800/3000 spin iterations) produced **zero** occurrences on the
pre-fix source. The detector itself was validated against hand-built
armed-but-unbuilt states and fires correctly on both, so the null result is
meaningful rather than a broken instrument. The likeliest explanation is that
threads released together both observe `_pc_keys == 0` and both run a full
`_pc_alloc`, so neither sees a partial pool; the dangerous interleaving needs
one thread to arrive strictly inside the other's fill loop. **The defect is
real by inspection and the fix costs nothing — but it is not demonstrated, and
the severity should be read accordingly.**

Reaching it at all requires calling `patra_cache_enable(1)` from two threads at
once, which the API's own doc comment already tells callers not to do ("call
once at startup before spawning worker threads"). `_pc_alloc` has exactly one
caller, so it is *not* lazy with respect to first cache use — an earlier draft
of the issue claimed otherwise and was wrong.

### Added
Three assertions in `test_pcache` pinning the invariant that an armed cache has
a fully-built pool — both tables non-null and every one of the 1024 slot
buffers allocated (1064 assertions, was 1061).

### Changed — toolchain pinned to cyrius 6.5.36
`[package].cyrius` was **6.5.33** against a 6.5.36 toolchain, which warned on
every build. Re-pinned and `lib/` re-synced (gitignored, so no tracked churn);
1064 assertions green after.

## [1.13.10] - 2026-08-21 — `patra_init` stops clobbering the host's log level

Closes the consumer request filed by **Agnostic** on 2026-08-21.

### Fixed

- **`patra_init` no longer calls `sakshi_set_level(SK_WARN)`.** That call is
  process-global, so any host which had configured its own level lost it the
  moment it opened a database — silently, with nothing logged to say so.

  Agnostic hit it during its M4 persistence work: adding a `patra_open` to
  start-up made **every `SK_INFO` line in the server disappear**, including
  `listening`, which is how an operator knows the process came up. Nothing
  failed; the log simply went quiet from INFO down. It took a live debugging
  session to trace, because "the server serves fine but stopped logging" does
  not point at the database.

  It is not the first consumer to hit it. AgnosAI evaluated patra, chose
  `lib/io.cyr` for unrelated format reasons, and left a warning in a downstream
  comment for the next reader — a note doing work that belonged here.

  ⚠ **The call was suppressing nothing of ours.** patra's entire sakshi surface
  is a single `sakshi_error` in `src/file.cyr`, and ERROR passes at WARN
  regardless. Global cost, no local benefit — so removing it changes nothing
  about patra's own output and simply stops the side effect.

  If patra ever grows chatty, the control belongs to patra: an internal level or
  a `patra_set_log_level` a host opts into, never the host's global one. The
  comment left at the call site says so.

  **Regression-guarded.** `tests/tcyr/patra.tcyr` → `init/log-level` sets a level,
  calls `patra_init`, and asserts it is unchanged — at both a verbose and a quiet
  level. Mutation-verified: restoring the line fails both assertions
  (`got 2, expected 4` / `got 2, expected 1`).

  **No API change, no behaviour change for any correct consumer.** A host that
  happened to rely on patra quieting its logs will now see its own configured
  level honoured, which is what it asked for.

### Changed

- **Cyrius toolchain pin 6.5.29 → 6.5.33.** Source-change-free, and unlike the
  6.5.29 bump it reformatted **nothing** — all 12 `src/` files pass `fmt --check`
  and `lint` unchanged, and `dist/patra.cyr` differs from 1.13.9 only by the
  version header and the log-level fix above. `lib/` re-synced with
  `lib sync --full` (it is gitignored, so that is a local snapshot refresh, not a
  tracked change). Full suite green on the new pin: **1061 tests, 8 fuzz**.

## [1.13.9] - 2026-08-20 — ORDER BY stops being quadratic; DELETE stops leaking pages

Closes **both** findings in sit's 2026-08-19 report.

### Fixed

- **`ORDER BY` is now O(N log N).** `_sort_result_multi` was an insertion sort
  that memcpy'd a whole result row per shift, so ordering cost O(N² × rowsize)
  *bytes moved* — not O(N²) swaps. Now a stable bottom-up merge sort over an
  **index permutation**, applied in place afterwards, so each row moves at most
  twice regardless of N. Measured on a two-`STR` schema with scrambled keys:

  | rows | plain scan | ORDER BY before | ORDER BY after | speedup |
  |---:|---:|---:|---:|---:|
  | 250 | 1,028 µs | 14,377 µs | 1,612 µs | 8.9× |
  | 500 | 1,988 µs | 56,508 µs | 3,330 µs | 17× |
  | 1,000 | 3,617 µs | 213,066 µs | 6,277 µs | 34× |
  | 2,000 | 7,188 µs | 831,005 µs | **12,792 µs** | **65×** |

  Per doubling it now costs ~2.0×, matching the unordered scan's 1.96×; it was
  3.9×. Overhead over the scan that produces the rows fell from **112× to 1.8×**
  at 2,000 rows. Stability is preserved (`<= 0` keeps equal rows in input
  order), which multi-column `ORDER BY` depends on.

  ⚠ **Small results regressed first, and that is fixed too.** Pure merge sort
  measured **+22% on `order_by_200`** (44.958 → 54.642 µs) because insertion
  sort is O(N) on near-sorted input and that benchmark is near-sorted — the
  quadratic only bites on scrambled data. Insertion-sorted base runs of 32 are
  merged from there, the standard hybrid, returning `order_by_200` to
  **45.135 µs — parity** — with the 65× intact. That base sort moves 8-byte
  indices, never rows.

- **`DELETE` now returns emptied data pages to the free list.** A page that lost
  its last row was written back with `DP_NROWS = 0` and left in the chain
  forever, so a table's file grew with the number of rows **ever inserted**
  rather than the number live.

  The free list itself already existed and worked — `page_alloc` pops from it,
  `page_free` pushes, and `bytes.cyr` / `btree.cyr` both use it. Only the
  row-delete path never did. `tbl_delete` now unlinks an emptied page and frees
  it, and the next insert reuses it.

  | workload (200 live rows, 8,000 inserts total) | before | after | reduction |
  |---|---:|---:|---:|
  | 40 × (insert 200 → `DELETE FROM t`) | 4,604 KB | **124 KB** | **37×** |
  | 40 × (targeted `DELETE … WHERE` + re-insert) | 5,516 KB | **952 KB** | 5.8× |

  Workload A is now at the floor: **0.62 KB per *live* row**, against the
  never-deleted baseline's 0.576. Growth is bounded by live rows, not by total
  inserts. Workload B improves less because a single-row delete rarely empties a
  whole page and its **B-tree index pages churn separately** — that half is the
  remaining work and stays on the roadmap.

  The **root** page is deliberately kept even when empty: `TBL_ROOT == 0` means
  "this table has no data page at all", which `tbl_create` refuses to register
  and the insert path treats as corrupt. A table that churns N pages reclaims
  N−1.

  Benchmarks show no cost: `delete_50` 135.739 → 132.670 µs, `insert_1k`
  22.866 → 21.054 µs.

### Changed

- Toolchain pin `6.5.27` → `6.5.29`. The newer formatter reindents continuation
  lines in `btree.cyr` / `table.cyr` / `where.cyr` — whitespace only,
  `git diff -w` empty.

1059 tests, 8/8 fuzz, lint clean, benchmarks at parity or better.

## [1.13.8] - 2026-08-18 — a WAL now belongs to a database, and WHERE stops lying about types

Closes the 1.13.x repair arc. 1059 tests (was 1043, +16), 8/8 fuzz, libro 15/15,
vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean.

### Security

- **A WAL was not bound to the database it protected.** Its salts authenticate
  its records against **its own header**, not against any database, so
  `wal_recover` replayed an orphaned `.wal` into whatever file later occupied
  that path. Reproduced: database A accumulates 30 rows and is closed with a
  transaction open, leaving `A.patra.wal`; `A.patra` is then deleted and
  recreated — the shape of restoring a backup over a database that had crashed.
  Opening the fresh file gave it **30 rows that were never inserted into it**,
  overwriting the one row that was.

  Found by `fuzz/fuzz_stmtseq.fcyr`, the statement-sequence harness added in
  1.13.7 *because* the audit's own "what the gates did not catch" section
  identified sequence coverage as the gap. The 16-dimension audit had missed it.

  **Fix.** The header carries a random `HDR_DBID` in its reserved region,
  assigned on first open under the same exclusive lock recovery already takes.
  `patra_hdr_init` zeroes the page, so every pre-existing file reads 0 and is
  migrated on next open — no format break, `PATRA_VER` stays 1. The WAL header
  carries the owning id at offset 24, widening `WAL_HDR_SZ` 24 → 32 and moving
  the record offset: **WAL format v3 → v4**. Recovery refuses a v4 WAL whose id
  does not match.

  **v2/v3 WALs carry no id and cannot be bound**, so they are replayed
  **best-effort**: every record must name a page that exists in this database.
  That is a sanity check, not proof of ownership — but refusing them outright
  would drop undo for a database that genuinely crashed under an older binary,
  leaving its half-written pages in place, which is its own corruption. Chosen
  deliberately over the stricter alternative.

  Verified both directions: the foreign WAL is no longer replayed (30 → 1), and
  a database's **own** abandoned-transaction WAL is still replayed and the
  transaction still undone.

### Fixed

- **A WHERE type mismatch evaluated to false instead of erroring**, so
  `intcol != 'str'` excluded every row where it should have matched them all —
  a confidently wrong empty answer rather than a diagnostic. `where_eval`
  compares per row and has no error channel, so conditions are now type-checked
  against the schema **once per statement, before any row is touched**, across
  all three exec paths (`_patra_query_exec`, `tbl_update`, `tbl_delete`).
  Mismatches return `PATRA_ERR_TYPE`, matching what v1.13.2 already did for
  `UPDATE SET`. Consistent with patra's no-coercion design.

  Scoped deliberately to genuine INT/STR mismatches. **BYTES/TEXT columns in a
  WHERE are left alone** — their documented and tested contract is that they
  match nothing, and turning that into an error is a separate contract change,
  not a type mismatch. An earlier revision of this change made it an error and
  broke `bytes where no match`; that was over-reach and was scoped back.

### Added

- `fuzz_stmtseq` gains the foreign-WAL invariant (exit 71–73), so the defect it
  found stays fixed, plus a check that every database is assigned a non-zero
  identity.

## [1.13.7] - 2026-08-18 — gates, so this class cannot recur (and one of them immediately found a new bug)

**The gates batch of the 1.13.x arc.** The audit's central finding was that all
26 defects lived in a tree where every gate passed, so fixes without gates only
reset the clock. 1043 tests (was 976, +67), **8 fuzz harnesses** (was 7),
libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean.

### Added

- **`fuzz/fuzz_stmtseq.fcyr` — statement-SEQUENCE invariants.** Every other
  harness fuzzes a single input: SQL text, file bytes, a WAL image. None drove
  the API through *orders* of operations, which is precisely why the transaction
  lock span (S0-4) and the unlogged header page (S1-2) were invisible — both
  need a sequence to observe. It walks transaction / mutation / read orderings
  and asserts, after each: rows and `TBL_NROWS` agree, an indexed lookup and a
  page-chain scan return the same rows, the exclusive lock is held for a
  transaction's whole span, redundant `commit`/`rollback` are inert, and a
  reopen after an abandoned transaction leaves a consistent file.

  Verified to catch what it was written for: removing the header WAL logging
  exits 13, removing the transaction-lock fix exits 32.

  **It also found a defect the 16-dimension audit did not** — see below.

- **Row-geometry property test.** Sweeps every column count 1..32 for INT and
  1..20 for STR, asserting `CREATE TABLE` accepts a schema exactly when its row
  fits a data page, and that anything accepted also survives a real `INSERT`.
  The 16-STR case — a legal column count and an impossible 4096-byte row —
  shipped as a silent page-buffer overflow until v1.13.2 because nothing swept
  the space rather than sampling it.

- **Four CI gates, each verified to fail when it should.** A gate nobody has
  watched fail is not a gate; libro's format check sat green over five
  unformatted files for exactly that reason.

  | Gate | Catches |
  |---|---|
  | Format check (per-file loop) | patra had **no format gate at all**; `src/lib.cyr` had drifted |
  | Test count vs `state.md` | the documented count disagreeing with the suite (CHANGELOG once said 894 against 893) |
  | `dist/` in sync + sidecar leaf count | a stale bundle, and an under-declared sidecar — `dist/patra.deps` shipped 11 leaves against 12 declared from ≤1.12.11 through 1.13.1 |
  | Version consistency | CHANGELOG **top** entry, README `[deps.patra]` tag, and `dist/` header all matching `VERSION` |

  The format gate is deliberately a per-file loop, never `cyrfmt --check src/*.cyr`
  — cyrfmt reads only `argv[1]` and silently ignores the rest, so the glob form
  exits 0 no matter what follows. The version check now compares the CHANGELOG's
  *top* entry rather than grepping for the string anywhere, which previously
  passed on any historical mention. The README tag check exists because that one
  value has drifted four separate times, caught by an audit every time and by CI
  never.

### Security

- **A WAL is not bound to the database it belongs to.** Found by the new
  sequence harness, hours after the audit that missed it. The salts authenticate
  a WAL's records against **its own header**, not against any database, so
  `wal_recover` replays an orphaned `.wal` into whatever file later occupies that
  path. Reproduced: a fresh database that should hold 1 row holds **30**,
  resurrected from a previous database's abandoned transaction. The realistic
  shape is restoring a backup over a database that had crashed.

  **Not fixed in this release.** The fix is a format change — a database id in
  the header's reserved 40..63 region, carried in the WAL header, widening
  `WAL_HDR_SZ` 24 → 32 and moving the record offset (v3 → v4) — and it carries a
  genuine compatibility decision: a v2/v3 WAL has no id and cannot be bound, so
  refusing it drops crash recovery for databases that crashed under an older
  binary while accepting it leaves the hole open for exactly those files. That is
  a maintainer call, not a mechanical fix, and rushing it into a batch about
  gates would have been the wrong instinct. Tracked as **1.13.8** with the
  reproduction; recorded as S1-8 in the audit report.

### Changed

- **`src/lib.cyr` reformatted** — the pre-existing drift carried unbundled since
  1.13.2, landed as its own change and proven binary-identical (same DCE hash,
  `git diff -w` empty) so it can never be confused with a functional diff. This
  is what the new format gate would have caught years earlier.

### Notes

- The multi-process invariants are probed from a **second open file
  description**, not a forked child. For `flock` that is exact — locks contend
  between open file descriptions exactly as they do between processes — and it
  keeps the harness single-binary and deterministic. It does **not** cover
  cross-process page-cache coherence, which still has no automated gate.
- `cyrfmt`'s scope is indentation, not signature spacing: `fn f(x):i64   {` is
  left untouched. Worth knowing before trusting the format gate to catch a style
  question it does not govern.

## [1.13.6] - 2026-08-18 — silent wrong answers

**S2 batch of the 1.13.x repair arc**
([audit](docs/audit/2026-08-18/security-review.md) S2-1 … S2-8, S0-6). Nothing
here crashes or corrupts memory; each item made patra confidently return the
wrong answer. 976 tests (was 951, +25), 7/7 fuzz, libro 15/15, vidya 19/19,
benchmarks unchanged, lint 0-warn, vet/deny clean.

### Fixed

- **Index mutations could not reach duplicate keys on the far side of a leaf
  split.** A split takes `sep = tk[32]` and pushes it up unchanged, so when a
  run of equal keys spans the boundary, entries equal to `sep` stay in the LEFT
  leaf while `_bt_find_leaf`'s strict `key < keys[i]` descent routes the key
  RIGHT.

  **Reads were never affected** — `_bt_rwalk` visits every child that can hold
  the key, which is why this survived so long — but `btree_remove_ref` and
  `btree_update_ref` used the single-path descent and silently touched nothing.
  Measured before the fix: 100 refs under one key, `btree_remove_ref` returned 0
  and all 100 refs stayed live. A `DELETE` or `UPDATE` of a duplicate key left a
  stale index entry behind, and (since 1.13.5) the ref repointing was skipped
  too. Both mutators now share `_bt_mut_walk`, whose descent mirrors `_bt_rwalk`
  exactly — so reads and mutations finally agree on which leaves can hold a key.

- **The index range planner covered only ±2^62.** `_idx_plan` seeded its bounds
  at `±(1 << 62)`, so every indexed key outside ±4611686018427387904 was
  silently dropped and an indexed range query disagreed with a plain scan of the
  same predicate. Now the full i64 domain, with saturating boundary arithmetic
  so `> i64max` and `< i64min` do not wrap into a spuriously wide range.
  Measured: a `WHERE id > 4` over keys `{5, 2^62+1, i64max}` returned **1 of 3**
  rows before, 3 after.

- **The tokenizer truncated at `MAX_TOKENS` and said nothing.** A long statement
  lost its tail — and a truncated `UPDATE` keeps its SET list while losing its
  `WHERE`, updating every row instead of one. Compounding it, an unterminated
  string literal was accepted as complete and a dangling trailing `AND`/`OR` was
  ignored, so `WHERE a = 1 AND` parsed as `WHERE a = 1`. Every one of those
  turned a truncated statement into a *valid-looking narrower* one rather than a
  syntax error. All three now report, via a **per-thread** lexer error flag
  (`TLS_LEXERR` — readers parse concurrently since v1.12.0, so a global would
  cross-contaminate parses).

  The truncation check also replaced a `break` inside a `while` loop containing
  `var` declarations — a pattern this toolchain does not reliably compile, and
  one CLAUDE.md forbids outright.

- **`_pt_atoi` wrapped modulo 2^64**, so an out-of-range integer literal aliased
  onto a different value and was stored or matched as that value. It now
  reports. Note `sql_parse` gates the error flag on **both** sides of the parser
  dispatch: the tokenizer's failures are known before parsing, but an
  out-of-range literal is only discovered when `_pt_atoi` converts it, which
  happens inside the parser.

- **`_bt_find_leaf` returned an internal node on both failure paths** (depth cap
  reached, and unreadable child — the latter returning `root`, itself internal
  in any tree deeper than one level). Its comment called this harmless because
  "the caller's key-match logic will find nothing", but the caller is
  `btree_insert`, which writes LEAF structure into whatever it gets back. Both
  paths now return 0, which is never a valid page, and `btree_insert` verifies
  `BT_LEAF` before mutating.

- **An over-long STR was truncated to 255 bytes in silence**, so two distinct
  values became identical on disk. `INSERT` and `UPDATE` now return
  `PATRA_ERR_ROWSZ`; 255 bytes remains the documented maximum and is unaffected.

### Changed

- **`test_insert_value_count_bounded` now expects `PATRA_ERR_SYNTAX`** where it
  expected `PATRA_ERR_COLCOUNT`. A 200-value INSERT is ~405 tokens, far past the
  128-token budget, so it is now rejected as untokenizable *before* the value
  count is examined. The old `COLCOUNT` was the right rejection for the wrong
  reason — reached only because the statement had already been quietly cut to
  127 tokens. A second case covers the genuine column cap with a 40-value insert
  that fits the token budget.

### Deferred

- **A WHERE type mismatch still evaluates to false rather than erroring**
  (`where.cyr`), so `intcol != 'str'` excludes every row where it should match
  them all. Unlike the items above, this is a **contract decision** — patra
  deliberately does no type coercion, and v1.13.2 made `UPDATE SET` reject
  mismatches outright, so the consistent move is for WHERE to reject too. But
  `where_eval` is called per-row deep inside the scan loop and has no error
  channel; doing it properly means validating conditions against the schema once
  per statement, across three exec paths. Deliberately not rushed into this
  batch.

## [1.13.5] - 2026-08-18 — the .patra file is untrusted input, and the index was lying about where rows live

**S1 malformed-file hardening**
([audit](docs/audit/2026-08-18/security-review.md) S1-5 … S1-7, S0-5, S3), plus
**S2-4 pulled forward from 1.13.6** — it turned out the bounds checks could not
land without it. 951 tests (was 935, +16), 7/7 fuzz, libro 15/15, vidya 19/19,
benchmarks unchanged, lint 0-warn, vet/deny clean.

### Security

- **`BT_NKEYS` was trusted from disk on every mutation path.** Four of ten reads
  were unclamped — `btree_insert`, `_bt_push_up`, `btree_remove_ref` and
  `_bt_leaf_compact` — while every *reader* clamped. A page claiming
  `BT_NKEYS = 1000` was used as a loop bound while filling `_pt_alloc(520)`
  scratch arrays sized for 65 slots: roughly 8 KB written into a 520-byte
  freelist block, straight through neighbouring freelist headers. All ten reads
  now clamp (`_bt_leaf_ins`/`_bt_int_ins` included — they re-read the field
  themselves rather than trusting the caller's check).

- **B-tree row refs were dereferenced without bounds checks.** Both halves of a
  ref come off a leaf page, so both are attacker-controllable. `page_read_checked`
  exists precisely for this and was used at **zero** of the three ref sites; the
  slot half was multiplied into a 4 KB buffer with no cap at all. A ref of
  `0x000000010000FFFF` addressed ~16 MB past the page buffer, was read by
  `where_eval`, and on a match was `memcpy`'d into the caller's result set — an
  out-of-bounds read and a direct heap-memory disclosure. New `_bt_row_ptr`
  validates the slot against a clamped `DP_NROWS`, and all three sites now use
  `page_read_checked` and honour its return.

- **`json_build_lens` ignored its `max` argument** — the parameter appeared only
  in the signature. `jsonl_append_obj_lens` allocated exactly 4096 bytes and
  relied on it. `_json_escape` was no better: its `cap = slen * 6 + 8` was
  derived from the **source** length, so the guard could never fire and bounded
  nothing about the destination. Both now take and honour a destination
  capacity, returning -1 rather than overrunning, and the caller emits nothing
  instead of a truncated line that would corrupt the JSONL stream for every
  later reader.

- **The result buffer was sized from `TBL_NROWS` and filled from `DP_NROWS`,
  with nothing reconciling them.** `tbl_scan_where` now takes the buffer's row
  capacity and stops at it, per-page `DP_NROWS` is clamped to what a page can
  physically hold (`_dp_nrows_clamped`), and the size multiply is guarded before
  it can wrap i64 negative — a negative total previously made `_pt_alloc` hand
  back a tiny block while `memset` silently no-oped. `tbl_scan` got the same
  capacity bound despite having no callers in-tree; an unbounded `memcpy` driven
  by an on-disk count is not worth leaving for a future caller.

- **`page_alloc` could return 0, and none of its ten call sites checked.**
  Rather than plumb an error through ten signatures, both failure modes are
  handled at the source: a corrupt `HDR_FREEHEAD` (now bounds-checked like any
  other on-disk pointer) drops the free list and extends the file instead of
  failing, and a failed extend write undoes the `HDR_PGCOUNT` bump. The two
  sites that would corrupt a table if handed a 0 — `tbl_create`'s schema and
  data pages, and `tbl_insert`'s fresh page — check explicitly.

### Fixed

- **`DELETE` left the index pointing at slots the rows had moved out of** (S2-4,
  scheduled for 1.13.6 and pulled forward). `tbl_delete` compacts a page by
  shifting survivors into lower slots, but a B-tree value is a `(page, slot)`
  pair and only the *deleted* rows' refs were invalidated. Every survivor that
  moved kept an entry naming its old slot.

  **This is why it had to ship here:** bounding the slot against `DP_NROWS`
  immediately broke `SELECT * FROM t1 WHERE id = 2` after a delete — the index
  had been silently depending on reading *past* `DP_NROWS`, where the
  pre-compaction bytes happened to still be sitting. The bounds check and this
  fix are the same change; landing either alone leaves the database wrong.

  New `btree_update_ref` repoints the entry in place. Deliberately not
  remove-then-insert: an in-place rewrite touches no structure, cannot split,
  and cannot change the root — which matters because `_exec_delete` never writes
  the schema page back, so a new root would be lost. Removing the repointing
  fails 7 assertions across two tests.

### Changed

- Long clamp comments rewrapped to stay inside the 120-column lint limit; the
  first version of this change shipped 6 lint warnings, and patra's CI treats
  lint as a hard gate.

## [1.13.4] - 2026-08-18 — the write-ahead log was not write-ahead

**S1 durability batch of the 1.13.x repair arc**
([audit](docs/audit/2026-08-18/security-review.md) S1-1 … S1-4). Four defects
that composed into one hole: a log that wasn't ordered ahead of the pages it
protected, a header page outside the log entirely, a cap that made large
transactions unrollback-able, and recovery that ran with no lock. 935 tests
(was 925, +10), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged,
lint 0-warn, vet/deny clean.

### Security

- **Before-images were never synced, so the log did not lead the writes it
  protected.** `wal_log_page` wrote the record with a plain `sys_write`; the only
  `fdatasync` of the WAL fd was in `wal_commit`, after the whole transaction.
  Meanwhile every statement ends in `patra_hdr_write`, which `fdatasync`s the
  **database** fd — forcing modified pages to stable storage while their
  before-images sat in the page cache. A crash in that window left modified pages
  on disk with no recoverable before-image.

  The record is now `fdatasync`ed before `wal_log_page` returns, and
  `page_write` **refuses to modify a page whose before-image could not be made
  durable**. Cost is bounded — at most one sync per distinct page per
  transaction, and only while a transaction is open (`_wal_fd < 0` outside one),
  which is why the benchmarks are unchanged.

- **The database header was never WAL-logged, so header mutations survived their
  own rollback.** Pages 1..N route through `page_write` → `wal_log_page`, but the
  4096-byte header at offset 0 is written directly by `patra_hdr_write`, which
  every statement reaches via `_db_hdr_commit` — including statements inside a
  transaction. `wal_rollback` restored page contents and nothing restored the
  header; `patra_rollback` then re-read that mutated header from disk.

  Concretely: `BEGIN; DELETE …; ROLLBACK;` restored the rows but left
  `TBL_NROWS` at its decremented value — the table's row count and its actual
  rows disagreed from then on. That divergence is also the feedstock for the
  S0-5 result-buffer defect, since `_patra_query_exec` sizes its buffer from
  `TBL_NROWS` and fills it from `DP_NROWS`.

  The header now gets a WAL record of its own. It is not part of the page
  numbering — page N lives at `PAGE_SIZE + N*PAGE_SIZE`, so offset 0 has no page
  number — hence a sentinel key (`WAL_HDR_PAGE = -1`) and `_wal_rec_offset` to
  map it back. **WAL format v2 → v3**; v2 files contain no header record and
  replay correctly under v3 logic, so they are still accepted on recovery
  (`WAL_VER_MIN`). A v3 WAL is refused by an older binary rather than
  mis-replayed.

- **A transaction touching more than 64 pages was silently unrollback-able.**
  `wal_log_page` stopped at a fixed `WAL_MAX_PAGES` cap, set a flag, returned
  success, and let `page_write` modify the page anyway. `patra_commit` reported
  `PATRA_ERR_FULL`; **`patra_rollback` did not check at all** — it restored the
  first 64 pages, left the rest modified, and returned success.

  The dedup list now **grows** instead of capping, so the situation does not
  arise. Refusing the write was tried first and is not viable: callers ignore
  `page_write`'s return, and a failed `page_alloc` write leaves a garbage page
  whose `DP_NEXT` sends `tbl_insert`'s tail-walk into an infinite loop — the
  existing test suite hung on it. `_wal_overflow` now trips only if the growth
  allocation itself fails, and `wal_rollback` reports it so a partial restore can
  never be silently reported as success.

- **Recovery ran before any lock was taken.** `patra_open` called `wal_recover`
  unlocked, so opening a database while another process had a transaction in
  flight replayed that transaction's before-images and unlinked its WAL — its
  later `COMMIT` then returned `PATRA_OK` with the data gone and no WAL to
  recover from. Recovery now runs under `LOCK_EX`, taken **non-blocking**: if the
  lock is held, another handle owns the file and any in-flight WAL, so recovery
  is neither needed nor safe there. Blocking would self-deadlock a consumer that
  opens a second handle while holding a transaction on the first.

- **Replay seeks were unchecked.** `wal_rollback` and `wal_recover` both did
  `_pt_seek(...)` and then wrote regardless — on a failed seek the restore landed
  at whatever the current file offset happened to be. Both now stop replay
  instead.

### Changed

- **`test_wal_overflow` now asserts the opposite of what it used to.** It
  previously encoded the defect — a 400-row transaction overflowing the WAL and
  `patra_commit` returning `PATRA_ERR_FULL` — and asserted that as correct. It
  now asserts that the same transaction commits cleanly **and rolls back
  completely**, which is what the fix delivers.

### Fixed

- A regression test for the header defect initially passed against the *unfixed*
  code, and was rewritten. `SELECT COUNT(*)` walks the page chain and never reads
  `TBL_NROWS`, so it cannot observe the corruption; the test now asserts on
  `TBL_NROWS` in the header directly, and fails (`got 0, expected 20`) without
  the fix. Worth recording as a method note: a regression test that has not been
  watched to fail is not yet evidence of anything.

## [1.13.3] - 2026-08-18 — an explicit transaction held its lock for exactly one statement

**S0 batch 2 of the 1.13.x repair arc** ([audit](docs/audit/2026-08-18/security-review.md) S0-4).
925 tests (was 915, +10), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks
unchanged, lint 0-warn, vet/deny clean.

### Security

- **`BEGIN` … `COMMIT` provided no cross-process isolation past its first
  statement.** `patra_begin` took `LOCK_EX` and set `DB_TX`, but `DB_TX` was read
  **only** in `patra_begin` / `patra_commit` / `patra_rollback`. No `_exec_*` path
  and no query path consulted it, so the first statement inside the transaction
  ran its own unconditional `patra_unlock(fd)` — and because flock is
  non-counted, that released the transaction's lock outright.

  `_patra_query_exec` was worse in kind: its `patra_lock_sh` **downgraded** the
  exclusive lock to shared before releasing it, so a `SELECT` inside a
  transaction briefly published a shared lock other readers could join.

  Measured by probing from a second open file description (which contends
  exactly as a second process does):

  | point | before | after |
  |---|---|---|
  | after `patra_begin` | EXCLUSIVE | EXCLUSIVE |
  | after 1st `INSERT` in txn | **FREE** | EXCLUSIVE |
  | after `SELECT` in txn | **FREE** | EXCLUSIVE |
  | after `COMMIT` | FREE | FREE |

  From the first statement until commit, another process could take `LOCK_EX` and
  write the same file. A subsequent `patra_rollback` then restored before-images
  over that process's committed pages via raw `sys_write` — **silent
  cross-process data destruction**, on a feature the README advertises and libro
  re-exports (`patrastore_begin` / `_commit` / `_rollback`).

  **Fix**: statements now defer to the transaction. Two helpers, `_tx_unlock` and
  `_tx_lock_sh`, no-op while `DB_TX` is set, so `patra_commit` / `patra_rollback`
  own the lock end to end. Applied to **47 unlock sites and the one shared-lock
  site** across the eleven `_exec_*` paths, `_patra_query_exec`, and
  `_patra_insert_row_impl`. Auto-commit statements outside a transaction are
  unchanged, and the 13 `patra_lock_ex` sites are deliberately left alone —
  re-acquiring an exclusive lock already held is a harmless no-op, and leaving
  them keeps statements correct even if `DB_TX` bookkeeping were ever wrong.

  Closing a handle with a transaction still open is unchanged: `sys_close`
  releases the lock at the OS level and the WAL is left for the next open's
  recovery.

  > This defect was written down as an action in the **2026-04-21** audit (§3.5 —
  > "audit every call site of `patra_lock_ex` to confirm lock span covers all
  > `page_write` calls in the tx"). It was never dispositioned into P0/P1/P2 and,
  > on the evidence, never run. It is fixed now, and §3.5 is annotated closed.

### Changed

- **`cyrius.cyml` trimmed from 75 lines to 53.** A manifest is not a changelog.
  The narrative — the 1.12.11 retrospective, the four-level `agnosai -> bote ->
  libro -> patra -> sakshi` measurement, the kavach anecdote — already lives in
  `CHANGELOG [1.13.0]` and the roadmap. What stays is the two operative rules a
  maintainer needs to not break the build, stated once: never write a bracketed
  `deps.NAME` header inside a comment (distlib's unanchored scan eats the leaf),
  and never add a git dep for anything the stdlib folds. The warning itself no
  longer contains the literal it warns about.

## [1.13.2] - 2026-08-18 — three ways ordinary SQL corrupted memory, all reporting success

**S0 batch of the 1.13.x repair arc** ([audit](docs/audit/2026-08-18/security-review.md)).
Each of these was reachable through the public API with plain SQL on a healthy
database — no attacker, no corruption, no tampering — and **each returned
`PATRA_OK` while doing it.** All three were reproduced with standalone programs
before being fixed, and each ships with a regression test that fails without its
fix. 915 tests (was 893, +22), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks
within noise, lint 0-warn, vet/deny clean.

### Security

- **A row wider than a page overflowed the page buffer on its first insert.**
  `tbl_create` validated the column *count* against `MAX_COLS` (32) but never the
  resulting **row size**. With `COL_STR_SZ = 256` and a `PAGE_SIZE - DP_DATA`
  (4072-byte) data area, **16 STR columns is a legal column count and an
  impossible 4096-byte row**. `tbl_insert`'s append path is guarded, but when
  that guard fails control falls through to the *fresh-page* branch, which was
  not — `memcpy(buf + DP_DATA, row_data, 4096)` wrote 24 bytes past a 4096-byte
  page slab. Measured before the fix: `CREATE` returned `0` and the first
  `INSERT` returned `0`.

  Now rejected at `tbl_create` with `PATRA_ERR_ROWSZ` (an error code that had
  been declared since the beginning and never used), with the same bound
  repeated in `tbl_insert` as defence in depth rather than trusting the
  on-disk schema. A 15-column (3840-byte) table is unaffected.

- **Assigning a string to an INT column wrote 256 bytes into an 8-byte slot.**
  `tbl_update` guarded `COL_BYTES` and `COL_TEXT` but never checked a `COL_STR`
  value against a `COL_STR` *column*, so the dispatch chain's final `else` fell
  through to `row_write_str`, whose unconditional
  `memset(row + off, 0, COL_STR_SZ)` obliterated every column after the target.
  Measured on `(id INT, age INT, tag STR)` holding `(7, 42, 'keepme')`:
  `UPDATE t SET age = 'oops'` returned `0`, set `age` to `1936748399` — the
  ASCII bytes of `"oops"` — and destroyed `tag`. **A plain typo in consumer SQL.**

  SET value types are now validated against their columns and mismatches return
  `PATRA_ERR_TYPE`. The validation runs **up-front, before any row is touched**,
  so a bad pair anywhere in the SET list rejects the whole statement instead of
  leaving a partial update behind.

- **`UPDATE` accepted an unbounded SET list and overran the parse buffer.**
  `_parse_update` was the only parser without the bound its four siblings have
  (`_parse_create`, column-list `INSERT`, `INSERT … VALUES`, and the `SELECT`
  projection all cap and return `PATRA_ERR_COLCOUNT`). The `PR_ITEMS` region
  spans offsets 72–800, so it holds **15** 48-byte entries: entry 16 overran into
  the ORDER BY region and entry 20 landed at offset 1032 — **inside WHERE
  condition 0**, which `_parse_where` then overwrote, because it runs after the
  SET loop. The regression test demonstrates the consequence directly: before the
  fix, a row that a rejected `UPDATE` should not have touched could no longer be
  found by the following `SELECT`.

  Now capped at `MAX_SET_ITEMS = 15`. **Note this is deliberately not
  `MAX_COLS`** — 32 entries reach offset 1608, still past `PR_WHERE` (1024). The
  bound is the region's capacity, derived in a comment beside the layout enum so
  it cannot drift.

### Fixed

- `CHANGELOG` `[1.13.1]` claimed **894 tests** where the suite reported 893, and
  claimed "all ten `dist/` bundles regenerated" — `dist/` holds two files, one of
  which is a bundle. Its date now matches its own git tag (2026-08-17).
- **`dist/patra.deps` under-declared its dependencies.** It shipped 11 stdlib
  leaves against the 12 named in `[deps].stdlib`, omitting `sakshi` — while
  `dist/patra.cyr` calls `sakshi_error` and `sakshi_set_level` and defines
  neither, so a clean-room consumer resolving from the sidecar was short a leaf.

  Root cause is upstream, in `cyrius distlib`: `_distlib_named_deps`
  (`cbt/commands.cyr:2486`) scans the manifest for the literal `[deps.`
  **unanchored**, so it matches inside `#` comment prose and adds that name to
  the "this is a fold, not a stdlib leaf" exclude set. This file's own comments
  discussing that block are what deleted the leaf. Its neighbour
  `_distlib_enum_profiles` (`:2364`) is line-anchored on purpose and its comment
  already warned that this one is not.

  Worked around by backticking the prose (11 → 12 leaves, `dist/patra.cyr`
  byte-identical). The parser fix belongs upstream and is filed on the roadmap.
  The sidecar had been short since at least 1.12.11, unchanged across the
  `deps.sakshi` removal boundary — which is the proof the removal never caused it.

### Documentation

- **`docs/audit/2026-08-18/security-review.md`** — full 16-dimension audit of
  1.13.1. **26 distinct defects in a tree where every gate passes**; that is the
  report's central finding. It also records why the gates missed them: the
  fuzzers drive SQL text and file bytes but never *API sequences*, nothing tests
  a schema the DDL accepts but storage cannot hold, and every concurrency test
  runs threads in one process — where a shared fd makes `flock` a no-op.
- **`docs/development/roadmap.md`** rewritten around the 1.13.2–1.13.8 repair
  arc, and cleaned of stale items. Notably **"drop the statement mutex on the
  read path" had been listed as deferred for thirteen releases after shipping in
  v1.12.0** — `lib.cyr:1358` and `:2027` state the shipped behaviour 1,260 lines
  from `lib.cyr:97`, which still claimed the opposite.
- **ADR-0001 re-verified under cyrius 6.5.27** (three pin bumps overdue, per its
  own standing commitment): builds are size-identical at 290,376 bytes but no
  longer byte-identical — 79,391 differing bytes, matching the compiler's own
  "79,449 bytes NOPed" note. DCE genuinely NOP-fills and still does not strip, so
  the size-regression conclusion stands and the ADR is **not** superseded.

## [1.13.1] - 2026-08-17 — every query allocated a result buffer sized for the whole table

**41× faster indexed lookups on a 32 MB database, and the curve is now flat.**
Filed by sit, whose object store does one indexed equality per object read.
Toolchain `6.5.19` → `6.5.27`. Full suite green (893 tests), 7/7 fuzz harnesses,
`dist/patra.cyr` regenerated at v1.13.1.

### Fixed

- **`_patra_query_exec` sized the result buffer by the TABLE's row count, not the
  query's.** `nrows * rsz` was allocated *and* `memset` on every query — including
  a single-row equality hit on an indexed column — making every lookup O(table
  rows) in both allocation and zeroing. Read latency therefore grew with database
  size even though the B-tree index was working perfectly.

  Phase-profiling `_patra_query_exec` over 100 indexed queries on a 4,000-row /
  32 MB table put it beyond doubt:

  | phase | per query |
  |---|---:|
  | SQL parse | 10.7 µs |
  | table + schema setup | 4.6 µs |
  | **result-buffer alloc + memset** | **1,902 µs** |
  | index range + fill | 14.8 µs |
  | `_rs_materialize` | 21 µs |

  **The B-tree lookup cost 14.8 µs; the buffer sized for the table cost 1,902 µs
  — 128× more than the lookup it served.** At 4,000 rows that is ~19 MB allocated
  and zeroed per query to return a single row.

  **Fix**: the planning half of the index path moved into a new `_idx_plan`, which
  runs *before* the allocation and returns the ref count (or -1 when the index
  cannot serve the query). The buffer is then sized by the actual result —
  `nrefs` on the index path, `nrows` on the scan fallback. The caller retains the
  refs buffer, so the B-tree is descended exactly **once**, not twice.

  | DB size | before | after | |
  |---|---:|---:|---:|
  | ~1.2 MB | 131,993 ns | 53,729 ns | 2.5× |
  | ~4.8 MB | 346,313 ns | 47,740 ns | 7.3× |
  | ~32 MB | 1,989,206 ns | 47,977 ns | **41×** |

  The after-column is **flat** — which is what an indexed equality lookup should
  have been all along.

  ⚠ **Scan-path queries are unchanged.** With no usable index the worst case
  really is every row, so `nrows` sizing stays correct there; only the index path
  can know its result size up front.

### Changed

- **Toolchain pin `6.5.19` → `6.5.27`.** No source change required; verified green
  on both pins.

### Lint

`cyrius lint` is now clean across `src/` + `programs/`: **0 warnings, 0 untracked
deferrals** (was 1 warning + 6 untracked).

- **Fixed the one warning** — a doubled blank line introduced by this release's
  `_idx_plan` insertion (`src/lib.cyr`). This was the only failure actually
  breaking the CI gate.
- **Four of the six "untracked deferrals" were false positives** and are now
  `#skip-lint`. The linter matches phrases like "not yet" and "deferred"; in each
  case the phrase described a **sentinel value** (`-1 = not yet allocated`, in
  `src/file.cyr` and twice in `src/sql.cyr`) or **lazy allocation** (the page-cache
  pool "is deferred to the first `patra_cache_enable(1)`", `src/pcache.cyr`) —
  not deferred work.
- **The two genuine deferrals are now tracked** in
  [`docs/development/roadmap.md`](docs/development/roadmap.md) § Open backlog and
  cross-referenced from the source: B-tree structural rebalancing
  (`_bt_leaf_compact` reclaims within a leaf but never removes an emptied one) and
  dropping the statement mutex on the read path (P2 step 2, blocked on a
  thread-safe page slab + freelist).

  ⚠ The cross-reference must sit on the **same line** as the trigger phrase — a
  reference on the following line still reports untracked.

## [1.13.0] - 2026-08-12

**Patra now has zero `[deps.*]` blocks — sakshi moves to the stdlib, and the pin
it replaced was silently downgrading every downstream consumer.** Toolchain
`6.4.65` → `6.5.19`. Full suite green (893 tests), 7/7 fuzz harnesses, benchmarks
clean, `dist/patra.cyr` regenerated at v1.13.0.

### Removed

- **`[deps.sakshi]` (was pinned at `2.4.2`).** `sakshi` is now declared in
  `[deps].stdlib`, where it tracks whatever the toolchain folds — **2.4.10** as of
  the 6.5.19 snapshot. `src/lib.cyr`'s `include "lib/sakshi.cyr"` is unchanged,
  and patra still uses exactly two symbols: `sakshi_error` (`src/file.cyr`) and
  `sakshi_set_level` (`src/lib.cyr`).

  **This was not an inert pin — it was an active defect for consumers.** The
  block's own comment claimed "Cyrius does not resolve transitive deps, so
  downstream consumers must replicate this block". Both halves were wrong by the
  time it mattered: sakshi is folded into the cyrius stdlib, and `cyrius deps`
  *does* walk transitive deps — it overlays a git dep's resolution **on top of**
  the `lib sync --full` snapshot, recursing through sibling manifests, on **every
  `cyrius build`** and not only on `deps`.

  ⚠ **Patra is itself folded into the cyrius stdlib** (`lib/patra.cyr` ships in
  the snapshot), so this block had a folded module pinning a sakshi **eight patch
  releases behind the sakshi the same snapshot ships** — and pushing it onto
  anything that reached patra transitively. Measured from four levels up:

  ```
  agnosai -> bote -> [deps.libro] -> [deps.patra] -> [deps.sakshi] 2.4.2
  ```

  The only signal is an unnamed "1 bundled lib(s) differ" shadow warning, and
  `deps --verify` cannot catch it: the lock is written *from disk*, so it records
  the downgraded file's hash. agnosai carried a defensive counter-pin for several
  releases because of this; bote still carries one until this fix is folded into
  a cyrius release.

  ⚠ **The 1.12.11 reasoning is the thing to avoid repeating.** That release
  deferred `2.4.2 → 2.4.6` as *"additive only, no consumer need"*. For a module
  folded into the toolchain, "no consumer need" is the wrong test — a stale pin
  here is not inert, it **overrides** what every consumer resolves.

  ⚠ **Do not re-add this as a git dep.** patra publishes `dist/patra.cyr`, and on
  a bundle-publishing library a git dep makes `cyrius distlib` reclassify the
  module out of the stdlib leaves, dropping it from the `.deps` sidecar. kavach
  hit exactly that.

  ✅ Verified the clean-room case rather than assuming it: `dist/patra.cyr`
  references `sakshi_error`/`sakshi_set_level` without defining them, and
  `dist/patra.deps` does not list `sakshi` (it did not before this change
  either). A clean-room consumer built from the bundle plus only the sidecar's
  declared leaves **compiles and runs `patra_init()` successfully** — cyrius
  resolves the folded stdlib module automatically. No packaging break.

### Changed

- **Toolchain pin `6.4.65` → `6.5.19`** — nine minor releases. Source needed no
  changes to build or pass; `lib/` diffs clean against the 6.5.19 snapshot after
  the sync **and** after a build.

- **`src/lib.cyr` and `src/wal.cyr` reformatted** for the 6.5.19 formatter, which
  was pre-existing drift surfaced by the pin bump rather than anything in this
  release. Two hunks: a continuation-line indent in `lib.cyr`, and `#ifdef` /
  `#else` / `#endif` directives indented to their surrounding block in `wal.cyr`.

  ⚠ **The `wal.cyr` hunk was verified before applying, not assumed.** Indenting
  preprocessor directives would silently select the wrong branch if cyrius's
  preprocessor were column-sensitive — and `_wal_gen_salts` uses `#ifdef` to pick
  between `sys_getrandom`, a raw `syscall(SYS_GETRANDOM)` and the agnos
  `SYS_TIME_UNIX` fallback, none of which a Linux test run would catch. Probed
  directly with column-0 and indented directives in one file: **both take the
  same branch.** Cosmetic, safe.

## [1.12.12] - 2026-07-17

**Migrate the five thread-local slots off hardcoded indices.** `src/sql.cyr`
(`TLS_TOKS`/`TLS_PR`/`TLS_NTOKS`, was 0/1/2) and `src/file.cyr`
(`TLS_SLAB_STACK`/`TLS_SLAB_TOP`, was 3/4) no longer hardcode integer slots in
cyrius's shared thread-local namespace — they are now claimed from cyrius's slot
allocator (`thread_local_alloc`, cyrius ≥ 6.4.65) exactly once at runtime via a
CAS-gated `_patra_tls_ensure()`, called at the head of `_sql_ensure` and
`_pg_slab_init`. This closes the shared-namespace collision class that produced
the v6.3.25 sigil↔patra `RECORD_LAYER_FAILURE` (cyrius issue
`2026-07-01-thread-local-slot-namespace-no-allocator`): allocator-managed slots
are always ≥ 16, so patra's slots can never alias sigil's or any app's frozen
0-15 slot. Behaviour is otherwise identical (same per-thread lazy buffer init).
Full suite (893 tests incl. P1/P2 concurrency) green. Toolchain pin `6.4.64` →
`6.4.65`.

## [1.12.11] - 2026-07-16

**Toolchain-pin patch — cyrius `6.3.5` → `6.4.64`.** Source-change-free (the
`dist/patra.cyr` diff is the one-line version header). Clears the build-time
pin-drift warning against the installed toolchain; 6.4.64 is the latest released
cyrius (verified a published release with tarball assets — CI-safe). sakshi stays
at 2.4.2 (2.4.6 exists upstream; deferred — additive only, no consumer need).

### Changed
- cyrius toolchain pin `6.3.5` → `6.4.64` (`cyrius.cyml [package].cyrius`);
  `cyrius.lock` re-resolved under the new pin (105 → 106 deps).
- DCE demo binary 282,240 → **273,752 bytes** (−8,488) — entirely cyrius codegen
  improvement across the 6.3.5 → 6.4.64 span; zero patra source changed.

### Fixed
- **Doc-sync debt flushed** (all clerical; a full state audit at this cut, then an
  adversarial review of the release diff that caught a second stratum the first
  pass missed): README `[deps.patra]` example tag `1.12.7` → current (had missed
  the 1.12.8–1.12.10 cuts — a repeat of the earlier 1.12.2–1.12.5 miss);
  `docs/doc-health.md` ledger refreshed (was stale at v1.12.6 with its VERSION row
  at 1.11.3 and a shipped request listed as open); `docs/development/requests/README.md`
  open-requests list synced (the argonaut P1 was archived at the v1.12.10 ship but
  still listed as open with a broken link); `docs/development/state.md` interior
  current-claims re-anchored (Status bullet stale at v1.12.7, Tests/cross-build
  bullets still citing pin 6.3.5, deps section still sakshi 2.4.0, source-layout
  line counts three cuts stale, consumers table missing argonaut).
- **v1.12.8 snapshot-fix ripple closed**: four docs still described the
  lazy-readback TOCTOU as a *live* hazard though v1.12.8's `_rs_materialize`
  closed it — README's concurrency caveat, roadmap's deferred-items list,
  `docs/architecture/002` / `003` (resolution notes added), and state.md's
  thread-safety contract. `docs/adr/0001` also gained the 6.4.64 re-check
  annotation this cut's records cite (DCE now genuinely NOP-fills — ~70.7 KB of
  `0x90` — builds size-identical but no longer byte-identical as under 6.2.x;
  still no strip, conclusion stands).

Gates: **893 tests**, **7 fuzz**, **40 benchmarks** (no regression — `insert_1k`
21.6 µs vs 22.3 µs at v1.12.7, `read_scan_4t_par` 135.1 µs vs 139 µs,
`dedup_insert_row_or_ignore_500` 9.7 µs vs ~10 µs at v1.12.6), libro 15/15, vidya 19/19,
lint 0-warn (src + dist), aarch64 + agnos cross-builds of `src/lib.cyr` clean,
clean-tree `CYRIUS_DCE=1` build. `dist/patra.cyr` regenerated at 6083 lines.

## [1.12.10] - 2026-07-13

**A single quote in a consumer-built `INSERT`/`WHERE` value no longer corrupts or
drops the row — the SQL tokenizer now implements standard `''` escaping, plus a new
`patra_quote_str` helper for string-building consumers.** Filed P1 by argonaut
(PID 1) via **libro**'s `patrastore_append`: a `'` in an audit field made the
generated `INSERT` malformed → `PATRA_ERR_SYNTAX` → the record was silently lost, so
the on-disk audit chain diverged from the in-memory one with no error surfaced to the
caller. Third consumer to hit this wall; latent for any statement built from string
values.

### Fixed
- **SQL string literals now unescape a doubled `''` to one `'` (standard SQL).** The
  tokenizer (`src/sql.cyr`) previously ended a `'...'` literal at the first inner
  quote with no lookahead, so `'it''s'` lexed to `STR_LIT "it"` + a stray `IDENT` →
  `PATRA_ERR_SYNTAX`. It now treats `''` as an escaped quote, spans the whole
  literal, and collapses `''`→`'` **in place** — the write cursor only trails after
  the first escape, so a literal with no `''` is never rewritten and stays a
  zero-copy slice. `INSERT`, `UPDATE … SET`, and `WHERE` string literals all benefit.
- **`patra_exec` / `patra_query` copy the SQL before tokenizing when it contains a
  `''`**, so the in-place unescape never mutates the caller's buffer (prepared
  statements already tokenize an owned copy). The common no-`''` path is unchanged
  and still zero-copy, gated by a single linear `_sql_has_dq` scan.

### Added
- **`patra_quote_str(dst, src, srclen) -> nbytes`** — escapes a raw value for safe
  inclusion in a single-quoted SQL literal (doubles each `'`); with the tokenizer's
  `''` unescaping, a value written as `'<quoted>'` round-trips byte-for-byte. Prefer
  `patra_bind_text` (prepared statements) where possible — it needs no escaping and
  no scratch buffer; `patra_quote_str` is for consumers that must build SQL as
  strings (e.g. libro's audit chain). `patra_bind_blob` remains deferred;
  `patra_bind_text` already covers all-TEXT rows.

### Notes
- Binds are unaffected — a `patra_bind_text` value never passes through the SQL
  string, so a bound `a'b` still stores verbatim (guarded by the existing
  `test_bind_text_quotes`).
- Gates: **893 tests** (was 885; new `test_exec_quote_escaping` adds a `''`
  round-trip through STR + TEXT columns, a `''` `WHERE` match, and a
  `patra_quote_str` check), 7 fuzz harnesses (incl. the SQL parser fuzzer),
  libro 15/15, vidya 19/19 — all green. `dist/patra.cyr` regenerated.
- Resolves `docs/development/requests/2026-07-13-argonaut-audit-insert-value-escaping.md`
  (moved to `requests/archive/`). Cyrius toolchain pin unchanged (source-only fix).

## [1.12.9] - 2026-07-06

**`.patra` file opens now work on agnos (and any non-Linux target) — routed
through the stdlib `file_open` ABI bridge instead of raw `sys_open`.** Surfaced
by the `owl` consumer: its sit-backed VCS change-marker gutter failed on the
agnos kernel with `patra: cannot open or create file`, reading every line as
"added" because the object store never opened.

### Fixed

- **Every `.patra` open/create failed off Linux.** patra opened the object
  store, WAL, and JSONL files with raw `sys_open(path, flags, mode)` — Linux
  argument order and Linux `O_*` flag *values*. agnos's `sys_open` is
  length-carrying: `(name, namelen, flags)`, with its own `AO_*` flag bits. So
  the Linux `flags` argument (e.g. `2 + O_NOFOLLOW` = `131074`) landed in the
  `namelen` slot, the kernel's path-length check rejected the bogus length, and
  the open returned `-1`. A silent ABI miscompile — no `ud2`, green build,
  broke at runtime on the target. (The stdlib flags this exact shape at
  `io.cyr`; patra simply wasn't using the bridge.)
- **Fix: route all five path-taking opens through `file_open` (stdlib `io`).**
  `file_open` computes `namelen` and translates Linux `O_CREAT` / `O_TRUNC` /
  `O_APPEND` / write bits → agnos `AO_*` per target; on Linux it is a verbatim
  passthrough. Sites converted: `_pt_file_create` + `_pt_file_open`
  (`src/file.cyr`), `wal_start` + `wal_recover` (`src/wal.cyr`), `jsonl_open`
  (`src/jsonl.cyr`).

### Notes

- **Linux behavior is unchanged** — `file_open` compiles to the identical
  `sys_open(path, flags, mode)` there; full suite green (885/885).
- **Hardening on agnos:** `O_EXCL` / `O_NOFOLLOW` are Linux-only bits that
  `file_open` does not carry to agnos, so on agnos the create is not
  `O_EXCL`-guarded at the syscall — it stays correct because `_pt_file_create`
  only runs after `_pt_file_open` has already failed (target absent).

## [1.12.8] - 2026-07-03

**TEXT/BLOB result readback no longer escapes the query's flock window — result
sets are now true snapshots.** Filed by the `yeo-cy-test` consumer
([issue](docs/development/issues/archive/2026-07-03-text-blob-readback-escapes-query-flock-window.md)).

### Fixed

- **Concurrent read/write on a TEXT/BLOB column could return a torn or stale
  value.** `patra_query` took a shared flock, copied each variable-length cell's
  on-disk **byte-reference** (page + len) into the result set, then **released the
  flock before returning**. The payload itself was read **lazily and unlocked** by
  `patra_result_read_text` / `patra_result_read_bytes` → `_bytes_read_chain`. In
  the v1.12.0 connection-per-thread model, a writer on another handle could take
  the exclusive flock and `UPDATE`/`DELETE` the row between the query returning and
  the readback — freeing or overwriting exactly those payload pages — so the reader
  got another row's bytes (or a freed-page chain), returned as `PATRA_OK` with no
  error. This defeated the "separate handles → lock-free parallel reads" promise
  ([ADR 0002](docs/adr/0002-connection-per-thread-concurrency.md)) for any table
  with a `TEXT`/`BYTES` column; fixed-width (`INT`) columns were always safe (read
  straight out of the in-memory result row).
- **Fix: materialize variable-length payloads into the result set under the
  query's flock.** New `_rs_materialize` (`src/lib.cyr`) snapshots every `TEXT`/
  `BYTES` cell of the final result into an owned heap buffer *while the shared
  flock is still held* (the flock now stays held through `ORDER BY` / `LIMIT` /
  projection — all in-memory — and is released at each return). A chain field's
  `BR_PAGE` slot then holds a heap pointer, so `patra_result_read_text` /
  `patra_result_read_bytes` become pure memory copies (safe against any later
  writer; the `db` arg is now unused but kept for API compatibility), and
  `patra_result_free` frees the per-cell buffers. No API or signature change; no
  new lock lifetime exposed to callers (the flock is fully released before
  `patra_query` returns, so there is no read-lock-held-across-iteration liveness
  cost and no risk of a leaked lock on an unfreed result set).
- **Trade-off:** payloads are now read eagerly at query time rather than on first
  access, so a `SELECT` that returns `TEXT`/`BYTES` cells the caller never reads
  pays their disk read + a transient heap copy up front. This is the standard
  snapshot cost and matches the caller-owned result-set model; fixed-width result
  sets are unchanged.

### Testing

- New regression `test_text_readback_snapshot` (`tests/tcyr/patra.tcyr`)
  deterministically reproduces the race single-threaded: query a multi-page TEXT
  row, `DELETE` it (freeing the chain to the freelist), reinsert the same size to
  **reuse** those pages with different bytes, then read the still-open result set —
  asserting it returns the original snapshot, not the reused-page bytes. Verified
  to **fail against the pre-fix code** and pass after. Full suite **885 / 885**
  (+6 assertions), 0 failures.

## [1.12.7] - 2026-06-29

**Per-handle tail-page cache — fixes the P2 connection-per-thread table-cache
race + cyrius `6.2.44` → `6.3.5`, sakshi `2.4.0` → `2.4.2`.** The insert
tail-page cache (`_tbl_lp_idx` / `_tbl_lp_page` in `src/table.cyr`) was a
**process-global single entry** shared by every db handle. Under the v1.12.0 P2
connection-per-thread model — each reader/writer on its own handle — that meant
one handle's insert could read **another handle's** cached `(table-index, page)`
entry. The page number is meaningful only within a specific file, so a second
handle over a *different* file with a table at the same directory index would
hit the stale entry and write outside its own page chain (the row vanished from
a later scan). This broke the connection-per-thread isolation invariant
[ADR 0002](docs/adr/0002-connection-per-thread-concurrency.md) relies on. Filed
by the `yeo-cy-test` consumer
([issue](docs/development/issues/2026-06-28-concurrent-read-table-lookup-cache-race.md)).

### Fixed

- **Table-insert tail-page cache moved into the db handle** (`DB_LP_IDX` /
  `DB_LP_PAGE` / `DB_LP_GEN`; handle grows 64 → 88 bytes) and **gen-gated**
  against `HDR_COMMITGEN`. `tbl_insert` now takes the handle's 3-word cache
  pointer and trusts a cached page only when it is for the same table index
  **and** stamped at the current on-disk commit generation that `_pc_refresh`
  re-reads on every locked op. A commit by another handle or process advances
  the generation, so a stale entry misses and the chain is walked afresh —
  closing both the cross-handle race and a latent cross-process staleness the
  old per-process global also had. `_db_hdr_commit` carries the cache's
  generation forward across the handle's own commit so consecutive single-row
  inserts still hit (O(n), no regression); `DELETE` / `DROP` / `ALTER` reset the
  per-handle entry since they free or shift pages within one generation.

### Changed

- **cyrius toolchain pin `6.2.44` → `6.3.5`** — clears the build-time pin-drift
  warning against the installed compiler. Source-compatible.
- **sakshi dep `2.4.0` → `2.4.2`** — additive agnos-only fixes (syscall-ABI
  routing + clock calibration under `#ifdef CYRIUS_TARGET_AGNOS`); patra's
  `sakshi_error` / `sakshi_set_level` / `sakshi_log_kv` call sites unchanged.

### Notes

- Gates: **879 tests** (+9: `tail-page cache per-handle` — same-file
  cross-handle interleave + cross-file isolation; verified to fail against a
  simulated process-global cache), **7 fuzz**, **40 benchmarks** (no regression
  — `insert_1k` 22.3 µs, `read_scan_4t_par` 139 µs), libro 15/15, vidya 19/19.
  Binary 282,240 bytes (+512 over v1.12.6 — the wider handle struct + gen logic).

## [1.12.6] - 2026-06-25

**`patra_insert_row_or_ignore` — `OR IGNORE` (skip-on-conflict) on the BYTES
write path (sit).** `patra_insert_row` is the only path that can write a `BYTES`
column, and it had no conflict handling — so sit's content-addressed object store
(`objects(hash STR, …, content BYTES)`) guarded every idempotent insert with a
pre-flight `SELECT` (`db_object_has`), paying **two B+ tree ops per object** on
the clone / fetch / push / `add` hot path. The new sibling probes the indexed key
and skips duplicates itself. Crucially it probes **before allocating the content
chain**, so a duplicate costs a single index probe and *zero* chain work — making
it a real win over the consumer's SELECT-then-insert (which a naive write-then-
free-on-conflict port would not have been, since the common case is a hit).

### Added

- **`patra_insert_row_or_ignore(db, tname, tnlen, ncols, types, ivals, sptrs, slens, bptrs, blens)`**
  — same signature as `patra_insert_row` (additive, non-breaking). If the table's
  indexed column already holds the row's key, the insert is skipped and the call
  returns `PATRA_OK` with `patra_rows_affected(db) == 0`; a fresh key inserts and
  reports `1` — the same ignored-vs-inserted split SQL `INSERT OR IGNORE` exposes
  via `patra_rows_affected` (v1.11.3). Requires an index on the conflict column
  (no index ⇒ nothing to dedup ⇒ always inserts, matching SQL `OR IGNORE`). The
  conflict probe (INT: direct `btree_search`; STR: hash candidates +
  `_memeq256` collision filter) runs before the `BYTES`/`TEXT` chain is written,
  so a duplicate never allocates or frees an overflow chain. Internal
  `_patra_insert_row_impl` gained an `or_ignore` flag; `patra_insert_row` is
  unchanged (passes `0`).

### Performance

- **Dup-hit object insert ~26× faster on the BYTES path.** New benchmarks
  (`tests/bcyr/patra.bcyr`, sit's `objects(hash STR, content BYTES)` workload, 500
  all-colliding re-inserts): `dedup_select_then_insert_row_500` (the SELECT-probe
  workaround) **272.6 µs** vs `dedup_insert_row_or_ignore_500` **10.4 µs**
  (~26×). The native path also edges the SQL `dedup_insert_or_ignore_500`
  (17.7 µs) by skipping tokenize/parse. No regression elsewhere (`insert_1k`
  ~23 µs).

### Fixed

- **`INSERT OR IGNORE` on an INT-indexed column no longer drops a write after a
  `DELETE`.** Both the new `patra_insert_row_or_ignore` and the pre-existing SQL
  `INSERT OR IGNORE` decided an INT conflict by *counting* index hits
  (`btree_search(...) > 0`). But `DELETE` lazy-tombstones the index entry (value
  → `-1`, key retained until VACUUM/compaction), so a deleted-then-reinserted INT
  key false-hit and the re-insert was **silently skipped** (`patra_rows_affected`
  `0`, row absent). The INT probe now filters tombstones — requiring a live
  (`!= -1`) ref — exactly as the STR/hash branch already did, applied to both
  probe sites. The STR path (sit's actual hash-keyed workload) was never
  affected. Surfaced by this release's adversarial review; regression-tested by
  the `patra_insert_row OR IGNORE (INT index, tombstone)` group.

### Notes

- **Request shipped — sit BYTES `OR IGNORE`**
  (`docs/development/requests/2026-06-25-sit-insert-row-or-ignore-bytes.md` →
  `requests/archive/`). Removes the last redundant lookup on sit's object-ingest
  path and unblocks sit **P-11** (index upsert without a full rewrite, which
  shares this BYTES-skip-on-conflict mechanism). `patra_bind_blob` (the broader
  deferred 1.10.3 alternative) remains unshipped — this sibling delivers the
  skip-on-conflict sit needed without widening the SQL/bind surface.
- **Gates:** **870 tests** (+36 over v1.12.5: the `patra_insert_row OR IGNORE`
  group — fresh/dup/new-key, content + rows_affected preservation, plain-insert
  still duplicates, no-index always-inserts, reopen persistence — plus the
  INT-index tombstone regression group covering delete-then-reinsert on both the
  programmatic and SQL paths), **7 fuzz**, **40 benchmarks** (+2), libro 15/15,
  vidya 19/19, lint 0-warn, aarch64 + agnos cross-builds clean. `dist/patra.cyr`
  regenerated at v1.12.6 (5803 lines). Binary 281,728 bytes (DCE demo, x86_64,
  6.2.44; +2,000 over v1.12.5's 279,728 — the new probe + public fn + tombstone
  filter).

## [1.12.5] - 2026-06-25

**Toolchain pin `6.2.28` → `6.2.44`, and the agnos port finished (last
syscall-ABI wart cleared).** A dependency-refresh patch that also closes the
mechanical tail of the 1.12.2 agnos sweep: the WAL's four `sys_unlink` call
sites now route through the portable `xunlink` wrapper, so `cyrius build
--agnos` of `src/lib.cyr` cross-compiles **warning-free** (was 4 ×
`'sys_unlink' expects 2 arguments, got 1` — agnos `sys_unlink` is
`(path, pathlen)`). Same swap also silences the Windows
`undefined function 'sys_unlink'` cross-build warning (`xunlink` carries the
win stub). Linux / macos / aarch64 behavior is byte-identical (834 tests pass) —
`xunlink` resolves to the same `sys_unlink(path)` on those targets.

With this cut both open upstream-tracking issues are confirmed dead and archived
(see **Notes**): the agnos cross-target blocker and the `cyrius distlib`
consecutive-blank-lines warning.

### Changed

- **cyrius toolchain pin `6.2.28` → `6.2.44`** (`cyrius.cyml [package].cyrius`).
  Latest released 6.2.x (host default). `cyrius lib sync` + `cyrius deps`
  re-resolved against the new pin; sakshi held at `2.4.0`. Build, 834 tests,
  7 fuzz, 38 benchmarks, libro 15 / vidya 19 integration, lint (0 warnings),
  and the `src/lib.cyr` aarch64 + agnos cross-builds all green on the new pin.

### Fixed

- **`src/wal.cyr` — WAL unlink routed through `lib/io.cyr` `xunlink`.** The four
  `sys_unlink(wal_path)` sites (`wal_commit`, `wal_rollback` ×2, `wal_recover`)
  hardcoded the 1-arg POSIX shape, which mis-arities on agnos (`(path, pathlen)`)
  and is undefined on Windows. `xunlink(path)` selects the per-target ABI
  (`#ifdef CYRIUS_TARGET_AGNOS` computes the length → `sys_unlink(path, len)`;
  win returns a `-1` stub; Linux/macos/aarch64 keep `sys_unlink(path)`). This was
  the documented "mechanical part" remaining from the 1.12.2 agnos ABI sweep.

### Notes

- **Issue archived — agnos cross-target ABI**
  (`docs/development/issues/2026-06-18-agnos-cross-target-abi.md` →
  `issues/archive/`). The issue's premise — patra has no agnos-native
  positional I/O, so it needs an architecture decision (mmap backend vs. kernel
  ask vs. defer) — was overtaken by events: **agnos 1.46 added `lseek` #58 +
  `flock` #59** via the syscall peer, patra adopted the `#ifdef
  CYRIUS_TARGET_AGNOS` guards in **1.12.2 / 1.12.3** (flock / fdatasync /
  getrandom / time), and with the `xunlink` fix above `src/lib.cyr` now
  cross-compiles for agnos warning-free. The "path 2" the issue named (kernel
  adds positional I/O) is what happened; no mmap backend was needed.
- **Issue archived — `cyrius distlib` consecutive blank lines**
  (`docs/development/issues/2026-05-27-cyrius-distlib-blank-lines.md` →
  `issues/archive/`). Resolved upstream: regenerating `dist/patra.cyr` under
  cyrius 6.2.44 and running `cyrius lint dist/patra.cyr` reports **0 warnings**
  (was 3 × "multiple consecutive blank lines"); distlib now collapses the
  header-separator and include-strip blank runs.
- **Binary size 279,728 bytes** (DCE demo, `programs/demo.cyr`, x86_64, under
  6.2.44) — +272 over 1.12.1's 279,456 (built under 6.2.28); ≈flat, minor
  codegen drift across the 16-patch toolchain span plus the `xunlink` inline.
  DCE and non-DCE remain byte-identical under cyrius 6.2.x (NOP-in-place).
- **`dist/patra.cyr` regenerated** at v1.12.5 via `cyrius distlib`.

## [1.12.4] - 2026-06-23

**Windows syscall-ABI correctness — WAL getrandom.** Completes the 1.12.2
flock / fdatasync / getrandom sweep for the one target it missed: **Windows**.
`_wal_gen_salts` drew its CSPRNG salts via a raw `syscall(SYS_GETRANDOM, …)`.
That resolves on Linux / aarch64 / macos / agnos (their syscall peers define the
`SYS_GETRANDOM` constant), but **Windows has no raw getrandom syscall** — its peer
deliberately omits the constant and routes randomness through
`bcryptprimitives.dll!ProcessPrng` via the `sys_getrandom()` wrapper. So
`cyrius build --win` failed to link with `undefined variable 'SYS_GETRANDOM'`.
Source-only; Linux / macos / aarch64 / agnos behavior byte-identical (834 tests
pass), and `cyrius build --win` now links the WAL path.

### Fixed

- **`src/wal.cyr` — `_wal_gen_salts` getrandom acquisition under `#ifdef CYRIUS_TARGET_WIN`.**
  Windows now calls the portable `sys_getrandom(buf, len, flags)` wrapper
  (→ `ProcessPrng`, returns `len` on success); every other target keeps the raw
  `syscall(SYS_GETRANDOM, …)` with its peer-supplied constant (never a hardcoded
  number). The stale "ABI-correct on every target" comment that assumed a raw
  getrandom syscall exists everywhere is corrected. Mirrors the existing
  `#ifdef CYRIUS_TARGET_AGNOS` guard on the time-fallback path.

## [1.12.3] - 2026-06-21

**AGNOS syscall-ABI correctness — WAL salt timestamp.** Follow-up to 1.12.2's
flock / fdatasync / getrandom sweep: the WAL salt-fallback path still issued a
raw `syscall(201)` (Linux `time()`), which mis-dispatches on the AGNOS ring-3
target (no #201). Source-only; Linux / macos / aarch64 behavior byte-identical.

### Fixed

- **`src/wal.cyr` — `_wal_gen_salts` time fallback under `#ifdef CYRIUS_TARGET_AGNOS`.**
  When `getrandom` is unavailable the WAL salt mixes in wall-clock seconds; this
  used Linux `time()` #201, not an agnos syscall. agnos now reads `time_unix` #46
  (unix seconds in rax, same ABI shape) from the syscall peer; Linux keeps #201.
  The last raw Linux syscall number in patra's agnos-reachable path is now gone.

## [1.12.2] - 2026-06-20

**AGNOS syscall-ABI correctness — flock / fdatasync / getrandom.** patra's
seek-based storage (WAL + B-tree files) hardcoded Linux x86_64 syscall numbers
that are wrong on the AGNOS ring-3 target, so `cyrius build --agnos` either
shadowed the syscall peer with conflicting values or trapped at runtime.
Source-only; Linux/macos/aarch64 behavior byte-identical.

### Fixed

- **`src/file.cyr` — `flock`/`fdatasync` under `#ifdef CYRIUS_TARGET_AGNOS`.**
  On agnos `flock` is kernel #59 and `lseek` #58 — both supplied by the cyrius
  syscall peer (`SYS_FLOCK` / `SYS_LSEEK`), so patra no longer redefines them on
  agnos (a redefinition shadowed the peer with a duplicate symbol). agnos has no
  per-fd `fdatasync`; durability maps to whole-FS `sync` #12. Linux/macos keep
  `SYS_FLOCK` #73 / `SYS_FDATASYNC` #75.
- **`src/wal.cyr` — removed the hardcoded `SYS_GETRANDOM = 318`.** #318 is the
  Linux x86_64 number; it collided with the agnos peer's #45 (last-def-wins →
  trap on agnos) and was redundant on Linux. `SYS_GETRANDOM` now comes from the
  syscall peer on every target (Linux #318, aarch64 #278, macos #318, agnos #45).

### Changed

- **VERSION `1.12.1` → `1.12.2`.**

## [1.12.1] - 2026-06-19

**Dependency-refresh patch — cyrius pin `6.2.22` → `6.2.28`, sakshi `2.2.3` →
`2.4.0`.** Source-change-free: patra carves out no stdlib modules, and the
sakshi bump (two minors, additive `sakshi_log_kv` — patra still calls only
`sakshi_error` / `sakshi_set_level`) introduces no API break. The cyrius bump
clears the build-time pin-drift warning against the installed toolchain.

### Changed

- **cyrius toolchain pin `6.2.22` → `6.2.28`** (`cyrius.cyml [package].cyrius`).
  Latest released 6.2.x. Build, 834 tests, 7 fuzz, 38 benchmarks, libro/vidya
  integration, lint, and the `dist/patra.cyr` regen all green on the new pin.
- **sakshi dep `2.2.3` → `2.4.0`** (`cyrius.cyml [deps.sakshi].tag`; README
  consumer-replication block bumped in lockstep). 2.4.0 is additive
  (`sakshi_log_kv` context-pair logging); patra's `sakshi_error` /
  `sakshi_set_level` call sites are unchanged. Consumers vendoring
  `dist/patra.cyr` must bump their replicated `[deps.sakshi]` tag to match.

### Notes

- **Binary size 243,728 → 279,456 bytes** (DCE demo, `programs/demo.cyr`,
  x86_64). The +35,728 is entirely cyrius codegen drift across the 6.2.22 →
  6.2.28 toolchain span — zero patra source changed (the `dist/patra.cyr` diff
  is the one-line version header). Measured on the host's installed 6.2.29
  (one patch ahead of the 6.2.28 pin); CI/release builds against 6.2.28. Under
  cyrius 6.2.x, DCE and non-DCE remain byte-identical (NOP-in-place; 373
  unreachable fns / 70,312 bytes NOPed).
- **agnos cross-target ABI** (`docs/development/issues/2026-06-18-agnos-cross-target-abi.md`)
  reviewed this cut — patra's random-access page engine has no agnos-native
  positional-I/O path (no `lseek`/`pread`/`flock`). Left open pending an
  architecture decision by the owner (mmap-backed backend vs. kernel
  positional-I/O ask vs. defer-and-guard); no code change in 1.12.1.

## [1.12.0] - 2026-06-18

**Concurrent readers (yeo-cy-test P2) + opt-in shared page cache + cyrius pin
`6.2.21` → `6.2.22`.** SELECTs now run in parallel across threads instead of
serializing on the process-global statement lock. The win is **~3.6×** read
throughput on a 4-thread scan (`read_scan_4t_serial` 514 µs → `read_scan_4t_par`
143 µs/scan). Reads are lock-free; writers stay serialized (single-writer). The
model is **connection-per-thread**: each worker opens its own handle over one
file, and the existing per-fd `flock` (shared for readers, exclusive for
writers) arbitrates across handles and processes — leveraging the OS page cache
for shared caching for free. The old shared-single-handle model still works
(just without read parallelism), so existing consumers need no change.

A shared in-process page cache also ships, but **OFF by default** — see Added.

### Added

- **Concurrent `SELECT`s (P2).** `patra_query` / `patra_query_prepared` no
  longer take the statement mutex. Each reader thread runs on its own handle
  (own fd + header). Made safe by moving the SQL parse scratch and the page-slab
  allocator into thread-local storage (`lib/thread_local.cyr`) and serializing
  the freelist behind an allocator mutex. `patra_init` now installs the calling
  thread's TLS block; worker threads spawned via `lib/thread.cyr` inherit one
  free (foreign threads must call `thread_local_init` once). **Migration for
  read parallelism:** open one handle per worker thread instead of sharing one.
- **`patra_cache_enable(on)` / `patra_cache_enabled()`** — opt-in shared page
  cache (process-global; one cache across all handles). **Default OFF.** It is
  redundant with the OS page cache for RAM-resident data and its global lock
  re-serializes the concurrent readers, so it is a net loss on warm workloads
  (measured ~3× slower on tmpfs: `read_scan_4t_cached` ~475 µs vs the 143 µs
  default). Enable it only for **cold / slow-disk read-heavy** workloads where
  avoiding real I/O beats the lock cost. Coherence (when enabled): Variant I
  invalidate-on-write (`page_write` evicts) for same-process, plus a header
  commit-generation gate for cross-handle / cross-process. The 4 MB pool is
  allocated lazily on first enable, so default-off consumers pay nothing.
- **`HDR_COMMITGEN`** — a monotonic commit-generation counter in the header's
  formerly-reserved byte 32. Bumped on every committed mutation; the page cache
  compares it to detect another handle's/process's writes. **No format break**:
  old and new files read 0 there, `PATRA_VER` stays 1, old/new binaries
  interoperate.

### Changed

- **cyrius toolchain pin `6.2.21` → `6.2.22`.** Clears the build-time pin-drift
  warning; source-change-free for the toolchain itself.

### Known limitations

- **BYTES/TEXT result-set reads under concurrent writers.** A result set stores
  BYTES/TEXT columns as a `(page, len)` reference materialized lazily by
  `patra_result_read_bytes` / `patra_result_read_text` *after* the query's read
  lock releases. A concurrent writer that frees+reuses those chain pages can make
  the lazy read return stale/foreign bytes — a **pre-existing** TOCTOU (not
  introduced or worsened by this release). Read a result set's BYTES/TEXT values
  before yielding to a writer that may delete those rows, or serialize. Eager
  materialization is deferred until a consumer needs it.

### Gates

- **834 tests** (+22: read-concurrency stress on per-thread handles,
  cross-handle visibility, commit-generation, page-cache unit + coherence),
  **7 fuzz** (+1: `fuzz_pcache` shadow-model invariant check), 38 benchmarks
  (+2: `read_scan_4t_par` 143 µs / `read_scan_4t_cached` 475 µs; no regression
  on the default path — `insert_1k` ~21 µs), libro 15/15, vidya 19/19, lint
  clean. New module `src/pcache.cyr`. `dist/patra.cyr` regenerated.

## [1.11.5] - 2026-06-18

**Atomic insert-returning-id (yeo-cy-test) + cyrius pin `6.2.19` → `6.2.21`.**
Closes the readback race the consumer flagged after adopting the v1.11.3
write-readback API. `patra_exec_prepared` + `patra_last_insert_id` are two
ops: under a lock-free worker pool sharing one handle, a concurrent INSERT can
land between them and overwrite `DB_LAST_ID`, so the echo can return another
worker's id (same hazard for `rows_affected` after a concurrent UPDATE /
DELETE). The stored rows were always uniquely id'd — only the readback raced —
but it was a real correctness hazard by inspection. The fix captures the field
*inside* the same statement-mutex critical section as the write. Additive, no
format change, no public-API break.

### Added

- **`patra_insert_returning(db, stmt, out_id)`** — execute a prepared INSERT
  and atomically read back its assigned `AUTOINCREMENT` id (auto or explicit)
  into `out_id` (a writable i64 cell; pass `0` to ignore). Returns the exec
  status. The id mirrors `patra_last_insert_id` exactly — a non-AUTOINCREMENT
  INSERT leaves it at the prior value, so the call is only meaningful on an
  AUTOINCREMENT target. Race-free replacement for `patra_exec_prepared` +
  `patra_last_insert_id` when concurrent writers share a handle.
- **`patra_exec_returning(db, stmt, out_affected)`** — execute a prepared
  INSERT / UPDATE / DELETE and atomically read back its affected-row count into
  `out_affected` (pass `0` to ignore). The race-free pairing of
  `patra_rows_affected` for concurrent UPDATE / DELETE under a shared handle.
  On a non-`PATRA_OK` status both APIs write `0` to the out-param (no stale
  value leaks).

### Changed

- **cyrius toolchain pin `6.2.19` → `6.2.21`.** Clears the build-time
  pin-drift warning against the installed toolchain; source-change-free for the
  toolchain itself (build, tests, fuzz, benchmarks, libro/vidya integration all
  green either way).

### Gates

- **795 tests** (+23: `insert_returning`, `insert_returning OR IGNORE`,
  `exec_returning`), 6 fuzz, 36 benchmarks (no regression — `insert_1k`
  ~21 µs, `insert_1k_prepared` ~15.3 µs), libro 15/15, vidya 19/19, lint clean.
  `dist/patra.cyr` regenerated.

## [1.11.4] - 2026-06-17

**Thread-safety mutex migrated to stdlib `lib/sync.cyr`.** The process-global
statement lock (`_patra_mtx`) now uses the cyrius stdlib's portable mutex
instead of patra's hand-rolled inline futex. Behavior is unchanged on patra's
Linux targets — the stdlib Linux backend is the same `atomic_cas` +
`FUTEX_WAIT`/`WAKE` 2-state scheme patra had vendored — but patra now gets the
per-OS backends (Windows `SRWLOCK`, macOS spinlock) for free and drops a
maintenance burden. Closes the loop on the v1.11.0 workaround: patra filed the
"no portable stdlib mutex" gap during P1, cyrius 6.2.x shipped `lib/sync.cyr`
(its header cites patra's issue), and this release adopts it.

### Changed

- **`_patra_lock` / `_patra_unlock` now call `mutex_lock` / `mutex_unlock`** from
  `lib/sync.cyr`; `patra_init` allocates the lock via `mutex_new()` instead of
  `fl_alloc(8)`. The no-init / single-threaded no-op path (lock cell `0`) is
  unchanged. Adds `"sync"` to `[deps].stdlib` and `include "lib/sync.cyr"` to
  `src/lib.cyr` (after `atomic`, which `sync` depends on). The inline
  `atomic_cas` / `SYS_FUTEX` calls are gone from patra's source.

### Gates

- **772 tests** (incl. the `test_concurrency` 4×250 shared-handle stress —
  exact count, zero torn rows), 6 fuzz, 36 benchmarks (no regression —
  `insert_1k` ~21 µs, `insert_1k_prepared` ~14.6 µs), libro 15/15, vidya 19/19,
  lint clean. `dist/patra.cyr` regenerated.

## [1.11.3] - 2026-06-17

**Write-readback API (yeo-cy-test) + cyrius pin `6.2.1` → `6.2.19`.**
The yeo-cy-test probe (full-stack SecureYeoman slice) re-ran on patra 1.11.2
and confirmed thread-safety P1 holds in a real concurrent consumer (250
concurrent POSTs → 250 unique ids, no external lock). It filed two LOW
"what did that write do?" gaps that block adopting `AUTOINCREMENT` for the
common insert-then-echo REST shape. Both are closed here — additive, no
format change, no public-API break.

### Added

- **`patra_last_insert_id(db)`** — the `AUTOINCREMENT` id of the most recent
  successful `INSERT` on the handle (auto-assigned or explicitly supplied), à
  la `sqlite3_last_insert_rowid`. Returns 0 on a fresh handle, a null handle,
  or when the last INSERT targeted a table with no `AUTOINCREMENT` column. An
  ignored `INSERT OR IGNORE` does not advance it; `UPDATE` / `DELETE` leave it
  untouched. Lets consumers drop the app-side id counter and use
  `AUTOINCREMENT` for `201`-with-created-row handlers (the gap that kept
  yeo-cy-test on explicit app-assigned ids).
- **`patra_rows_affected(db)`** — rows matched by the most recent
  `INSERT` / `UPDATE` / `DELETE`, à la `sqlite3_changes`. A successful INSERT
  is 1; an ignored `INSERT OR IGNORE` is 0; `UPDATE` / `DELETE` report the
  WHERE-matched count. Lets a `PUT` / `DELETE` handler distinguish "updated"
  from "nothing there" without a pre-`SELECT` existence probe.
  Both readbacks are captured at the `_exec_insert` / `_exec_update` /
  `_exec_delete` choke points, so they cover `patra_exec`, prepared
  statements, and `patra_insert_row` alike. New handle fields `DB_LAST_ID` /
  `DB_ROWS_AFFECTED` (DB handle 48 → 64 bytes); `tbl_update` / `tbl_delete`
  surface their matched count via `_tbl_rows_affected`.

### Changed

- **cyrius pin `6.2.1` → `6.2.19`.** No source change required for the bump
  itself (clears the build-time pin-drift warning against the installed
  6.2.19 toolchain).

### Gates

- **772 tests** (+25: `last_insert_id`, `last_insert_id OR IGNORE`,
  `rows_affected`, `rows_affected OR IGNORE`), 6 fuzz, 36 benchmarks (no
  regression — `insert_1k` ~22 µs, `insert_1k_prepared` ~14.7 µs, the
  readback `store64`s within noise), libro 15/15, vidya 19/19, lint clean.
  `dist/patra.cyr` regenerated.

## [1.11.2] - 2026-06-14

**SQL-tokenizer enum namespaced (`TK_*` → `SQLT_*`) to clear a symbol
collision with co-linked tokenizers.** patra's internal SQL token enum
in `src/sql.cyr` used unprefixed `TK_*` constants (`TK_IDENT = 2`,
`TK_COUNT = 36`, …). When patra is co-linked into a binary that also
pulls a separate tokenizer exporting its own `TK_*` token-kind constants
(e.g. [vyakarana](https://github.com/MacCracken/vyakarana)'s
`TK_IDENT = 0` / `TK_COUNT = 10` palette), cyrius's flat symbol namespace
silently resolves both names to one definition — and unlike duplicate
`fn`s, an enum-member-vs-`var` collision is **not** warned. The foreign
values won, so inside patra's SQL parser `TK_IDENT` became `0`, aliasing
patra's own `TK_EOF = 0`: every SQL identifier tokenized as EOF and
`sql_parse()` failed on otherwise-valid queries (e.g.
`SELECT content FROM objects WHERE hash = '…'`), surfacing as
`patra_query` returning 0. Discovered downstream in owl 1.4.0
(`sit` library swap, where owl co-links vyakarana + sit→patra).

### Fixed

- **`enum TokType` members renamed `TK_*` → `SQLT_*`** (247 refs, confined
  to `src/sql.cyr` + the SQL test). Internal-only — no public API change
  (these constants were never part of patra's exported surface; consumers
  use `patra_query` / `patra_exec`, not the token enum). Any consumer
  co-linking patra with another `TK_*`-exporting library is now collision-
  free. Full `.tcyr` suite 747/747 green; `dist/patra.cyr` regenerated.

## [1.11.1] - 2026-06-12

**cyrius pin `6.1.15` → `6.2.1` (ecosystem-wide stdlib pin sweep).**

### Changed

- **cyrius pin → 6.2.1.** No source changes — patra's `[deps] stdlib` carries no
  carved-out modules, and its sole external dep (sakshi) is unaffected. Verified
  green on 6.2.1: `cyrius deps` resolves cleanly, full `.tcyr` suite 747/747,
  bench 1/1, `dist/patra.cyr` regenerated.

## [1.11.0] - 2026-06-09

**Thread-safety: shared handles are now safe (yeo-cy-test P1).** A patra
db handle can now be shared across threads — concurrent `patra_exec` /
`patra_query` / prepared-statement / `patra_insert_row` calls are
internally serialized and memory-safe. This removes the footgun that
forced yeo-cy-test's worker pool to wrap **every** patra call in an
external `g_db_lock`. Also bumps the cyrius toolchain pin 6.0.3 → 6.1.15.

### Fixed

- **P1 — concurrent same-handle access no longer corrupts state.** The
  SQL parse/exec path uses process-global scratch (`_sql_toks`,
  `_sql_pr` in `sql.cyr`) shared across **all** db handles in the
  process, so two threads parsing at once clobbered each other's tokens
  and parse result — even on different databases — silently corrupting
  writes or crashing. v1.11.0 adds a process-global futex mutex
  (`_patra_mtx`) that serializes every self-contained statement
  operation. Because the racing scratch is process-global, the lock is
  too: a per-DB lock would leave a two-handle data race. The guarantee:
  **concurrent same-handle (and cross-handle) statement calls are
  memory-safe and serializable** — the P1 minimum bar. Verified by a new
  4-thread / 1000-insert stress test (`test_concurrency`): exact row
  count, zero torn rows; with the lock disabled the same test corrupts
  the DB so the count query returns nothing.

### Added

- **`atomic` stdlib dependency** (`cyrius.cyml [deps].stdlib`) and
  `include "lib/atomic.cyr"` in `lib.cyr` — supplies `atomic_cas` /
  `atomic_store` / `atomic_fence` for the futex mutex fast path
  (`atomic_cas` 0→1 acquire, `FUTEX_WAIT`/`FUTEX_WAKE` under contention;
  the stdlib `thread.cyr` 2-state scheme). **Consumers vendoring
  `dist/patra.cyr` must add `"atomic"` to their own `[deps].stdlib`** —
  cyrius does not resolve transitive deps (same constraint as the
  `sakshi` block; see README § Dependencies).
- `test_concurrency` unit test (+4 assertions, 743 → 747) — the unit
  suite now includes `lib/thread.cyr` + `lib/mmap.cyr` to spawn real
  worker threads against a shared handle.

### Changed

- **cyrius toolchain pin 6.0.3 → 6.1.15.** Build, full test suite, fuzz,
  benchmarks, and the aarch64 cross-build of `src/lib.cyr` all clean on
  the new pin with no source changes required for the bump itself.
- `dist/patra.cyr` regenerated via `cyrius distlib` (5130 → 5215 lines;
  now carries the `_patra_mtx` mutex + `atomic_*` call sites).

### Thread-safety contract (documented)

- Each **auto-commit statement** call (`patra_exec`, `patra_query`,
  `patra_prepare`, `patra_exec_prepared`, `patra_query_prepared`,
  `patra_insert_row`) is internally locked and safe to call concurrently
  on a shared handle.
- **Explicit `patra_begin` … `patra_commit` spans are NOT internally
  serialized** — per-call locking cannot make a multi-call transaction
  atomic across threads. A caller mixing explicit transactions with
  concurrent access must serialize the transaction span itself (or keep
  transactions on one thread). `patra_begin` / `patra_commit` /
  `patra_rollback` are intentionally left unlocked.
- Result-set accessors operate on caller-owned result sets (no shared
  state) and need no lock.
- Reader/writer parallelism (concurrent `SELECT`s, per-DB locking) is
  **P2** — out of scope here; the single internal lock caps DB work at
  one operation at a time, which is fine for sub-millisecond ops.

### Verified (cyrius 6.1.15, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **747 / 747** pass (+4 over
  v1.10.3 — the `test_concurrency` group: shared-handle open, count
  survives concurrent writers, all rows present / none lost, no corrupt
  rows).
- 6 / 6 fuzz harnesses clean.
- `cyrius bench tests/bcyr/patra.bcyr`: 36 benchmarks, **no regression**
  — mutex overhead is within measurement noise (`insert_1k_exec` 20 µs,
  `insert_1k_prepared` 14 µs; the uncontended `FUTEX_WAKE` on unlock is
  <2 % of a 20 µs insert and the kernel no-ops it when there are no
  waiters).
- Integration: libro 15 / 15, vidya 19 / 19. Lint clean (0 warnings
  across `src/` + `programs/`).
- aarch64 cross-build of `src/lib.cyr` clean (futex mutex + `atomic.cyr`
  carry aarch64 branches; `SYS_FUTEX` = 98 on arm64).
- DCE demo binary: 237,128 bytes (+5,696 over v1.10.3 — `atomic.cyr` +
  the mutex helpers and per-entry-point lock wrappers).

## [1.10.3] - 2026-05-27

**Bind parameters (yeo-cy-test HIGH) — closes the 1.10.x arc.** The final
and highest-impact yeo-cy-test blocker: `?` placeholders +
`patra_bind_int` / `patra_bind_text` close the SQL string-escaping hole.
All 5 yeo-cy-test blockers are now shipped; patra returns to a
no-queued-backlog state.

### Added

- **`?` placeholders + `patra_bind_int(stmt, idx, val)` /
  `patra_bind_text(stmt, idx, ptr, len)`** (sqlite3_bind_* shape). A `?`
  in an INSERT value, WHERE value, or UPDATE SET value is parsed to a
  bind slot; `patra_prepare` records the placeholder count, the
  `patra_bind_*` calls fill a per-statement bind area, and `_apply_binds`
  substitutes the concrete value into the restored parse result before
  exec — so every downstream path sees ordinary `COL_INT` / `COL_STR`
  values and needs no change. Bind buffers must stay valid until
  `patra_exec_prepared` / `patra_query_prepared` runs; binds can be
  re-set and the statement re-executed. Out-of-range bind index returns
  the new `PATRA_ERR_PARAM`.
- A bound text value flows into a `TEXT` column the same as into `STR`,
  so `INSERT INTO notes (body) VALUES (?)` + `patra_bind_text` stores
  arbitrary-size free text safely — **retiring the base64 stopgap** the
  SecureYeoman port was using.

### Security

- **SQL string-injection / escaping hole closed.** Previously the only
  way to store free text via `patra_exec` was to inline it as a `'…'`
  literal, and the tokenizer closes a literal at the first `'` with no
  `''` doubling or escapes — so a value containing a quote either
  truncated (`PATRA_ERR_SYNTAX`) or, crafted, injected SQL. Bound values
  are written to the row / compared as bytes and are never reparsed as
  SQL, so quotes and other metacharacters cannot escape the value.
  Regression-tested (`test_bind_text_quotes`, fuzz 170–172):
  `O'Brien'; DROP TABLE t--` bound as text stores verbatim, table intact.
- `patra_exec` / `patra_query` now reject a statement containing `?`
  (`PATRA_ERR_PARAM` / `0`) — placeholders require prepare + bind, so an
  unbound `COL_PARAM` can never reach a storage path.

### Changed

- `patra_bind_blob` (binary into BYTES via `?`) is intentionally **not**
  included — BYTES stays write/read-only via `patra_insert_row`. Deferred
  until a consumer needs SQL-driven binary writes.
- `dist/patra.cyr` regenerated via `cyrius distlib` (4986 → 5130 lines).

### Verified (cyrius 6.0.3, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **743 / 743** pass (+32 over
  v1.10.2 — 8 bind-parameter groups incl. INSERT/WHERE/UPDATE binds,
  rebind+reuse, the injection regression, text-into-TEXT, and error
  paths).
- 6 / 6 fuzz harnesses clean; `fuzz_sql` gains 14 bind invariants (exit
  codes 160–173) incl. a quote-injection case.
- `cyrius bench tests/bcyr/patra.bcyr`: 36 benchmarks, no regression
  (`insert_1k` 19 µs, `insert_1k_prepared` 14 µs — `_apply_binds`
  no-ops for unparameterized statements).
- Integration: libro 15 / 15, vidya 19 / 19. Lint clean.
- DCE demo binary: 231,432 bytes (+3,504 over v1.10.2).

## [1.10.2] - 2026-05-27

**TEXT column type (yeo-cy-test MEDIUM).** Second patch of the 1.10.x
arc. Surfaces variable-length text to SQL, lifting the 256-byte `STR`
cap that blocked real document storage. Shipped as a patch to keep the
yeo-cy-test batch in the 1.10 line (precedent: 1.6.1, 1.7.1). With this
in, `base64 + TEXT` already stores arbitrary-size text via `patra_exec`;
1.10.3 (bind parameters) will retire the base64 stopgap entirely.

### Added

- **`TEXT` column type** — `CREATE TABLE t (body TEXT)` (and `ALTER TABLE
  … ADD COLUMN body TEXT`). A TEXT cell is written from a SQL string
  literal in `INSERT` / `UPDATE` and stored in the same chain-page infra
  as `COL_BYTES` (16-byte `(first_page, length)` row ref, payload spilled
  across `PAGE_BYTES` pages), so the fixed-width row layout is preserved.
  Read back with the new `patra_result_get_text_len(rs, row, col)` +
  `patra_result_read_text(db, rs, row, col, out)` accessors. Unlike the
  256-byte `STR` slot, TEXT has no length cap.
- Composes with `AUTOINCREMENT` (1.10.1) and column-list / positional
  INSERT, and with `INSERT OR IGNORE` (a TEXT chain written for a row
  that's then skipped on a dedup hit is reclaimed, not orphaned).

### Changed

- TEXT chains are freed on `DELETE`, `DROP TABLE`, and `ALTER TABLE …
  DROP COLUMN` — reusing the existing BYTES chain-cleanup paths via a new
  `_col_is_chain` predicate that both BYTES and TEXT answer to (keeps the
  size, cleanup, and guard switches in sync).
- `UPDATE … SET text_col = '…'` rewrites the cell: the old chain is freed
  and a new one written.
- **Constraints:** `WHERE` on a TEXT column never matches and `CREATE
  INDEX` on TEXT is rejected (`PATRA_ERR_TYPE`) — variable-length values
  aren't comparable / hashable (same contract as BYTES). `BYTES` stays
  binary and programmatic-only (`patra_insert_row`); the TEXT vs BYTES
  split mirrors SQLite's TEXT vs BLOB.
- `dist/patra.cyr` regenerated via `cyrius distlib` (4912 → 4986 lines).

### Verified (cyrius 6.0.3, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **711 / 711** pass (+31 over
  v1.10.1 — 9 new TEXT groups incl. >256-byte, multipage, update,
  delete-frees-chain, WHERE/index rejection, ALTER ADD).
- 6 / 6 fuzz harnesses clean; `fuzz_sql` gains 10 TEXT invariants (exit
  codes 140–149).
- `cyrius bench tests/bcyr/patra.bcyr`: 36 benchmarks, no regression
  (`insert_1k` 20 µs, `bytes_insert_2kb` 26 µs unchanged).
- Integration: libro 15 / 15, vidya 19 / 19. Lint clean (now a hard CI
  gate — caught a 126-char `ColType` line during this cut, since split).
- DCE demo binary: 227,928 bytes (+1,648 over v1.10.1).

## [1.10.1] - 2026-05-27

**AUTOINCREMENT / rowid (yeo-cy-test LOW).** First patch of the 1.10.x arc
working the remaining yeo-cy-test blockers. Shipped as a patch (not a
minor) to keep the whole consumer-feedback batch in the 1.10 line —
consistent with patra precedent (1.6.1, 1.7.1 shipped features as
patches). Removes the hand-rolled id counter consumers seeded from
`SELECT id … ORDER BY id` at boot.

### Added

- **`AUTOINCREMENT` column modifier** — `CREATE TABLE t (id INT
  AUTOINCREMENT, …)`. When an INSERT omits the column (column-list form)
  or supplies `0` (positional), patra assigns the next id = current
  `max + 1` (`1` for an empty table); an explicit non-zero value is
  honored. INT-only, at most one per table (both rejected at parse with
  `PATRA_ERR_SYNTAX`). Composes with `OR IGNORE` (the auto id is computed
  before the dedup probe, so an auto id — always unique — never dedups;
  only explicit ids do). Deleting the highest row lets its id be reused
  (derive-from-MAX semantics, matching the consumer's prior `MAX(id)`
  pattern).

### Changed

- Schema page gains an additive `SCH_AUTOINC_COL` marker (offset 4072,
  stored as `col_idx + 1` so `0` = none). Backward-compatible: a zeroed
  old schema reads `0`, and an old patra opening a new autoinc DB just
  sees a normal INT column — no format break.
- `dist/patra.cyr` regenerated via `cyrius distlib` (4894 → 4912 lines).
- **CI/release modernization** (`.github/workflows/{ci,release}.yml`,
  patterned on sigil): the ~40-line manual cyrius tarball install is
  replaced by the upstream `install.sh` one-liner, still sourcing the
  version from the `cyrius.cyml` pin (no hardcoded version in YAML, per
  CLAUDE.md) and resolving deps via `cyrius deps`. CI `lint` is now a
  hard gate — any `warn` line fails the build (patra's `src/*.cyr` +
  `programs/*.cyr` lint clean, so no exemptions needed) — replacing the
  prior advisory `|| true`.

### Verified (cyrius 6.0.3, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **680 / 680** pass (+28 over
  v1.10.0 — 5 new AUTOINCREMENT groups).
- 6 / 6 fuzz harnesses clean; `fuzz_sql` gains 13 AUTOINCREMENT
  invariants (exit codes 120–132) covering parse guards, sequential
  auto-assign, explicit/zero handling.
- `cyrius bench tests/bcyr/patra.bcyr`: 36 benchmarks, no regression —
  `insert_1k` 20 µs unchanged (the auto-assign branch is one load + test
  for non-autoinc tables).
- Integration: libro 15 / 15, vidya 19 / 19.
- DCE demo binary: 226,280 bytes (+1,216 over v1.10.0).

## [1.10.0] - 2026-05-27

**Consumer-driven feature release (yeo-cy-test).** Clears two of the
blockers the SecureYeoman → Cyrius port probe filed against patra
(2026-05-27): column-list INSERT (MEDIUM) and the sakshi transitive-dep
packaging gap (LOW). Toolchain pin moves 6.0.1 → 6.0.3 within the 6.0.x
line. The higher-impact yeo-cy-test items — bind parameters / SQL string
escaping (HIGH), TEXT/VARLEN columns (MEDIUM), rowid / AUTOINCREMENT
(LOW) — remain on the [roadmap](docs/development/roadmap.md) for a later
cut.

### Added

- **Column-list INSERT** — `INSERT INTO t (a, b) VALUES (…)`. Values bind
  to the named columns by name (any order); columns left unnamed take
  their zero/empty default. Plain positional `INSERT INTO t VALUES (…)`
  is unchanged. The value count must equal the named-column count
  (`PATRA_ERR_COLCOUNT` otherwise); an unknown column name is
  `PATRA_ERR_NOTFOUND`, a column named twice is `PATRA_ERR_SYNTAX`, and a
  value whose type mismatches its column is `PATRA_ERR_TYPE`. Composes
  with `OR IGNORE` and with prepared statements. Removes the positional
  brittleness yeo-cy-test hit porting SQLx/axum code that names columns.
  Parser carries the column-name list in the free tail of the 4096-byte
  parse-result buffer (`PR_INS_COLS` at 2824, past the WHERE region —
  INSERT never populates WHERE); exec resolves each name via
  `_wh_resolve_col` and binds into the row.

### Changed

- `cyrius` pin bumped 6.0.1 → 6.0.3 in `cyrius.cyml`. Patch bump within
  the 6.0.x line. 6.0.3 also heals the 6.0.1 `cyrius deps --lock`
  regression — `cyrius.lock` now serializes full content (81-byte stub →
  6595 bytes / 81 deps); the regenerated lock ships with this release.
- `dist/patra.cyr` regenerated via `cyrius distlib` (4785 → 4894 lines;
  the column-list parser/exec additions).

### Documentation

- README gains a **Dependencies** section documenting the sakshi
  transitive-dep requirement: cyrius does not resolve transitive deps, so
  a consumer declaring `[deps.patra]` must also declare `[deps.sakshi]`
  at patra's pinned tag or the link fails on undefined `sakshi_*`
  symbols. Mirrored as a maintainer note in `cyrius.cyml [deps.sakshi]`.
  The single-include `dist/patra.cyr` bundle carries the same
  requirement.
- README **SQL Supported** lists the column-list INSERT form and its
  bind/default semantics.

### Verified (cyrius 6.0.3, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **652 / 652** pass (+32 over
  v1.9.5 — 6 new column-list INSERT test groups).
- 6 / 6 fuzz harnesses clean; `fuzz_sql` gains 20 column-list invariants
  (exit codes 100–119) covering malformed lists, valid named lists,
  reorder, omitted-column defaults, and the unknown/count error paths.
- `cyrius bench tests/bcyr/patra.bcyr`: 36 benchmarks complete; no
  regression vs the v1.9.5 baseline — the column-list branch adds zero
  overhead to positional INSERT (`parse_insert` 7 µs).
- Integration: libro 15 / 15, vidya 19 / 19.
- DCE demo binary: 225,064 bytes (60,606 NOPed) under `CYRIUS_DCE=1`.

## [1.9.5] - 2026-05-21

**Cyrius 6.0 toolchain bump.** Pins `cyrius` 5.11.4 → 6.0.1 —
patra's first major-version cyrius bump. Cyrius 6.0 renames the
named compiler (`cc5` → `cycc`, `cc5_aarch64` → `cycc_aarch64`)
and removes the legacy aliases on the release-asset path, but
patra's CI invokes the `cyrius` CLI wrapper (`cyrius build`,
`cyrius test`, `cyrius lint`, `cyrius distlib`) rather than the
named-compiler binary directly, so no workflow surgery was
required for the rename itself. Pattern-match against agnosys
(commits 4588938 + b1e9eca) — that repo's CI invokes
`cc5 --version` as a verify step and ships an aarch64
cross-build, so it had to migrate both call sites; patra's
narrower CI surface inherits the rename transparently.

### Changed

- `cyrius` pin bumped 5.11.4 → 6.0.1 in `cyrius.cyml`. Major
  bump driven by the `cc5` → `cycc` compiler-binary rename
  (Cyrius 6.0 release manifest). No language-level breakage
  surfaced in patra: lint clean (0 warnings on `src/lib.cyr`
  include graph), full test sweep green.
- `dist/patra.cyr` regenerated via `cyrius distlib` at v1.9.5
  (4785 lines, unchanged shape — bundle regen tracks the
  package.version stamp).

### Verified (cyrius 6.0.1, x86_64)

- `cyrius test tests/tcyr/patra.tcyr`: **620 / 620** pass.
- 6 / 6 fuzz harnesses clean (btree, bytes, file, jsonl, sql,
  wal); each ran to completion under the 10s CI timeout.
- `cyrius bench tests/bcyr/patra.bcyr`: 35 benchmarks complete;
  no regressions vs 1.9.4 baseline
  (btree_insert_1k 4µs, btree_search_1k 2µs,
  insert_500_sync_batch 81µs, insert_1k_prepared 14µs).
- `cyrius build programs/demo.cyr`: DCE-clean, 322 unreachable
  fns NOPed (59,889 bytes).
- libro integration: **15 / 15** asserts pass.
- vidya integration: **19 / 19** asserts pass.
- aarch64 cross-build of `src/lib.cyr`: produces a valid ARM
  aarch64 ELF (1262 unreachable fns NOPed) — confirms 1.9.1's
  aarch64 portability still holds under cyrius 6.0.

### Notes

- CI workflows (`.github/workflows/ci.yml`,
  `.github/workflows/release.yml`) are unchanged: patra's
  install path copies `$CYRIUS_DIR/bin/*` wholesale, so it
  picks up `cycc` automatically when present and continues to
  copy any legacy `cc5` binary if a transitional release ships
  both. No `cc5 --version` / `cc5_aarch64` references existed
  in patra to update — the only `cc5` mention in-tree is the
  historical-incident comment in `scripts/version-bump.sh`
  describing cyrius's own pre-5.6.39 drift, kept as context.

### Docs (same-day follow-up)

Conformance pass against the genesis [first-party-documentation.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/first-party-documentation.md) + [example_claude.md](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/example_claude.md) standards:

- **`CLAUDE.md` refactored** to durable rules only. Stripped the
  inlined "Stable: 1.9.x — …" multi-version narrative block and
  the inlined version number; volatile state now lives in
  [`docs/development/state.md`](docs/development/state.md). Matches
  the cyrius / sit CLAUDE.md shape.
- **`docs/development/state.md` created** — live volatile state:
  current version, cyrius / sakshi pins, binary sizes
  (~224 KB demo, ~266 KB aarch64 `src/lib.cyr` cross-build),
  11-module source layout table, full 35-bench numbers under
  cyrius 6.0.1, dependency pins, consumers, recent-release table
  through 1.9.5, known footguns.
- **`docs/doc-health.md` created** — bucketed ledger (Fresh /
  Stale / Read-through / Evergreen / Archive / Open-question)
  covering all ~18 markdown files. Dedicated "Cyrius language
  usage across docs" drift table.
- **`docs/development/issues/archive/`** created. The
  `2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md` issue
  moved there with an `ARCHIVED` header — **resolved upstream in
  cyrius 6.0.1**: internal buffer raised 131,072 → 524,288 bytes
  (4× bump), verified by feeding a 6,665,292-byte concatenated
  source to `cyrfmt` (output now caps at 524,289 bytes, not
  131,072). Patra's largest source file is 130,692 bytes after
  v1.9.2's ASCII pass — well under the new cap.
- **`docs/development/BENCHMARKS.md` re-baselined** under cyrius
  6.0.1. Full 35-bench sweep, two runs, medians taken. Re-baseline
  notes section calls out the deltas vs the prior 2026-04-24 /
  v1.8.1 / cyrius 5.6.39 table:
  - tmpfs-bound benches: flat-to-faster (0–10%) — compiler-side
    wins from cyrius 5.6.39 → 6.0.1
  - `select_where_1k`: ~22% faster (1.51 ms → 1.18 ms) — largest
    tmpfs improvement, from WHERE-evaluator codegen wins
  - `insert_500_sync_full`: 19.7 ms → 3.22 ms (~84%) and
    `insert_500_sync_batch`: 300 µs → 90 µs (~70%) — **hardware-
    class shift**, not a compiler/source claim. Disk-bound; the
    underlying NVMe is faster on this measurement host. The
    BATCH-vs-FULL speedup ratio recomputes from ~64× to ~36×;
    the absolute BATCH improvement is what consumers actually see
  - No regressions anywhere; `bytes_read_2kb` shifted 5 → 6 µs but
    that's within the 4–16 µs min/max noise range
- **`CONTRIBUTING.md`** — `cc2` (pre-`cc5`-era compiler reference)
  → `cyrius.cyml [package].cyrius` pointer; expanded with deps /
  fuzz / bench / process steps.
- **`docs/development/roadmap.md` + `completed-phases.md`** —
  rewritten through the 1.9.x line; previously stopped at 1.8.3 /
  1.6.0 respectively.
- **`docs/adr/README.md` + `docs/adr/template.md`** + **`docs/
  architecture/README.md`** created — ADR / architecture index +
  ADR-authoring template per the standard.

No source changes; CHANGELOG narrative and doc tree only.

## [1.9.4] - 2026-05-11

### Changed

- **Stdlib annotation pass**: every public fn in `src/*.cyr`
  carries a `: i64` return-type annotation. Mechanical pass
  matching cyrius's v5.11.x annotation arc; parse-only, zero
  runtime / codegen change.
- `cyrius` pin bumped 5.8.64 → 5.11.4 — required for `: i64`
  return-type syntax (v5.10.x REAL TYPE SYSTEM).
- `dist/patra.cyr` regenerated via `cyrius distlib` at v1.9.4.
  Ready for next cyrius-side fold-in slot.

### Verified

- `cyrius build src/lib.cyr build/patra`: green.

## [1.9.3] - 2026-05-05

### Changed

- `cyrius` pin bumped 5.7.48 → 5.8.64 ahead of the cyrius v5.8.65
  stdlib foldin. Patra is on the foldin manifest; this patch is
  the prerequisite for cyrius's `[deps].patra.tag` to point at
  1.9.3 in the foldin slot.
- `[deps.sakshi].tag` bumped 0.9.0 → 2.2.3 — closes a 1.3.0+
  version-of-sakshi gap (patra had been pinned to a very old
  sakshi). Modules path corrected at the same time:
  `"sakshi.cyr"` → `"dist/sakshi.cyr"` (the canonical convention
  used by every other dep manifest).
- No source changes beyond the manifest fixes. `dist/patra.cyr`
  rebuilt at 4785 lines.

### Verified

- `cyrius test`: **620 / 620** asserts pass against cyrius 5.8.64
  with sakshi 2.2.3 resolved.
- Manifest/module path now canonical; future bumps won't trip the
  resolver.

## [1.9.2] - 2026-04-30

**Lint / fmt clean surface — pre-existing pollution flushed.** 1.9.1
landed the toolchain bump and aarch64 unblock but flagged ~50
upstream-surfaced lint warnings + fmt drift on test/fuzz files as
"pre-existing pollution, not 1.9.1 introduced, not CI-blocking".
This patch closes those out so the surface lints + formats clean
end-to-end. Also extends the syscall-wrapper migration started in
1.9.1 to the remaining `SYS_CLOSE` / `SYS_READ` / `SYS_WRITE`
callers (no portability impact — those numbers are arch-stable —
but the `sys_*` wrapper form removes the per-call-site
`syscall arity mismatch` warnings that surfaced during aarch64
cross-build).

### Changed

- **Banner-comment unicode → ASCII** across `tests/tcyr/patra.tcyr`,
  `tests/bcyr/patra.bcyr`, and four fuzz harnesses. 1,558 occurrences
  of `─` (U+2500 BOX DRAWINGS LIGHT HORIZONTAL, 3 bytes UTF-8) →
  `-`, plus 39 `—` (em-dash) → `--` and 27 `→` (arrow) → `->`.
  Visual structure preserved; pure encoding swap.

  Two side effects this fixes:
  1. **38 `line exceeds 120 characters` lint warnings vanish.**
     `cyrlint` counts bytes, not characters, so a 60-char banner
     of `─`s was 180 bytes wide and tripped the 120-byte cap. Same
     issue across all 9 long-line warnings in `fuzz/*.fcyr`.
  2. **`tests/tcyr/patra.tcyr` falls under the 128 KB
     cyrfmt/cyrlint internal buffer cap** (134,107 → ~131,000
     bytes), eliminating the false-positive
     `unclosed braces at end of file` warning at line 3681 and the
     silent truncation that broke `cyrfmt --write` on this file.
     Root cause filed in
     `docs/development/issues/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md`
     — same shape as the v5.7.36 distlib 64 KB → 256 KB fix that
     should propagate to cyrfmt/cyrlint upstream.

- **Multi-blank-line cluster** at `tests/tcyr/patra.tcyr:1006-1009`
  collapsed (between the v0.11 SHA-256 and Transactions sections) —
  the only two `multiple consecutive blank lines` lint warnings.

- **Syscall wrapper migration extended — 27 sites across 5 modules**
  (continues 1.9.1's `sys_open`/`sys_unlink` migration):
  - `src/page.cyr` — 2 sites (`page_read`, `page_write` — both
    `sys_read`/`sys_write`).
  - `src/wal.cyr` — 13 sites (`wal_start` header write, `wal_log_page`
    read+write, `wal_commit` close, `_wal_hdr_verify` read,
    `wal_rollback` close+read+write+close, `wal_recover`
    close+read+write+close).
  - `src/file.cyr` — 4 sites (`patra_hdr_read` read, both write paths,
    `_pt_file_create` write+close).
  - `src/jsonl.cyr` — 5 sites (`jsonl_close`, `jsonl_append` write × 2,
    `jsonl_read` read, `jsonl_read_streaming` read).
  - `src/lib.cyr` — 3 sites (open-handle close paths).

  Pattern: `syscall(SYS_CLOSE, fd)` → `sys_close(fd)`,
  `syscall(SYS_READ, fd, buf, n)` → `sys_read(fd, buf, n)`,
  `syscall(SYS_WRITE, fd, buf, n)` → `sys_write(fd, buf, n)`.
  Pass-through on x86_64. Net effect on aarch64 cross-build:
  warning count down on cleanly-wrappable callers; the remaining
  direct callers (`SYS_LSEEK`, `SYS_FLOCK`, `SYS_FDATASYNC`,
  `SYS_GETRANDOM`, `syscall(201, …)` for `time(2)`) stay direct —
  no stdlib wrappers exist for those today, and their numbers are
  either arch-stable or arch-defined per-file.

### Fixed

- **`cyrfmt --write` no longer corrupts `tests/tcyr/patra.tcyr`.**
  The file is now under the 128 KB upstream tool buffer ceiling so
  fmt processes the full content. Previously
  `cyrfmt --write tests/tcyr/patra.tcyr` was a destructive operation
  (silent data loss — truncated mid-identifier near
  `test_like_underscor`, dropping `fn main()`'s closing brace and
  the `var r = main(); syscall(SYS_EXIT, r)` epilogue). See the
  upstream issue file referenced above.

### Added

- **`docs/development/issues/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md`**
  — root-cause writeup of the upstream cyrfmt/cyrlint 128 KB
  buffer limit. Includes a synthetic reproducer, byte-precise
  cause, suggested upstream fix (match v5.7.36 distlib's 64K→256K
  bump, or stream the input/output), and the pinned workaround
  applied here. To revisit when next cyrius bump lands.

### Verified

- Build clean on 5.7.48: `OK`, only the expected `dead: sakshi_error`
  unused-import report.
- 620/620 unit tests, 6/6 fuzz harnesses (btree, bytes, file,
  jsonl, sql, wal), libro integration 15/15, vidya integration
  19/19, demo runs cleanly.
- Lint sweep `0 warnings` across every `src/*.cyr`,
  `programs/*.cyr`, `tests/tcyr/*.tcyr`, `tests/bcyr/*.bcyr`,
  `fuzz/*.fcyr`. Fmt sweep `0 drift` across the same surface.
- aarch64 cross-build still produces a valid ARM aarch64 ELF
  (`CYRIUS_DCE=1 cyrius build --aarch64 src/lib.cyr build/patra-aarch64`
  → `ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV),
  statically linked, no section header`). Remaining `syscall arity
  mismatch` warnings are now confined to the unwrappable LSEEK /
  FLOCK / FDATASYNC / GETRANDOM / time callers.
- `dist/patra.cyr` regenerated (4785 lines, v1.9.2).
- Lockfile (sakshi 0.9.0) unchanged.

## [1.9.1] - 2026-04-30

**aarch64 portability + toolchain bump 5.7.8 → 5.7.48.** The
syscall surface migrates off raw `SYS_OPEN` / `SYS_UNLINK`
(absent from aarch64's syscall table — the kernel only has the
AT-variants on arm64) onto the stdlib's arch-translating
`sys_open(path, flags, mode)` / `sys_unlink(path)` wrappers.
`build/patra-aarch64` now produces a valid ARM aarch64 ELF;
unblocks downstream consumers that need to cross-compile
through patra (yukti's device manager, vidya, sit, libro).

### Changed

- **Toolchain pin bumped 5.7.8 → 5.7.48** (`cyrius.cyml`). 40
  patches across 35 days — the longest minor in cyrius history
  (v5.7.0 2026-03-26 → v5.7.48 2026-04-30 closeout backstop).
  The arc is mostly stdlib expansion (json pretty-print +
  streaming + RFC 6901 pointer in v5.7.40-5.7.42, regex engine
  in v5.7.18, JSON tagged-tree engine in v5.7.20, sandhi HTTP
  fold at v5.7.0, Landlock + getrandom syscall wrappers in
  v5.7.35) and aarch64 backend hardening (f64 basic ops in
  v5.7.30, codebuf cap raised in v5.7.34) — none of which patra
  exercises. Two latent language gotchas surface during the
  bump — both audited, neither requires a patra code change:
  - `var buf[N]` inside a function body is **static data**, not
    stack — consecutive calls share backing memory, so any
    `Str` or pointer aliasing into `buf` dangles on the next
    call. Patra has zero such sites in src/ — discipline note
    in CLAUDE.md ("Heap-allocate large buffers — `var
    buf[256000]` bloats binary by 256KB") was followed
    consistently. All buffers go through `pg_alloc()` /
    `fl_alloc()`.
  - 5.x stdlib lookup helpers (`toml_get`, `args_get`, etc.)
    take cstr keys, not `Str`. Patra rolls its own SQL parser /
    JSON tokenizer / B-tree and consumes none of the affected
    helpers — `[deps] stdlib` lists only `syscalls`, `string`,
    `alloc`, `freelist`, `io`, `fmt`, `str`, `vec`. Nothing to
    migrate.

  Notable 5.7.x additions patra doesn't currently exercise but
  worth flagging:
  - `cyrius smoke` / `cyrius soak` subcommands (v5.7.38) —
    natural fit for the alloc-pressure-heavy test surface.
  - `cyrius api-surface` (v5.7.33) — public-API diff gate;
    could formalize patra's stable surface for libro / vidya /
    sit / yukti / daimon.
  - `lib/security.cyr` Landlock + `lib/random.cyr` getrandom
    (v5.7.35) — useful for path-traversal hardening on
    `.patra` file open paths.
  - `lib/test.cyr` v1 with `test_each` table-driven dispatch
    (v5.7.43) — could compress the 620-assertion suite.

  Full gate verified on 5.7.48: build 0 warnings (modulo
  expected `dead:` reports from DCE), `cyrius lint` 0 warnings
  on every `src/*.cyr`, 620/620 unit tests pass, 6/6 fuzz
  harnesses pass (btree, bytes, file, jsonl, sql, wal),
  benchmarks running cleanly (1.8.x perf claims preserved:
  insert_1k_prepared 14µs, dedup_insert_or_ignore_500 14µs,
  insert_500_sync_batch 87µs), libro integration 15/15 pass,
  vidya integration 19/19 pass, demo runs cleanly. Lockfile
  unchanged (sakshi 0.9.0 tag didn't move).

- **Syscall wrapper migration — 9 sites across 3 modules**
  (the aarch64 unblock):
  - `src/jsonl.cyr:11` — `jsonl_open(path)` now uses
    `sys_open(path, 132162, 420)` (was raw
    `syscall(SYS_OPEN, …)`).
  - `src/file.cyr:178` — `_pt_file_create(path)` now uses
    `sys_open(path, 194 + O_NOFOLLOW, 420)`.
  - `src/file.cyr:191` — `_pt_file_open(path)` now uses
    `sys_open(path, 2 + O_NOFOLLOW, 0)`.
  - `src/wal.cyr:77` — `wal_start(...)` now uses
    `sys_open(wal_path, 578, 420)`.
  - `src/wal.cyr:204` — `wal_recover(...)` now uses
    `sys_open(wal_path, 0, 0)`.
  - `src/wal.cyr:149,177,197,227` — four `wal_*` cleanup
    paths now use `sys_unlink(wal_path)` (was raw
    `syscall(SYS_UNLINK, …)`).

  The wrappers are pass-through on x86_64 (same `SYS_OPEN = 2`
  / `SYS_UNLINK = 87` as before — no behavioral change) and
  dispatch through `SYS_OPENAT(AT_FDCWD, …)` /
  `SYS_UNLINKAT(AT_FDCWD, …)` on aarch64. Flag values are
  POSIX-stable across arches; the migration is purely
  call-site syntax. Verified:
  `CYRIUS_DCE=1 cyrius build --aarch64 src/lib.cyr
  build/patra-aarch64` → "ELF 64-bit LSB executable, ARM
  aarch64, version 1 (SYSV), statically linked, no section
  header". Nine `syscall arity mismatch` warnings remain on
  the *other* direct syscall callers (`SYS_FDATASYNC`,
  `SYS_LSEEK`, `SYS_READ`, `SYS_WRITE`, `SYS_CLOSE`,
  `SYS_FLOCK`) — those are arch-stable so no portability
  blocker, but a follow-on patch could migrate them to their
  matching `sys_*` wrappers for warning hygiene.

- `dist/patra.cyr` regenerated (4785 lines, v1.9.1). Generated
  code byte-identical to v1.9.0 modulo the version header and
  the 9 syscall call sites — semantic equivalence on x86_64
  preserved.

## [1.9.0] - 2026-04-26

**`json_build` → `patra_json_build` rename to clear stdlib
collision with `lib/json.cyr`.** Required by cyrius v5.7.9's
new duplicate-fn warning.

### Changed (BREAKING — minor bump)

- **`fn json_build(buf, max, keys, vals, types, n)` →
  `fn patra_json_build(buf, max, keys, vals, types, n)`** in
  `src/jsonl.cyr`. The fn name collided with
  `lib/json.cyr::json_build/1` (the general pairs-vec utility);
  consumers including both modules saw last-include-wins
  semantics with the losing arity silently miscompiling. Cyrius
  v5.7.9 now emits a `warning: duplicate fn` at registration
  time; this rename makes patra's variant unambiguous and matches
  the `patra_*` namespace prefix used elsewhere in patra
  (`patra_open`, `patra_close`, `patra_prepare`, etc.). Body and
  semantics unchanged.
- Test caller in `tests/tcyr/patra.tcyr::test_json_build`
  updated to call `patra_json_build`.
- Comment in `src/jsonl.cyr` referring to the buffer-size
  contract updated to use the new name.

### Migration

Consumers calling `json_build(buf, max, keys, vals, types, n)`
on a patra dep ≥ 1.9.0 must rename the call to
`patra_json_build(...)`. The 7-arg `json_build_lens(...)` is
unchanged and remains the recommended path for inputs that may
contain embedded NUL bytes.

### Compiler version

- Toolchain pin: cyrius v5.7.8 (the most-recent released cyrius
  as of this patra release). Cyrius v5.7.9 — when released —
  is the version where the duplicate-fn warning actually fires;
  this patra release does NOT require it. The pin moves to v5.7.9
  in the next patra patch after the cyrius v5.7.9 tarball is
  available on GitHub Releases. (Pinning ahead of an unreleased
  cyrius version is what tripped the v1.9.0 first-push CI: the
  installer 404'd on `cyrius-5.7.9-x86_64-linux.tar.gz`.)

## [1.8.3] - 2026-04-24

Release-prep pass: format, lint, doc summaries, regenerated dist bundle.

### Changed
- **`cyrius fmt`** applied to `src/btree.cyr` and `src/lib.cyr` —
  whitespace-only continuation-line reflow on three multi-line argument
  lists. No behavior change.
- **`cyrius lint`** clean across all 11 source files (was 1 warning;
  shortened two over-long section-header comments in `src/file.cyr`
  and `src/lib.cyr` that exceeded the 120-byte cap when counting the
  UTF-8 box-drawing chars).
- **`cyrius doc`** clean across all public APIs. The doc tool extracts
  the LAST `#` line immediately above each `fn`; multi-line block
  comments were causing fragments like "writes — losing data on close
  would defeat the durability contract." to surface as `patra_close`'s
  doc string. Added single-line summary comments to the bottom of the
  affected blocks in `src/file.cyr` and `src/lib.cyr` (`pg_alloc`,
  `pg_free`, `patra_close`, `patra_set_sync_mode`, `patra_get_sync_mode`,
  `patra_prepare`, `patra_exec_prepared`, `patra_result_get_str_len`,
  `patra_result_read_bytes`, `patra_insert_row`, `patra_hdr_write_nosync`,
  `patra_hdr_verify`). Existing detailed block comments are retained
  for human readers; the trailing single-liner just gives the doc tool
  something clean to extract.
- **`dist/patra.cyr`** regenerated via `cyrius distlib` — 4777 lines,
  v1.8.3 header. Bundle shape unchanged from 1.8.2 except the version
  string and the formatted/doc-cleaned source.

### Verified
- `cyrius build programs/demo.cyr build/demo` — clean
- `cyrius test tests/tcyr/patra.tcyr` — 620 / 620 passing
- `cyrius fuzz fuzz/` — 6 / 6 passing
- `cyrius lint src/*.cyr` — 0 warnings across 11 files
- `cyrius fmt src/*.cyr --check` — no diffs
- `cyrius doc --check src/*.cyr` — 0 undocumented across 11 files
- `cyrius distlib` — `dist/patra.cyr` regenerated, 4777 lines

## [1.8.2] - 2026-04-24

Three perf optimizations bundled, all flagged as deferred in 1.8.1's
"Considered, Deferred" section. Each lands a measurable win and they
compose cleanly: prepared statements call into the same hot paths that
the slab + word-at-a-time helpers accelerate.

### Added
- **4KB page-slab allocator** (`pg_alloc` / `pg_free` in `src/file.cyr`).
  LIFO stack of pre-allocated `PAGE_SIZE` buffers replaces
  `fl_alloc(PAGE_SIZE)` / `fl_free` at ~45 hot sites across
  `btree.cyr`, `bytes.cyr`, `table.cyr`, `lib.cyr`, `file.cyr`.
  `PG_SLAB_MAX = 32` caps retained memory; overflow falls back to
  freelist transparently. Skips size-class lookup + per-call freelist
  bookkeeping on the dominant 4KB scratch-buffer pattern.
- **Word-at-a-time `_memeq256(a, b)`** in `src/row.cyr` — 32 × 8-byte
  loads, returns 1 if equal, 0 otherwise. Used by `_exec_insert`'s
  INSERT OR IGNORE STR conflict-probe verify (replaces the
  `memeq(..., COL_STR_SZ)` byte loop). Stdlib `memeq` is byte-by-byte
  for portability; this helper is COL_STR_SZ-specific.
- **Prepared statements** — four new public APIs in `src/lib.cyr`:

  | API                                   | Effect |
  |---------------------------------------|--------|
  | `patra_prepare(db, sql)`              | Tokenize + parse once, return opaque stmt handle (4112 bytes; owns a copy of the SQL string). 0 on parse error. |
  | `patra_exec_prepared(db, stmt)`       | Dispatch a prepared DDL/DML stmt without re-parsing. |
  | `patra_query_prepared(db, stmt)`      | Same, for SELECT. Returns result set or 0. |
  | `patra_finalize(stmt)`                | Free the stmt + its owned SQL buffer. Safe on 0. |

  The stmt holds an 8-byte SQL pointer + length + a 4096-byte snapshot
  of the parsed `_sql_pr`. `_stmt_restore` copies the snapshot into
  `_sql_pr` (word-at-a-time, since stdlib `memcpy` is byte-by-byte
  and a 4KB byte-loop would eat most of the win) before dispatching
  through the existing `_exec_*` / `_patra_query_exec` paths. Single-
  threaded — the `_sql_pr` global is overwritten per call.
- **`_patra_query_exec(db)`** internal split — extracted the body of
  `patra_query` so prepared-query and ad-hoc query share the same
  implementation. No caller-visible effect.
- **25 new tests** (595 → 620): prepared INSERT + SELECT, dispatch
  across all DDL/DML stmt types, syntax-error returns 0, stmt owns
  its SQL buffer (input freed-after-prepare still works),
  `patra_finalize(0)` is a no-op, prepared INSERT OR IGNORE on
  STR-indexed table (exercises slab + memeq256 + prepared together).
- **2 new benchmarks**:

  | Bench                  | Avg / insert |
  |------------------------|--------------|
  | `insert_1k_exec`       | 22µs         |
  | `insert_1k_prepared`   | 14µs         |

  ~36% faster per repeated INSERT. The saving (~8µs) matches the
  `parse_insert` bench; the prepared path skips the tokenize+parse
  on each call and the word-at-a-time `_stmt_restore` keeps the
  4KB snapshot copy from eating the win.

### Changed
- **47 `fl_alloc(PAGE_SIZE)` call sites** routed through `pg_alloc`;
  matching `fl_free` calls routed through `pg_free`. Internal change
  — no caller-visible effect. Existing freelist allocations for
  non-PAGE_SIZE buffers (token arrays, refs buffers, row scratch)
  unchanged.

### Notes
- All 620 tests pass against the new paths. Slab cap of 32 buffers
  bounds retained memory at 128 KB; chosen to comfortably cover the
  deepest btree walk (page reads at every level + path tracking +
  scratch).
- Prepared statements are single-threaded by design; `_sql_pr` is
  global, and concurrent prepare + exec_prepared would race. Patra's
  flock-protected single-writer model already enforces this.
- The slab + memeq256 deltas are too small to show on individual
  benches at this scale (each saves a few hundred ns per op);
  they're load-bearing for the prepared-statement win, where 4KB
  copies and 256-byte compares per call would otherwise dominate.

## [1.8.1] - 2026-04-24

Optimization-review pass after the 1.6.1 → 1.8.0 perf-feature sweep.
Surveyed Cyrius compiler changes since the prior pin and the vidya
knowledge base for tractable patra-side wins, then shipped what
actually clears the bar.

### Changed
- **Cyrius toolchain pin** raised from `5.6.21` to `5.6.39`. The
  5.6.21→5.6.39 compiler chain shipped:
  - **Linear-scan register allocation** (5.6.20–24) — Poletto-Sarkar
    picker auto-enabled for x86; reduces stack-frame load/store on
    hot loops with several locals (e.g. `sql_tokenize`, parser
    recursive-descent, btree walks). cc5-on-self measured a net
    −2–5% across regalloc phases.
  - **Codebuf NOP compaction** (5.6.27) — strips picker's 4-byte NOP
    fills post-regalloc and repairs disp32/JMP displacements.
    cc5-on-self: −2.13% binary, −16 KB cache pressure.
  - **Dead-store elimination** (5.6.18) — removes redundant
    `STORE_LOCAL` when the next instruction overwrites the same
    local.
  - **Bare-truthy branch fix** (5.6.21) — the 5.6.x truthy-on-fn-call
    codegen regression that prompted patra's earlier defensive `!= 0`
    sweep (since reverted).

  Pin is metadata-only — the local installed `cyrius` is what
  actually generates code. The bump documents the compatibility
  floor that captures these gains for downstream users on older
  pins.

- **No patra-side code changes.** All 595 tests, 6 fuzz harnesses,
  and 33 benchmarks pass against the bumped pin. Bench numbers
  unchanged from 1.8.0 (since the local cyrius was already 5.6.39
  during the 1.8.0 release run).

### Added
- **`docs/development/BENCHMARKS.md`** — baseline table for all 33
  benches plus a "perf arc 1.6.0 → 1.8.1" section showing the
  cumulative wins from sit's perf-review sweep. Captured on
  Linux 6.18 / btrfs / NVMe / x86-64 with cyrius 5.6.39.

### Considered, Deferred
- **Slab allocator for row buffers** — vidya's `allocators` entry
  flags this as a tractable medium-effort win on insert-heavy
  workloads. Deferred until a profiled hot-path actually points at
  allocation pressure; the patch-strategy preference says no
  speculative refactors. Patra's existing `fl_alloc` / `alloc`
  split (freelist + bump) already covers the documented patterns.
- **Word-at-a-time `memeq` for COL_STR_SZ comparisons** — could
  shave a few hundred nanoseconds off the `INSERT OR IGNORE` STR
  verify path, but the cost there is dominated by `btree_search`
  + `page_read`, not the byte loop. Not currently a bottleneck.
- **Prepared statements / cached SQL parse trees** — every
  `patra_exec` re-tokenizes + re-parses (8–10µs/call). For sit's
  300-object clone that's ~3ms in parsing, dwarfed by the
  fdatasync-bound writes 1.8.0 already amortized. Real win exists
  but the API + schema work belongs in 1.9.0, not a patch.

## [1.8.0] - 2026-04-24

Group commit / batched fsync. Third and final follow-up from sit's v0.6.4
perf review — the `clone-100commits` bottleneck is 300 × ~1ms fdatasync
on the implicit-per-exec path, which an opt-in batch mode collapses by
flushing once per 64 writes instead of once per write. Drops single-INSERT
durability cost from ~19.5ms to ~306µs on real-disk btrfs/nvme — about
**64× faster** for the workload sit hits during clone.

### Added
- **Per-DB sync mode (`PATRA_SYNC_FULL` / `PATRA_SYNC_BATCH`)** with
  three new public APIs in `src/lib.cyr`:

  | API                                   | Effect |
  |---------------------------------------|--------|
  | `patra_set_sync_mode(db, mode)`       | Switch mode. Flushes pending writes before the switch so no batch crosses a mode boundary unsynced. |
  | `patra_get_sync_mode(db)`             | Returns the current mode (testing / introspection). |
  | `patra_flush(db)`                     | Force durability of any pending BATCH-mode writes. No-op in FULL mode. Idempotent. |

  Default mode is `PATRA_SYNC_FULL` (current 1.7.1 behavior — fdatasync
  after every mutating exec, durable on every call). Mode is per-handle
  and not persisted in the file, so reopen returns to FULL.

- **`PATRA_BATCH_FLUSH_N = 64`** — auto-flush threshold. After 64
  un-synced writes the next exec triggers an implicit fdatasync,
  bounding the worst-case crash window to 64 ops regardless of how
  long the consumer holds the handle.

- **`_db_hdr_commit(db, fd, hdr)`** internal helper. Every implicit
  per-exec header write in `_exec_*` and `patra_insert_row` (10 sites
  in `src/lib.cyr`) now routes through this helper. FULL mode delegates
  to the legacy `patra_hdr_write` (with fdatasync); BATCH mode calls
  the new `patra_hdr_write_nosync` (added to `src/file.cyr`) and bumps
  the pending counter, auto-flushing at threshold. Explicit transactions
  (`patra_begin`/`patra_commit`) are unchanged — `patra_commit` still
  fdatasyncs on commit regardless of mode, since the WAL contract
  requires it.

- **`patra_close(db)` flushes** any pending BATCH-mode writes before
  releasing the fd. Without this guard a consumer could lose data on a
  clean shutdown — defeats the durability contract.

- **10 new tests** (585 → 595): default-mode-is-FULL, BATCH same-process
  visibility, explicit `patra_flush` (incl. idempotence), `patra_close`
  flushes pending, mode resets to FULL on reopen, switching mode flushes
  pending, auto-flush threshold (70 writes → consistent reads).

- **2 new benchmarks** (run on a real-disk btrfs/nvme path; `/tmp` is
  tmpfs where fdatasync is a no-op and the win is invisible):

  | Bench                          | Time / insert |
  |--------------------------------|---------------|
  | `insert_500_sync_full`         | 19.483ms      |
  | `insert_500_sync_batch`        | 306µs         |

  Math checks out: 500 inserts × 1 fdatasync at ~19.5ms = ~10s for
  FULL; 500 inserts × ~8 fdatasyncs (500/64 + final flush) = ~152ms
  for BATCH ≈ 306µs/insert amortized.

### Changed
- **DB struct grew** from 32 to 48 bytes (`DB_SYNC_MODE` at offset 32,
  `DB_BATCH_PENDING` at offset 40). Internal — no caller-visible
  effect; consumers only see the new APIs.

### Notes
- BATCH mode's durability contract: a successful `patra_exec` means
  the operation is in OS page cache and visible to the same process,
  but may not survive a crash until the next fdatasync (auto at
  64-op threshold, on `patra_flush`, on `patra_close`, or on explicit
  `patra_commit` for the transactional path).
- BATCH does not weaken `patra_begin`/`patra_commit` — explicit
  transactions still fsync on commit. The mode only affects the
  implicit per-exec path that 1.7.0/1.7.1 callers (and sit) hit when
  not using explicit transactions.
- Sit's `clone-100commits` workload is exactly the shape this
  optimizes: many independent INSERTs, no explicit BEGIN/COMMIT,
  durability acceptable per-batch rather than per-row.

## [1.7.1] - 2026-04-24

STR-keyed B+ tree indexes — the prerequisite called out in 1.7.0's
caveat. Sit's `hash STR` and `path STR` columns can now carry a
`CREATE INDEX`, and `INSERT OR IGNORE` against those columns probes
the tree directly instead of falling through to the no-index pass-through.
Reuses the existing i64-keyed btree with djb2-64 hash + verify-on-hit:
no parallel implementation, no file-format change.

### Added
- **`_str_hash64(ptr, len)`** in `src/row.cyr` — djb2-64 over the
  input bytes followed by zero-padding to `COL_STR_SZ`. Matches the
  hash of a 256-byte zero-padded slot, so query-time literals hash
  identically to stored rows.
- **`_idx_key_from_row(schema, ncols, ic, row)`** dispatcher — INT cols
  return the raw i64; STR cols return `_str_hash64` of the slot.
  Replaces every `row_read_int(row, koff)` site that was reading the
  indexed column key (`src/lib.cyr` × 4, `src/table.cyr` × 3).
- **`CREATE INDEX ON t (str_col)`** — `_exec_create_index`'s INT-only
  rejection at `src/lib.cyr:780` is replaced with a `COL_BYTES` rejection
  only. Population loop hashes each row's STR slot.
- **WHERE indexed-eq STR fast path** (`src/lib.cyr:1107-1145`) — when
  the indexed col is STR and the WHERE has a `=` literal, hash the
  literal and use it as both `idx_lo` and `idx_hi`. The downstream
  `where_eval` re-check at `src/where.cyr:149-153` does the byte-compare
  that filters any hash collisions, so the fast path is correctness-
  preserving by construction. Range ops on STR (`<`, `>`, `<=`, `>=`)
  fall through to scan since hashed keys don't preserve ordering.
- **`INSERT OR IGNORE` STR verify path** (`src/lib.cyr:207-256`) — INT
  cols stay on the `max=1` btree probe; STR cols pull up to 256
  candidates, then byte-compare the 256-byte slot against the inserted
  row's slot to filter false positives. Verified hit → return `PATRA_OK`
  without inserting.
- **20 new tests** (565 → 585): STR index create + select, STR-indexed
  `INSERT OR IGNORE` dedup hit/miss, UPDATE keeps tree consistent,
  DELETE drops ref + reinsert, persistence across reopen, hash-bucket
  saturation safety with 50 distinct STR keys.
- **`fuzz_sql.fcyr`** gains a STR-indexed dedup probe path.
- **3 new benchmarks**:

  | Bench                              | Time           |
  |------------------------------------|----------------|
  | `str_dedup_insert_or_ignore_500`   | 16µs / attempt |
  | `select_str_idx_eq_500`            | 256µs          |
  | `select_str_scan_500`              | 324µs          |

  STR `INSERT OR IGNORE` matches INT's 14µs (the hash + verify is paid
  only on candidate-set walk, not the early-skip path). STR-indexed
  equality select is ~21% faster than the scan baseline; smaller
  speedup than INT's ~39% because `where_eval` already byte-compares
  the same way the scan does — the win is just the smaller candidate
  set.

### Changed
- **CREATE INDEX no longer rejects STR columns.** Test
  `test_create_index` updated to assert `CREATE INDEX ON ci (name)`
  returns `PATRA_OK` instead of `PATRA_ERR_TYPE`. The existing
  `PATRA_ERR_TYPE` rejection now applies only to `COL_BYTES` columns.
  No other behavior change for INT-keyed callers.

### Notes
- Hash collisions are correctness-neutral: every read-side path
  (`where_eval`, `INSERT OR IGNORE` conflict probe) byte-compares the
  full 256-byte slot. Engineered worst-case collision sets degrade
  selectivity but never produce wrong rows.
- Sit's `hash STR` and `path STR` columns are now indexable — that's
  the actual unblock for the 1.7.0 dedup win on sit's primary
  workload.

## [1.7.0] - 2026-04-24

`INSERT OR IGNORE`. Second of three follow-ups requested by sit's v0.6.4
perf review. Collapses every consumer's content-addressed-dedup pattern
from `SELECT exists?` + conditional `INSERT` (two SQL ops, full result-set
materialization) to a single `INSERT OR IGNORE` (one parse + one B-tree
probe + early return on hit).

### Added
- **`INSERT OR IGNORE INTO …` SQL syntax.** Parses identically to plain
  `INSERT` but sets a per-statement `PR_INSERT_IGNORE` flag (`src/sql.cyr`).
  Tokenizer adds `TK_IGNORE`; the existing `TK_OR` is reused.
- **Conflict probe in `_exec_insert`** (`src/lib.cyr:207-228`). When the
  flag is set and the table has a B-tree index (`SCH_IDX_COL >= 0`),
  `btree_search` looks up the would-be inserted key. ≥1 hit → return
  `PATRA_OK` without inserting (and without taking the WAL path).
  Tables with no index have no conflict surface, so `INSERT OR IGNORE`
  there behaves identically to plain `INSERT`. The probe runs against
  whichever column carries the auto-index (first INT col, see
  `src/table.cyr:80-88`) or an explicit `CREATE INDEX`.
- **22 new tests** (543 → 565): parse-side accept/reject + flag check,
  dedup hit, dedup miss, no-index passthrough, persistence across
  reopen.
- **`fuzz_sql.fcyr`** gains 5 new invariants covering malformed
  `INSERT OR …`, valid `INSERT OR IGNORE`, and the flag-clear-on-vanilla
  path.
- **2 new benchmarks** comparing the SELECT-then-conditional-INSERT
  workaround against `INSERT OR IGNORE` for 500 conflicting attempts
  against a 500-row indexed table:

  | Bench                              | Time / attempt |
  |------------------------------------|----------------|
  | `dedup_select_then_insert_500`     | 254µs          |
  | `dedup_insert_or_ignore_500`       | 14µs           |

  ~18× faster on the dedup-hit path. The win is one parse + one B-tree
  probe + early return, vs one parse + one full SELECT result-set
  materialization + one INSERT parse + one INSERT (which itself has to
  rewalk the same key for the index update).

### Changed
- **PR layout** (`src/sql.cyr` `enum PROff`): added
  `PR_INSERT_IGNORE = 64`, shifted `PR_ITEMS` from 64 to 72. The
  layout-invariant test (`test_parse_result_layout_invariant`) still
  passes — every PR_ITEMS-based write fits inside 4096, SELECT
  projection still ends below `PR_AGG_TYPE`. Internal change; no
  caller-visible effect.

### Notes
- `INSERT OR IGNORE`'s conflict surface today is the table's single
  B-tree index, which patra's auto-index logic only creates on the
  first INT column. STR-keyed indexes are still future work — sit's
  `hash STR` / `path STR` columns therefore can't yet take advantage
  of `OR IGNORE`. Tracked as a prerequisite once the patch-strategy
  cadence makes that the right next item.

## [1.6.1] - 2026-04-24

Sized string accessor. First of three follow-ups requested by sit's
v0.6.4 perf review (2026-04-25); see
[`docs/development/roadmap.md`](docs/development/roadmap.md).

### Added
- **`patra_result_get_str_len(rs, row, col)`** — returns the byte length
  of a STR value at `(row, col)` via a bounded scan over the 256-byte
  slot, capped at `COL_STR_SZ`. Returns `-1` for non-STR columns.
  Mirrors the existing `patra_result_get_bytes_len` shape so consumers
  can drop ad-hoc `strnlen` wrappers (sit's S-31 defense). The bounded
  scan also keeps the accessor safe if a future writer skips the
  `COL_STR_SZ` zero-fill that `row_write_str` performs today.
- **6 new tests** (537 → 543) covering empty / mid-length / 255-char
  ceiling / non-STR-column-returns-`-1` cases.

## [1.6.0] - 2026-04-23

`COL_BYTES`: variable-length binary column. Motivated by [sit](https://github.com/MacCracken/sit)
(sovereign version control) migrating its object store from loose files
on disk to patra-backed tables. Unblocks atomic blob+tree+commit through
patra's WAL — previously split between patra (refs) and loose files
(object bodies), which meant `sit commit` couldn't land atomically.

### Added
- **`COL_BYTES` column type** — variable-length binary payloads, no
  per-value cap beyond the chain-page overflow scheme. Stored as a
  16-byte `(first_page, length)` row ref pointing at a chain of
  `PAGE_BYTES` pages (`BY_DATA_MAX = 4072` bytes per page). Row ref of
  `(0, 0)` is an empty blob — no pages allocated.
- **`src/bytes.cyr`** — new module with `_bytes_write_chain` (emits the
  chain tail-first so the returned page is the head), `_bytes_read_chain`
  (bounds-checks every page through `page_read_checked` + `PAGE_BYTES`
  type marker), and `_bytes_free_chain` (walks the chain, frees each
  page onto the free list).
- **`patra_insert_row`** — programmatic insert API with parallel arrays
  indexed 0..ncols-1. Per-column slot selection by `types[i]`: COL_INT
  uses `ivals[i]`, COL_STR uses `sptrs[i]/slens[i]`, COL_BYTES uses
  `bptrs[i]/blens[i]`. The only path that writes BYTES — SQL `INSERT`
  can't carry binary through the tokenizer.
- **`patra_result_get_bytes_len(rs, row, col)`** and
  **`patra_result_read_bytes(db, rs, row, col, out)`** — read-path API.
  Caller allocates `out` sized to the declared length; the read walks
  the chain once.
- **SQL `BYTES` keyword** in `CREATE TABLE ... (col BYTES)`. `BLOB` is
  accepted as a case-insensitive legacy alias so habitual spellings
  still parse to the canonical `COL_BYTES` token.
- **Chain cleanup on DELETE, DROP TABLE, ALTER TABLE DROP COLUMN** —
  when a row with a BYTES column is removed (or the BYTES column
  itself is dropped), every chain page is released onto the free list.
  Non-BYTES tables skip the per-row chain scan via
  `_tbl_has_bytes` guard.
- **62 new tests** (475 → 537), covering: `CREATE TABLE` with BYTES,
  round-trip of small / empty / multi-page (10 000 bytes, 3 chain
  pages) blobs, 20-row iteration, DELETE frees chains, DROP TABLE +
  reclaim via free list, SQL INSERT/UPDATE rejected on BYTES columns,
  WHERE on BYTES never matches (by design), ALTER ADD COLUMN BYTES
  defaults to empty `(0, 0)`, ALTER DROP COLUMN BYTES frees chains,
  persistence across close/reopen.
- **`fuzz_bytes.fcyr`** — 5 mutations on the head chain page (bad
  `BY_TYPE`, oversized `BY_LEN`, self-cycle via `BY_NEXT`,
  out-of-file `BY_NEXT`, negative `BY_LEN`). All return cleanly.
- **Benchmarks** — `bytes_insert_2kb` (~40µs) and `bytes_read_2kb`
  (~6µs) added to the bench suite.

### Changed
- **Cyrius toolchain pin raised** from `5.5.27` to `5.6.21`. (Development
  briefly pinned to `5.6.19` with a defensive `!= 0` sweep around a
  5.6.x truthy-test-on-fn-call codegen regression; cyrius 5.6.21 shipped
  the fix and the workaround was reverted before tag.)
- **WHERE on BYTES columns is a no-match by design.** Variable-length
  binary isn't meaningfully comparable via `=` / `LIKE` / ordered ops;
  sit's workflow keys off a sibling `hash STR` column.

### Not Added
- **Compression** — sankoch is the compression layer; sit pre-compresses
  its objects. Patra stores bytes verbatim.
- **Streaming / chunked reads** — v1 is "read whole value into caller
  buffer". Chunked reads are a later refinement if a consumer needs them.
- **B-tree indexing on BYTES** — lookup goes through a sibling STR
  column (e.g. `hash STR` → `content BYTES`). No index on the bytes.

### File format
- `.patra` on-disk format is unchanged in structure. `COL_BYTES = 2`
  and `PAGE_BYTES = 4` are new values in existing enum slots. Databases
  written before 1.6.0 stay readable with no migration; databases with
  BYTES columns are **not** back-compatible with 1.5.x (earlier
  versions would mis-interpret the column type).

## [1.5.5] - 2026-04-21

Switch bundle generation from the ad-hoc `scripts/bundle.sh` shell
script to `cyrius distlib`. No functional change to the published
bundle — `dist/patra.cyr` has the same shape and content as v1.5.4.

### Changed
- **`cyrius.cyml`** — added a `[lib] modules = [...]` section
  declaring the concatenation order that `cyrius distlib` consumes.
  Bumped `[package].cyrius` from `5.5.22` to `5.5.26` (distlib is
  the path the cyrius toolchain now endorses across the ecosystem
  as of 5.5.26).
- **Bundle is now generated by `cyrius distlib`.** Rebuild command
  updated from `sh scripts/bundle.sh` to `cyrius distlib`.

### Removed
- **`scripts/bundle.sh`** — superseded by `cyrius distlib`. The
  module list it hardcoded is now declared in `cyrius.cyml`'s
  `[lib]` section; the toolchain reads it and writes `dist/patra.cyr`
  directly. One less ecosystem shell script to maintain.

## [1.5.4] - 2026-04-21

Drop `.cyrius-toolchain` as the toolchain source of truth. `cyrius.cyml`
`[package].cyrius` is now the single place the Cyrius compiler version
lives. No source / format / test changes.

### Removed
- **`.cyrius-toolchain`** file — historical holdover from before
  `cyrius.cyml` carried the toolchain pin (introduced in 1.1.0 and
  kept around for CI convenience). Removing it eliminates the
  "which one is authoritative?" ambiguity that caused the 1.1.0 latent
  bug (ci.yml / release.yml version mismatch 4.10.3 vs 3.2.1).

### Changed
- **`.github/workflows/ci.yml` and `release.yml`** now read the
  Cyrius version from `cyrius.cyml` via the same
  `grep '^cyrius = ' … | sed …` pattern already used for the version-
  consistency check. The `CYRIUS_VERSION` env-var override still works.

### Validation
- 475 passed, 0 failed (unchanged).
- 5 fuzz harnesses pass.
- No runtime behavior changed — this is purely a build-system cleanup.

## [1.5.3] - 2026-04-21

Audit P2 + P(-1) scaffold pass. Closes out the security-review work
scheduled against the 2026-04-21 external review. On-disk `.patra`
format unchanged; **WAL format is v2** (salted) — 1.5.2 WALs are refused.

### Added
- **WAL format v2: salted per-record auth** (wal.cyr). WAL header grows
  8B → 24B with a pair of 8-byte salts drawn from `SYS_GETRANDOM` on
  every `wal_start` (time+counter fallback when the syscall is
  unavailable). The per-record hash is now
  `djb2-derived(salt1, page_num, page_data) XOR salt2`. Protects
  against accidental corruption, stale-WAL replay, *and* cross-WAL
  replay. Audit §3.4 / §4.3. Does not defeat an attacker who can read
  `.wal` — documented as out of scope in `SECURITY.md`.
- **`json_build_lens` + `jsonl_append_obj_lens`** (jsonl.cyr). New
  length-aware JSON builders take a `vlens` array for explicit STR
  lengths. Embedded NUL bytes now emit as `[NUL]` instead of
  silently truncating. Audit §2.6 — closes the log-forging primitive.
  Legacy `json_build` / `jsonl_append_obj` preserved as thin wrappers
  using `strlen` for backward compatibility.
- **`SECURITY.md`** rewritten with concrete threat model, per-surface
  mitigation table, supported / unsupported deployment matrix (NFS:
  not supported; `fork` without `close`: not supported; non-flock
  concurrent writers: not supported), known limitations, and
  pointers to `docs/audit/2026-04-21/`.
- **Three new fuzz harnesses** (2 → 5 total):
  - `fuzz_btree.fcyr` — plants 5 pathological B-tree root mutations
    (NKEYS=2B, bogus child = 999999 / self / header-page, flipped LEAF);
    asserts `patra_query` returns cleanly.
  - `fuzz_wal.fcyr` — 5 WAL corruptions (empty, 4B-truncated, 1 MiB
    garbage, v1 header, v2 header with all-zero records); asserts the
    DB row-77 invariant survives every run.
  - `fuzz_jsonl.fcyr` — 7 adversarial JSONL cases (25-digit overflow,
    exact cutoff, negative, missing key, malformed line, long lines,
    embedded control bytes).
- **`test_parse_result_layout_invariant`** — static-assert-equivalent
  test that `PR_ITEMS + MAX_COLS*{CR,IR,SET,SEL}_SZ` stays within the
  4096-byte parse-result buffer, `PR_ORDERBY_COLS + OB_MAX*OB_SZ`
  stays below `PR_WHERE`, and `PR_WHERE + WH_MAX*WH_ENTRY_SZ` stays
  within 4096. Catches future parser growth that would quietly
  corrupt adjacent metadata. Audit §4.4.

### Changed
- `_wal_hash` signature: now takes `(pg, page_data, salt1, salt2)`.
- WAL header size: 8 → 24 bytes.
- WAL version: 1 → 2.
- `SECURITY.md` expanded from 13 lines to a proper policy document.

### Breaking (runtime, not source)
- **Stale `.wal` files from 1.5.1 or 1.5.2 are refused.** The version
  byte now requires 2. Committed data is untouched; any in-flight
  transaction at upgrade is lost.

### Validation
- 475 passed, 0 failed (was 467 — +5 layout invariants, +2 salt-era
  WAL paths covered by existing tests, +1 reshape).
- **5 fuzz harnesses pass** (was 2 — fuzz_btree / fuzz_wal / fuzz_jsonl
  new; fuzz_file / fuzz_sql unchanged).
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

### Known (not scheduled)
- Cyrius 5.5.x DCE still a no-op (ADR 0001).
- Consumers still using `jsonl_append_obj` (strlen-based) are unchanged;
  migration to `jsonl_append_obj_lens` is opt-in.

## [1.5.2] - 2026-04-21

Audit P1 hardening. Five security fixes driven by
`docs/audit/2026-04-21/security-review.md`. On-disk `.patra` format
unchanged; WAL format unchanged since 1.5.1.

### Added
- **Cyrius toolchain pin raised** 5.5.18 → 5.5.22 to match the
  installed compiler.
- **`_json_escape` covers all 0x00–0x1F** (jsonl.cyr). Adds `\b` (0x08)
  and `\f` (0x0C) shortcuts alongside existing `\t \n \r`, and emits
  `\u00XX` for every other control byte. `load8` results masked with
  `& 0xff` so high bytes (≥ 0x80) are not mis-classified as controls.
  Internal cap widened `slen*2` → `slen*6+8` to accommodate worst-case
  expansion. Audit §2.6, §3.6 — closes the "emits invalid JSON" vector
  for STR columns containing control bytes.
- **`jsonl_get_int` overflow guard** (jsonl.cyr). Any input whose
  running parse exceeds `MAX_I64 / 10 = 922337203685477580` now returns
  0 rather than silently wrapping. Audit §2.7.
- **`O_NOFOLLOW` on all database / JSONL opens** (file.cyr, jsonl.cyr).
  `_pt_file_create` and `_pt_file_open` now set `O_NOFOLLOW` (Linux
  flag `0x20000`), as does `jsonl_open`. A symlinked target path
  causes `open(2)` to fail with `ELOOP`; `patra_open` returns 0.
  Audit §2.8 — closes the CVE-2025-68146-style TOCTOU/symlink plant.
- **`fdatasync(db_fd)` before WAL unlink** (wal.cyr `wal_commit`).
  Data pages are flushed to stable storage before the WAL file is
  removed. Audit §2.9 — closes the LevelDB-class "committed data
  lost on crash between WAL unlink and kernel writeback" window.
- **`page_offset` overflow check** (page.cyr). Returns `-1` for
  `num < 0` or `num > 2^50`; callers' existing `_pt_seek(...) < 0`
  guards propagate the error cleanly. Audit §2.4 — defeats the
  attacker-planted `HDR_FREEHEAD = 0x0040_0000_0000_0001` wrap.
- **5 new test groups / 31 new assertions** (436 → 467):
  `json escape control chars` (NUL, 0x01, 0x08, 0x0C, 0x1F, 0x20,
  0x80), `jsonl_get_int overflow` (25-digit overflow, exact cutoff,
  MAX+n), `symlink refused` (real DB + symlink → `patra_open` returns
  0), `page_offset overflow` (cap + negative), `wal commit durable`
  (begin/insert/commit/close/reopen round-trip).

### Changed
- `cyrius.cyml` `cyrius` pin: `"5.5.18"` → `"5.5.22"`.
- `.cyrius-toolchain`: `5.5.18` → `5.5.22`.

### Validation
- 467 passed, 0 failed (was 436).
- 2 fuzz harnesses pass.
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

### Known (tracked for 1.5.3)
- **Audit P2 + P-1** items remain: new fuzz harnesses (btree / wal /
  jsonl / header mutation), salt-based WAL authentication (currently
  only integrity — attacker who knows the djb2-derived hash can forge
  records), NFS/fork SECURITY notes, static test that `_sql_pr` math
  still holds as the parser grows.
- Cyrius 5.5.x DCE still a no-op (ADR 0001).
- Embedded NUL in STR column → `strlen`-based `json_build` still
  silently truncates the tail. Closing this requires an API change
  (pass explicit lengths to `jsonl_append_obj`); scheduled for 1.5.3
  once consumer impact is scoped.

## [1.5.1] - 2026-04-21

Audit P0 hardening. Six security fixes driven by
`docs/audit/2026-04-21/security-review.md`. **WAL file format changes**
— on-disk `.patra` format unchanged, but any stale `.wal` from 1.5.0 or
earlier is refused rather than replayed (the DB is left intact; only
uncommitted transactions are lost on upgrade).

### Added
- **`page_read_checked(fd, hdr, num, buf)`** (page.cyr) — validates
  `1 ≤ num < HDR_PGCOUNT` before reading. Rejects the Magellan-class
  OOB-read vector where a malformed `.patra` points a B-tree child at
  an arbitrary page number. Every recursive B-tree walker switched to
  the checked variant.
- **`BT_MAX_DEPTH = 10` recursion cap** (btree.cyr) — `_bt_find_leaf`,
  `_bt_rwalk`, `_bt_compact_walk`, and `btree_free_all` now take a
  depth argument and abort at the cap. `_bt_path` enlarged from 48 to
  80 bytes to match. A malformed tree with a cycle terminates cleanly
  instead of stack-exhausting.
- **WAL format v1** (wal.cyr) — 8-byte header (`"PTWA"` magic +
  version) + per-record 8-byte hash of `(page_num || page_data)`.
  `_wal_hdr_verify` refuses bare / mis-versioned WAL files;
  `wal_recover` / `wal_rollback` stop replay on the first hash
  mismatch (earlier records still apply). Defeats torn writes and the
  "hostile `.wal` drop" scenario from audit §2.3.
- **WHERE condition cap** (`WH_MAX = 32`) and **INSERT value cap**
  (`MAX_COLS = 32`) in the parser — returns
  `PATRA_ERR_SYNTAX` / `PATRA_ERR_COLCOUNT` before writing past
  `_sql_pr + PR_WHERE` / `_sql_pr + PR_ITEMS`. Closes audit §2.5 + §2.10
  heap-corruption vectors.
- **Extended `patra_hdr_verify`** (file.cyr) — now also checks
  `HDR_VER == PATRA_VER`, `HDR_PGCOUNT >= 1`,
  `HDR_TBLCOUNT <= MAX_TABLES`, and `HDR_FREEHEAD < HDR_PGCOUNT`.
  Returns typed `PATRA_ERR_MAGIC` / `PATRA_ERR_PAGE`. Audit §3.7.
- **6 new test groups / 12 assertions** (424 → 436): `insert value
  count bounded`, `where condition count bounded`, `wal bad magic
  refused`, `wal checksum stops replay`, `hdr verify bad tblcount`
  (covers version + freehead + zero-pgcount cases), `btree bad child
  pointer` (deliberate corruption via `page_write`; query must not
  crash). Mirrors the deterministic invariants listed in audit §4.2
  #6, 7, 10, 11, and subset of §2.1.
- **Fuzz harness `fuzz_file.fcyr`** updated to exercise the new
  rejections (wrong version, over-cap tblcount, out-of-range
  freehead).

### Changed
- **B-tree public signatures gain `hdr`**: `btree_search`,
  `btree_remove_ref`, `btree_compact`, `_bt_range`, `_bt_find_leaf`.
  Updated callers in `table.cyr`, `lib.cyr`, tests, and benchmarks.
- **`_bt_path` size**: 48B → 80B (6 → 10 depth slots).

### Breaking (runtime, not source)
- **Stale `.wal` files from 1.5.0 or earlier are not replayed.** They
  lack the 1.5.1 magic. Patra refuses to replay and leaves the file on
  disk for inspection. Any uncommitted transaction in-flight at upgrade
  is lost; committed data is untouched. Applications that orchestrate
  patra upgrades should flush/commit before upgrading.

### Validation
- 436 passed, 0 failed (was 424).
- 2 fuzz harnesses pass (fuzz_file extended with 2 new invariants).
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

### Known (tracked for 1.5.2+)
- P1 items from the audit remain: `_json_escape` 0x00–0x1F coverage,
  `jsonl_get_int` overflow guard, `O_NOFOLLOW` on opens,
  `fdatasync(db_fd)` before WAL unlink, `page_offset` overflow check.
- P2 + P-1 items: new fuzz harnesses (btree/wal/jsonl/header mutation),
  salt-based WAL authentication (currently only integrity), NFS/fork
  SECURITY notes.
- Cyrius 5.5.x DCE still no-op (ADR 0001).

## [1.5.0] - 2026-04-21

Whole-tree B-tree page reclaim, Cyrius 5.5.x DCE limitation documented,
and a security audit landed in `docs/audit/2026-04-21/`. On-disk format
unchanged.

### Added
- **`btree_free_all(fd, hdr, root)`** — depth-first walk of every page
  in a B-tree, freeing leaves and internals before the root. Replaces
  the single-page `page_free(fd, hdr, ir)` calls in `tbl_drop`,
  `_exec_alter_add`, and `_exec_alter_drop_col`. Closes the
  long-standing leak where `DROP TABLE` and `ALTER TABLE ADD/DROP
  COLUMN` only freed the B-tree root and left every internal/leaf page
  permanently allocated.
- **2 new test groups** (424 → 424 incl. fuzz, +2 to unit suite):
  `btree reclaim on drop` (verifies the free-list grows by ≥5 pages
  on a 300-row drop with a multi-level tree) and `btree reclaim on
  alter add` (verifies file growth ≤3 pages after ALTER ADD COLUMN
  INT on a 200-row indexed table — the rebuild reuses freed pages
  instead of extending the file).
- **`docs/adr/0001-cyrius-5-5-dce-toolchain-limitation.md`** —
  documents the investigation into why `CYRIUS_DCE=1` produces
  byte-identical builds under Cyrius 5.5.x. Decision: keep the
  env var in CI/release for forward compatibility, accept the
  inflated binary size, track upstream.
- **`docs/audit/2026-04-21/security-review.md`** — external research
  cataloging 15 CVEs/incidents most-relevant to Patra's scope (SQLite
  Magellan, MongoBleed, LMDB, LevelDB durability, flock TOCTOU, etc.),
  10 bug classes with concrete reproductions, module-by-module
  concerns, and 14 next-step actions. Findings are scheduled by
  severity for **1.5.1** (P0/P1 fixes) and later.

### Changed
- `tbl_drop` (table.cyr), `_exec_alter_add`, `_exec_alter_drop_col`
  (lib.cyr) all switched from single-page `page_free` to
  `btree_free_all`.

### Validation
- 424 passed, 0 failed (was 421 — 421 carried + 3 reclaim assertions
  recombined into 2 groups, plus a tightened ALTER add bound).
- 2 fuzz harnesses pass.
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

### Known
- **Cyrius 5.5.x DCE no-op** stands. Demo binary remains ~190KB
  rather than the ~120KB baseline from Cyrius 4.10.3. Tracked in
  `docs/adr/0001-cyrius-5-5-dce-toolchain-limitation.md`.

## [1.4.1] - 2026-04-21

ALTER TABLE DROP COLUMN — completes roadmap backlog #4. On-disk format
unchanged.

### Added
- **`ALTER TABLE t DROP COLUMN name`** — removes a column and rewrites
  every row, dropping the column's bytes. Schema entries after the
  dropped position shift left by one. Returns `PATRA_ERR_COLCOUNT` when
  the table has only one column (can't leave zero-column tables).
  Returns `PATRA_ERR_NOTFOUND` for unknown column / unknown table.
- **Index handling**:
  - If the dropped column was the indexed column → index is torn down
    (`SCH_IDX_COL = -1`, root freed). Queries fall back to scan; a new
    `CREATE INDEX` can be issued afterward.
  - If the dropped column precedes the indexed column → `SCH_IDX_COL`
    shifts left by one and the B-tree is rebuilt.
  - If the dropped column follows the indexed column → position
    unchanged and the B-tree is rebuilt (refs change with row rewriting).
- **6 new test groups / 32 new assertions** (389 → 421): parser
  refresh, drop middle col (data + index intact), drop indexed col
  (index torn down, can re-CREATE INDEX), drop col before indexed
  (index position shifts), drop-last-col rejected, drop unknown
  col/table rejected, persistence across reopen.

### Changed
- **`StmtType`** extended with `STMT_ALTER_DROP_COL`.
- **`test_parse_alter`** updated: the 1.4.0 "DROP not supported"
  assertion is replaced with one that verifies the new parse path
  succeeds, plus a new "missing COLUMN keyword" syntax-error case.

### Known
- **B-tree internal/leaf pages leak** on DROP COLUMN when the dropped
  column was indexed or when the table was indexed on another column —
  same pre-existing pattern as ADD COLUMN and `tbl_drop`. Tree-wide
  page reclaim is a separate cleanup.

### Validation
- 421 passed, 0 failed (was 389).
- 2 fuzz harnesses pass.
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

## [1.4.0] - 2026-04-21

ALTER TABLE (partial — ADD COLUMN + RENAMEs). On-disk format unchanged;
schema-page layout unchanged. Closes roadmap backlog #4 for the common
migration operations. `ALTER TABLE ... DROP COLUMN` lands in 1.4.1.

### Added
- **`ALTER TABLE t ADD COLUMN name INT|STR`** — appends a column to the
  end of the schema. Existing rows get the default value (0 for INT,
  empty string for STR). Implementation: gather all rows into a scratch
  buffer with the default appended, free the old data-page chain and
  B-tree root, rewrite the schema page with the new column, allocate a
  fresh data root + B-tree (if the table was indexed), then reinsert
  every row via the normal path (which maintains TBL_NROWS, last-page
  cache, and B-tree). Refs in the rebuilt B-tree reflect the new row
  positions.
- **`ALTER TABLE t RENAME TO new_name`** — updates `TBL_NAME` in the
  table directory. Collisions with existing tables are rejected.
- **`ALTER TABLE t RENAME COLUMN old TO new`** — updates `SCH_CNAME` in
  the schema page. WHERE/ORDER BY/projection resolve against the new
  name; the existing B-tree index is unaffected (indexed by column
  position, not name).
- **8 new test groups / 44 new assertions** (345 → 389): parser,
  RENAME TO + collision + unknown-table, RENAME COLUMN + index-unaffected
  + collision + unknown-col, ADD COLUMN on empty table, ADD COLUMN on
  populated table with index rebuild + subsequent insert + UPDATE on new
  col, ADD COLUMN STR default, ADD COLUMN collision / unknown table,
  ADD COLUMN persistence across reopen.

### Changed
- **`TokType` + `StmtType` extended** with `TK_ALTER/ADD/COLUMN/RENAME/TO`
  and `STMT_ALTER_ADD/RENAME_TBL/RENAME_COL`.

### Known
- **DROP COLUMN** is not supported in 1.4.0 — `ALTER TABLE t DROP COLUMN x`
  still returns `PATRA_ERR_SYNTAX`. Lands in 1.4.1.
- **B-tree internal/leaf pages leak on ADD COLUMN** when the table had
  an index — matches the pre-existing `tbl_drop` behavior (only the root
  page is freed). Acceptable for now; whole-tree page reclaim is a
  separate cleanup.

### Validation
- 389 passed, 0 failed (was 345).
- 2 fuzz harnesses pass.
- 24 benchmarks within baseline variance.
- libro (15) + vidya (19) integration unchanged.

## [1.3.0] - 2026-04-20

LIKE operator + B-tree compaction (VACUUM). On-disk format unchanged.

### Added
- **`LIKE` operator** (roadmap backlog #6) — new comparison operator for
  string columns. Supports `%` (zero or more chars) and `_` (exactly one
  char). Implemented as iterative backtracking on the last `%` seen.
  Works alongside other WHERE conditions (`AND`/`OR`). Available in
  `SELECT`, `UPDATE`, and `DELETE` WHERE clauses.
- **`VACUUM table_name`** (roadmap backlog #5) — reclaims lazy-deleted
  B-tree entries for a table. DELETE and UPDATE tombstone index entries
  (val=-1) rather than structurally remove them; VACUUM walks all leaves
  and shifts live entries forward, updating `BT_NKEYS`. Empty leaves are
  left in-tree by design (avoids full B-tree delete rebalance). Point
  queries are already efficient over tombstones; the structural benefit
  is leaf headroom for future inserts and cleaner selectivity-gate
  inputs.
- **2 new benchmarks**: `parse_like` (~14µs) and
  `select_idx_500_tombstones` / `select_idx_500_vacuumed` pair
  (~410µs each — tombstone overhead on point lookups is within noise,
  confirming the v0.16.0 lazy-delete design was sound).
- **15 new test assertions across 9 test groups** — LIKE prefix,
  suffix, contains, underscore, literal, parse; VACUUM reclaim + parser
  + no-index + unknown-table. Total 331 → 345.

### Changed
- **`CmpOp` extended** with `CMP_LIKE = 6`. String comparison routes LIKE
  patterns to the new `_like_match` helper; all other ops unchanged.
- **`TokType`/`StmtType` extended** with `TK_LIKE`, `TK_VACUUM`,
  `STMT_VACUUM`.

### Validation
- 345 passed, 0 failed (was 314).
- 2 fuzz harnesses pass.
- 24 benchmarks (was 22). Existing benchmarks within baseline variance.
- libro (15 pass) + vidya (19 pass) integration unchanged.

### Known
- **`CYRIUS_DCE=1` appears to be a no-op under Cyrius 5.5.x** — DCE and
  non-DCE builds of `build/demo` are byte-identical (180KB vs 130KB on
  1.2.0 / Cyrius 4.10.3). The compiler still reports 219 dead functions
  but does not remove them. This is a toolchain-side concern, not a
  Patra regression, but it inflates the binary and warrants a follow-up
  once the Cyrius 5.x DCE pass is understood.

## [1.2.0] - 2026-04-20

SELECT column-list projection + Cyrius 5.5 toolchain. On-disk format unchanged.

### Added
- **SELECT column list** (`SELECT col1, col2 FROM t`) — roadmap backlog #3.
  Projection runs after WHERE, ORDER BY, and LIMIT, so sorts and filters can
  reference columns not in the projection. Up to `MAX_COLS` (32) projected
  columns per query. Duplicate columns are allowed and emitted twice.
  Unknown column names cause `patra_query` to return 0 (null result set).
  `SELECT *` and aggregates are unchanged (`PR_PROJ_N = 0`).
- **5 new integration test groups + 1 parser test group** — 40 new
  assertions covering single-col, multi-col, reordered projection,
  WHERE/ORDER BY/LIMIT on non-projected cols, unknown col, and duplicate
  cols. 274 → 314 passed.

### Changed
- **Cyrius toolchain pin raised 4.10.3 → 5.5.18** (`.cyrius-toolchain`,
  `cyrius.cyml`). Clean compile, all tests/fuzz/benchmarks pass on the
  new toolchain. No source changes required.

### Validation
- 314 passed, 0 failed (was 274).
- 2 fuzz harnesses pass.
- 22 benchmarks within baseline variance (no projection-path regressions
  on existing `SELECT *` queries).
- libro (15 pass) + vidya (19 pass) integration unchanged.

## [1.1.1] - 2026-04-16

Indexed-query planner improvements. No API changes; on-disk format unchanged.

### Changed
- **Indexed-ref cap raised 256 → 1024** (`src/lib.cyr`). Range queries
  returning up to 1024 matching refs now take the index path instead of
  silently falling back to a full table scan on overflow. The 8KB ref
  buffer is transient per query (fl_alloc/free).
- **Selectivity-based planner gate** — after collecting refs from the
  B-tree, the query engine compares `nrefs` against `TBL_NROWS` (tracked
  per table). When `nrefs >= 128` **and** the index would return ≥50%
  of the table's rows, the engine falls back to a full scan. Avoids
  paying the B-tree walk when the index offers no I/O savings
  (duplicate-heavy or low-cardinality queries on small tables).

### Added
- **`select_idx_range_400_of_2000` benchmark** — 2,000 unique keys,
  range query returning 400 refs (20% selectivity). Demonstrates the
  #1 cap-raise win: previously capped out at 256 and scanned 2,000
  rows; now uses the index. Current result: ~274 µs.
- **21 → 22 benchmarks** (was 20 before 1.1.0 added the unique-keys
  case).

### Fixed
- **`select_idx_eq_500` duplicate-heavy workload** — previously relied
  on the 256-cap overflow fallback as a de-facto planner. With the cap
  at 1024 that fallback no longer triggered and the duplicate-heavy
  path became ~30 % slower than scan. The selectivity gate now routes
  this case to scan explicitly. Result: **~159 µs** (was 185 µs with
  #1 alone, 142 µs with cap-overflow fallback).

### Validation
- 274 passed, 0 failed (unchanged).
- 2 fuzz harnesses pass.
- 22 benchmarks.
- `multipage indexed` test still passes (50 rows sharing `id=1`): the
  selectivity gate correctly sends it to scan, which returns all 50
  rows as expected.

## [1.1.0] - 2026-04-16

### Changed
- **Manifest renamed** `cyrius.toml` → `cyrius.cyml` to match first-party
  convention (ark, nous, sigil). Toolchain pin moved into `[package]` as
  `cyrius = "4.10.3"`; `[toolchain]` section dropped.
- **CI/release workflows rebuilt** to mirror ark. `CYRIUS_VERSION` is now
  read from `.cyrius-toolchain` in both workflows (fixes a latent
  ci.yml/release.yml version mismatch: 4.10.3 vs 3.2.1). Release tag
  filter tightened from `'*'` to `'[0-9]*'` (semver-only).
- **Dead code elimination enabled** — every `cyrius build` invocation in
  CI and release now runs with `CYRIUS_DCE=1`. Applies to demo, fuzz
  harnesses, benchmarks, and integration binaries. Addresses roadmap
  backlog #1 ("60KB overhead — investigate dead code elimination").
- **Release artifacts expanded** — GitHub release now ships the source
  tarball, the bundled `patra-<tag>.cyr` single-file include, and the
  DCE-built demo binary, each listed in `SHA256SUMS`.

### Added
- **`cyrius lint` step in CI** — runs per-source-file lint across all
  ten `src/*.cyr` modules (non-fatal, advisory output).
- **Bundle regeneration in release** — `sh scripts/bundle.sh` runs during
  release to rebuild `dist/patra.cyr` from current sources and publish
  it as a release asset.

### Removed
- **`bp_flush()` no-op stub** — 1-line dead function in `src/page.cyr`
  plus its sole call in `src/lib.cyr:patra_open()`. Reserved for a
  buffer pool that was investigated and rejected in v0.10.0 (4x slower
  than OS page cache). No functional change.

### Validation
- 274 passed, 0 failed (unchanged).
- 2 fuzz harnesses pass.
- 21 benchmarks (was 20 — see below).

### Benchmarks
- **New: `select_idx_eq_unique_500`** — indexed equality on 500 rows with
  distinct keys. Measures the happy path the B-tree was designed for.
  Result: **61µs** vs `select_scan_500` at 100µs — indexed is ~39% faster.
- **Kept: `select_idx_eq_500`** — 500 rows all sharing `id=1`. B-tree hits
  the 256-ref cap, engine falls back to linear scan (correctness guard
  from v0.16.0). Measures fallback overhead, not index efficacy: 142µs
  vs scan 100µs — the B-tree walk is wasted work here, by design.
- The v0.8.0 CHANGELOG's "16% faster indexed SELECT" claim was measured
  on the duplicate-key benchmark before the v0.16.0 fallback existed and
  before v0.14.0 grew `COL_STR_SZ` from 64 to 256. No longer representative;
  superseded by `select_idx_eq_unique_500`.

## [1.0.0] - 2026-04-15

Patra 1.0 — the sovereign database is stable.

### Summary

Zero-dependency SQL database engine in pure Cyrius. 3,103 lines of source
across 10 modules, bundled as a single `dist/patra.cyr` include.

**SQL**: CREATE TABLE, DROP TABLE, CREATE INDEX, INSERT, SELECT, UPDATE,
DELETE. WHERE with 6 operators and AND/OR. ORDER BY (multi-column, ASC/DESC).
LIMIT. Aggregates: COUNT(*), SUM, MIN, MAX.

**Storage**: .patra file format with 4KB pages, B+ tree order-64 index,
free list page recycling. Values are i64 or 256-byte fixed strings.

**Durability**: Write-ahead logging with automatic crash recovery.
Transaction API (BEGIN/COMMIT/ROLLBACK). fdatasync on commit. WAL overflow
detection on transactions exceeding 64 pages.

**Concurrency**: flock advisory locking (exclusive writes, shared reads).

**JSONL**: Append-only JSON Lines mode with field extraction. libro-compatible.

### Validation
- 274 passed, 0 failed.
- 2 fuzz harnesses pass (fuzz_file, fuzz_sql).
- 20 benchmarks.
- Hardened: indexed UPDATE, DROP+recreate, rollback persistence, multi-page
  indexed queries all tested.

## [0.17.0] - 2026-04-15

### Added
- **Hardening tests** — 18 new assertions across 4 test groups:
  - UPDATE on indexed column (B-tree remove old key + insert new key)
  - DROP TABLE + recreate with different schema
  - Transaction rollback persistence across close/reopen
  - Multi-page indexed query (50 rows across ~4 pages)

### Fixed
- **`test_page_overflow` comment** — row size calculation updated to
  reflect 256-byte strings (was still referencing 64-byte era).

### Validation
- 274 passed, 0 failed (was 256).
- 2 fuzz harnesses pass.

## [0.16.0] - 2026-04-15

### Added
- **DROP TABLE** — `DROP TABLE name` removes a table, frees its data pages,
  schema page, and B-tree index root. Table directory is compacted.
- **WAL overflow detection** — transactions exceeding 64 page writes now
  set an overflow flag. `patra_commit()` returns `PATRA_ERR_FULL` when
  WAL capacity was exceeded (data is still committed, but crash-safety
  is degraded beyond the 64-page window).
- **B-tree index fallback on overflow** — when a range query returns the
  maximum 256 refs, the query engine falls back to linear scan to
  guarantee complete results.

### Validation
- 256 passed, 0 failed (was 240).
- 2 fuzz harnesses pass (fuzz_file, fuzz_sql).
- New tests: DROP TABLE (4 groups), WAL overflow (1 group).

## [0.15.0] - 2026-04-15

### Fixed
- **SQL parser: WHERE with no conditions** — `SELECT * FROM t WHERE`
  (trailing WHERE, no condition) was accepted as valid. Now returns
  `PATRA_ERR_PARSE`. Root cause: `_parse_where` returned successfully
  with count=0 after consuming the WHERE token. Added `count == 0`
  check before storing results.

### Changed
- **Toolchain min raised to 4.9.3** (was 3.3.5). CI updated to 4.10.3.
- **`cyrius.toml` updated** — added `[deps]` section with stdlib and
  sakshi deps. Added `[toolchain]` section.
- **Bundle script** — rewritten from bash to sh. All source files now
  have includes stripped (`grep -v "^include "`).
- **`.cyrius-toolchain`** — added, pinned to 4.10.3.

### Validation
- 240 passed, 0 failed.
- 2 fuzz harnesses pass (fuzz_file, fuzz_sql).
- Bundle compiles clean (3025 lines).

## [0.14.0] - 2026-04-11

### Changed
- **`COL_STR_SZ` raised from 64 to 256 bytes** — string columns now support up to 255 characters (was 63). Fixes truncation of SHA-256 hex hashes (64 chars), UUIDs (36 chars), and longer text fields. Breaking change for existing .patra files — databases created with 0.13.0 are not compatible (row layout changed).

## [0.13.0] - 2026-04-11

### Added
- **Bundled distribution**: `dist/patra.cyr` — single-file 3,013-line bundle for stdlib inclusion. No `include` statements, no SHA-256, no stdlib dependencies baked in. Consumers provide their own stdlib.
- **`scripts/bundle.sh`** — generates `dist/patra.cyr` from source modules in dependency order.

### Changed
- Patra is now distributable as a stdlib dependency via `dist/patra.cyr`. Projects like libro can `include "lib/patra.cyr"` without SHA-256 conflicts (sigil handles crypto, patra handles storage).

## [0.12.0] - 2026-04-10

### Removed
- **`src/sha256.cyr`**: Hand-rolled SHA-256 (161 lines) deleted. Was included in build but
  never called by any database module. Crypto is sigil's responsibility — available as
  `lib/sigil.cyr` in the cyrius stdlib.
- SHA-256 known-answer tests removed from `patra.tcyr` (3 assertions).

### Changed
- Minimum Cyrius version pinned to 3.3.5 in cyrius.toml.

## [0.11.1] - 2026-04-09

### Changed
- Stdlib distribution formatted via cyrfmt
- Version bump for cyrius 3.2.5 stdlib inclusion

## [0.11.0] - 2026-04-09

### Added

- SHA-256 hash (FIPS 180-4): `sha256(data, len, out)`, `sha256_hex(data, len, out)`
  - Verified against NIST test vectors ("", "abc", "hello")
- Write-ahead logging (WAL): page before-images logged before modification
  - Automatic crash recovery on patra_open (replays WAL if present)
  - Max 64 pages per transaction, dedup to avoid double-logging
- Transaction API: `patra_begin(db)`, `patra_commit(db)`, `patra_rollback(db)`
  - Rollback restores all pages modified in the transaction
  - Without BEGIN/COMMIT, each patra_exec is auto-committed (existing behavior preserved)
- fdatasync on WAL commit for durability guarantee

### Testing

- 243 unit tests across 61 test groups
- SHA-256 FIPS test vectors
- Transaction commit persistence + rollback verification

## [0.10.0] - 2026-04-09

### Added

- CREATE INDEX ON table (col) — index any INT column, populates from existing rows
- Aggregate queries: SELECT COUNT(*), SUM(col), MIN(col), MAX(col) with WHERE support
- Multi-column ORDER BY: `ORDER BY age DESC, name ASC` — up to 8 columns
- JSONL field extraction: jsonl_get_str(), jsonl_get_int() — parse fields from JSON lines

### Investigated

- Buffer pool (16-slot write-through page cache) — reverted. 4x slower due to memcpy overhead. OS page cache is sufficient for current workloads.

### Testing

- 237 unit tests across 58 test groups

## [0.9.0] - 2026-04-09

### Added

- Multi-column ORDER BY: `ORDER BY age DESC, name ASC`
- ASC/DESC per column in ORDER BY
- B-tree index maintenance on UPDATE (remove old ref, insert new ref when indexed column changes)
- fdatasync after header writes and JSONL appends (durability guarantee)

### Testing

- 212 unit tests across 54 test groups
- Multi-column sort tests with mixed ASC/DESC

## [0.8.0] - 2026-04-09

### Added

- .patra file format: 4KB pages, "PTRA" magic header, free list page recycling
- Page manager: alloc, read, write, free list
- Row encoding: i64 + 64-byte fixed strings, null-padded
- SQL parser: recursive descent tokenizer with case-insensitive keywords
  - CREATE TABLE, INSERT, SELECT, UPDATE, DELETE
  - WHERE (=, !=, <, >, <=, >=) with AND/OR
  - ORDER BY (ascending, single column), LIMIT
- B+ tree index: order-64, auto-created on first INT column
  - Insert with leaf and internal node splitting
  - Search (exact key, duplicate support), range scan
  - Indexed SELECT for equality AND range queries (>, >=, <, <=)
  - AND range combination (e.g., `id > 1 AND id < 5` → single B-tree range [2,4])
  - 16% faster indexed SELECT vs full scan on 500 rows (198us vs 235us)
- JSON Lines mode: append-only JSONL storage with flock
  - JSON object builder with string escaping
  - libro-compatible audit log backend
- flock advisory locking: exclusive for writes, shared for reads
- Result set API: count, get_int, get_str, col_name, col_type, free
- sakshi integration: structured tracing via Cyrius stdlib (>= 3.2.1)
- CI/CD: GitHub Actions workflows for build, test, fuzz, bench, security scan, release

### Fixed

- `jsonl_append` now checks write return value, returns PATRA_ERR_IO on failure
- `_json_escape` bounds overflow guard added
- `page_alloc` propagates page_read errors from free list
- `_exec_update` only writes header on success (was writing unconditionally)
- Index column bounds check in insert and query paths
- OR queries correctly fall back to linear scan (was using index for first condition only)

### Testing

- 194 unit tests across 52 test groups
- 2 fuzz harnesses (SQL parser + malformed file invariants)
- 20 benchmarks (SQL parsing, page I/O, B-tree, INSERT, SELECT, UPDATE, DELETE, JSONL, ORDER BY)
- Integration tests: libro audit log, vidya knowledge index

### Known Limitations

- DELETE/UPDATE do not update the B-tree index (stale refs filtered by verification)
- Only first INT column is auto-indexed (no CREATE INDEX syntax)
- No JOINs, subqueries, or aggregates
- No crash recovery (WAL) or transaction semantics (BEGIN/COMMIT)

## [Unreleased]
