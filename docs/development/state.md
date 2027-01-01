# Patra — Live State Snapshot

> Volatile state for this project. Refreshed every release. Do not inline
> this content into `CLAUDE.md` or `README.md` — they're durable rules only.
>
> Historical release narrative lives in [`../../CHANGELOG.md`](../../CHANGELOG.md)
> and [`completed-phases.md`](completed-phases.md). This file is a point-in-time
> snapshot.

## Current

> **v1.17.10 (2027-01-01)** — **cyrius 6.8.6 → 6.8.8; the optimized build tested and measured.** Patch release; no line of
> code changed, and the bundle differs in its version line and one comment. The same work in about 58 % of 1.17.9's
> instructions, and in about 33 % in a program built with `cyrius build --release`. CI runs the test files, the fuzz
> harnesses, libro and vidya in both builds. 2,787 assertions, 47 benchmarks; run under qemu for aarch64 and riscv64, on no
> other hardware; the optimized build on x86_64 Linux only.
> Before it:
>
> **v1.17.9 (2026-12-29)** — **cyrius 6.8.5 → 6.8.6.** Patch release; no source line changed, and the bundle differs in its
> version line only. 2,787 assertions, 47 benchmarks; run under qemu for aarch64 and riscv64, on no other hardware.
> Before it:
>
> **v1.17.8 (2026-12-28)** — **`ORDER BY … LIMIT` starts its walk at the `WHERE`'s bound.** Patch release; cyrius 6.8.2 →
> 6.8.5. The page below a cursor (`WHERE seq < ? ORDER BY seq DESC LIMIT n`) walked the index from its newest entry, and past
> a third of the table it gave up for a scan and a sort. The walk begins at the first entry the conditions of an `AND` leave
> the column (`_idx_range`), and ends with the last: 200 of 40,000 rows, half way down, 4,354 → 74 pages. It stops at a
> deleted row's entry as at a live one's, which an `AUTOINCREMENT` `INSERT` gains from, too. Rows tied on every `ORDER BY`
> column come in the index's order where a scan answered before. yeo-cy-test's request, the only one open. 2,787 assertions
> (was 2,739), 47 benchmarks; run on pi, rv, ecb, ach and cass.
> Before it:
>
> **v1.17.7 (2026-12-24)** — **`patra_init` refuses when too few thread-local slots are left for it.** Patch release;
> cyrius 6.8.0 → 6.8.2. patra claims 14 of a process's 112 and looked at the last one's answer only: with 12 or fewer
> left it crashed, or kept its state in slot -1, the word before the thread's block. `patra_init` claims them first of all
> and answers `PATRA_ERR_IO` without the 13 it needs, the thread's block untouched; `patra_thread_release` does nothing until
> one has had its slots and its block. Architecture note 001. New `tests/tcyr/patra_slots.tcyr` (8, own CI step). 2,739
> assertions; run on pi, rv (new), ecb, ach and cass.
> Before it:
>
> **v1.17.6 (2026-12-23)** — **patra goes on after `alloc_reset()`, and leaves the program's memory alone.** Patch release
> on the same cyrius 6.8.0. Three mutexes, the reserved pages, the page of zeros a file grows by, the page cache's registry
> and its pool were on `alloc()`'s heap, which a program may take back whole: the next statement never returned, or patra
> wrote into the program's data, or the program's data into the database. The mutexes are words of patra's own data and the
> rest three freelist blocks (`_pt_keep`); `patra_init` called again frees no lock and, until a thread is started, keeps the
> TLS block it set up. Architecture note 007. New `tests/tcyr/patra_reset.tcyr` (41, own CI step). 2,739 assertions; run on
> pi, ecb, ach and cass. Before it:
>
> **v1.17.5 (2026-12-22)** — **what a killed or waiting statement could cost: rows no lookup finds, a whole table, two
> threads for good.** Patch release on the same cyrius 6.8.0, from a second reading of all twelve modules. An index has an
> entry for each row of a key whatever a kill left there (an `INSERT` after a killed `DELETE` lost a row to every lookup,
> since 1.17.1); `UPDATE` / `DELETE` by an index check the rows, not the pages alone; the ordered walk scans when two
> entries lead to one row; a freed page is linked to a free page only, and a free list that is a cycle already is given up
> (an ALTER lost the table, `PATRA_OK`); no writer waits for a file's lock with the statement mutex held (`DB_MTX`);
> the commit generation goes out before a statement's first page (another process's page cache); `jsonl_append` to a pipe
> on an Intel Mac and a console on Windows; a crafted file's lengths and unterminated slots bounded. New harness
> `fuzz_kill`. 2,739 assertions; run on pi, ecb, ach and cass. Before it:
>
> **v1.17.4 (2026-12-21)** — `patra_thread_release()`: a thread that ends gives back the page slab and parse scratch patra
> kept for it (about 37 KB a thread, for the life of the process, before). cyrius 6.7.21 → 6.8.0. Closes both agnostic
> 0.4.6 issues; the second, a resident set growing by a different amount each run, is transparent huge pages and not
> patra's. 2,534 assertions. Before it:
>
> **v1.17.3 (2026-12-18)** — on agnos 1.57.18 or later, built by cyrius 6.7.22 or later, `jsonl_append` to the console,
> a pipe or a socket answered `PATRA_ERR_IO` for a record it had written; `_pt_fdatasync`'s agnos arm now asks the fd's
> kind. cyrius 6.7.18 → 6.7.21. 2,502 assertions, plus 16 in the new agnos-arm step. Before it:
>
> **v1.17.2 (2026-12-12)** — `jsonl_read` asks for at most 1 GiB per read (macOS refused a count over INT_MAX, Windows
> wrapped 2^32 to 0); 2,502 assertions. Before it:
>
> **v1.17.1 (2026-12-11)** — **a P(-1) audit of all twelve modules: rows lost or written into another table, a
> mistyped `WHERE` that emptied a table, a kill between two writes; `UPDATE` / `DELETE` use the indexes; byte loops
> gone.** Patch release on the same cyrius 6.7.18. Closes bhava's issue (a `STR` holding a NUL), both open sit requests
> and ten roadmap items. The worst of what it fixes: an `INSERT` after a `ROLLBACK` written to a page that was free or
> another table's; a `COMMIT` undone by the next statement when its WAL could not be removed; ALTER failing part-way
> and losing rows (now built beside and switched with one write); a failed page read taken for the page before it;
> `DELETE FROM t WEHRE …` run as `DELETE FROM t` (trailing tokens are a syntax error now); heap writes from a crafted
> B-tree page and from a 34-placeholder `UPDATE`. A data page now names its table and a B-tree node its tree
> ([ADR-0007](../adr/0007-data-page-owner.md)), so writers can follow an index; a B-tree split is one write to the tree;
> every autocommit statement killed at any page write leaves every row findable. Instructions: `INSERT` 4.6× fewer,
> point `SELECT` 5.1×, a filtered scan 31×, `SELECT *` 14×. sit's table on disk: 10,000 inserts in a transaction
> 3,534 → 201 ms, 4,000 updates 5,497 → 183 ms. **2,502 assertions** (2,497 at 1.17.1, 2,224 before), the same on aarch64 under
> `qemu-aarch64`. Binary **249,720 B** DCE-on (+16,952). Breaking: see CHANGELOG [1.17.1].
>
> **v1.17.0 (2026-12-07)** — **every open issue closed: named indexes and an ordered index walk, failed page writes
> reported, private files; cyrius 6.7.10 → 6.7.18.** Minor release closing all seven consumer-filed issues (sit 1.12.2 ×2,
> majra 2.12.3, agnostic ×4). `CREATE INDEX name ON t (col)` adds up to seven named indexes beside a table's primary
> (the unnamed form keeps its meaning — sit's OR IGNORE dedup depends on it; [ADR-0006](../adr/0006-named-indexes-beside-the-primary.md)),
> every write maintains them, and `ORDER BY <indexed INT column> … LIMIT n` walks the index and stops: agnostic's
> newest-51-of-10,000 listing goes from 1,045,501,307 to 3,412,559 instructions (306×). A file with a named index is
> header version 2, which older patra refuses. No write statement reports success over a failed `page_write` any more
> (`tbl_insert` lost rows to a full disk; ~20 other callers discarded the result) and the writes that left damage are
> reordered — new before what points at it, old freed after. A failed before-image read is refused, not logged as
> zeros. New databases are `0600` and a WAL takes its database's mode; every descriptor is close-on-exec; the WAL
> path no longer leaks per open; a STR literal over 255 bytes is refused in a WHERE (and `patra_insert_row_or_ignore`
> no longer matches its prefix). **2,224 assertions** (was 2,075), 46 benchmarks (was 43), aarch64 2,224 / 2,224 under `qemu-aarch64`. Binary
> **232,768 B** DCE-on (the 6.7.18 toolchain alone −64,104; the code +24,864). INSERT +563 instructions (+0.56 %).
>
> **v1.16.6 (2026-10-19)** — **a negative BYTES / TEXT length: `patra_insert_row` and `patra_bind_text` refuse it,
> and a stored one reads as length -1, `PATRA_ERR_PAGE`.** Patch release (cyrius issue
> `2026-10-18-patra-negative-bytes-ref-length-answered-raw`; every answer the cyrius maintainer's decision, at the
> cyrius 6.7.16 open and, for the bind, its fold wave): `patra_insert_row` and `patra_insert_row_or_ignore` refuse a
> negative BYTES / TEXT length with `PATRA_ERR_PARAM` before anything is written (they stored it and answered
> `PATRA_OK`); `patra_bind_text` refuses a negative length with `PATRA_ERR_PARAM` and stores nothing, the placeholder
> keeping what it held (it stored it, and a prepared `INSERT` / `UPDATE` wrote it — a TEXT cell kept it, a STR cell was
> emptied — and a `WHERE` matched no row); and `_rs_materialize` gives a stored negative length -1, so the getters
> answer -1 and the reads `PATRA_ERR_PAGE` (the getters answered the stored value). `dist/` changes in those three
> functions and the doc comments. **2,075 assertions** (was 1,752); aarch64 2,075 / 2,075 under `qemu-aarch64`; not
> re-run on hardware. Pin unchanged at 6.7.10.
>
> **v1.16.5 (2026-10-18)** — **the harnesses' fixtures are per-target, and `fuzz_bytes` reaches the chain: a malformed
> BYTES / TEXT chain or ref reads as `PATRA_ERR_PAGE`.** Patch release (cyrius issues
> `2026-10-17-patra-failed-sync-row-assumes-dev-null-refuses-fsync-on-macos`,
> `2026-10-17-patra-other-suites-open-tmp-paths-on-windows`,
> `2026-10-18-patra-fuzz-bytes-plants-corruption-at-a-heap-address` and
> `2026-10-18-patra-oversized-bytes-ref-reads-as-empty-value`): on macOS the failed-sync test's bare
> `patra_hdr_write` row runs through the sync seam, its premise asserted (macOS syncs `/dev/null`), and `_scr` moves into
> `tests/scratch_path.cyr`, which every harness with a `/tmp/<name>` path now uses (20 more literals), a new CI step
> refusing a bare one. `fuzz_bytes` took its chain page from a query result — a heap pointer since 1.12.8 — and so
> wrote every mutation far past the end of the file (on cass, 50 GB); it now takes it from the row on disk, proves each
> mutation landed and the file stayed within `HDR_PGCOUNT` pages, and asserts the read path's answer. Two read-path
> defects it then met are fixed (`dist/` changes): a malformed chain read as an empty value, `PATRA_OK` (now
> `PATRA_ERR_PAGE`, the row's length kept), and a chain looping back read as `PATRA_OK` with the wrong bytes; a third,
> found beside them, too: a ref naming more bytes than the file can hold read as an empty value, `PATRA_OK` (now length
> -1 and `PATRA_ERR_PAGE`, the cyrius maintainer's decision). **1,752
> assertions** (was 1,645). **ecb and ach: 1,675 / 1,675** (was 1,566 / 1,567); **cass: the suite 1,672 / 1,672,
> `patra_uninit` 18 / 18, raw-include 6 / 6, 8 / 8 fuzz** (1.16.4: 15 / 18 and 0 / 6); aarch64 1,752 / 1,752 under
> `qemu-aarch64` and on pi — built by cyrius 6.7.15 lane trees. Pin unchanged at 6.7.10.
>
> **v1.16.4 (2026-10-17)** — **the suite runs on Windows.** Patch release, tests only (cyrius issue
> `2026-10-16-patra-suite-dev-null-fixture-fails-on-windows`): `tests/tcyr/patra.tcyr`'s 18 `/tmp/<name>` fixtures go
> through `_scr` (relative on Windows, where `/tmp` is a drive-rooted path that need not exist), and the failed-sync
> test opens `NUL` there, its *nothing to sync* row skipped by name with its premise asserted (Windows' flush gives no
> errno to tell nothing-to-sync from a failure). **On cass: 1,565 / 1,565**, built by the cyrius 6.7.14 release tree
> (which carries 6.7.13's `xflock` re-lock fix and 6.7.14's PE seek fix). Linux 1645 / 1645 and aarch64 unchanged;
> `dist/` differs only in its version line; pin unchanged at 6.7.10.
>
> **v1.16.3 (2026-10-15)** — **a contended lock on Windows is read as contended.** Patch release, one fix
> (cyrius issue `2026-10-15-patra-flock-contended-ignores-windows-xflock`). Since cyrius 6.7.12 `xflock` on
> Windows is `LockFileEx` and answers a held non-blocking lock with -11; `_pt_flock_contended` knew only EAGAIN
> (Linux, macOS), so a contended `patra_open` on Windows judged the header unlocked and refused a file whose
> recovery was one statement away. Now -11 is contended there. **1645 assertions** (was 1631; the new
> `test_contended_open_defers_to_recovery`, fork-free so it runs on Windows), aarch64 1645 / 1645 under
> `qemu-aarch64`. **Run on Windows hardware (cass) for the first time**: the suite built by cyrius 6.7.12 passes
> 1,556 / 1,565 — every row of the new test; the 1.16.2 sources fail exactly its three bug rows more. The nine
> rows failing on both are recorded (CHANGELOG [1.16.3] *Found*), the worst a cyrius `_xflock_win` defect that
> lets a second handle write in the middle of a transaction (20 of 60 rows lost). Linux x86_64 / aarch64 builds
> byte-identical to 1.16.2; pin unchanged at 6.7.10 (the fix needs a 6.7.12 build to act; on older toolchains
> Windows behaves as before).
>
> **v1.16.2 (2026-10-14)** — **failures are reported, not taken for success; headers verified on every
> statement.** Patch release. A failed `fdatasync` was reported as durability at ten sites — worst, `wal_commit`
> unlinked the WAL over unsynced committed pages; now every one is checked, `patra_commit` rolls back what it
> cannot make durable, and the failure is sticky on the handle (`DB_SYNC_ERR`), because Linux reports a writeback
> error once. A transaction that could not log a write is rolled back at COMMIT instead of committed in part.
> Three ways to lose acknowledged rows are closed (ALTER staged only `TBL_NROWS` rows and freed the rest; ALTER
> could commit a root of 0; `SELECT *` sized from a count that can read low), and `CREATE TABLE t ()` no longer
> makes the file unopenable. Every statement verifies the header it re-reads, after WAL recovery; a 0 handle or
> result set is refused; `wal_rollback` keeps a WAL it cannot read; a database without an identity gets one from
> its first writer. Then **every statement survives a refused allocation anywhere**: the ~70 unchecked
> allocations are checked, every failure path leaves the on-disk free list naming only free pages, a B-tree split
> reserves its pages before its first write, a query refused part-way fails instead of answering unsorted or
> empty, and a statement that fails mid-way inside a transaction makes COMMIT roll back — swept over 8,246 forked
> children. And **two transactions on two databases, on two threads, no longer destroy each other's indexes**
> (the B-tree insert's path was a process global; [ADR-0005](../adr/0005-writer-state-per-call-or-thread.md)).
> **1631 assertions** (was 1413), mutation-verified; aarch64 1631 / 1631 under `qemu-aarch64`; the demo and libro /
> vidya run under wine. Binary **272,008 B** DCE-on. +345 instructions per INSERT in a transaction (+0.16 %) over
> the committed tree. Six patra-found items wait on their triggers (roadmap *Open — patra's own*).
>
> **v1.16.1 (2026-10-14)** — **`patra_open` refuses before `patra_init`; `EXISTS` no longer depends on how
> full the file is; cyrius 6.7.5 → 6.7.10.** Patch release closing the two bugs libro 2.10.8 filed. A process
> that never called `patra_init` died with SIGSEGV in `patra_open` (no TLS block for the page slab, no
> `_pc_mtx`); now `patra_open` logs `patra: patra_init() has not run` and returns 0, and new
> `patra_initialized()` lets a wrapper check first. `patra_cache_enable(1)` had the same fault and returns
> `PATRA_ERR_IO`; `patra_init` returns `PATRA_ERR_IO` and leaves the flag 0 when its own allocations are
> refused. `CREATE TABLE` of an existing table returned `PATRA_ERR_FULL` at the 63-table cap, and
> `ADD COLUMN` of an existing column `PATRA_ERR_COLCOUNT` at the 32-column cap; both are `PATRA_ERR_EXISTS`
> now, and `tbl_find` scans at most 63 slots whatever the on-disk count says (the review found the reorder
> exposed `CREATE TABLE` to it). **1413 assertions** (was 1389) plus **18** in the new
> `tests/tcyr/patra_uninit.tcyr`, a process that never calls `patra_init` (own CI step); aarch64 1413 / 1413
> and 18 / 18 under `qemu-aarch64`. Binary **247,128 B** DCE-on. Benchmarks unchanged (one +7 % row is placement: identical instruction counts).
> No consumer-filed or upstream item is open; six patra-found items wait on their triggers (roadmap
> *Open — patra's own*), two of them from this release's review.
>
> **v1.16.0 (2026-10-08)** — **WAL recovery before every statement; five silent wrong answers become errors;
> cyrius 6.6.18 → 6.7.5.** Minor release. A process that dies mid-transaction while others hold the database open
> is now recovered before their next statement — writers under `LOCK_EX`, a reader by converting to it — instead of
> only at the next `patra_open`; a replay flushes the page cache and moves `HDR_COMMITGEN` on. Cost: one failed
> `open(2)` per statement, about 2.5 us here (`select_point_10k` 22.8 → 25.5 us). The opt-in page cache checks its
> 1,027 allocations, and its fd registry its two. `LIMIT 0` returns no rows; `SUM` / `MIN` / `MAX` need an `INT`
> column; identifiers over 31 bytes are `PATRA_ERR_SYNTAX` where defined; `ORDER BY` an unknown or a `TEXT` /
> `BYTES` column fails the query. **1389 assertions** (was 1305), 43 benchmarks (was 41); aarch64 1389 / 1389 under
> `qemu-aarch64`. Binary **247,600 B** DCE-on. Nothing of patra's own is open.
>
> **v1.15.2 (2026-10-06)** — **cyrius 6.6.9 → 6.6.18; `dist/` regenerated by the 6.6.18 distlib.** No
> `src/` change. `dist/patra.deps` keeps its 14 leaves (the compile-verify fixpoint now alone decides them, and
> confirms all 14); `dist/patra.cyr` opens with a compile-verified `# Requires` block, so `include
> "dist/patra.cyr"` alone compiles. New `tests/tcyr/patra_raw_include.tcyr` (6 assertions), run by CI from a
> staging dir with no `cyrius.cyml`. **1305 assertions** (unchanged).
>
> **v1.15.1 (2026-09-28)** — **the CSPRNG-failure fallback separates two processes in one second, and
> cyrius 6.6.6 → 6.6.9.** `_pt_rand64` / `_wal_gen_salts`' fallback (for a restricted container, seccomp or an
> old kernel) had one-second resolution, so two processes falling back in the same second drew the same
> database id and WAL salts; it is now `_pt_time_mix()` (wall-clock ns XOR monotonic × golden ratio XOR a
> stack address, plus the counter — cyrius 6.6.10 `lib/hashseed.cyr`'s mix), proven by a two-child fork test.
> A refused `_pt_alloc(8)` now branches to the fallback explicitly. **1305 assertions** (was 1301). From
> cyrius 6.6.10 bite 14.
>
> **v1.15.0 (2026-09-23)** — **no raw syscalls: every kernel touch goes through
> the stdlib, and cyrius 6.6.4 → 6.6.6.** All 346 raw `syscall(…)` calls (345
> lines: 24 in `src/`, the rest harness exits, unlinks and opens) replaced by
> stdlib wrappers. fdatasync goes through one `_pt_fdatasync` (`sys_fdatasync` on
> Linux and macOS, `xfsync` elsewhere). `src/file.cyr`'s private `SYS_*` /
> `LOCK_*` tables are deleted. `[deps] stdlib` gains `chrono` + `random` (12 → 14
> leaves). A CI gate now rejects raw syscalls and numeric open flags,
> mutation-verified. Closes the 2026-09-21 issue.
>
> ⚠ **Three platform defects found and fixed on the way, by inspection, none run
> on the affected OS** (plus an agnos kernel gap, filed with agnos). On macOS a new database could not be created and a WAL was not
> truncated: `src/` still passed the x86 open-flag numbers `194` / `578`. Also on
> macOS, database ids and WAL salts never came from the CSPRNG (getentropy's
> 0-on-success read as failure). On Windows every write inside a transaction
> failed (unrouted fdatasync → -ENOSYS, checked by `wal_log_page`). All fixed.
>
> ⭐ **The suite runs on aarch64 for the first time**: 1301/1301, 8/8 fuzz and
> 3/3 programs under `qemu-aarch64`. Before, most of the harnesses did not
> compile there. **1301 assertions** (was 1288); binary **225,496 B** DCE-on
> (+152 over 1.14.3). The parser retires identical instructions before and after
> (counted with `perf_event_open`), so the `parse_*` microbenchmarks' movement is
> code placement.
>
> 🔴 **Found by this cut's review, pre-existing, not fixed:** WAL recovery runs
> only at `patra_open`. A process that dies mid-transaction while another holds
> the database open leaves the survivor reading uncommitted rows, able to make
> them permanent, or able to lose its own later commits.
> [`issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md`](issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md)
> (fixed in 1.16.0).

> **v1.14.3 (2026-09-13)** — **the WAL's `O_NOFOLLOW` followed symlinks on
> aarch64.** `src/file.cyr`'s private `enum OpenFlag` carried the x86_64 values,
> which on aarch64 are `O_LARGEFILE` / `O_DIRECT`. So `wal_start` followed a
> symlink at the WAL path and truncated its target, and `_pt_sync_dir`'s
> directory open got EINVAL. The values come from the stdlib now (cyrius 6.6.4).
> Also, WAL timestamps used raw `syscall(201, 0)`, which is LISTEN(2) on aarch64,
> so every timestamp was -22. Toolchain 6.6.2 → 6.6.4. *(This cut did not
> refresh this file; entry backfilled at v1.15.0.)*

> **v1.14.2 (2026-09-12)** — toolchain 6.6.0 → 6.6.2, source-change-free.
> *(Backfilled at v1.15.0.)*

> **v1.14.1 (2026-09-07)** — **the table-open prologue exists once, and reports
> failure.** Ten statement paths carried the same six-line prologue — find the
> table, take its `TBL_SCHEMA` page, `pg_alloc` a buffer, read the page — and
> **all ten discarded `page_read`'s return**. `pg_alloc` recycles slab pages
> **without zeroing**, so a failed read left the previous occupant's bytes: most
> plausibly *another table's schema*, which the statement then used while
> reporting `PATRA_OK`. v1.14.0 mitigated it by zeroing on failure, which
> demoted a wrong-table operation to a silent no-op; this is the real fix.
>
> `_tbl_open` writes the table index, schema page number and loaded page into
> three caller-owned cells (`&idx` — the address-of-locals idiom `_bt_range`
> already uses, so no allocation on the query hot path) and returns a status
> every caller propagates. ⚠ **The "ten different cleanup paths" that made
> v1.14.0 defer this did not apply at the prologue**: the schema page is the
> only thing allocated at that point in any of the ten callers, and the helper
> frees it itself, so every new error path is uniformly
> `_tx_unlock(db, fd); return tor;`. The varied cleanups live further down each
> function, past what this touches. The one asymmetry is `_patra_query_exec`,
> which returns a result set, so its failure value stays `0`.
>
> ⚠ **Roughly line-count neutral** — six lines of prologue per site became six
> lines of call-and-check. The value is one place to change and a status that is
> no longer discarded, not brevity.
>
> Also fixed a second defect the extraction exposed: `_patra_query_exec` was the
> only site taking its column count from `entry + TBL_NCOLS` while the other
> nine read `SCH_NCOLS`, so it **sized the row from the table directory and read
> the column entries from the schema page** — two independent on-disk copies.
> They are written in lockstep, so they agree on a healthy file; where they
> disagreed the row size did not match the layout it was read with.
>
> The leak the deferral was about is **asserted, not argued**: the page slab is
> a stack, so `TLS_SLAB_TOP` is exact accounting over 64 failed and 64
> successful opens. Mutation-verified three ways.
> **1288 assertions** (was 1260), binary unchanged at 225,312 B.

> **v1.14.0 (2026-09-07)** — **P(-1) hardening sweep: 23 defects, seven of
> them silent wrong answers.** A 12-lens adversarial audit, every finding
> refuted by two independent reviewers and re-verified by hand before any fix,
> and **every fix mutation-verified** (15 mutations, each confirming its test
> fails without its fix). ⚠ **Every defect lived in a tree where all gates
> passed** — v1.13.12's 1,064 assertions, 8 fuzz, lint/vet clean — which is the
> same finding the 2026-08-18 audit reported and the reason P(-1) exists.
>
> The four that matter most, all reachable from ordinary SQL with no crafted
> input: a **B+ tree split whose separator tied the parent's** orphaned a
> sibling subtree, so an indexed `SELECT` silently lost rows a scan still found
> (96 rows, no `CREATE INDEX` — the auto-index on the first INT column is
> enough — `WHERE id = 200` returned 0 against a scan's 23); **WAL state was
> process-global** while transactions are per-database, so a second
> `patra_begin` on any other database hijacked the first's log and
> `patra_rollback(A)` restored B's pages into B while returning `PATRA_OK` to A;
> the **page cache was keyed by page number alone**, so two databases in one
> process served each other's pages (page numbering restarts at 1 in every
> file, so *every* page collided); and **`ALTER TABLE … ADD COLUMN` destroyed
> every row** and returned `PATRA_OK` when the widened row exceeded page
> capacity.
>
> Also: the `.wal` was the one file patra opens **without `O_NOFOLLOW`**, and
> the only one opened `O_CREAT|O_TRUNC` — a planted symlink at the predictable
> `<db>.wal` path truncated a victim file and filled it with WAL bytes
> (reproduced: 202 B → 12,368 B beginning `PTWA`); `patra_begin` discarded
> `wal_start`'s failure, turning an unopenable WAL into a transaction whose
> rollback restored nothing and reported success; 14 chain walks could loop
> forever **inside the flock window**; and `INSERT OR IGNORE` duplicated a row
> once tombstones pushed a key past 256 index entries.
>
> ⭐ **Performance**: a transaction no longer fdatasyncs every statement —
> **1.054 ms → 109.7 µs** per insert on a 2,000-row transaction (**9.6×**),
> which also means a transaction is no longer *slower* than autocommit. Of the
> 40 pre-existing benchmarks, one moved more than 6% (`insert_1k_prepared`
> +7.7%, the cost of the new clamps on the insert path).
>
> ⚠ **A shipped regression test was passing vacuously.** `test_wal_bound_to_
> database`, added at v1.13.8 to guard the WAL's database binding, never
> exercised it — removing the binding entirely left the test green. Repaired and
> re-verified. Second vacuous-gate finding in two releases.
>
> **1260 assertions** (was 1064), 8 fuzz, 41 benchmarks.
>
> ⚠ **The hardening diff was itself reviewed the same way, and five defects
> were found in the FIXES** — including a blocker: re-keying the page cache
> gave `_pc_evict` the same "no identity, do nothing" guard as `_pc_get`, which
> is right for a read and catastrophic for an invalidate. All five fixed and
> guarded; see the CHANGELOG.

> **v1.13.12 (2026-09-07)** — **cyrius 6.5.36 → 6.6.0, and `CYRIUS_DCE=1`
> finally eliminates.** 6.5.37 through 6.6.0 — 38 releases, source-change-free. The
> headline 6.6.0 break — `Result` / `Option` / `Either` moved to a value form,
> deleting `payload()` / `tagged_new()` and adding a tag argument to seven more —
> **does not reach patra**: zero call sites for any of the 17 affected symbols
> across `src/`, `programs/`, `tests/`, `fuzz/` and `dist/`, no `?` propagation,
> and every one of patra's 40+ enums is C-style constants. `lib/result.cyr` is in
> the closure transitively via `io.cyr` but only as a declaration; the six
> Result-returning `io` entry points are `_r`-suffixed and patra calls none. A
> full `fn`-signature diff of the 27-file closure across the span finds arity
> changes in **`result.cyr` only** — it is the sole closure member of the five
> stdlib files that changed arity, and `tagged.cyr` is not reachable from patra
> at all. The 6.6.0 P0 struct-pointer
> miscompile was live 6.5.57–6.5.73 — patra was pinned 6.5.36, *below* the
> window, so no shipped patra binary was built by an affected compiler, and the
> shape is unreachable anyway (no `struct`, no typed `var x: T`). **No formatter
> drift**: all 15 `src/` + `programs/` files pass `fmt --check` unchanged.
> ⭐ **The real news is size.** cyrius **6.5.72** made `CYRIUS_DCE=1` genuinely
> remove bytes instead of NOP-padding them. Same-tree A/B under 6.6.0:
> **302,856 B → 212,744 B, −90,112 B (−29.75 %)**, and the eliminated binary
> runs correctly. That **supersedes ADR-0001** after four and a half
> months and three dated re-verifications (6.2.19, 6.4.64, 6.5.27) that each
> concluded "still no strip". ⚠ The 6.5.72
> attribution is upstream's, not a local A/B — every `cyrius` entry point on this
> host dispatches to the installed `cycc` regardless of the manifest pin, so an
> old-vs-new measurement could not be taken here.
> Stdlib snapshot re-synced (`lib sync --full`, 108 → 109 `.cyr`, new
> `hashseed.cyr`); folded **sakshi 2.4.11 → 2.4.12**, inert for patra.
> **Closes the last open upstream issue** — `cyrius distlib`'s unanchored
> `deps.NAME` scan, fixed in cyrius **6.5.28** and stale for three cuts;
> mutation-verified under 6.6.0 rather than taken on the CHANGELOG's word.
> Also fixed four documents asserting measurably false things (see CHANGELOG).
> 1064 assertions, unchanged.

> **v1.13.11 (2026-08-30)** — **the page-cache pool is built before the cache
> is armed.** `_pc_alloc` guarded on `_pc_keys` and then assigned that same
> global on its first statement — before `_pc_bufs` existed and before either
> table was filled — and it ran outside `_pc_mtx`. Two concurrent
> `patra_cache_enable(1)` calls could therefore interleave so that the second
> skips the init, sets `_pc_on = 1`, and arms every entry point over an unbuilt
> pool; `_pc_put`'s `load64(_pc_bufs + slot * 8)` then reads through a null
> base. The allocation now happens under `_pc_mtx`, and `_pc_alloc` builds into
> locals and publishes `_pc_keys` **last** (it is the global its own guard
> tests), which keeps it correct standalone — the agnos build's `mutex_lock` is
> a no-op. Found by a samay v1.0.4 concurrency audit scanning the vendored
> cyrius stdlib for a lazy-init pattern; the `chrono` sibling is filed upstream
> and is cyrius's to fix.
> ⚠ **Not reproduced.** ~1,600 runs across four harness shapes (barrier release,
> observer thread, staggered arrival) found zero occurrences pre-fix, with the
> detector validated against hand-built bad states. Threads released together
> both see `_pc_keys == 0` and both run a full `_pc_alloc`, so neither observes
> a partial pool — the bad interleaving needs one thread strictly inside the
> other's fill loop. Real by inspection, free to fix, **not demonstrated** —
> read the severity accordingly. Reaching it also needs a concurrent
> `patra_cache_enable`, which the API doc already tells callers not to do.
> **Also: cyrius pin 6.5.33 → 6.5.36**, no tracked churn (`lib/` is gitignored).
> 1064 assertions (was 1061).

> **v1.13.10 (2026-08-21)** — **`patra_init` stops clobbering the host's log
> level.** Its last line was an unconditional `sakshi_set_level(SK_WARN)`, which
> is process-global: any host that had configured its own level silently lost it
> on the first `patra_open`. Agnostic hit it during M4 persistence work — adding
> a `patra_open` to start-up made every `SK_INFO` line in its server vanish,
> including `listening`, and it took a live debugging session to trace because
> "serves fine, stopped logging" does not point at the database. AgnosAI had hit
> the same thing, chose `lib/io.cyr` instead, and left a warning in a downstream
> comment rather than filing.
> ⚠ The call suppressed **nothing of patra's own**: the whole sakshi surface here
> is one `sakshi_error` in `file.cyr`, and ERROR passes at WARN regardless. So
> removal needed no compensating change — no demotion of our own logs, no new
> API. Regression-guarded (`init/log-level`) and mutation-verified.
> **Also: cyrius pin 6.5.29 → 6.5.33**, source-change-free — no reformatting this
> time, `dist/` byte-identical apart from the fix itself.

> **v1.13.9 (2026-08-20)** — **ORDER BY stops being quadratic; DELETE stops
> leaking pages.** Both findings in sit's 2026-08-19 report, closed together.
> `_sort_result_multi` was an insertion sort that memcpy'd a whole result row
> per shift (O(N² × rowsize) *bytes moved*); it is now a stable merge sort over
> an index permutation applied in place — **65× at 2,000 scrambled rows
> (831,005 → 12,792 µs)**, ~2.0× per doubling against the scan's 1.96×.
> ⚠ Pure merge sort regressed `order_by_200` by 22% (insertion sort is O(N) on
> near-sorted input, which that benchmark is); insertion-sorted base runs of 32
> restore parity (45.135 µs) with the 65× intact — **do not "simplify" the
> hybrid away**. And `DELETE` now unlinks an emptied data page and returns it to
> the free list, which already existed and was already used by `bytes.cyr` /
> `btree.cyr` — only the row-delete path never called it. A 200-live-row table
> churned through 8,000 inserts went **4,604 KB → 124 KB (37×)**, i.e. 0.62 KB
> per *live* row against a 0.576 never-deleted baseline: growth is now bounded
> by live rows, not total inserts. The targeted-delete pattern improves less
> (5,516 → 952 KB) because single-row deletes rarely empty a page and **B-tree
> index pages churn separately** — that remains on the roadmap. The ROOT page is
> kept even when empty (`TBL_ROOT == 0` means "no data page", which the insert
> path treats as corrupt). No benchmark cost: `delete_50` 135.7 → 132.7 µs.
> Toolchain 6.5.27 → 6.5.29.
>
> **v1.13.8 (2026-08-18)** — **a WAL now belongs to a database.** Its salts only
> ever authenticated its records against its own header, so an orphaned `.wal`
> was replayed into whatever file later took that path: a fresh database that
> should have held 1 row held **30**, resurrected from a previous database's
> abandoned transaction. The header now carries a random `HDR_DBID` (reserved
> region, assigned on first open — old files read 0 and migrate, `PATRA_VER`
> unchanged), the WAL header carries the owning id (**format v3 → v4**), and
> recovery refuses a mismatch. v2/v3 WALs cannot be bound, so they replay
> best-effort with every record required to name a page this database has —
> chosen over refusing them, which would leave a genuinely-crashed database's
> half-written pages in place. **Found by the statement-sequence fuzzer added in
> 1.13.7**, which the audit's own gap analysis called for; the 16-dimension
> audit had missed it. Also: a **WHERE type mismatch** now returns
> `PATRA_ERR_TYPE` instead of silently evaluating false, validated once per
> statement across all three exec paths. **Closes the 1.13.x repair arc.**
> **1061 tests / 8 fuzz green.**

- **Version**: 1.17.10 (read `VERSION` for the authoritative number)
- **Cyrius toolchain**: **6.8.8** (pinned in `cyrius.cyml [package].cyrius`; 6.5.19 → 6.5.27 at v1.13.1, → 6.5.29 at v1.13.9, → 6.5.33 at v1.13.10, → 6.5.36 at v1.13.11, → 6.6.0 at v1.13.12, → 6.6.2 at v1.14.2, → 6.6.4 at v1.14.3, → 6.6.6 at v1.15.0, → 6.6.9 at v1.15.1, → 6.6.18 at v1.15.2, → 6.7.5 at v1.16.0, → 6.7.10 at v1.16.1, → 6.7.18 at v1.17.0, → 6.7.21 at v1.17.3, → 6.8.0 at v1.17.4, → 6.8.2 at v1.17.7, → 6.8.5 at v1.17.8, → 6.8.6 at v1.17.9, → **6.8.8 at v1.17.10**; each source-change-free on its own — 1.16.6 under 6.7.18 passed 2,075 / 2,075, 8 / 8 fuzz, libro and vidya before any 1.17.0 change). `lib/` now holds the declared closure only — **36 files**, all in `cyrius.lock` (re-counted v1.17.10; 6.8.8 changed twelve of them, `cyrius deps --verify` 36 / 36; at v1.17.9 6.8.6 changed the seven syscall files; at v1.17.8 6.8.5 adds `overflow.cyr` and changed 27 of the other 35, `cyrius deps --verify` 36 / 36; 35 files at v1.17.7, where 6.8.2 adds `syscalls_riscv64_linux.cyr` and changed 23 of the other 34, `cyrius deps --verify` 35 / 35; 34 files at v1.17.4, where 6.8.0 adds `fatal.cyr` and changed 27 of the other 33, `cyrius deps --verify` 34 / 34; 33 files at v1.17.3, where 6.7.21 adds `alloc_scope.cyr` and changed 28 of the other 32, `cyrius deps --verify` 33 / 33; 32 files at v1.17.0, where 6.7.18 changed 23; 6.7.10 changed 19 at v1.16.1; `cyrius deps --locked` clean. At v1.15.0 `cyrius deps --relock` was needed to lock the two new leaves). The 6.5.29 bump reformatted `btree.cyr` / `table.cyr` / `where.cyr` — continuation-line indent only, `git diff -w` empty. **Neither the 6.5.33 nor the 6.5.36 nor the 6.6.0 bump reformatted anything**: all 12 `src/` files (and all 3 in `programs/`) pass `fmt --check` and `lint` unchanged at each, and `dist/patra.cyr` regenerates byte-identically apart from its version header. `lib/` re-synced with `lib sync --full` at v1.13.12: **108 → 109 `.cyr` files** (37 changed, 1 added — `hashseed.cyr`), the 109 inclusive of the 7-file `unicode/` subtree; `lib/` is gitignored, so this is a local snapshot refresh. ✅ **Version dispatch honours the pin** (re-verified v1.15.0): scratch manifests pinned to 6.6.0 / 6.6.2 / 6.6.6 each run their own compiler, with no drift warning, and `cyrius which` names the pinned `cycc`. The v1.13.12 finding that every driver ran the installed `cycc` no longer holds. ⚠ **But `cyrius build` re-syncs every declared stdlib leaf into `lib/` from the pinned toolchain before it compiles, even with `--no-deps`**, so an old `lib/` copied into a scratch tree is overwritten, and a pin bump can only be A/B'd as compiler + snapshot together.
  Progression: 6.1.15 (v1.11.0) → 6.2.1 (v1.11.1, stdlib
  pin sweep) → 6.2.19 (v1.11.3) → 6.2.21 (v1.11.5) → 6.2.22 (v1.12.0) →
  6.2.28 (v1.12.1) → 6.2.44 (v1.12.5, dep-refresh patch) → 6.3.5 (v1.12.7,
  first 6.3.x) → 6.4.64 (v1.12.11, first 6.4.x — latest released, verified
  published with tarball assets), each clearing the
  build-time pin-drift warning against the installed toolchain.
  The toolchain bumps are source-change-free; the v1.12.5 cut also finished the
  agnos port (WAL `sys_unlink` → `xunlink`) — build, tests, fuzz, benchmarks,
  libro/vidya integration, and the `src/lib.cyr` aarch64 **and agnos**
  cross-builds all green.
- **sakshi**: **no pin — it comes from the stdlib.** `[deps.sakshi]` was
  removed in **v1.13.0**; `sakshi` is declared in `[deps].stdlib` and tracks
  whatever the toolchain folds (**2.7.4** under 6.8.8; 2.7.3 from 6.8.2 to 6.8.6; 2.7.1 under 6.8.0 and 6.7.21; 2.5.10 under 6.7.18; 2.5.9 under 6.7.10; 2.5.7 under 6.7.5; 2.5.2 under 6.6.4–6.6.6; 2.4.12 under 6.6.0; 2.4.10 under 6.5.19). **patra now has ZERO
  `[deps.*]` blocks**, which is what "Zero deps. Pure Cyrius." should have meant
  all along.

  ⚠ **The old pin was not inert — it downgraded consumers.** It sat at 2.4.2
  while the snapshot shipped 2.4.10, and its comment claimed "cyrius does not
  resolve transitive deps". That is false: `cyrius deps` overlays a git dep's
  resolution **on top of** the `lib sync --full` snapshot, recursing through
  sibling manifests, on **every `cyrius build`**. Since patra is **itself folded
  into the stdlib**, this was a folded module forcing an eight-releases-stale
  sakshi onto anything that reached it — measured four levels up as
  `agnosai -> bote -> [deps.libro] -> [deps.patra] -> [deps.sakshi] 2.4.2`.
  agnosai carried a defensive counter-pin for several releases because of it.

  ⚠ **Do not re-add it**, and do not repeat the v1.12.11 reasoning that deferred
  a bump as "additive only, no consumer need" — for a folded module that test is
  wrong, because the pin *overrides* what consumers resolve.
- **Binary**: **158,160 bytes** DCE-on / **282,816 bytes** DCE-off, and in the optimized build 117,200 / 196,800
  (`programs/demo.cyr`, x86_64, measured at v1.17.10 under cyrius 6.8.8, all of the change the toolchain's). At v1.17.9
  under 6.8.6, 186,832 / 327,872 (the second needs `CYRIUS_DCE=0` there, where a build leaves dead code out by
  default), the same as at v1.17.8 under 6.8.5, all of the change the toolchain's: v1.17.7 built by
  6.8.5 is the same size. At v1.17.7 under cyrius 6.8.2, 186,736 / 319,552: +64 / +64 over v1.17.6, which 6.8.2 builds to
  the size 6.8.0 did, 186,672 / 319,488. That was v1.17.5's 186,672 / 319,480 and one word, and v1.17.5's
  was +4,128 / +4,128, one page, over v1.17.4's
  182,544 / 315,352 on the same pin. DCE-on, 1.17.3 built by 6.8.0 is the size of 1.17.4.
  At v1.17.3 under cyrius 6.7.21, 178,448 / 302,960, all of the change the toolchain's: 1.17.2
  built by 6.7.21 is the same size, built by 6.7.18 249,720 / 384,888. At v1.17.1 under cyrius 6.7.18, 249,720 / 384,888: +16,952 / +12,856 over v1.17.0's
  232,768 / 372,032. v1.17.0, step by step from 1.16.6 on 6.7.10
  (272,008 / 411,272, rebuilt at the v1.17.0 cut to confirm): the **6.7.18 toolchain −64,104 / −60,008** (1.16.6
  built by it: 207,904 / 351,264), the 1.17.0 code +24,864 / +20,768 — DCE-on its text crossed a 4 KB boundary and
  moved the RW segment out one page (`readelf -l`) — (named indexes, the ordered walk, the
  write-failure reordering, the seams). Before that: 272,008 / 411,272
  (measured at v1.16.2 under cyrius 6.7.10, and byte-identical at v1.16.3,
  whose change compiles only on Windows; +8,360 /
  +8,360 over v1.16.1's 247,128 / 386,392, the checks and the fault seams). At
  v1.16.1, step by step from 1.16.0 on 6.7.5 (247,600 / 382,768): the 6.7.10 toolchain −552 / −552,
  the 1.16.1 code +80 / +4,176 — DCE-off its 568 B of text crossed a 4 KB boundary
  and moved the RW segment out one page (`readelf -l`). At v1.16.0, step by
  step from 1.15.2 on 6.6.18 (242,600 / 365,480, measured at the v1.16.0 refresh): the
  6.7.5 toolchain +872 / +13,160, the 1.16.0 code +4,128 / +4,128. At v1.15.0 under
  6.6.6 it was **225,496 / 340,184**. Step by
  step from 1.14.3 on 6.6.4 (225,344 / 319,552): the 6.6.6 toolchain +136 /
  +4,232, declaring `chrono` + `random` +64 / +16,448 (their unused API, which DCE
  removes), the sweep −48 / −48. Prior anchor: 225,312 / 319,520 at v1.14.0 under
  6.6.0 (+12,504 DCE-on over v1.13.12, the cost of the P(-1) guards, the
  per-database WAL slot table and the fd→dbid registry).
  ⭐ **These two numbers stopped being equal at v1.13.12.** cyrius **6.5.72** made
  `CYRIUS_DCE=1` genuinely eliminate instead of NOP-padding: same tree, same
  compiler, **−90,112 B (−29.75 %)**, compiler note `92506 bytes of dead code
  eliminated` (the 2,394 B gap is section/page alignment, not unstripped code).
  CI and release build with `CYRIUS_DCE=1`, so the DCE-on figure (**249,720 B** at v1.17.1; 232,768 B at v1.17.0; 272,008 B at v1.16.2 — 255,488 B before the allocation sweep; 247,128 B at v1.16.1; 247,600 B at v1.16.0; 225,496 B at v1.15.0; 212,744 B at v1.13.12) is the shipped size;
  quote the DCE-off figure only when comparing against pre-1.13.12 rows, every
  one of which was a no-strip build. This **supersedes**
  [`../adr/0001-cyrius-5-5-dce-toolchain-limitation.md`](../adr/0001-cyrius-5-5-dce-toolchain-limitation.md).
  ⚠ Do **not** read v1.13.11's 306,952 → 212,744 as a DCE delta: it also spans
  cyrius 6.5.68's `DECODE_LEN` fix (~4,088 B off the default path), which matches
  the observed −4,096 B in the DCE-off figure. The stdlib snapshot refresh is
  **not** part of it — old and new snapshots build byte-for-byte the same sizes
  in both DCE modes, verified. The A/B above is the isolated figure.

  Historic (all DCE-inert, so directly comparable to the 302,856 column):
  **302,744 bytes** at
  v1.13.8 under 6.5.27. The 1.13.x repair arc added **+12,368** over v1.13.1's
  290,376 — bounds checks, type validation, the tx-aware lock helpers, the
  growable WAL dedup list, and the database-identity binding. Prior: 290,392 at
  v1.13.7; 273,752 at
  v1.12.7 under 6.3.5; +512 over v1.12.6's 281,728 — the wider db handle
  struct (64 → 88 B for the per-handle `DB_LP_*` tail-page cache) + gen-gate
  logic. Prior: 281,728 at v1.12.6 (+2,000 over v1.12.5's 279,728 — the
  `patra_insert_row_or_ignore` probe + public fn + INT-probe tombstone filter).
  (v1.12.5 was +272 over
  v1.12.1's 279,456 under 6.2.28 — codegen drift across the 6.2.28 → 6.2.44
  span plus the `xunlink` inline; the larger +35,728 jump was the earlier
  6.2.22 → 6.2.28 span at v1.12.1, zero patra source changed.) Under 6.4.64 /
  6.5.27, `CYRIUS_DCE=1` and non-DCE builds were **size-identical** — DCE
  NOP-filled (`0x90`) the unreachable-fn bytes in place without removing them.
  That held from 5.5.x through 6.5.71 and **no longer does**; see the DCE
  paragraph above.
  ✅ **Every cross-build is warning-free under 6.8.8** (v1.17.10: the five test files and the demo for aarch64, riscv64, Windows and both Mach-O targets, the demo for agnos, each with `CYRIUS_RELEASE=1` too: for aarch64, riscv64, Windows and arm64 macOS that gives the plain build, byte for byte) **and under 6.8.6** (v1.17.9: the same as at v1.17.8) **and under 6.8.5** (v1.17.8: the five test files for aarch64, riscv64, Windows and both Mach-O targets, the demo for all but the last two and for agnos) **and under 6.8.2** (v1.17.7: the five test files and the demo for aarch64, riscv64, Windows and both Mach-O targets, `--agnos` of the demo) **and under 6.8.0** (v1.17.6, v1.17.5 and v1.17.4: the same targets, since v1.17.5 both Mach-O ones of every harness too) **and under 6.7.21** (v1.17.3: `--aarch64` and `--win` of the suite, the uninit test,
  8 fuzz and 3 programs, `--agnos` of the demo) **and under 6.7.18** (re-measured v1.17.0, and v1.17.1 with the suite built too: `--aarch64`, `--agnos`, `--win` of
  `programs/demo.cyr` with no warning, both Mach-O targets of `src/lib.cyr` compiling). Under 6.7.10 (re-measured v1.16.1):
  `--aarch64` (the suite, the uninit test, 8 fuzz, 3 programs, all run green), `--agnos`, both
  Mach-O targets and `--win` (zero unrouted-syscall warnings, where 6.6.6 had 5
  stdlib-sourced ones). Earlier: both cross-builds of `src/lib.cyr` warning-free again under 6.6.6
  (re-measured v1.15.0). The two warnings v1.13.12 found under 6.6.0 were fixed
  upstream without a filing: `--aarch64`'s false-positive `lib/io.cyr:442:31:
  raw syscall 32 is x86_64 dup` at 6.6.4, and `--agnos`'s undefined
  `_agnos_getenv` only at 6.6.6. 1.14.3 on 6.6.4 still emitted the agnos one. Under
  6.6.6 the Windows build carried 5 unrouted-syscall warnings, all reproduced by a
  stdlib-only build (patra's own count went 13 → 0 at v1.15.0), and both Mach-O
  targets carried stdlib-sourced "not routed" warnings; under 6.7.10 none remain.
  **CI cross-builds only the agnos demo** (v1.17.3).
- **Status**: **v1.17.10 — cyrius `6.8.6` → `6.8.8`; the optimized build tested and measured.** Before it:
  **v1.17.9 — cyrius `6.8.5` → `6.8.6`.** Before it:
  **v1.17.8 — `ORDER BY … LIMIT` starts its index walk at the `WHERE`'s bound; cyrius `6.8.2` → `6.8.5`.** Before it:
  **v1.17.7 — `patra_init` refuses without the thread-local slots it needs; cyrius `6.8.0` → `6.8.2`.** Before it:
  **v1.17.6 — nothing patra keeps is on `alloc()`'s heap, so a program may reset it.** Before it:
  **v1.17.5 — an index never holds fewer entries than rows; the free list closes no cycle and survives one; writers wait for a file without the statement mutex; a killed writer reaches other processes' page caches.** Before it:
  **v1.17.4 — `patra_thread_release()`; cyrius `6.7.21` → `6.8.0`.** Before it:
  **v1.17.3 — on agnos, a flush of an fd that is no file is no failure; cyrius `6.7.18` → `6.7.21`.** Before it:
  **v1.17.2 — `jsonl_read` asks for at most 1 GiB per read.** Before it:
  **v1.17.1 — a P(-1) audit: trailing tokens refused; a rolled-back INSERT's page forgotten; WAL removal checked; ALTER whole or not at all; every page read checked; autocommit writes ordered so that a kill leaves every row findable; data pages and B-tree nodes name their owner; `UPDATE` / `DELETE` / aggregates through the indexes; word-at-a-time page clears and copies.** Before it:
  **v1.17.0 — named indexes (`CREATE INDEX name ON t (col)`, up to 7 beside the primary; file version 2) and an ordered index walk for `ORDER BY … LIMIT`; no write statement reports success over a failed page write, and the writes that left damage are reordered; a failed before-image read is refused; new files `0600`, WAL mode follows the database, descriptors close-on-exec; the WAL path freed; an over-length STR literal refused; cyrius `6.7.10` → `6.7.18`.** Before it:
  **v1.16.6 — `patra_insert_row` (and its OR IGNORE twin) refuses a negative BYTES / TEXT length with `PATRA_ERR_PARAM`, writing nothing, `patra_bind_text` refuses a negative length with `PATRA_ERR_PARAM`, storing nothing, and a stored negative length reads as length -1, `PATRA_ERR_PAGE`.** Before it:
  **v1.16.5 — every harness's scratch paths go through `tests/scratch_path.cyr` (CI-gated) and the macOS sync row through the seam: the suites read 0 failures on ecb, ach and cass; `fuzz_bytes` reaches the chain, and a malformed BYTES / TEXT chain or ref reads as `PATRA_ERR_PAGE` (was an empty value, or for a chain looping back the wrong bytes, `PATRA_OK`); a ref longer than the file answers length -1.** Before it:
  **v1.16.4 — the suite's fixtures are per-target (scratch paths, `NUL`): 1,565 / 1,565 on Windows hardware with a cyrius 6.7.14 build.** Before it:
  **v1.16.3 — a contended lock on Windows (cyrius ≥ 6.7.12's `LockFileEx`, -11) is read as contended; first run on Windows hardware.** Before it:
  **v1.16.2 — failed syncs, refused writes and refused allocations reported (commit rolls back; sticky `DB_SYNC_ERR`); headers verified per statement after recovery; three row-loss paths closed; the 0 handle refused.** Before it:
  **v1.16.1 — `patra_open` / `patra_cache_enable(1)` refuse before `patra_init`, which now fails closed (new `patra_initialized()`); `PATRA_ERR_EXISTS` before the table and column caps; `tbl_find` bounded to 63 slots; cyrius `6.7.5` → `6.7.10`.** Before it:
  **v1.16.0 — WAL recovery before every statement; five silent wrong answers become errors; cyrius `6.6.18` → `6.7.5`.** Before it:
  **v1.15.2 — cyrius `6.6.9` → `6.6.18` + `dist/` regenerated (requires block, option-2 sidecar).** Before it:
  **v1.15.1 — the CSPRNG-failure fallback's resolution + cyrius `6.6.6` → `6.6.9`.** Before it:
  **v1.15.0 — raw-syscall sweep + cyrius `6.6.4` → `6.6.6`.** Every
  kernel touch goes through a stdlib wrapper, CI-gated; three platform defects
  fixed on the way (two macOS, one Windows); the suite runs on aarch64 under
  qemu for the first time. The pin is the latest released cyrius. Before it:
  **v1.14.3** — the WAL's `O_NOFOLLOW` followed symlinks on aarch64 (a private
  x86-valued `enum OpenFlag`); **v1.14.2** — toolchain-only; **v1.14.1** —
  `_tbl_open`, the table-open prologue that reports failure; **v1.14.0** — the
  P(-1) sweep, 23 defects; **v1.13.12** — toolchain-pin patch (cyrius `6.5.36` →
  `6.6.0`), `CYRIUS_DCE=1` genuinely eliminates, supersedes ADR-0001. Recent prior cuts: **v1.13.11** —
  the page-cache pool is built under `_pc_mtx` before the cache is armed
  (`_pc_alloc` published `_pc_keys`, the global its own guard tests, first);
  **v1.13.10** — `patra_init` stops clobbering the host's process-global sakshi
  log level; **v1.13.9** — `ORDER BY` merge-sort (**65×** at 2,000 scrambled
  rows) + `DELETE` returns emptied data pages to the free list (**37×** less
  file growth on a churned table); **v1.13.8** — a WAL is now bound to its
  database (WAL format v3 → v4), closing the 1.13.x repair arc; **v1.12.10** —
  SQL `''` escaping + `patra_quote_str` (argonaut/libro P1: a `'` in a
  consumer-built INSERT/WHERE value no longer drops the row); **v1.12.8** —
  TEXT/BYTES result readback materialized inside the query's flock window, so
  result sets are true snapshots (yeo-cy-test). Standing capability
  since **v1.12.0 — concurrent readers (P2)**: `SELECT`s run
  in parallel instead of serializing on the statement mutex — **~3.6×** read
  throughput on a 4-thread scan (`read_scan_4t` 514 → 143 µs/scan). Model is
  **connection-per-thread**: each worker opens its own handle, and the per-fd
  `flock` (shared readers / exclusive writers) arbitrates across handles +
  processes; writers stay single-writer. Made safe by per-thread TLS parse
  scratch + page slab (`lib/thread_local.cyr`, slots 0–4), a process-global
  allocator mutex `_pt_alloc_mtx` around the non-thread-safe freelist, and
  dropping `_patra_lock` from the query path only. A shared in-process page
  cache (`src/pcache.cyr`) also shipped but is **OFF by default**
  (`patra_cache_enable`): it is redundant with the OS page cache and its global
  lock re-serializes readers, so it regresses warm workloads (~3× slower on
  tmpfs) — useful only for cold/slow-disk read-heavy work. `HDR_COMMITGEN`
  (reserved header byte 32, no format break) is the cache's cross-handle/process
  generation gate. The old shared-single-handle model still works. (The item
  deferred at v1.12.0 — eager BYTES/TEXT result materialization — **shipped in
  v1.12.8**: `_rs_materialize` snapshots every TEXT/BYTES cell under the query's
  flock, closing the lazy-read TOCTOU.) See
  [`../adr/0002-connection-per-thread-concurrency.md`](../adr/0002-connection-per-thread-concurrency.md)
  + [`../adr/0003-opt-in-page-cache.md`](../adr/0003-opt-in-page-cache.md).
- **Thread-safety contract**: `SELECT` (`patra_query` / `patra_query_prepared`)
  is lock-free and runs concurrently — use one handle per reader thread for
  parallelism (⚠ **1.14.0: a shared handle is NOT safe** — since v1.12.0 the read
  path is lock-free, so concurrent SELECTs on one handle race the
  per-handle header/fd-offset). Auto-commit writes are serialized + safe across
  threads. Explicit `patra_begin … patra_commit` spans are **not** internally
  serialized — keep transactions single-threaded or serialize the span. Result-set
  accessors touch caller-owned memory only — since v1.12.8 `patra_result_read_bytes`
  / `read_text` are pure memcpys from an owned heap snapshot taken while the
  query's shared flock was held (`_rs_materialize`), so result sets are true
  snapshots, safe against any later writer (the former lazy chain-walk staleness
  exception is gone).
- **Primary target**: Linux x86_64, the only target CI builds or runs.
  **aarch64**: since v1.15.0 every harness builds warning-free and passes under
  `qemu-aarch64` (1645/1645, 18/18, 8/8, 3/3 at v1.16.3), checked by hand; at
  v1.16.5 under `qemu-aarch64` and on real hardware (pi): 1752/1752, 18/18, 8/8, 3/3;
  at v1.16.6 under `qemu-aarch64` (the pin): 2075/2075, 18/18; at v1.17.0 under `qemu-aarch64` (the 6.7.18 pin): 2224/2224, 24/24, 8/8, 3/3; at v1.17.1 likewise 2497/2497, 24/24, 8/8; at v1.17.3 (the 6.7.21 pin) 2502/2502, 24/24, 8/8, 3/3; at v1.17.4 (the 6.8.0 pin) 2534/2534, 24/24, 8/8, 3/3; at v1.17.5 (the same pin) 2739/2739, 24/24, 9/9, 3/3, there and on pi; at v1.17.6 (the same pin) the same there, `patra_reset` 40/40 too, and on pi 2739/2739, 40/40, 24/24;
  at v1.17.7 (the 6.8.2 pin) the five test files there and on pi, `patra_slots` 8/8 the new one. **riscv64**: the same
  five on real hardware (rv) at v1.17.7, 2739/2739. Both at v1.17.8 (the 6.8.5 pin), under qemu and on pi and rv: the five
  test files, 2787/2787; under qemu also 9/9 fuzz and 3/3 programs. At v1.17.9 (the 6.8.6 pin) and
  v1.17.10 (the 6.8.8 pin) the same under qemu, not on hardware.
  **agnos** cross-builds (in CI since v1.17.3), but is not run; patra's own agnos arms run in CI compiled for Linux
  (`tests/agnos_flush.cyr`, v1.17.3). **macOS (both Mach-O)** cross-builds; the
  suite ran on ecb and ach at v1.16.4 (1,566 / 1,567, one fixture row) and at
  v1.16.5 (1,675 / 1,675, every other harness passing), built by cyrius lane
  trees, and at v1.17.5 and v1.17.6, built by the 6.8.0 pin (2,417 / 2,417, every other harness passing), and at v1.17.7, by 6.8.2, the five test files, and at v1.17.8, by 6.8.5, the same five (2,465 / 2,465). **Windows PE**
  cross-builds, and at v1.16.3 the suite ran on Windows hardware (cass) for the
  first time, built by cyrius 6.7.12 (1,556 / 1,565; the nine failures are
  pre-existing and recorded); at v1.16.4, built by the cyrius 6.7.14 release
  tree, 1,565 / 1,565; at v1.17.3, built by the 6.7.21 pin, 2,334 / 2,334, 24 / 24, 8 / 8 fuzz and 3 / 3 programs (v1.17.4 ran under wine only: 2,366 / 2,366; v1.17.5 under wine and on cass: 2,408 / 2,408, 24 / 24, 9 / 9, 3 / 3; v1.17.6 on cass: the same; v1.17.7 there: 2,408 / 2,408, the other four test files, `patra_slots` 136 / 136; v1.17.8 there: 2,456 / 2,456 and the same four); at v1.16.5 1,672 / 1,672, and every other harness passes there too, `fuzz_bytes`
  included once it stopped writing past the end of its file (CHANGELOG [1.16.5]). Built by a cyrius before 6.7.12 (the pin was 6.7.10 until v1.17.0; it is 6.8.8)
  Windows has no `flock`: single-process, no WAL replay. From 6.7.12 `xflock` is
  `LockFileEx`, recovery runs under it, and since v1.16.3 a contended open is
  recognised — but a same-mode re-lock lets another handle in mid-transaction
  (a cyrius defect, below). It flushes, and enforces `O_NOFOLLOW`, since cyrius 6.6.9. On agnos before 1.57.7
  contended `flock` did not wait (patra's filing, resolved in agnos). Per-target guarantees:
  [`roadmap.md` *Platforms*](roadmap.md#platforms--what-patra-guarantees-where).

## Source layout

12 modules, **11,627 lines** total in `src/` (re-measured with `wc -l src/*.cyr`
at v1.17.10; 11,626 at v1.17.9 and v1.17.8; 11,591 at v1.17.7; 11,574 at v1.17.6; 11,484 at v1.17.5; 11,171 at v1.17.4; 11,118 at v1.17.1; 11,148 at v1.17.0; 9,967 at v1.16.3; 9,952 at v1.16.2; 8,476 at v1.16.1; 8,394 at v1.16.0; 8,095 at v1.15.0). The v1.14.0 anchor of 8,080 was not re-measured by 1.14.1–1.14.3:
the tree stood at 8,111 at v1.14.3, and the sweep removed 16 lines net.

| File | Lines | Responsibility |
|------|------:|----------------|
| `src/lib.cyr` | 4340 | **v1.17.8: the ordered walk goes through a range (`OW_LO`, `OW_HI`), from its near end to its far one; `_ord_plan` takes it from `_idx_range`; a tombstone past the last row wanted ends it** — **v1.17.7: `patra_init` claims the thread-local slots first and refuses without them; `patra_thread_release` asks `_patra_tls_set`** — **v1.17.6: `patra_init` names the locks (`_patra_locks_init`), takes one kept block, and keeps the TLS block it has (`_patra_tls_kept`)** — **v1.17.5: `_stmt_flock` / `_db_locked_ex` (the file lock is waited for without the statement mutex; `DB_MTX`); `_dml_plan` checks the rows; `_ow_tie` (the ordered walk asks each key for repeats); `patra_prepare` takes no lock; a result set ends its names** — **v1.17.4: `patra_thread_release`** — **v1.17.1: one `_row_insert` behind INSERT and `patra_insert_row`; one `_alter_rebuild` behind both ALTERs (build beside, switch with one header write); `_dml_plan` / `_ref_sort` drive UPDATE and DELETE by index; the query function split into `_query_rows` / `_query_agg` / `_query_scan` / `_query_fill_refs`; `_plan_stale` / `_refs_dup` (an index out of step with its rows is scanned around); `_autoinc_next` from the index; `patra_prepare` refuses over 32 placeholders; DROP TABLE leaves the directory first** — public API + includes (entry point); **v1.17.0: `CREATE INDEX name` (named slots, header version 2); INSERT / insert_row maintain the named indexes and take back on a refusal; ALTER ADD / DROP COLUMN write the new root and schema before freeing anything and rebuild the named indexes; `_idx_plan` over every slot (`_idx_range`); the ordered index walk `_ord_plan` / `_ow_walk`; `_stmt_tx_mark` / `_stmt_tx_check` report a failed page write; `_db_hdr_commit_moved`; the WAL path `_pt_alloc`'d and freed; `patra_insert_row` refuses an over-length STR before its probe**; **v1.16.3: `patra_open`'s and `_pt_recover_held`'s Windows comments**; **v1.16.2 (allocation sweep): every query-path, statement-entry, CREATE, AUTOINCREMENT, CREATE INDEX and `patra_open` allocation checked; a refused sort or result copy fails the query; `_stmt_tx_mark` / `_stmt_tx_check` mark a transaction whose statement failed after writing; INSERT takes back a row its index refused; CREATE INDEX builds before freeing the old index; ALTER indexes only stored rows and drops an index it cannot finish; `patra_init` reserves the failure-path pages. v1.16.2: statement entry acts on `_pc_refresh`'s status after recovery; `patra_commit` rolls back a marked or undurable transaction; `DB_SYNC_ERR`; ALTER allocates its roots first and counts the chain; the scan recounts on overflow; 0-handle guards and bounds-checked `patra_result_*`; `_db_assign_id`**; **v1.16.1: `_patra_inited` / `patra_initialized()`, set last by `patra_init` (which now returns `PATRA_ERR_IO` and leaves it 0 on a refused allocation) and tested first by `patra_open`; `ADD COLUMN` tests the name before the column cap**; **v1.16.0: every statement enters through `_db_lock_ex` / `_db_lock_sh` (lock, replay an orphaned WAL, re-read the header), `_pt_recover_held` shared with `patra_open`; `_pr_limit`, `_ob_validate`**; **v1.12.8: `_rs_materialize` — TEXT/BYTES result cells snapshotted to owned heap buffers under the query's flock (result sets are true snapshots; `read_text`/`read_bytes` become pure memcpys, freed by `patra_result_free`)**; v1.12.10: `_sql_has_dq` copy-before-tokenize + `patra_quote_str`; **v1.12.7: per-handle tail-page cache `DB_LP_IDX`/`DB_LP_PAGE`/`DB_LP_GEN` (handle 64 → 88 B), init in `patra_open`, gen carry-forward in `_db_hdr_commit`, reset in `_exec_delete`/`_exec_drop`/alter; `tbl_insert` call sites pass `db + DB_LP_IDX`**; `patra_insert_row` / `patra_insert_row_or_ignore` (v1.12.6, probe-before-chain `OR IGNORE` via `_patra_insert_row_impl`'s `or_ignore` flag; INT probe filters `-1` tombstones, shared with the SQL `OR IGNORE` fix) / `result_read_bytes`; prepared statements (`patra_prepare` / `_exec_prepared` / `_query_prepared` / `_finalize`); column-list INSERT bind (v1.10.0); AUTOINCREMENT + `_max_int_col` (v1.10.1); TEXT insert/update/read (v1.10.2); bind params (v1.10.3); process-global mutex `_patra_mtx` (v1.11.0; stdlib `mutex_*` v1.11.4); write-readback `patra_last_insert_id` / `patra_rows_affected` (v1.11.3); atomic `patra_insert_returning` / `patra_exec_returning` (v1.11.5); **P2 (v1.12.0): `thread_local_init` + `_pt_alloc_mtx` in `patra_init`, read-path lock drop in `patra_query`/`_query_prepared`, `_pc_refresh` (header re-read + gen gate) on every locked op, `_db_hdr_commit`/`patra_commit` gen-bump + `_pc_set_gen`** |
| `src/sql.cyr` | 1212 | **v1.17.4: `_sql_release`** — **v1.17.1: `_stmt_end`: anything after a statement is a syntax error; keywords matched by length** — **v1.17.0: `CREATE INDEX name ON t (col)`** — **v1.16.2: `CREATE TABLE t ()` is a syntax error; `_sql_ensure` reports a refused parse scratch (lexer error 2)** — **v1.16.0: `PR_HAS_LIMIT`; `_ident_fits` refuses a defined name over 31 bytes** — tokenizer + recursive-descent parser — **v1.12.10: standard `''` escaping in string literals (in-place collapse, zero-copy when no `''`)** — CREATE / INSERT / SELECT / UPDATE / DELETE / CREATE INDEX / ALTER / VACUUM; INSERT OR IGNORE; column-list INSERT (v1.10.0); AUTOINCREMENT (v1.10.1); TEXT type (v1.10.2); `?` bind placeholders (v1.10.3); aggregates; column-list projection; BYTES / BLOB keyword; **P2 (v1.12.0): per-thread TLS parse scratch — `_stoks`/`_spr`/`_sntoks` accessors + `_sql_ensure`** |
| `src/btree.cyr` | 824 | **v1.17.5: an entry goes in whether or not an equal one is there, and one of equal ones comes out** — **v1.17.1: `_bt_load` checks type, key count and owner on every node read; a split writes both halves to new pages and switches with one write, so the root page never moves; no duplicate (key, ref)** — **v1.17.0: `SchXidx` (the named-index table on the schema page); every page write checked (`_bt_err`); both splits write the new right half before truncating the old node** — **v1.16.2: `btree_create` checks its buffer and its write; a split reserves its buffers and pages before its first write (`_bt_reserve`), held with the descent path in a per-call `BtSplitCtx` on `btree_insert`'s stack (was process globals); `_bt_err` is per thread (`_bt_err_get` / `_set`); `_bt_mut_walk` falls back to one reserved page per level (`_bt_spare`)** — **v1.14.0: separators are placed by the page number of the child that split (`_bt_child_pos`), not by key — a tie with the parent's separator orphaned a whole subtree; `btree_search_t` reports truncation; the read walk has a node budget.** B+ tree order-64; insert / split / search / range / lazy delete / compaction / whole-tree free; schema index + autoinc markers (`SCH_IDX_*`, `SCH_AUTOINC_COL`) |
| `src/table.cyr` | 1402 | **v1.17.5: a refused INSERT / UPDATE takes back only the entries it made** — **v1.17.1: one checked chain walk (`_dp_walk` / `_dp_step`); pages stamped with their table (`_dp_stamp` / `_dp_owned`); index entries in before the row, out after the page write; UPDATE / DELETE over a list of refs; `tbl_scan`, `tbl_drop`, `tbl_unappend` removed** — **v1.17.0: index slots (`_ix_*`: the primary and the named indexes), `_ix_build`; `tbl_insert` checks its writes and writes a new tail page before linking it; `tbl_create` gives its pages back on a failed write; UPDATE (every slot) and DELETE free a row's old chains only after the page write; DELETE relinks before freeing an emptied page** — **v1.16.2: `tbl_chain_rows`; `tbl_scan_where` reports overflow; `tbl_create` refuses no columns and duplicate names; the row count stops at 0; `tbl_unappend` (INSERT's undo when the index refuses the row); UPDATE writes new TEXT first and inserts the new index entry before removing the old, restoring the row on a refusal; the last inserted ref and rows-affected count per thread.** **v1.16.1: `tbl_create` tests the name before the table cap; `tbl_find` scans at most `MAX_TABLES` slots** — table create / insert / scan / update / delete + index maintenance + BYTES/TEXT chain cleanup (`_col_is_chain`); TEXT UPDATE rewrite; `_tbl_rows_affected` matched-count handshake (v1.11.3); **v1.12.7: `tbl_insert` takes the handle's 3-word tail-page cache `lpc` + gen-gates on `HDR_COMMITGEN` (was process-global `_tbl_lp_*`)** |
| `src/wal.cyr` | 961 | **v1.17.1: added pages not logged; records at explicit offsets; a WAL that cannot be removed is emptied or the commit fails (`_wal_retire`); one that is there but cannot be opened fails the statement; the logged-page list is a hash set** — **v1.17.0: a failed before-image read refused (`_pt_read`); the WAL created 0600 and given its database's mode (`_pt_match_mode`); close-on-exec opens** — write-ahead logging — page before-images, crash recovery, salted records; **v1.16.2: `WS_WRITES`, `wal_writes` / `wal_mark_failed` (a statement that fails after writing marks the transaction); slots claimed by CAS and released last; `_wal_find` returns at the first match; every `wal_log_page` failure marks the transaction; `wal_commit` keeps the WAL on a failed sync; a WAL that cannot be read is kept, one that is not a regular file refused; `O_NONBLOCK` opens**; **v1.16.0: `wal_exists`; `wal_recover` returns `WAL_RECOVER_NONE` / `_DONE` / `_REFUSED`, and fails closed on a refused scratch allocation**; **v1.15.0: salts and database ids from `random_bytes`, the time fallback from `clock_epoch_secs` — one code path each, no per-target arms**; **v1.14.0: per-database WAL state (`WalSlot` table keyed by the database fd, replacing nine process-globals — see [ADR-0004](../adr/0004-per-database-wal-and-cache-identity.md)), `O_NOFOLLOW` on both opens, checked restore writes that KEEP the WAL on failure, `_pt_sync_dir` after create and every unlink** |
| `src/file.cyr` | 984 | **v1.17.6: `_pt_keep`; the allocator's mutex a word of data; `TLS_MINE`** — **v1.17.5: an fd with no position has nothing to sync; `TLS_FREED`, `TLS_GENOUT`, `TLS_HELD`** — **v1.17.4: `_pg_slab_release`; the slab's array from `_pt_alloc`** — **v1.17.3: the agnos flush asks the fd's kind on a -1** — **v1.17.1: `_pt_zero` / `_pt_copy` (8 bytes at a time); `_pt_flock` resumes after a signal; the create race; `DP_OWNER`; the page-read seam and the short / killing write seam** — **v1.17.0: `_pt_cloexec`, `_pt_match_mode`, the database created 0600; the read / write seams (`_pt_read` / `_pt_write`); `TLS_WFAIL`; `PATRA_VER_XIDX` accepted by `patra_hdr_verify`** — **v1.16.3: `_pt_flock_contended` reads -11 as contended on Windows (cyrius ≥ 6.7.12's `LockFileEx`)** — **v1.16.2: `patra_hdr_write` checks its sync; the `_pt_sync_fail_*` / `_pt_alloc_fail_*` test seams (architecture note 004, incl. `_hits` and `_pages`); `_pt_flock_contended`, `_pt_sync_nothing_to_sync`; the reserved failure-path pages `_pt_spare_free` / `_pt_spare_scratch`, CAS-claimed (architecture note 005); `pg_free` without a slab stack; `_pt_file_create` removes a file it could not finish** — `.patra` format, header (incl. `HDR_COMMITGEN`, v1.12.0), flock helpers (`patra_lock_sh`/`ex`/`unlock`), constants; **v1.15.0: `_pt_fdatasync` (the one per-target sync choice), `xlseek` / `xflock`, no private `SYS_*` / `O_*` / `LOCK_*`, symbolic open flags**; 4 KB page-slab allocator (`pg_alloc` / `pg_free`, v1.8.2; **per-thread TLS slab v1.12.0**); **P2 (v1.12.0): `_pt_alloc`/`_pt_free` allocator mutex around the non-thread-safe freelist** |
| `src/jsonl.cyr` | 485 | **v1.17.2: at most 1 GiB per read (`_pt_rw_chunk`)** — **v1.17.1: keys found only where a key is, at the top level; escaped quotes; i64 bounds; a torn last line is closed before an append** — **v1.17.0: `jsonl_open` close-on-exec** — **v1.16.2: `jsonl_append` checks its writes and sync; `jsonl_read` / `jsonl_count` check their allocations (0 / -1)** — JSON Lines I/O, JSON builder, field extraction, escaping; `patra_json_build` (renamed from `json_build` in v1.9.0) |
| `src/pcache.cyr` | 485 | **v1.17.6: the registry and the pool one kept block each, taken with the mutex held; the mutex a word of data** — **v1.17.1: a generation per database; a copy under the same id shares no pages** — **v1.16.1: `patra_cache_enable(1)` refuses before `patra_init` (`PATRA_ERR_IO`).** **v1.16.0: `_pc_alloc` / `_pc_reg_init` check their allocations; `patra_cache_enable` returns `PATRA_ERR_IO`.** **v1.14.0: slots keyed on `(HDR_DBID, page)` via the `pc_register` fd→dbid registry — page-number-only keying let two databases in one process serve each other's pages ([ADR-0004](../adr/0004-per-database-wal-and-cache-identity.md)).** **P2 (v1.12.0): opt-in shared page cache.** 1024-slot open-addressed cache keyed by page#, single global mutex, copy-out under lock, Variant I invalidate-on-write, `HDR_COMMITGEN` gen gate. `_pc_get`/`_pc_put`/`_pc_evict`/`_pc_check`/`_pc_set_gen`/`_pc_flush`; public `patra_cache_enable` / `patra_cache_enabled` (**default OFF** — lazy 4 MB pool on first enable) |
| `src/where.cyr` | 237 | **v1.17.5: slots read to their end (`_slot_len`)** — **v1.17.1: columns resolved once per statement (`_where_bind`); short-circuit evaluation; a STR literal holding a NUL refused** — **v1.17.0: an over-length STR literal (not LIKE) is `PATRA_ERR_ROWSZ`** — WHERE evaluation — 7 operators (incl LIKE), AND / OR; BYTES/TEXT columns never match |
| `src/bytes.cyr` | 191 | **v1.17.5: a chain that comes back on itself is malformed** — **v1.17.1: read and free check every page read** — **v1.16.2: a refused chain write gives its pages back (`_bytes_unwind`); frees use the reserved scratch page** — variable-length chain storage (BYTES + TEXT) — write / read / free across PAGE_BYTES pages (BY_DATA_MAX = 4072) |
| `src/row.cyr` | 159 | **v1.17.5: `_slot_len`** — **v1.17.1: `_str_has_nul`; word-at-a-time copies** — row encoding: i64, 256-byte strings, 16-byte (page, len) chain refs; `_col_is_chain` (BYTES/TEXT); word-at-a-time `_memeq256` for INSERT OR IGNORE STR (v1.8.2) |
| `src/page.cyr` | 347 | **v1.17.5: `page_free_buf` links to a free page only; `_held_*` (a list that is a cycle); `_pt_gen_out` (the generation before the first page); `_file_pages`** — **v1.17.1: a short read is `PATRA_ERR_PAGE`, a failed one `PATRA_ERR_IO`; the page count reaches the file before a new page is used; `page_alloc` checks the free-list link it takes** — **v1.17.0: `page_write` records the statement's first failure (`_pt_wfail_*`) and writes through `_pt_write`** — **v1.16.2: `page_alloc` checks its buffers and refuses a free-list head that is not a free page; `page_free` falls back to a reserved page (`page_free_buf`)** — 4 KB page alloc / read / write / free list + WAL integration |

**Include order matters**: `file → pcache → wal → page → row → bytes → sql → where → btree → table → jsonl`. (`pcache` after `file` for PAGE_SIZE/HDR_*, before `page` which calls into it.)

## Tests / Fuzz / Bench

- **Unit**: `tests/tcyr/patra.tcyr` — **2787 / 2787** assertions pass under
  cyrius 6.8.8, plain and, since v1.17.10 a CI step of its own, in the optimized build (v1.17.8: +48, two new groups — `test_ordered_walk_starts_at_the_bound`, which counts pages, and
  `test_ordered_walk_from_a_bound_matches_a_scan`, against a twin table with no index; 2739 from v1.17.5 to v1.17.7; v1.17.5: +205, eight new groups — `test_index_never_holds_too_few`, `test_dml_checks_the_rows_it_plans_on`,
  `test_ordered_walk_meets_equal_entries`, `test_freed_page_follows_a_free_one`, `test_waiting_writer_holds_nobody_up`,
  `test_pcache_sees_a_killed_writer`, `test_crafted_length_is_bounded_by_the_file`, `test_slot_without_a_nul` — and a
  pipe's rows in `test_failed_sync_reported`; 2534 at v1.17.4: +32, what a thread keeps; 2502 at v1.17.3; plus 16 / 16 in `tests/agnos_flush.cyr`, patra's agnos arms compiled for Linux from a
  staged copy of `src/`, its own CI step since v1.17.3; 6 / 6 in `tests/tcyr/patra_raw_include.tcyr`, which CI runs from a
  manifest-less staging dir, and 18 / 18 in `tests/tcyr/patra_uninit.tcyr`, a process that never calls
  `patra_init`, its own CI step since v1.16.1 — 24 / 24 since v1.17.0, which calls the six write entry points on a 0 handle — and 41 / 41 in `tests/tcyr/patra_reset.tcyr`, a process a row that takes back `alloc()`'s heap between two calls of patra, its own CI step since v1.17.6 — and 8 / 8 in `tests/tcyr/patra_slots.tcyr`, a process a row that leaves patra 0, 1, 5, 12, 13 or 14 thread-local slots, its own CI step since v1.17.7), and 2787 / 2787 on aarch64 under `qemu-aarch64` and on pi, and on riscv64 under `qemu-riscv64` and on rv (by hand, v1.17.8; under both emulators again at v1.17.9 and v1.17.10; 2739 / 2739 on aarch64 at v1.17.7, on riscv64, rv, too; v1.17.6 and v1.17.5; 2534 / 2534 at v1.17.4; 2497 / 2497 at v1.17.1;
  2224 / 2224 at v1.17.0; 2075 / 2075 at v1.16.6; 1752 / 1752 there and on pi at v1.16.5).
  At v1.17.8, on cass 2,456 / 2,456, `patra_slots` 136 / 136, `patra_reset` 402 / 402, `patra_uninit` 24 / 24; on ecb and ach 2,465 / 2,465, 8 / 8, 41 / 41, 24 / 24. At v1.17.7, on cass 2,408 / 2,408, `patra_slots` 136 / 136, `patra_reset` 402 / 402, `patra_uninit` 24 / 24; on ecb and ach 2,417 / 2,417, 8 / 8, 41 / 41, 24 / 24. At v1.17.6, on cass 2,408 / 2,408, `patra_reset` 402 / 402 (every row in one process there), `patra_uninit` 24 / 24; on ecb and ach 2,417 / 2,417, 41 / 41, 24 / 24. The Windows build under wine and on cass (v1.17.5): 2,408 / 2,408, `patra_uninit` 24 / 24; macOS on ecb and ach (v1.17.5): 2,417 / 2,417, 24 / 24; under wine (v1.17.4): 2,366 / 2,366, `patra_uninit` 24 / 24; under wine and on cass (v1.17.3): 2,334 / 2,334, `patra_uninit` 24 / 24; under wine (v1.17.1): 2,329 / 2,329, `patra_uninit` 24 / 24 (the Linux-only rows compile out; 2,108 / 2,108 at v1.17.0).
  On Windows (cass, built by cyrius 6.7.12, v1.16.3) 1,556 / 1,565: nine pre-existing failures, recorded in
  CHANGELOG [1.16.3]; at v1.16.4, built by the cyrius 6.7.14 release tree, 1,565 / 1,565 (one row skipped by name
  there, its premise asserted in its place); at v1.16.5 1,672 / 1,672, and `patra_uninit` 18 / 18 and raw-include 6 / 6
  there too (were 15 / 18 and 0 / 6: `/tmp` paths). On macOS (ecb, ach) 1,675 / 1,675 at v1.16.5 — the failed-sync
  test's macOS arm adds its premise row (`_pt_fdatasync` of `/dev/null` is 0) and drives the bare-helper row through
  the seam. (+273 at v1.17.1, twenty new groups: `test_trailing_tokens_refused`, `test_rollback_drops_tail_cache`,
  `test_autoincrement_marker_and_range`, `test_wal_that_cannot_be_removed`, `test_torn_wal_record_mid_transaction`,
  `test_wal_skips_added_pages`, `test_malformed_btree_nodes`, `test_index_root_never_moves`,
  `test_failed_split_loses_nothing`, `test_killed_autocommit_shares_no_page`, `test_killed_autocommit_statements` (15
  statements, a process killed before each of their page writes), `test_pcache_generation_per_database`,
  `test_bind_and_value_limits`, `test_jsonl_fields_and_torn_lines`, `test_dml_through_an_index` (random statements
  against an unindexed twin), `test_dml_never_follows_a_stale_entry`, `test_queries_read_what_they_need`,
  `test_alter_is_all_or_nothing`, `test_statements_report_failed_reads` (the read-seam sweep) and
  `test_open_creates_once`; mutation-verified.) (+149 at v1.17.0, every one mutation-verified — `test_walk_checks_keys_and_version_first` 8, added by the
  release review, and `test_descriptors_close_on_exec` 11 and
  `test_files_created_owner_only` 9 (Linux), `test_open_close_keeps_nothing` 14, `test_statements_report_failed_writes`
  12 — the write-seam sweep over the allocation sweep's twelve scenarios, one forked child per page write, whose
  template database now also carries a named index on each table — `test_before_image_read_failure_refused` 22,
  `test_overlong_str_literal_refused` 15, `test_named_index` 40 and `test_ordered_index_walk` 18.)
  (+323 at v1.16.6: `test_negative_length_insert_refused` 87, `test_negative_ref_length_read_refused` 100
  and `test_negative_bind_text_refused` 136 — a negative BYTES / TEXT length through `patra_insert_row` and its OR
  IGNORE twin, refused with nothing written; BYTES and TEXT refs with negative stored lengths beside whole and empty
  cells; a negative `patra_bind_text` length into a prepared `INSERT`, `UPDATE … SET` and `WHERE`, refused with
  nothing stored, beside a never-bound statement's answer; mutation-verified.)
  (+107 at v1.16.5: `test_bytes_chain_overrun_refused` 9, `test_malformed_chain_read_refused` 23 and
  `test_oversized_ref_read_refused` 75 — a chain looping back, a ref shorter than its chain, a BYTES and a TEXT cell
  whose chain is malformed, and BYTES and TEXT refs longer than the file beside whole, empty and at-the-bound cells;
  mutation-verified.)
  (+14 at v1.16.3: `test_contended_open_defers_to_recovery` — `_pt_flock_contended`'s
  unit rows, and a fork-free contended open over a dead writer's WAL; mutation-verified, and on cass the 1.16.2
  sources fail its three bug rows.) (+218 at v1.16.2: `test_statements_survive_refused_allocations` 22 — the allocation seam swept over every
  allocation of fourteen statement scenarios, JSONL and a new thread's first statements, plus five queries for a
  wrong answer, 8,246 forked children, with the index compared to its rows directly and the on-disk free list
  walked; `test_insert_refusal_gives_text_back` 12; `test_concurrent_transactions_two_databases` 3;
  `test_failed_sync_reported` 52, `test_zero_handles_and_cells` 38,
  `test_unreadable_wal_kept` 21, `test_dbid_assigned_by_first_writer` 13, `test_create_with_corrupt_table_count`
  +14, `test_header_judged_after_recovery` 10, `test_rename_column_and_vacuum_commit` 9,
  `test_create_column_list_checks` 8, `test_row_count_drift_low` 8, `test_row_count_never_negative` 4,
  `test_alter_survives_refused_allocations` 4 — the last sweeps a refused allocation over every allocation of
  ALTER ADD / DROP COLUMN, in autocommit and in a transaction, one forked child each. Every fix
  mutation-verified, using the test-only sync and allocation seams.) (+24 at v1.16.1: `test_create_exists_at_table_cap` 10, `test_create_with_corrupt_table_count` 5,
  `test_add_column_exists_at_column_cap` 9; all mutation-verified, as is the uninit file — without either
  refusal it exits 139, without `patra_init`'s TLS check 3 of its rows fail.) (+84 at v1.16.0:
  `test_wal_recovery_outside_open` 31 — a forked child dies mid-transaction, three survivor modes, the
  own-transaction and incomplete-replay cases; `test_pcache_alloc_refused` 6; `test_identifier_length` 16;
  `test_order_by_unknown_column` 11; `test_limit` +8, `test_aggregates` +9, the layout invariant +3. Each fails
  on the code before its fix; the WAL group is mutation-verified three ways.) (+4 at v1.15.1: `test_time_mix_fallback` — two forked children with the same counter
  and address-space layout must draw different fallback values). At v1.15.0 the same suite (then 1301) passed
  on **aarch64** under `qemu-aarch64` (checked by hand, not in CI). (+13 at v1.15.0: the *seeds and syncs go
  through the stdlib wrappers* group (CSPRNG path taken, salts differ,
  `_pt_fdatasync`'s error sign, compiled out on agnos and Windows), the *create
  refuses an existing file; wal_start truncates* group (`O_EXCL`, `O_TRUNC`), and
  the symlink test's planted-link precondition. Mutation-verified five ways.) (+28 at v1.14.1: the
  `_tbl_open` contract and propagation groups.) (+196 at v1.14.0: regression tests for all 23 P(-1) defects,
  every one of them mutation-verified — see the CHANGELOG. Notable additions:
  an index-vs-scan property oracle over skewed insert orders, a two-database
  WAL-isolation group, a cross-database page-cache group, a crafted-cyclic-chain
  group whose failure mode is a HANG rather than an assertion, a crafted table
  directory group, and a 20-round threaded lock-order test)
  (+3 at v1.13.11: the page-cache
  pool-built invariant — an armed cache has both tables non-null and all 1024
  slot buffers allocated, pinning the `_pc_alloc` publish order) (+8 at v1.12.10: the `exec '' escaping` group — a `''` value
  round-trips through STR + TEXT columns via `patra_exec`, a `''` WHERE literal
  matches, and `patra_quote_str` doubles quotes; +6 at v1.12.8: the `text readback snapshot (flock-window fix)`
  group — query a multi-page TEXT row, free + reuse its pages, and assert the
  still-open result set returns the original snapshot; verified to fail against
  the pre-fix lazy readback). (+9 over v1.12.6: the `tail-page cache per-handle`
  group —
  same-file cross-handle interleave + cross-file isolation; verified to fail
  against a simulated process-global cache). (+36 at v1.12.6: the
  `patra_insert_row OR IGNORE` group —
  fresh / dup / new-key, content + `rows_affected` preservation, plain-insert
  still duplicates, no-index always-inserts, reopen persistence — plus the
  INT-index tombstone regression group (delete-then-reinsert on both the
  programmatic and SQL `OR IGNORE` paths). Earlier +39 at
  v1.12.0: the P2 groups — `read concurrency`
  (4 reader threads, own handle each, lock-free), `cross-handle visibility`,
  `commit generation`, `page cache` (pcache unit) + `page cache coherence`
  (enabled, write/read interleave); the prior concurrency groups stay in, so
  the suite pulls `lib/thread.cyr` + `lib/mmap.cyr`).
- **Fuzz**: 9 harnesses in `fuzz/` — **`fuzz_kill`** (v1.17.5: random statements, a third of them killed at a page write or
  refused one or an allocation, the page cache on in two runs of six; after each, lookups, ranges, OR lists, sums and
  ordered walks against a plain scan, and the free list; 1.17.4 fails its five runs that kill), `fuzz_btree`, `fuzz_bytes`,
  `fuzz_file`, `fuzz_jsonl`, `fuzz_sql`, `fuzz_wal`, **`fuzz_pcache`** (v1.12.0,
  200k random `_pc_put`/`_pc_get`/`_pc_evict`/`_pc_check` ops vs a shadow model
  — dedupe / probe-with-holes / gen-gate invariants). All clean under the 10 s
  CI timeout. `fuzz_sql` carries 20 column-list INSERT invariants (100–119) +
  13 AUTOINCREMENT (120–132) + 10 TEXT (140–149) + 14 bind-parameter (160–173) + 18 named-index / over-length
  literal (200–217, v1.17.0), `fuzz_stmtseq` (with a named index kept in agreement with a scan, and the ordered walk with
  a full sort, across mutation orderings, a rollback, ALTER, VACUUM and a reopen — 90–103, v1.17.0)
  (statement-sequence invariants, added v1.13.7 — the modality that was
  missing when the 2026-08-18 audit found 26 defects in a green tree). All 8
  also build for aarch64 and pass under `qemu-aarch64` (v1.15.0; re-run v1.17.1); before 1.15.0,
  six of them did not compile there (`SYS_UNLINK`). All 8 build for agnos too,
  since `fuzz_stmtseq`'s five `sys_unlink` calls became `xunlink`. `fuzz_bytes`
  reaches the BYTES chain since v1.16.5 — from 1.12.8 it took its target from a
  result set's heap pointer and wrote every mutation past the end of the file —
  and each section now proves its mutation landed and the file stayed within
  `HDR_PGCOUNT` pages. `fuzz_btree` damages a two-level tree at random since v1.17.1 (250 rounds: type, count,
  keys, children, owner; then every operation on it); the 1.17.0 code fails it.
- **Benchmarks**: `tests/bcyr/patra.bcyr` — **47 benchmarks** (+1 at v1.17.8: `listing_10k_limit51_half_way`, the page half way down agnostic's listing,
  56,214,703 → 517,975 instructions and 3,902 → 153 pages; not timed) (none added at v1.17.1) (+3 at v1.17.0: `insert_1k_named_idx`,
  `listing_10k_limit51_scope_idx` and `listing_10k_limit51_named_idx` — agnostic's crew listing without and with a
  named index on `submitted`: 1,045,501,307 → 3,412,559 instructions per query, 306×; wall-clock taken at load 25–30,
  262 ms → 1.39 ms; per-operation instruction counts against 1.16.6 in CHANGELOG [1.17.0]) (v1.16.2: none added; instruction counts +240 per INSERT in a transaction, +75 per unique indexed lookup; timing within placement and disk noise, CHANGELOG [1.16.2]) (v1.16.1: none added; three interleaved runs each of 1.16.0 on 6.7.5, 1.16.0 on 6.7.10 and 1.16.1 found no change, from tmpfs and, for the fdatasync rows, from a real disk (`insert_500_sync_full` 915 → 918 → 915 us) — the one tmpfs row past 4 %, `insert_2k_in_txn` +7.2 %, retires 178,787 instructions per INSERT on both trees, so placement; the later `tbl_find` clamp adds 21 per INSERT; CHANGELOG [1.16.1]) (+2 at v1.16.0: `select_point_10k` and `update_point_10k`, the smallest locked statements, added to price the per-statement WAL probe — 22.8 → 25.5 us and 18.0 → 20.7 us, medians of three runs before / after; see CHANGELOG [1.16.0] for the rest of the A/B) (+1 at v1.14.0: `insert_2k_in_txn`, on a real-disk path, which is what exposed that an explicit transaction fdatasync'd on EVERY statement and was therefore slower than autocommit — **1.054 ms → 109.7 µs per insert, 9.6×**) (+2 v1.12.6:
  `dedup_insert_row_or_ignore_500` ~10 µs vs `dedup_select_then_insert_row_500`
  ~273 µs = ~26× on sit's BYTES dup-hit hot path; +2 v1.12.0:
  `read_scan_4t_par` ~143 µs/scan = ~3.6× the serialized baseline, and
  `read_scan_4t_cached` ~475 µs = the opt-in cache's tmpfs regression); full
  table baselined under cyrius 6.0.1 at v1.9.5, re-measured at v1.17.1. **Every row measured again at
  v1.17.10**, in three builds and in instructions beside the times, in [`BENCHMARKS.md`](BENCHMARKS.md) (times: best of 30 interleaved runs, host shared, load 6 – 8).
  Anchors for the next cut, v1.17.10 under cyrius 6.8.8, the plain build, instructions and time:
  - `insert_1k` 18,414, 3.48 µs · `insert_1k_prepared` 13,846, 3.23 µs · `insert_2k_in_txn` 15,172, 11.1 µs
  - `select_1k` 383,084, 51.1 µs · `select_where_1k` 509,112, 59.3 µs · `select_point_10k` 15,542, 2.27 µs · `update_point_10k` 15,814, 2.64 µs
  - `btree_insert_1k` 2,060, 576 ns · `btree_search_1k` 1,635, 385 ns · `order_by_200` 127,469, 5.58 µs · `delete_50` 122,861, 27.3 µs
  - `read_scan_4t_par` 196,985, 6.49 µs · `read_scan_4t_cached` 345,700, 8.53 µs
- **Integration**: libro 15/15, vidya 19/19 assertions pass.

## Dependencies (current pins)

All git-tag pinned in `cyrius.cyml`. No FFI, no C, no libsqlite3.

**There are none as of v1.13.0** — `cyrius.cyml` has zero `[deps.*]` blocks.

- **sakshi** — *was* a git dep at 2.4.2, removed in v1.13.0 and moved to
  `[deps].stdlib`, where it now resolves to the folded **2.7.4** in cyrius 6.8.8 (2.7.3 in 6.8.2 to 6.8.6; 2.7.1 in 6.8.0 and 6.7.21; 2.5.10 in 6.7.18; 2.5.9 in 6.7.10; 2.5.7 in 6.7.5; 2.5.6 in 6.6.18; measured per installed toolchain: 2.4.12 in 6.6.0, 2.5.1 in 6.6.1–6.6.2, 2.5.2 from 6.6.3 — so 2.5.1 arrived with v1.14.2 and 2.5.2 with v1.14.3, neither recorded here at the time; unchanged 6.6.4 → 6.6.6). History:
  0.9.0 → 2.2.3 in v1.9.3 (with the modules-path correction `sakshi.cyr` →
  `dist/sakshi.cyr`), 2.2.3 → 2.4.0 in v1.12.1, 2.4.0 → 2.4.2 in v1.12.7.
  Patra's `sakshi_error` call site is unchanged
  throughout, including across this removal.

**Cyrius stdlib declared explicitly** in `cyrius.cyml [deps].stdlib` — **14
leaves**: `syscalls`, `string`, `alloc`, `freelist`, `io`, `fmt`, `str`, `vec`,
`atomic`, `sync`, `thread_local`, `chrono`, `random`, `sakshi`. `chrono` +
`random` added in **v1.15.0** for `clock_epoch_secs` / `random_bytes`, replacing
raw syscalls. `atomic` added in v1.11.0 for the
thread-safety mutex; `sync` in v1.11.4 (portable `lib/sync.cyr` mutex);
`thread_local` in **v1.12.0** for the per-thread parse scratch + page slab
(`thread_local_init` / `_get` / `_set`, 16 slots via `%fs` / `TPIDR_EL0`).
**Consumers vendoring `dist/patra.cyr` by hand should replicate `"atomic"`,
`"sync"`, `"thread_local"`, `"chrono"` and `"random"` in their own
`[deps].stdlib`**, so `cyrius deps` vendors and locks them (`[deps.patra]`
consumers get them from the sidecar). It is not a build requirement: the
bundle's own `include "lib/…"` lines resolve from the pinned toolchain. That
was checked at v1.15.0 with a consumer declaring the old 12 leaves.

⚠ **`sakshi` is NO LONGER an instance of that constraint** — it is a folded
stdlib module now, and cyrius resolves it automatically. `dist/patra.cyr`
references `sakshi_error` without defining it, and **`dist/patra.deps` lists
`sakshi`**: 14 emitted leaves against 14 declared, which CI asserts on every
build.

> ⚠ **This paragraph asserted the opposite** — "`dist/patra.deps` does not list
> `sakshi` (it never did)" — and used it as the premise of a clean-room-build
> argument. Both halves were wrong. The sidecar *did* omit `sakshi` from
> ≤1.12.11 through 1.13.1 (a `cyrius distlib` parser bug, fixed upstream in
> cyrius 6.5.28) and has listed it since v1.13.2. Corrected at v1.13.12 by
> measurement; the same false claim was in `README.md`. Because the premise is
> gone, the clean-room-build conclusion is no longer supported by it — the
> sidecar simply declares `sakshi` like every other leaf.

The unit test also pulls
`thread` + `mmap`, but those are test-only (not a runtime dep of the library;
worker threads spawned via `lib/thread.cyr` inherit a TLS block free).

## Storage layout (`.patra` files on disk)

```
Offset    Size     Content
0         4        Magic: "PTRA"
4         4        Version: 1, or 2 once a named index has been created (v1.17.0)
8         8        Page count
16        8        Free list head (page number, 0 = none)
24        8        Table count
32        32       Reserved
64        4032     Table directory (up to 63 tables × 64 bytes each)
4096      4096     Page 1 (data or B-tree node)
8192      4096     Page 2
...
```

Page types: B-tree leaf, B-tree internal, JSONL data, BYTES chain.
BYTES rows reference a chain head + total length; chain pages cap
payload at `BY_DATA_MAX = 4072`. Since v1.17.1 the upper half of a data page's type word names its
table's schema page, and a B-tree node's its root ([ADR-0007](../adr/0007-data-page-owner.md)); 0 on a page
written by an older patra, which does not read that half.

## Consumers

| Project | Usage |
|---------|-------|
| **libro** | Audit log storage (JSONL append-only mode) |
| **daimon** | Agent state persistence |
| **vidya** | Knowledge index (topic lookup, priority ordering) |
| **agnoshi** | Command history |
| **mela** | Marketplace data |
| **hoosh** | Model registry |
| **sit** | git-format object store (`hash STR` + `content BYTES`) — primary v0.6.x → v0.8.x perf-review driver |
| **argonaut** | audit-record persistence via libro's `patrastore_append` — filed the v1.12.10 `''` escaping P1 |
| **agnostic** | users, API keys, crew outcomes and listings — filed four of the seven v1.17.0 issues (file modes, page writes, over-length literal, the newest-rows listing) and both v1.17.4 ones (what an ended thread keeps; resident growth) |
| **majra** | durable job queue, a transaction per enqueue — filed the v1.17.0 before-image read issue |
| **bhava** | optional persistent store (`BhvPatraStore`, its `store` feature) — filed the v1.17.1 STR-with-a-NUL issue |

## Recent shipped releases

| Version | Date | Summary |
|---------|------|---------|
| 1.17.10 | 2027-01-01 | **cyrius 6.8.6 → 6.8.8; the optimized build tested and measured.** No line of code changed. The 47 benchmarks take 42 to 74 % of 1.17.9's instructions, and 16 to 53 % in the optimized build. CI runs the tests, the fuzz harnesses, libro and vidya in both. 2,787 assertions; also under `qemu-aarch64` and `qemu-riscv64`. |
| 1.17.9 | 2026-12-29 | **cyrius 6.8.5 → 6.8.6.** No source line changed; the bundle differs in its version line only. 2,787 assertions; also under `qemu-aarch64` and `qemu-riscv64`. |
| 1.17.8 | 2026-12-28 | **`ORDER BY … LIMIT` starts its walk at the `WHERE`'s bound; cyrius 6.8.2 → 6.8.5.** yeo-cy-test's request. The page below a cursor on an indexed `INT` column walked the index from its end and gave up past a third of the table for a scan and a sort. The walk begins at the first entry the conditions of an `AND` leave the column, and ends with the last, in both directions: 200 of 40,000 rows, half way down, 4,354 → 74 pages, 211× fewer instructions; +1 % at the newest end. It stops at a deleted row's entry, too: an `AUTOINCREMENT` `INSERT` after all rows but the newest were deleted, 72 → 10 pages. Rows tied on every `ORDER BY` column come in the index's order where a scan answered before. 2,787 assertions; run on pi, rv, ecb, ach and cass. |
| 1.17.7 | 2026-12-24 | **`patra_init` refuses when too few thread-local slots are left for it; cyrius 6.8.0 → 6.8.2.** patra claims 14 of the 112 a process has, and only the last one's -1 ("none left") was looked at: with 12 or fewer left, `thread_local_get` / `_set` used slot -1, the word before the thread's block, and `patra_init` crashed or answered `PATRA_OK` over it; cyrius 6.8.3 ends the program for that. It claims them first now and answers `PATRA_ERR_IO` without the 13 it needs, so `patra_open` refuses, and the thread's block is as it was; `patra_thread_release` does nothing until a `patra_init` has had both. New `patra_slots.tcyr`, 8 rows, 5 of them red on 1.17.6. 2,739 assertions; run on pi, rv, ecb, ach and cass. |
| 1.17.6 | 2026-12-23 | **patra goes on after `alloc_reset()`, and leaves the program's memory alone.** Its mutexes, reserved pages, the page of zeros a file grows by, the page cache's registry and its pool were on `alloc()`'s heap: after `alloc_reset()`, or out of an `alloc_push` scope, the next statement never returned, or patra wrote into the program's data, or the program's data into the database. They are words of patra's own data and three freelist blocks. `patra_init` called again frees no lock another thread holds and loses no scratch (46 KB a call on Linux). Two first opens at once leave no handle without the page cache. `patra_reset.tcyr`, 41 assertions, 40 of them red on 1.17.5; run on pi, ecb, ach and cass. |
| 1.17.5 | 2026-12-22 | **What a killed or waiting statement could cost.** An `INSERT` or `UPDATE` after a killed `DELETE` shared an index entry with the row that had moved, and no lookup found that row again (since 1.17.1); `UPDATE` / `DELETE` by an index could visit a page that no longer held the row and answer `PATRA_OK`; an ordered `LIMIT` query gave a row twice; a killed statement's free list became a cycle and ALTER lost the table; an autocommit write to a second database from inside a transaction could wait for ever; another process's page cache kept serving what a killed writer had changed; `jsonl_append` to a pipe (Intel Mac) or a console (Windows) reported a failure. A crafted file's lengths and unterminated slots are bounded. 2,739 assertions, 9 fuzz harnesses, run on pi, ecb, ach and cass. |
| 1.17.4 | 2026-12-21 | **`patra_thread_release()`; cyrius 6.7.21 → 6.8.0.** A thread that had called patra kept its page slab and parse scratch after it ended, about 37 KB each, 256 B of it on the bump heap; called last on a thread, the new call gives all of it back (the filed repro: 610 blocks and 3,744 KiB for 100 threads → 0 blocks). agnostic's other filing, a resident set growing by a different amount each run, is transparent huge pages: 1.16.6 varies the same way, and patra's live memory is flat. 2,534 assertions. |
| 1.17.3 | 2026-12-18 | **On agnos, a flush of an fd that is no file is no failure; cyrius 6.7.18 → 6.7.21.** fsync#115 (cyrius 6.7.22 on agnos 1.57.18) answers -1 for a failed flush and for the console, a pipe or a socket alike, so `jsonl_append` there answered `PATRA_ERR_IO` for a written record; `_pt_fdatasync`'s agnos arm asks the fd's kind. Found by cyrius 6.7.22's agnos lane. 2,502 assertions, + 16 in `tests/agnos_flush.cyr`. |
| 1.17.2 | 2026-12-12 | **`jsonl_read` asks for at most 1 GiB per read** (`_pt_rw_chunk`): macOS refused a count over INT_MAX and Windows wrapped 2^32 to 0, so a file over 2 GiB read nothing. Found by cyrius 6.7.19. 2,502 assertions. |
| 1.17.1 | 2026-12-11 | **A P(-1) audit: rows lost or in the wrong table, a mistyped `WHERE`, a kill between two writes; `UPDATE` / `DELETE` by index; byte loops gone.** bhava's issue, sit's two requests and ten roadmap items closed. Breaking: anything after a statement is `PATRA_ERR_SYNTAX`; a `STR` holding a NUL is `PATRA_ERR_PARAM`; `SUM` past an i64 fails; an ALTER needs room for a second copy of the table. Data pages and B-tree nodes name their owner ([ADR-0007](../adr/0007-data-page-owner.md)); one checked walk over a table's pages ([note 006](../architecture/006-data-page-chains.md)). `INSERT` 203,361 → 43,822 instructions, point `SELECT` 193,559 → 37,881, `SELECT *` of 1,000 rows 15.9 M → 1.1 M; WAL syncs of 1,000 inserts in a transaction 169 → 3. **2,497 assertions**, 46 benchmarks. Binary 249,720 B DCE-on. |
| 1.17.0 | 2026-12-07 | **Every open issue closed: named indexes and an ordered index walk, failed page writes reported, private files; cyrius 6.7.10 → 6.7.18.** Seven consumer filings (sit 1.12.2 ×2, majra 2.12.3, agnostic ×4). `CREATE INDEX name ON t (col)` adds up to seven named indexes beside the primary, maintained by every write ([ADR-0006](../adr/0006-named-indexes-beside-the-primary.md)); `ORDER BY <indexed INT> … LIMIT n` walks the index and stops (agnostic's listing 306× fewer instructions); a file with a named index is version 2. No write statement reports success over a failed page write (swept: 1,727 bad children with only `tbl_insert` fixed, none after); a failed before-image read refused; files `0600`, WAL mode follows, descriptors close-on-exec; the WAL path freed; an over-length STR literal refused. **2,224 assertions**, 46 benchmarks. Binary 232,768 B DCE-on. |
| 1.16.6 | 2026-10-19 | **A negative BYTES / TEXT length: `patra_insert_row` and `patra_bind_text` refuse it, and a stored one reads as length -1, `PATRA_ERR_PAGE`.** cyrius issue `2026-10-18-patra-negative-bytes-ref-length-answered-raw`, both answers the cyrius maintainer's decisions (cyrius 6.7.16 open): `patra_insert_row` / `_or_ignore` answer `PATRA_ERR_PARAM` for a negative length before anything is written (OR IGNORE before its key probe; they stored it, `PATRA_OK`), and `_rs_materialize` bounds a ref's length from below too, so a stored negative length reads -1 from the getters (was the stored value) and `PATRA_ERR_PAGE` from the reads. The release review's find, answered by the same decision extended (cyrius 6.7.16 fold wave): `patra_bind_text` answers `PATRA_ERR_PARAM` for a negative length and stores nothing, so the placeholder keeps what it held (it stored it: a prepared `INSERT` / `UPDATE` wrote it — a TEXT cell kept it, a STR cell was emptied — and a `WHERE` matched no row). New `test_negative_length_insert_refused` (+87), `test_negative_ref_length_read_refused` (+100) and `test_negative_bind_text_refused` (+136), **2,075**; aarch64 2,075 / 2,075 under `qemu-aarch64`. Pin 6.7.10 unchanged. |
| 1.16.5 | 2026-10-18 | **The harnesses' fixtures are per-target; `fuzz_bytes` reaches the chain, and a malformed BYTES / TEXT chain or ref reads as `PATRA_ERR_PAGE`.** On macOS the failed-sync test's bare `patra_hdr_write` row goes through the sync seam (macOS syncs `/dev/null`; its premise asserted), and `_scr` moves into `tests/scratch_path.cyr`, used by every harness with a `/tmp/<name>` path (the no-init and raw-include tests, six fuzz harnesses, the benchmark, the libro / vidya programs); a CI step refuses a bare `/tmp` literal. `fuzz_bytes` took its target from a result set's heap pointer (since 1.12.8) and wrote past the end of the file (50 GB on cass); it now takes the row's on-disk ref, proves each mutation landed and the file's size, and asserts the read path refuses all five. Three read-path fixes: `_rs_materialize` keeps a malformed chain's length so the read answers `PATRA_ERR_PAGE` (it read as an empty value, `PATRA_OK`), `_bytes_read_chain` refuses a page holding more than the ref has left (a chain looping back read `PATRA_OK` with the wrong bytes), and a ref naming more bytes than the file can hold answers length -1 and reads `PATRA_ERR_PAGE` (it read as an empty value since 1.14.0; the cyrius maintainer's decision). 1,752 assertions (+107); ecb / ach 1,675 / 1,675 (was 1,566 / 1,567); cass the suite 1,672 / 1,672, `patra_uninit` 18 / 18, raw-include 6 / 6 (were 15 / 18, 0 / 6), 8 / 8 fuzz. Pin unchanged at 6.7.10. |
| 1.16.4 | 2026-10-17 | **The suite runs on Windows.** Tests only: the 18 `/tmp/<name>` fixtures of `tests/tcyr/patra.tcyr` go through `_scr` (relative on Windows), and the failed-sync test opens `NUL` there, skipping its *nothing to sync* row by name (Windows' flush gives no errno to tell it from a failure). On cass, built by the cyrius 6.7.14 release tree: **1,565 / 1,565**. Found, not fixed: macOS fails one row (`/dev/null` syncs there), and the other harnesses' `/tmp` paths on Windows — both reported to cyrius. `dist/` differs only in its version line; pin 6.7.10 unchanged. |
| 1.16.3 | 2026-10-15 | **A contended lock on Windows is read as contended.** Since cyrius 6.7.12 `xflock` on Windows is `LockFileEx` and a held non-blocking lock is -11; `_pt_flock_contended` knew only EAGAIN, so a contended `patra_open` judged the header unlocked (and refused a file a dead writer's WAL would repair). -11 is contended on Windows now. New fork-free `test_contended_open_defers_to_recovery` (+14, **1645**); first run on Windows hardware (cass, 6.7.12 build: 1,556 / 1,565, the 1.16.2 sources fail the three bug rows more). Found there, not fixed: a cyrius `_xflock_win` same-mode re-lock that lets a second handle write mid-transaction (40 / 60 rows), and eight more pre-existing Windows rows. Linux builds byte-identical to 1.16.2; pin 6.7.10 unchanged. |
| 1.16.2 | 2026-10-14 | **Failures are reported, not taken for success; headers verified on every statement; every statement survives a refused allocation; transactions on two databases on two threads keep their indexes.** The ~70 unchecked allocations checked and swept statement by statement (8,246 forked children): failure paths no longer leave the on-disk free list naming a written page, a B-tree split reserves before writing, a refused query fails instead of answering unsorted or empty, a statement that fails mid-way in a transaction makes COMMIT roll back. Writer state per call / per thread (ADR-0005); WAL slots claimed by CAS. **1631 tests**, mutation-verified (one survivor, leak-only). Binary 272,008 B DCE-on; +0.16 % instructions per INSERT in a transaction. A failed `fdatasync` was reported as durability at ten sites (`wal_commit` unlinked the WAL over unsynced pages); all checked, `patra_commit` rolls back what it cannot make durable, and the failure is sticky on the handle (`DB_SYNC_ERR`). A transaction with a write it could not log is rolled back at COMMIT (it committed in part). Three row-loss paths closed (ALTER staged `TBL_NROWS` rows only; ALTER could commit root 0; `SELECT *` sized from a low count); `CREATE TABLE t ()` no longer makes the file unopenable; duplicate column names refused. Headers verified per statement after recovery, and by `patra_open` under its lock after recovery (Windows: unlocked). 0 handle / result set refused; `wal_rollback` keeps a WAL it cannot read; FIFO / directory WAL paths refused without hanging; first writer assigns a missing `HDR_DBID`. RENAME COLUMN and VACUUM commit through `_db_hdr_commit`. Test-only sync and allocation seams (architecture notes 004, 005); CI dangling-link gate and `cyrius test --timeout`. +218 tests over 1.16.1, every fix mutation-verified; two adversarial reviews (21 findings: 18 fixed, 3 recorded). |
| 1.16.1 | 2026-10-14 | **`patra_open` refuses before `patra_init`; `EXISTS` before the caps; cyrius 6.7.5 → 6.7.10.** The two libro 2.10.8 filings. `patra_open` without `patra_init` died with SIGSEGV (no TLS block for the page slab, then a null `_pc_mtx`), inside the create of a new file; now it logs and returns 0 first, via a `_patra_inited` flag set last by `patra_init`, which now fails closed on a refused allocation (`PATRA_ERR_IO`); new public `patra_initialized()`. Twin: `patra_cache_enable(1)` → `PATRA_ERR_IO`. `CREATE TABLE` of an existing table returned `PATRA_ERR_FULL` at 63 tables; twin: `ADD COLUMN` of an existing column returned `PATRA_ERR_COLCOUNT` at 32. Both `PATRA_ERR_EXISTS` now. The release's review found the reorder exposed `CREATE TABLE` to an unverified on-disk table count (SIGBUS): `tbl_find` now scans at most 63 slots. New own-process test `patra_uninit.tcyr` (18) + CI step; **1413 tests** (+24), all mutation-verified; aarch64 green under qemu; benchmarks unchanged. Binary 247,128 B DCE-on. On agnos / cx, `patra_open` without `patra_init` used to run and now returns 0. |
| 1.16.0 | 2026-10-08 | **WAL recovery before every statement; five silent wrong answers become errors; cyrius 6.6.18 → 6.7.5.** Recovery ran only at `patra_open`, so a process dying mid-transaction left the others reading, keeping (via `BEGIN`'s `O_TRUNC`) or replaying over its uncommitted pages; now every locked statement replays an orphaned WAL under `LOCK_EX` (a reader converts), bumping `HDR_COMMITGEN` and flushing the page cache — two-process fork test, failing 12 on 1.15.2, mutation-verified three ways; ~2.5 us per statement. `_pc_alloc` / `_pc_reg_init` check their allocations. Minor because of five semantic repairs: `LIMIT 0` → no rows, `SUM`/`MIN`/`MAX` need `INT`, identifiers > 31 B → `PATRA_ERR_SYNTAX`, `ORDER BY` an unknown or chain column → error. Gates: **1389 tests** (+84), 8/8 fuzz, 43 benchmarks, libro 15/15, vidya 19/19, aarch64 1389/1389 under qemu. Binary 247,600 B DCE-on. Closes [the 2026-09-23 issue](issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md). |
| 1.15.2 | 2026-10-06 | **cyrius 6.6.9 → 6.6.18; `dist/` regenerated by the 6.6.18 distlib.** Sidecar 14 → 14 leaves (none dropped); bundle opens with a compile-verified `# Requires` block, so `include "dist/patra.cyr"` alone compiles; new raw-include test (6/6), CI-run without a manifest. No `src/` change; **1305 tests**. |
| 1.15.1 | 2026-09-28 | **The CSPRNG-failure fallback separates two processes in one second; cyrius 6.6.6 → 6.6.9.** `_pt_rand64` / `_wal_gen_salts` fell back to `clock_epoch_secs() * k + counter`, so two processes falling back in the same second drew the same database id and WAL salts; now `_pt_time_mix()` (ns wall clock XOR monotonic × golden ratio XOR a stack address + counter), proven by a two-child fork test that fails on the old formula. A refused `_pt_alloc(8)` branches to the fallback explicitly. Gates: **1305 tests** (+4), 8/8 fuzz, fmt+lint 0-warn, no raw syscalls, `dist/` regenerated and reproducible. From cyrius 6.6.10 bite 14. |
| 1.15.0 | 2026-09-23 | **No raw syscalls: every kernel touch through the stdlib; cyrius 6.6.4 → 6.6.6.** 346 raw `syscall(…)` calls (345 lines — 24 in `src/`) replaced by stdlib wrappers; fdatasync through one `_pt_fdatasync`; `file.cyr`'s private `SYS_*` / `LOCK_*` tables deleted; `[deps] stdlib` + `chrono`, `random` (12 → 14 leaves); CI gate against raw syscalls and numeric open flags, mutation-verified (345 + 14 hits pre-sweep). ⚠ Found and fixed three platform defects by inspection: macOS could not create a database or truncate a WAL (`194` / `578` flags), macOS ids and WAL salts never used the CSPRNG, Windows failed every write in a transaction (unrouted fdatasync). ⭐ Suite runs on aarch64 for the first time (qemu: 1301/1301, 8/8, 3/3). 🔴 Review found a pre-existing multi-process crash-recovery bug, filed, not fixed. Gates: **1301 tests** (+13), 8/8 fuzz, 41 benchmarks, libro 15/15, vidya 19/19, fmt+lint 0-warn, vet/deny clean. Binary 225,496 B DCE-on. Closes [the 2026-09-21 issue](issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md). |
| 1.14.3 | 2026-09-13 | **The WAL's `O_NOFOLLOW` followed symlinks on aarch64.** A private `enum OpenFlag` carried x86_64 values (`O_LARGEFILE` / `O_DIRECT` on aarch64), so `wal_start` followed and truncated a planted symlink's target and `_pt_sync_dir` got EINVAL; values now from the stdlib. WAL timestamps used raw `syscall(201, 0)` (LISTEN(2) on aarch64 — every timestamp -22). Toolchain 6.6.2 → 6.6.4. *Backfilled at v1.15.0: this cut did not refresh state.md.* |
| 1.14.2 | 2026-09-12 | Toolchain 6.6.0 → 6.6.2, source-change-free. *Backfilled at v1.15.0.* |
| 1.14.1 | 2026-09-07 | **The table-open prologue exists once, and reports failure.** Ten statement paths carried the same six-line prologue and **all ten discarded `page_read`'s return** — and `pg_alloc` recycles slab pages *without zeroing*, so a failed read left the previous occupant's bytes, most plausibly another table's schema, used while reporting `PATRA_OK`. v1.14.0 zeroed on failure (a silent no-op); `_tbl_open` now returns a status all ten callers propagate, writing idx / page-number / page into caller-owned cells via `&local` so the query hot path allocates nothing. ⚠ The "ten different cleanup paths" that deferred this **did not apply at the prologue** — the schema page is the only allocation there and the helper owns it, so every error path is uniformly `_tx_unlock; return tor;`. Also fixed a second defect it exposed: the query path was the only site sizing rows from `TBL_NCOLS` while reading entries from `SCH_NCOLS`. Leak asserted via `TLS_SLAB_TOP` over 64 failed + 64 successful opens; mutation-verified three ways. Roughly line-count neutral by design. Gates: **1288 tests** (+28), 8/8 fuzz, 41 benchmarks, libro 15/15, vidya 19/19. Binary unchanged, 225,312 B. |
| 1.14.0 | 2026-09-07 | **P(-1) hardening sweep — 23 defects, seven of them silent wrong answers reachable from plain SQL, every one of them in a tree whose gates all passed.** 12-lens adversarial audit, two independent refuters per finding, hand-re-verified before any fix, **all 23 mutation-verified** (15 mutations). Headline four: a **B+ tree split whose separator tied the parent's** orphaned a sibling subtree so indexed `SELECT` lost rows a scan found (96 ordinary rows, no `CREATE INDEX` needed); **WAL state was process-global** so a second `patra_begin` on any other database hijacked the first's log and `patra_rollback(A)` restored B into B returning `PATRA_OK`; the **page cache was keyed by page number alone** so two databases served each other's pages; **`ALTER ADD COLUMN` destroyed every row** and returned `PATRA_OK` when the row outgrew a page. Plus: `.wal` opened without `O_NOFOLLOW` (reproduced symlink-plant file destruction), `patra_begin` discarding `wal_start`'s failure, 14 unbounded chain walks that hung inside the flock window, `INSERT OR IGNORE` duplicating past 256 index entries, missing `AUTOINCREMENT` on `patra_insert_row`, a two-handle mutex/flock deadlock, and `patra_close` abandoning transactions. ⭐ Perf: transactions stopped fdatasyncing per statement — **1.054 ms → 109.7 µs/insert (9.6×)**; 1 of 40 existing benchmarks moved >6%. ⚠ Found that **v1.13.8's WAL-binding regression test had been passing vacuously**. Gates: **1260 tests** (+196), 8/8 fuzz, 41 benchmarks, libro 15/15, vidya 19/19, fmt+lint+vet+deny clean. Binary 225,312 B DCE-on. See [ADR-0004](../adr/0004-per-database-wal-and-cache-identity.md). |
| 1.13.12 | 2026-09-07 | **cyrius `6.5.36` → `6.6.0` (6.5.37 through 6.6.0, 38 releases), source-change-free — and `CYRIUS_DCE=1` finally eliminates.** 6.6.0's `Result`/`Option`/`Either` value-form arity break does not reach patra: zero call sites for any of the 17 affected symbols across `src/`/`programs/`/`tests/`/`fuzz/`/`dist/`, no `?` propagation, every enum C-style; a full `fn`-signature diff of the 27-file closure finds arity changes only in `result.cyr`/`tagged.cyr`. The 6.6.0 P0 struct-pointer miscompile was live 6.5.57–6.5.73 — patra was pinned *below* the window and declares no `struct` anyway. No formatter drift (15/15 files unchanged). ⭐ cyrius **6.5.72** made DCE genuinely remove bytes: same-tree A/B **302,856 → 212,744 B, −90,112 (−29.75 %)**, **superseding ADR-0001** after four and a half months and three dated "still no strip" re-verifications. ⚠ The 6.5.72 attribution is upstream's — every `cyrius` entry point on this host dispatches to the installed `cycc` regardless of the pin, so a local old-vs-new A/B is not possible. Stdlib re-synced (108 → 109 `.cyr`, folded sakshi 2.4.11 → 2.4.12). **Closed the last open upstream issue** (`distlib`'s unanchored `deps.NAME` scan — fixed in cyrius 6.5.28, stale for three cuts), mutation-verified under 6.6.0. Corrected four documents asserting measurably false things, incl. the `dist/patra.deps`-omits-`sakshi` claim in README + this file. Gates: **1064 tests**, 8/8 fuzz, 40 benchmarks no regression, libro 15/15, vidya 19/19, fmt+lint 0-warn, `dist/` in sync at 12 leaves. |
| 1.13.11 | 2026-08-30 | **The page-cache pool is built before the cache is armed.** `_pc_alloc` guarded on `_pc_keys` and assigned that same global on its **first** statement — before `_pc_bufs` existed and before either table was filled — and ran outside `_pc_mtx`, so two concurrent `patra_cache_enable(1)` calls could interleave such that the second skips init, sets `_pc_on = 1`, and arms every entry point over an unbuilt pool (`_pc_put`'s `load64(_pc_bufs + slot * 8)` reads through a null base). Allocation moved under `_pc_mtx`; `_pc_alloc` builds into locals and publishes `_pc_keys` **last**, which keeps it correct standalone — the agnos build's `mutex_lock` is a no-op. ⚠ **Never reproduced**: ~1,600 runs across four harness shapes found zero occurrences pre-fix, detector validated against hand-built bad states; threads released together both see `_pc_keys == 0`. Real by inspection, free to fix, not demonstrated. Found by a samay v1.0.4 concurrency audit. Also cyrius pin 6.5.33 → 6.5.36. **1064 tests** (+3). |
| 1.13.10 | 2026-08-21 | **`patra_init` stops clobbering the host's log level.** Its last line was an unconditional `sakshi_set_level(SK_WARN)`, which is process-global: any host that had configured its own level silently lost it on the first `patra_open`. Agnostic hit it adding a `patra_open` to start-up — every `SK_INFO` line in its server vanished, including `listening`, and it took a live debugging session to trace, because "serves fine, stopped logging" does not point at the database. ⚠ The call suppressed **nothing of patra's own** (the whole sakshi surface is one `sakshi_error`, and ERROR passes at WARN regardless), so removal needed no compensating change. Regression-guarded (`init/log-level`) and mutation-verified. Also cyrius pin 6.5.29 → 6.5.33, source-change-free. |
| 1.13.9 | 2026-08-20 | **`ORDER BY` stops being quadratic; `DELETE` stops leaking pages.** `_sort_result_multi` was an insertion sort that memcpy'd a whole result row per shift (O(N² × rowsize) *bytes moved*); now a stable merge sort over an index permutation applied in place — **65× at 2,000 scrambled rows (831,005 → 12,792 µs)**. ⚠ Pure merge sort regressed `order_by_200` by 22% (insertion sort is O(N) on near-sorted input, which that benchmark is); insertion-sorted base runs of 32 restore parity with the 65× intact — **do not "simplify" the hybrid away**. `DELETE` now unlinks an emptied data page and returns it to the free list, which already existed and was used by `bytes.cyr`/`btree.cyr` — only the row-delete path never called it: a 200-live-row table churned through 8,000 inserts went **4,604 KB → 124 KB (37×)**, i.e. growth bounded by live rows rather than total inserts. Targeted single-row deletes improve less (5,516 → 952 KB) — they rarely empty a page, and B-tree index pages churn separately. The ROOT page is kept even when empty (`TBL_ROOT == 0` means "no data page"). No benchmark cost. Both findings from sit's 2026-08-19 report. Toolchain 6.5.27 → 6.5.29. |
| 1.13.8 | 2026-08-18 | **Closes the 1.13.x arc. A WAL is now bound to its database.** The salts authenticated a WAL's records against its OWN header, not against any database, so an orphaned `.wal` was replayed into whatever file later took that path — a fresh DB that should hold 1 row held 30, resurrected from a previous database's abandoned transaction (the shape of restoring a backup over a crashed database). Header gains a random `HDR_DBID` in its reserved region, assigned on first open under the lock recovery already takes; `patra_hdr_init` zeroes the page so pre-existing files read 0 and migrate — no format break, `PATRA_VER` stays 1. WAL header carries the owning id at offset 24, `WAL_HDR_SZ` 24 → 32, **format v3 → v4**; recovery refuses a mismatch. v2/v3 carry no id and replay **best-effort** (every record must name a page this database has) — chosen over refusing, which would leave a genuinely-crashed database's half-written pages in place. Verified both directions: foreign WAL 30 → 1, own WAL still replayed and the txn still undone. **Found by `fuzz_stmtseq`, added in 1.13.7 because the audit's own gap analysis called for sequence coverage — the 16-dimension audit missed it.** Also: **WHERE type mismatch** returns `PATRA_ERR_TYPE` instead of evaluating false (`intcol != 'str'` excluded every row where it should match all), validated once per statement across all three exec paths; scoped to genuine INT/STR mismatches, BYTES/TEXT left at their documented match-nothing contract. Gates: **1059 tests** (+16), 8/8 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean. |
| 1.13.7 | 2026-08-18 | **Gates batch — the audit's central finding was that all 26 defects lived in a fully green tree.** Added `fuzz/fuzz_stmtseq.fcyr` (8th harness): the missing modality — every other harness fuzzes a single input, none drove the API through ORDERS of operations, which is why the transaction lock span and the unlogged header page were invisible. Verified to catch both (exit 13 / exit 32 when the fixes are removed). Added a row-geometry property test sweeping column counts 1..32 INT / 1..20 STR instead of sampling. Added four CI gates, **each verified to fail when it should**: per-file format check (patra had NO format gate; `src/lib.cyr` had drifted), test count vs this file, `dist/` sync + sidecar leaf count, and version consistency across the CHANGELOG *top* entry / README `[deps.patra]` tag / dist header. The format gate is deliberately a per-file loop — `cyrfmt --check src/*.cyr` reads only argv[1] and exits 0 regardless. `src/lib.cyr` reformatted as its own binary-identical change (drift carried since 1.13.2). ⚠ **The new harness found a defect the audit missed:** a WAL is not bound to its database — an orphaned `.wal` replays into whatever file later takes that path (fresh DB holding 1 row held 30). Deferred to **1.13.8**: it is a WAL format change (v3 → v4) with a genuine compatibility decision about unbindable older WALs. Gates: **1043 tests** (+67), **8/8 fuzz**, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean. |
| 1.13.6 | 2026-08-18 | **S2 batch — silent wrong answers.** Index mutations could not reach duplicate keys across a leaf split: `sep` is pushed up unchanged, so equal keys stay LEFT while strict `key < keys[i]` descent routes RIGHT. Reads were fine (`_bt_rwalk` visits every candidate child); `btree_remove_ref`/`update_ref` used `_bt_find_leaf` and silently touched nothing — measured, 100 refs under one key, `remove_ref` returned 0, all 100 stayed live. Both now share `_bt_mut_walk`. `_idx_plan` covered only ±2^62 (a range query returned 1 of 3 rows over `{5, 2^62+1, i64max}`) — now full i64 with saturating boundary arithmetic. Tokenizer truncation at `MAX_TOKENS`, unterminated string literals, dangling `AND`/`OR`, and `_pt_atoi`'s modulo-2^64 wrap all now report via a **per-thread** `TLS_LEXERR` (readers parse concurrently); `sql_parse` gates it on both sides of dispatch because an out-of-range literal is only found during parsing. The truncation check also removed a `break` inside a `while` with `var` declarations — a forbidden pattern. `_bt_find_leaf` returned an internal node on both failure paths while `btree_insert` wrote leaf structure into it; now returns 0 and the caller verifies `BT_LEAF`. Over-long STR rejected instead of truncated to 255. `test_insert_value_count_bounded` re-expected: a 200-value INSERT is ~405 tokens and is now SYNTAX (untokenizable) rather than COLCOUNT reached via silent truncation. **Deferred:** WHERE type mismatch still returns false rather than erroring — a contract decision needing per-statement validation across three exec paths. Gates: **976 tests** (+25), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean. `dist/patra.cyr` at 6633 lines. |
| 1.13.5 | 2026-08-18 | **S1 malformed-file hardening + S2-4 pulled forward.** All ten `BT_NKEYS` reads now clamp (four mutation paths were unclamped while every reader clamped — a corrupt count wrote ~8 KB into a 520-byte block). All three B-tree ref sites now use `page_read_checked` and new `_bt_row_ptr`, which validates the slot against a clamped `DP_NROWS` — previously a crafted ref reached ~16 MB past the page buffer and its bytes were memcpy'd into the caller's result set. `json_build_lens` honours `max` and `_json_escape` takes a destination capacity (its old guard was derived from the SOURCE length and could never fire). `tbl_scan_where` takes a row capacity, `DP_NROWS` is clamped per page, and the result-size multiply is guarded against i64 wrap. `page_alloc` recovers from a corrupt free list instead of returning 0 to ten unchecking callers. **S2-4 shipped here out of necessity:** bounding the slot broke indexed lookups after DELETE, because `tbl_delete` shifted survivors without repointing their `(page, slot)` refs — index correctness had been depending on reads past `DP_NROWS`. New `btree_update_ref` repoints in place (not remove+insert: cannot split, cannot change the root, which `_exec_delete` would lose). Gates: **951 tests** (+16), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean. `dist/patra.cyr` at 6490 lines. |
| 1.13.4 | 2026-08-18 | **S1 durability batch — the write-ahead log was not write-ahead.** Before-images went to disk unsynced while `patra_hdr_write` fdatasync'd the database fd every statement; records are now synced before `wal_log_page` returns and `page_write` refuses to modify a page whose before-image is not durable (bounded to explicit transactions — benchmarks unchanged). **Header page now WAL-logged** via a sentinel record (offset 0 is outside the page numbering), closing the `BEGIN; DELETE; ROLLBACK` divergence that left `TBL_NROWS` decremented while the rows came back — **WAL format v2 → v3**, v2 still accepted on recovery. **WAL dedup list grows** instead of capping at 64, so a large transaction is no longer silently unrollback-able; refusing the write was tried and rejected (callers ignore `page_write`'s return, and a garbage page spins `tbl_insert`'s tail-walk — the suite hung). `wal_rollback` now reports a partial restore. **Recovery runs under a non-blocking `LOCK_EX`** rather than unlocked, so opening a database no longer destroys another process's in-flight transaction. Unchecked replay seeks fixed. `test_wal_overflow` rewritten — it had encoded the defect as correct. Gates: **935 tests** (+10), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean, suite wall time 0.5s. `dist/patra.cyr` at 6260 lines. |
| 1.13.3 | 2026-08-18 | **S0 batch 2 — `BEGIN`…`COMMIT` gave no cross-process isolation past its first statement.** `DB_TX` was consulted only by begin/commit/rollback, so every `_exec_*` and the query path released the transaction's flock on the way out (non-counted, so one unlock is total), and `_patra_query_exec`'s `patra_lock_sh` downgraded EX→SH first. Another process could take `LOCK_EX` and commit mid-transaction; a later `patra_rollback` then wrote before-images over its committed pages. Fixed with `_tx_unlock`/`_tx_lock_sh` (no-op while `DB_TX` set) across **47 unlock sites + 1 lock_sh**, spanning the eleven `_exec_*` paths, `_patra_query_exec` and `_patra_insert_row_impl`; the 13 `patra_lock_ex` sites deliberately left alone (re-acquiring a held exclusive lock is a harmless no-op). Regression test probes lock state from a second open file description and fails 4 assertions without the fix. **Closes the 2026-04-21 audit §3.5 action, which had never been dispositioned or run.** Also trimmed `cyrius.cyml` 75→53 lines (a manifest is not a changelog). Gates: **925 tests** (+10), 7/7 fuzz, libro 15/15, vidya 19/19, benchmarks unchanged, lint 0-warn, vet/deny clean. `dist/patra.cyr` at 6152 lines. |
| 1.13.2 | 2026-08-18 | **S0 batch of the 1.13.x repair arc — three memory-safety defects reachable from plain SQL, all returning `PATRA_OK`.** Row-geometry guard at `tbl_create` (`PATRA_ERR_ROWSZ`, a code declared since the beginning and never used) closing a 24-byte page-buffer overflow on any table whose row exceeds `PAGE_SIZE - DP_DATA`; up-front SET type validation in `tbl_update` closing a 256-byte write at an 8-byte INT offset (validated before any row is touched, so no partial update); and `MAX_SET_ITEMS = 15` on `_parse_update`'s SET list — **deliberately not `MAX_COLS`**, since 32 entries still overrun `PR_WHERE`. All three reproduced with standalone programs before fixing; each has a regression test verified to fail without its fix. Also: `dist/patra.deps` restored to 12 leaves (`sakshi` had been missing since ≥1.12.11 — root cause is `cyrius distlib`'s unanchored `[deps.` scan matching comment prose, filed upstream; bundle byte-identical), CHANGELOG [1.13.1]'s 894→893 test count and "ten dist/ bundles" corrected, roadmap rewritten around the repair arc, ADR-0001 re-verified under 6.5.27. Gates: **915 tests** (+22), **7/7 fuzz**, libro 15/15, vidya 19/19, benchmarks within noise, lint 0-warn, vet/deny clean, clean-tree DCE build. Binary 290,376 → **290,392 bytes** (+16, the guards). `dist/patra.cyr` at 6124 lines. |
| 1.13.0 | 2026-08-12 | **Zero `[deps.*]` blocks — `[deps.sakshi]` (2.4.2) removed and moved to `[deps].stdlib` (folded 2.4.10); cyrius `6.4.65` → `6.5.19`.** The old pin was actively downgrading consumers: patra is itself folded into the stdlib, and `cyrius deps` overlays a git dep on top of the snapshot on *every build*, so a folded module was forcing an eight-releases-stale sakshi onto anything reaching it transitively (`agnosai -> bote -> libro -> patra -> sakshi 2.4.2`). agnosai carried a defensive counter-pin for several releases because of it; bote still does until this is folded into a cyrius release. Nine-minor toolchain jump needed no source changes to build or pass. `src/lib.cyr` + `src/wal.cyr` reformatted for the 6.5.19 formatter (pre-existing drift) — the `wal.cyr` hunk indents `#ifdef`/`#else`/`#endif`, **probed first** since a column-sensitive preprocessor would silently pick the wrong branch in `_wal_gen_salts`'s getrandom/agnos selection, which no Linux test run would catch; both forms take the same branch. Gates: **893 tests**, **7/7 fuzz**, benchmarks clean, fmt+lint 0-warn across 15 files, vet/deny clean, `lib/` diffs clean against the 6.5.19 snapshot after sync *and* after build. `dist/patra.cyr` regenerated at 6081 lines (v1.13.0). |
| 1.12.11 | 2026-07-16 | **Toolchain-pin patch — cyrius `6.3.5` → `6.4.64` (first 6.4.x; latest released, verified published with tarball assets).** Source-change-free (the `dist/patra.cyr` diff is the one-line version header); `cyrius.lock` re-resolved under the new pin (105 → 106 deps). Binary 282,240 → **273,752 bytes** (−8,488 — entirely cyrius codegen improvement across the 6.3.5 → 6.4.64 span, zero patra source changed). Also flushed audit-found doc-sync debt (two passes — an adversarial diff review caught a second stratum the first pass missed): README `[deps.patra]` example tag (sat at 1.12.7 through three cuts — a repeat of the 1.12.2–1.12.5 miss), doc-health.md ledger (stale at v1.12.6), requests/README.md open-list (argonaut P1 archived but still listed), this file's Status line (stale at v1.12.7) plus its interior current-claims (Tests/cross-build pins, sakshi dep row, source line counts, consumers table missing argonaut), the v1.12.8 snapshot-fix ripple (README / roadmap / arch notes 002–003 / this file's thread-safety contract still described the closed lazy-readback TOCTOU as live), and ADR-0001's missing 6.4.64 annotation. sakshi stays 2.4.2 (2.4.6 upstream is additive; deferred, no consumer need). Gates: **893 tests**, **7 fuzz**, **40 benchmarks** (no regression — `insert_1k` 21.6 µs vs 22.3 at v1.12.7, `read_scan_4t_par` 135.1 µs vs 139, `dedup_insert_row_or_ignore_500` 9.7 µs vs ~10 at v1.12.6), libro 15/15, vidya 19/19, lint 0-warn (src + dist), aarch64 + agnos cross-builds clean, clean-tree `CYRIUS_DCE=1` build. `dist/patra.cyr` at 6083 lines. |
| 1.12.10 | 2026-07-13 | **A single quote in a consumer-built `INSERT`/`WHERE` value no longer corrupts or drops the row — the SQL tokenizer now implements standard `''` escaping, plus a new `patra_quote_str` helper (argonaut/libro, P1).** libro's `patrastore_append` builds each audit row by raw string interpolation; a `'` in a service/action/detail field made the `INSERT` malformed → `PATRA_ERR_SYNTAX` → the record was silently dropped, diverging the on-disk audit chain from the in-memory one (third consumer to hit this wall). Fix: the tokenizer (`src/sql.cyr`) treats a doubled `''` as one escaped quote, spans the whole literal, and collapses `''`→`'` **in place** (only trails after the first escape → no-`''` literals stay zero-copy); `patra_exec`/`patra_query` copy the SQL first when a `''` is present (via a linear `_sql_has_dq` scan) so the caller's buffer is never mutated (prepare already owns its copy). New `patra_quote_str(dst, src, srclen)` doubles quotes for string-building consumers; binds (`patra_bind_text`) are unaffected — they never pass through the SQL string. `INSERT`, `UPDATE … SET`, and `WHERE` literals all benefit. Gates: **893 tests** (+8, `test_exec_quote_escaping`), 7 fuzz (incl. the SQL parser fuzzer), libro 15/15, vidya 19/19. `dist/patra.cyr` at 6083 lines. Toolchain pin unchanged (6.3.5). Resolves + archives `requests/2026-07-13-argonaut-audit-insert-value-escaping.md`. |
| 1.12.9 | 2026-07-06 | **`.patra` file opens now work on agnos (and any non-Linux target) — routed through the stdlib `file_open` ABI bridge instead of raw `sys_open` (owl).** owl's sit-backed VCS change-marker gutter failed on the agnos kernel with `patra: cannot open or create file`, reading every line as "added" because the object store never opened. |
| 1.12.8 | 2026-07-03 | **TEXT/BLOB result readback no longer escapes the query's flock window — result sets are now true snapshots (yeo-cy-test).** `patra_query` copied only each variable-length cell's on-disk byte-ref (page + len) into the result set and **released its shared flock before returning**; the payload was read **lazily and unlocked** by `patra_result_read_text`/`read_bytes` → `_bytes_read_chain`. Under the v1.12.0 connection-per-thread model a writer on another handle could `UPDATE`/`DELETE` the row in the gap between query and readback — freeing/overwriting those pages — so the reader got a torn/stale value returned as `PATRA_OK` (fixed-width `INT` columns were always safe; this only hit `TEXT`/`BYTES`). Fix: new `_rs_materialize` (`src/lib.cyr`) snapshots every `TEXT`/`BYTES` cell of the final result into an owned heap buffer **while the shared flock is still held** (now held through `ORDER BY`/`LIMIT`/projection — all in-memory — and released at each return); the chain field's `BR_PAGE` slot then holds a heap pointer, so `read_text`/`read_bytes` become pure memcpys (safe against later writers; `db` arg now unused) and `patra_result_free` frees the buffers. No API change; the flock is fully released before `patra_query` returns (no read-lock-across-iteration liveness cost, no leaked-lock risk). Trade-off: payloads read eagerly at query time (standard snapshot cost). Gates: **885 tests** (+6; `test_text_readback_snapshot` deterministically reuses freed pages and asserts the snapshot — verified to fail pre-fix), lib-only. `dist/patra.cyr` at 5947 lines. |
| 1.12.7 | 2026-06-29 | **Per-handle tail-page cache — P2 table-cache race fix + cyrius `6.2.44` → `6.3.5`, sakshi `2.4.0` → `2.4.2`.** The insert tail-page cache (`_tbl_lp_idx` / `_tbl_lp_page`, `src/table.cyr`) was a process-global single entry shared across every db handle. Under the v1.12.0 P2 connection-per-thread model, one handle's insert could read **another handle's** cached `(table-index, page)` — and since a page number is meaningful only within one file, a second handle over a *different* file with a table at the same directory index hit the stale entry and wrote outside its own page chain (the row vanished from a later scan). Moved into the db handle (`DB_LP_IDX` / `DB_LP_PAGE` / `DB_LP_GEN`; handle 64 → 88 B) and **gen-gated** against `HDR_COMMITGEN`: `tbl_insert` takes the handle's 3-word cache pointer and trusts a cached page only for the same table index at the current on-disk commit gen (`_pc_refresh` re-reads it per locked op), so a cross-handle/process commit misses and walks the chain afresh — also closing a latent cross-process staleness the old per-process global had. `_db_hdr_commit` carries the gen forward across a handle's own commit (O(n), no regression); DELETE/DROP/ALTER reset the entry. Closes the 2026-06-28 yeo-cy-test issue (archived). sakshi bump is additive agnos-only fixes (no API change). Gates: **879 tests** (+9; verified to fail against a simulated process-global cache), **7 fuzz**, **40 benchmarks** (no regression — `insert_1k` 22.3 µs, `read_scan_4t_par` 139 µs), libro 15/15, vidya 19/19, lint 0-warn. `dist/patra.cyr` at 5865 lines. Binary 282,240 bytes. |
| 1.12.6 | 2026-06-25 | **`patra_insert_row_or_ignore` — `OR IGNORE` on the BYTES write path (sit).** New sibling of `patra_insert_row` (same signature, additive/non-breaking): if the table's indexed column already holds the row's key, skip the insert and return `PATRA_OK` with `patra_rows_affected` `0` (ignored) / `1` (inserted) — the v1.11.3 split, on the one write path that carries BYTES. The conflict is probed (INT: `btree_search`; STR: hash candidates + `_memeq256` collision filter) **before** the content chain is allocated, so a duplicate costs one index probe and zero chain work. Removes sit's pre-flight `db_object_has` SELECT on clone / fetch / push / `add`; unblocks sit **P-11**. `_patra_insert_row_impl` gained an `or_ignore` flag (`patra_insert_row` passes `0`, behavior unchanged). Also **fixed** an INT-index `OR IGNORE` tombstone bug (a deleted-then-reinserted INT key false-hit → silent dropped write) in both this new path and the pre-existing SQL `INSERT OR IGNORE`; the INT probe now filters `-1` tombstones like the STR branch (found by the release's adversarial review). Perf: `dedup_insert_row_or_ignore_500` **10.2 µs** vs `dedup_select_then_insert_row_500` **260.5 µs** (~26×), edging SQL `dedup_insert_or_ignore_500` ~17 µs by skipping tokenize/parse. Gates: **870 tests** (+36), **7 fuzz**, **40 benchmarks** (+2; `insert_1k` ~22 µs unregressed), libro 15/15, vidya 19/19, lint 0-warn, aarch64 + agnos cross-builds clean. `dist/patra.cyr` at 5803 lines. Binary 281,728 bytes. |
| 1.12.5 | 2026-06-25 | **cyrius pin `6.2.28` → `6.2.44` + agnos port finished.** The WAL's four `sys_unlink(wal_path)` sites (`wal_commit`, `wal_rollback` ×2, `wal_recover`) routed through `lib/io.cyr` `xunlink` — per-target ABI (agnos `(path,pathlen)`, win `-1` stub, Linux/macos/aarch64 unchanged), so `cyrius build --agnos src/lib.cyr` now cross-builds **warning-free** (was 4× `'sys_unlink' expects 2 arguments, got 1`) and the Windows `undefined function 'sys_unlink'` warning is gone too — the documented mechanical tail of the 1.12.2 agnos sweep. Both upstream-tracking issues confirmed dead & archived: agnos cross-target ABI (agnos 1.46 added `lseek`/`flock` — no mmap backend needed) and `cyrius distlib` blank-lines (`cyrius lint dist/patra.cyr` 0 warnings under 6.2.44). Gates: **834 tests**, **7 fuzz**, **38 benchmarks** (no regression — `insert_1k` ~23 µs, `read_scan_4t_par` ~138 µs), libro 15/15, vidya 19/19, lint 0-warn, aarch64 + agnos cross-builds clean. `dist/patra.cyr` at 5713 lines. Binary 279,728 bytes. |
| 1.12.4 | 2026-06-23 | **Windows syscall-ABI correctness — WAL getrandom.** Completes the 1.12.2 flock/fdatasync/getrandom sweep for Windows: `_wal_gen_salts` drew CSPRNG salts via a raw `syscall(SYS_GETRANDOM, …)`, but Windows has no raw getrandom syscall (peer omits the constant; randomness routes through `bcryptprimitives.dll!ProcessPrng`). Under `#ifdef CYRIUS_TARGET_WIN` it now calls the `sys_getrandom()` wrapper; every other target keeps the raw syscall with its peer-supplied constant. Source-only; Linux/macos/aarch64/agnos byte-identical (834 tests); `cyrius build --win` now links the WAL path. |
| 1.12.3 | 2026-06-21 | **agnos syscall-ABI correctness — WAL salt timestamp.** Follow-up to 1.12.2: the WAL salt fallback still issued a raw `syscall(201)` (Linux `time()`), which mis-dispatches on the agnos ring-3 target (no #201). Under `#ifdef CYRIUS_TARGET_AGNOS` it now reads `time_unix` #46 from the syscall peer; Linux keeps #201. The last raw Linux syscall number in patra's agnos-reachable path is gone. Source-only; Linux/macos/aarch64 byte-identical. |
| 1.12.2 | 2026-06-20 | **agnos syscall-ABI correctness — flock/fdatasync/getrandom.** patra's seek-based storage hardcoded Linux x86_64 syscall numbers wrong on the agnos ring-3 target. Under `#ifdef CYRIUS_TARGET_AGNOS`: `flock` #59 / `lseek` #58 now come from the cyrius syscall peer (patra no longer redefines them — a redefinition shadowed the peer); agnos has no per-fd `fdatasync` so durability maps to whole-FS `sync` #12; removed the hardcoded `SYS_GETRANDOM = 318` (Linux number, collided with agnos #45) so it comes from the peer on every target. Linux/macos keep #73/#75. Source-only; Linux/macos/aarch64 byte-identical. First step of the agnos port the 2026-06-18 issue called for. |
| 1.12.1 | 2026-06-19 | **Dependency-refresh patch — cyrius `6.2.22` → `6.2.28`, sakshi `2.2.3` → `2.4.0`.** Source-change-free (the `dist/patra.cyr` diff is the one-line version header). sakshi 2.4.0 is additive (`sakshi_log_kv`); patra's `sakshi_error` / `sakshi_set_level` sites unchanged. Binary 243,728 → **279,456 bytes** — entirely cyrius codegen drift across the toolchain span, not a patra change (host-built on 6.2.29, one ahead of the 6.2.28 pin). Gates: **834 tests**, **7 fuzz**, **38 benchmarks** (no regression — `insert_1k` ~22 µs, `read_scan_4t_par` ~156 µs), libro 15/15, vidya 19/19, lint clean. Reviewed the open agnos cross-target ABI issue (no positional I/O on agnos) — left open pending an owner architecture decision; no code change. |
| 1.12.0 | 2026-06-18 | **Concurrent readers (yeo-cy-test P2) + opt-in page cache + cyrius 6.2.21 → 6.2.22.** `SELECT`s run in parallel — `patra_query`/`patra_query_prepared` no longer take the statement mutex; **~3.6×** read throughput on a 4-thread scan (514 → 143 µs/scan). Model is **connection-per-thread** (each worker its own handle; per-fd flock arbitrates readers/writers across handles + processes; writers single-writer). Made safe by per-thread TLS parse scratch + page slab (`lib/thread_local.cyr`, slots 0–4), a `_pt_alloc_mtx` allocator mutex around the non-thread-safe freelist, and dropping `_patra_lock` from the query path. New module `src/pcache.cyr`: an **opt-in** (`patra_cache_enable`, **default OFF**) shared page cache — Variant I invalidate-on-write + `HDR_COMMITGEN` gen gate; off by default because it's redundant with the OS page cache and its global lock re-serializes readers (~3× slower on tmpfs). `HDR_COMMITGEN` uses reserved header byte 32 (no format break). Old shared-handle model still works. Deferred: eager BYTES/TEXT materialization (pre-existing lazy-read TOCTOU — documented). Gates: **834 tests** (+39), **7 fuzz** (+`fuzz_pcache`), **38 benchmarks** (+2; default path unregressed — `insert_1k` ~21 µs), libro 15/15, vidya 19/19, lint clean. ADRs [0002](../adr/0002-connection-per-thread-concurrency.md) + [0003](../adr/0003-opt-in-page-cache.md), arch notes 001–003. `dist/patra.cyr` at 5682 lines. Binary 243,728 bytes. |
| 1.11.5 | 2026-06-18 | **Atomic insert-returning-id (yeo-cy-test) + cyrius 6.2.19 → 6.2.21.** `patra_insert_returning(db, stmt, out_id)` (run a prepared INSERT, write its assigned AUTOINCREMENT id to `out_id`) and `patra_exec_returning(db, stmt, out_affected)` (run any prepared write, write its affected-row count) capture the value *inside* the same statement-mutex critical section as the write — closing the v1.11.3 readback race where a concurrent write on a shared handle could land between `patra_exec_prepared` and `patra_last_insert_id`/`patra_rows_affected` and make the echo return another worker's value. Out-param `0` ignores it; a non-`PATRA_OK` status writes `0` (no stale leak). Field semantics unchanged — these are the atomic read-with-the-write variants. cyrius pin clears the build-time drift warning. Gates: **795 tests** (+23: `insert_returning`, `insert_returning OR IGNORE`, `exec_returning`), 6 fuzz, 36 benchmarks (no regression — `insert_1k` ~21 µs, `insert_1k_prepared` ~15.3 µs), libro 15/15, vidya 19/19, lint clean. `dist/patra.cyr` at 5321 lines. Binary 239,984 bytes. |
| 1.11.4 | 2026-06-17 | **Thread-safety mutex migrated to stdlib `lib/sync.cyr`.** `_patra_lock`/`_patra_unlock` now call the stdlib portable mutex (`mutex_lock`/`mutex_unlock`; `patra_init` → `mutex_new()`) instead of patra's hand-rolled inline futex — behavior identical on Linux (the stdlib Linux backend is the same `atomic_cas` + `FUTEX_WAIT`/`WAKE` 2-state scheme), with Windows `SRWLOCK` / macOS spinlock backends for free. Closes the v1.11.0 P1 workaround loop (patra filed the missing-portable-mutex gap; cyrius 6.2.x shipped `lib/sync.cyr`, header cites patra's issue). Adds `"sync"` to `[deps].stdlib`. Gates: **772 tests** (incl. `test_concurrency` 4×250 shared-handle stress), 6 fuzz, 36 benchmarks (no regression — `insert_1k` ~21 µs, `insert_1k_prepared` ~14.6 µs), libro 15/15, vidya 19/19, lint clean. `dist/patra.cyr` regenerated. Binary 239,520 bytes. |
| 1.11.3 | 2026-06-17 | **Write-readback API (yeo-cy-test) + cyrius 6.2.1 → 6.2.19.** `patra_last_insert_id(db)` (AUTOINCREMENT id of the last successful INSERT — auto or explicit — à la `sqlite3_last_insert_rowid`; 0 for none / no autoinc col / ignored OR IGNORE; unmoved by UPDATE/DELETE) and `patra_rows_affected(db)` (rows matched by the last INSERT/UPDATE/DELETE, à la `sqlite3_changes`; 1 on insert, 0 on ignored OR IGNORE, WHERE-count on UPDATE/DELETE) close the two LOW yeo-cy-test gaps that blocked using `AUTOINCREMENT` for insert-then-echo REST handlers. Captured at the `_exec_insert`/`_exec_update`/`_exec_delete` choke points (covers `patra_exec`, prepared, `patra_insert_row`); DB handle 48 → 64 B (`DB_LAST_ID`/`DB_ROWS_AFFECTED`); UPDATE/DELETE counts via `_tbl_rows_affected`. cyrius pin clears the build-time drift warning. Gates: **772 tests** (+25), 6 fuzz, 36 benchmarks (no regression — readback `store64`s within noise; `insert_1k` ~22 µs, `insert_1k_prepared` ~14.7 µs), libro 15/15, vidya 19/19, lint clean. `dist/patra.cyr` at 5311 lines. |
| 1.11.2 | 2026-06-14 | **SQL-tokenizer enum namespaced `TK_*` → `SQLT_*`.** patra's internal SQL token enum collided with co-linked tokenizers exporting their own `TK_*` (e.g. vyakarana) under cyrius's flat symbol namespace — an enum-member-vs-`var` collision cyrius does **not** warn — so `TK_IDENT` aliased patra's `TK_EOF = 0` and every SQL identifier tokenized as EOF (discovered downstream in owl 1.4.0). Renamed 247 refs, confined to `src/sql.cyr` + the SQL test; internal-only, no public API change. 747/747 green; `dist/patra.cyr` regenerated. |
| 1.11.1 | 2026-06-12 | **cyrius pin `6.1.15` → `6.2.1` (ecosystem-wide stdlib pin sweep).** No source changes — patra carves out no stdlib modules and its sole external dep (sakshi) is unaffected. Verified green on 6.2.1: `cyrius deps` clean, 747/747, `dist/patra.cyr` regenerated. |
| 1.11.0 | 2026-06-09 | **Thread-safety P1 (yeo-cy-test concurrency milestone) + cyrius 6.0.3 → 6.1.15.** A shared db handle is now safe across threads: a process-global futex mutex (`_patra_mtx`, `atomic_cas` + `FUTEX_WAIT`/`WAKE`) serializes every auto-commit statement op (`patra_exec` / `patra_query` / `patra_prepare` / `patra_exec_prepared` / `patra_query_prepared` / `patra_insert_row`). Process-global on purpose — the racing scratch (`_sql_toks` / `_sql_pr`) is process-global across all handles, so a per-DB lock would leave a two-handle race. Consumers drop their external `g_db_lock`. Caveat: explicit `patra_begin … patra_commit` spans are **not** internally serialized (left unlocked) — keep transactions single-threaded. Adds the `atomic` stdlib dep. Gates: **747 tests** (+4, `test_concurrency` 4×250 stress), 6 fuzz, 36 benchmarks (no regression — mutex within noise), libro 15/15, vidya 19/19, lint clean, `src/lib.cyr` aarch64 cross-build clean. `dist/patra.cyr` at 5215 lines. DCE demo 237,128 bytes. |
| 1.10.3 | 2026-05-27 | **Bind parameters (yeo-cy-test HIGH) — closes the 1.10.x arc (5/5).** `?` placeholders + `patra_bind_int` / `patra_bind_text` (sqlite3_bind_* shape); parser marks a `COL_PARAM` slot, `_apply_binds` substitutes the bound value into the restored parse result before exec (downstream sees plain COL_INT/COL_STR). **Closes the SQL string-injection / escaping hole** — bound values are written/compared as bytes, never reparsed as SQL (regression-tested with a quote+`DROP TABLE` payload). `patra_exec`/`patra_query` reject `?` directly (`PATRA_ERR_PARAM`). `patra_bind_blob` deferred (BYTES stays `patra_insert_row`-only). Gates: 743 tests, 6 fuzz (+14 bind invariants), 36 benchmarks (no regression), libro 15/15, vidya 19/19, lint clean. `dist/patra.cyr` at 5130 lines. |
| 1.10.2 | 2026-05-27 | **TEXT column type (yeo-cy-test MEDIUM) — 1.10.x arc patch 2 of 3.** `CREATE TABLE t (body TEXT)` / `ALTER … ADD COLUMN body TEXT`: variable-length, SQL-writable text (string literals in INSERT/UPDATE), stored in the BYTES chain-page infra (16-byte ref), read via `patra_result_get_text_len` / `patra_result_read_text`. Lifts the 256-byte STR cap. WHERE + CREATE INDEX on TEXT rejected (variable-length); BYTES stays binary/programmatic — TEXT/BYTES mirrors SQLite TEXT/BLOB. Chain cleanup via `_col_is_chain`. Gates: 711 tests, 6 fuzz (+10 TEXT invariants), 36 benchmarks (no regression), libro 15/15, vidya 19/19, lint clean. `dist/patra.cyr` at 4986 lines. |
| 1.10.1 | 2026-05-27 | **AUTOINCREMENT / rowid (yeo-cy-test LOW) — 1.10.x arc patch 1 of 3.** `CREATE TABLE t (id INT AUTOINCREMENT, …)`; INSERT omitting the column (column-list) or supplying `0` (positional) gets the next id = `max + 1`, explicit non-zero honored. INT-only, one per table, composes with `OR IGNORE`. Additive backward-compatible `SCH_AUTOINC_COL` schema marker (no format break). Feature shipped as a patch to keep the yeo-cy-test batch in the 1.10 line (precedent: 1.6.1, 1.7.1). Gates: 680 tests, 6 fuzz (+13 autoinc invariants), 36 benchmarks (no regression), libro 15/15, vidya 19/19. `dist/patra.cyr` at 4912 lines. |
| 1.10.0 | 2026-05-27 | **Consumer-driven feature release (yeo-cy-test).** Column-list INSERT — `INSERT INTO t (a, b) VALUES (…)` binds values by name in any order; omitted columns take their zero/empty default; positional INSERT unchanged (MEDIUM blocker). sakshi transitive-dep packaging documented in README § Dependencies + `cyrius.cyml` (LOW blocker — cyrius doesn't resolve transitive deps, so consumers must replicate `[deps.sakshi]`). cyrius pin 6.0.1 → 6.0.3 (also heals the 6.0.1 0-byte-lockfile regression). Gates: 652 tests, 6 fuzz (+20 column-list invariants), 36 benchmarks (no regression), libro 15/15, vidya 19/19. `dist/patra.cyr` regenerated at 4894 lines. Deferred: bind parameters (HIGH), TEXT/VARLEN (MEDIUM), rowid (LOW). |
| 1.9.5 | 2026-05-21 | **Cyrius 6.0 toolchain bump (pin-only patch).** `cyrius` pin 5.11.4 → 6.0.1 — patra's first major-version cyrius bump. Cyrius 6.0 renames the named compiler (`cc5` → `cycc`, `cc5_aarch64` → `cycc_aarch64`); patra's CI invokes the `cyrius` CLI wrapper, so no workflow surgery was required (pattern-matched against agnosys commits `4588938` + `b1e9eca`, which had to migrate `cc5 --version` + `cc5_aarch64` call sites). All gates green: lint 0, 620 tests, 6 fuzz, 35 benchmarks (no regression), libro 15/15, vidya 19/19, `src/lib.cyr` aarch64 cross-build clean. `dist/patra.cyr` regenerated at 4785 lines. |
| 1.9.4 | 2026-05-11 | **Stdlib `: i64` return-type annotation pass.** Every public fn in `src/*.cyr` carries a `: i64` return-type annotation. Mechanical parse-only pass tracking cyrius's v5.11.x annotation arc (REAL TYPE SYSTEM); zero runtime / codegen change. Pin 5.8.64 → 5.11.4. |
| 1.9.3 | 2026-05-05 | **sakshi tag + path corrections; pin 5.7.48 → 5.8.64** ahead of cyrius's v5.8.65 stdlib foldin. sakshi dep tag 0.9.0 → 2.2.3 and `modules` path `"sakshi.cyr"` → `"dist/sakshi.cyr"` (canonical convention). 620 / 620 asserts pass against the new pin. |
| 1.9.2 | 2026-04-30 | **Lint / fmt clean surface — pre-existing pollution flushed.** Banner-comment unicode → ASCII across `tests/tcyr/patra.tcyr` + `tests/bcyr/patra.bcyr` + four `fuzz/*.fcyr` files (1558 `─` + 39 `—` + 27 `→`). Kills 38 byte-length lint warnings; brings `patra.tcyr` 134,107 → ~131,000 bytes under cyrfmt/cyrlint's 128 KB buffer cap (root cause filed at [`issues/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md`](issues/archive/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md)). 27 more `SYS_CLOSE/READ/WRITE` callsites migrated to stdlib wrappers. |
| 1.9.1 | 2026-04-27 | **aarch64 portability + pin 5.7.8 → 5.7.48** (40 patches; the longest minor in cyrius history). Migrated 9 raw `syscall(SYS_OPEN/SYS_UNLINK, …)` sites in `src/{jsonl,file,wal}.cyr` onto `sys_open` / `sys_unlink` stdlib wrappers — aarch64's syscall table omits both legacy numbers (kernel exposes only AT-variants on arm64). `build/patra-aarch64` first produces a valid ARM aarch64 ELF — unblocks downstream consumers (yukti, vidya, sit, libro) that need to cross-compile through patra. Pass-through on x86_64. |
| 1.9.0 | 2026-04-25 | **BREAKING: `json_build` → `patra_json_build` rename.** Clears a silent collision with `lib/json.cyr::json_build/1` (the general pairs-vec utility) — cyrius v5.7.9 surfaces this as a `warning: duplicate fn` at registration time. Toolchain pin 5.6.39 → 5.7.8. New `scripts/version-bump.sh` keeps `VERSION` + `cyrius.cyml package.version` + `CLAUDE.md` Version line + a CHANGELOG stub in lockstep. |
| 1.8.3 | 2026-04-24 | Release-prep pass — fmt clean, lint 0 warnings across 11 src files, `dist/patra.cyr` regenerated at 4771 lines. |
| 1.8.2 | 2026-04-22 | **Three perf optimizations.** (1) **4 KB page-slab allocator** (`pg_alloc` / `pg_free` in `src/file.cyr`) — LIFO stack of pre-allocated PAGE_SIZE buffers replaces `fl_alloc(PAGE_SIZE)` at ~45 hot sites; cap PG_SLAB_MAX=32 with freelist fallback. (2) **Word-at-a-time `_memeq256`** in `src/row.cyr` for INSERT OR IGNORE STR conflict-probe verify (32 × 8-byte loads vs 256 × 1-byte). (3) **Prepared statements** — parse once, dispatch many; 22 µs → 14 µs per repeated INSERT (≈36% faster). |
| 1.8.1 | 2026-04-21 | Cyrius pin raised to 5.6.39. |
| 1.8.0 | 2026-04-20 | **Group commit / batched fsync** — opt-in `PATRA_SYNC_BATCH` mode (`patra_set_sync_mode` / `patra_flush`) auto-flushes every 64 writes; ~64× faster on real-disk inserts (19.5 ms → 306 µs). |
| 1.7.1 | 2026-04-19 | **STR-keyed B+ tree indexes** via djb2-64 hash + verify-on-hit. ~21% faster equality select vs scan; INSERT OR IGNORE on STR matches INT at 16 µs/attempt on dedup hit. |
| 1.7.0 | 2026-04-18 | **`INSERT OR IGNORE INTO …` SQL syntax** — ~18× faster than SELECT-then-INSERT workaround on dedup-hit. |
| 1.6.1 | 2026-04-17 | `patra_result_get_str_len` — unblocks sit dropping its `strnlen` defensive wrapper. |
| 1.6.0 | 2026-04-16 | **`COL_BYTES` variable-length binary column.** Chain-page storage (`BY_DATA_MAX = 4072`), programmatic `patra_insert_row` / `patra_result_read_bytes` API, chain cleanup on DELETE / DROP / ALTER DROP. `BYTES` keyword (canonical), `BLOB` legacy alias. Unblocks sit's loose-file → patra-backed object store migration. |

Full history in [`../../CHANGELOG.md`](../../CHANGELOG.md). Pre-1.6 narrative in [`completed-phases.md`](completed-phases.md). Forward-looking items in [`roadmap.md`](roadmap.md).

## CI / verification hosts

- **CI**: x86_64 Linux only — `cyrius build` + **format check** (per-file loop, added v1.13.7) + lint (**hard gate** since v1.10.1 — any `warn` fails) + **no raw syscalls / numeric open flags** (v1.15.0; comment-stripped scan of `src/`, `tests/`, `fuzz/`, `programs/`, mutation-verified) + 2787 tests (`--timeout 300`; count at v1.17.10) + the **no-`patra_init` process** (`patra_uninit.tcyr`, v1.16.1) + **the heap taken back between two calls** (`patra_reset.tcyr`, v1.17.6) + **a process with few thread-local slots left** (`patra_slots.tcyr`, v1.17.7) + **the agnos arms run on Linux and the agnos cross-build** (`tests/agnos_flush.cyr`, v1.17.3, mutation-verified) + **test-count-vs-state.md assertion** + 9 fuzz + 47 benchmarks + libro + vidya integration + **all of these tests, harnesses and programs again in the optimized build** (`CYRIUS_RELEASE=1`, v1.17.10, mutation-verified; red with a toolchain that does not know the switch) + **`dist/` sync and sidecar-leaf check** + **no dangling links between the docs** (v1.16.2; out-of-repo links skipped, four historical ones allowlisted) + **version consistency** across VERSION / cyrius.cyml / CHANGELOG top entry / README `[deps.patra]` tag / dist header (the last four added v1.13.7, each verified to fail when it should). Toolchain installed via the upstream `install.sh`, version sourced from the `cyrius.cyml` pin; deps resolved via `cyrius deps`.
- **Release**: tag-driven on `[0-9]*`; verifies `VERSION == cyrius.cyml package.version == git tag`; ships source tarball + `dist/patra.cyr` bundle + DCE demo binary + SHA256SUMS. Same `install.sh` toolchain step as CI.
- **aarch64**: verified by hand, not in CI. Since v1.15.0 the unit suite, all 8 fuzz harnesses and the 3 programs build warning-free for aarch64 and run green under `qemu-aarch64` on the verification host (at v1.17.10 under 6.8.8 and at v1.17.9 under 6.8.6 the five test files, 9 / 9 and 3 / 3 there; at v1.17.8 under 6.8.5 the five test files there and on pi, 2787 / 2787, and 9 / 9, 3 / 3 there; at v1.17.7 under 6.8.2 the five test files there and on pi, `patra_slots` 8 / 8 among them, fuzz and programs not re-run; re-run at v1.17.6 under 6.8.0: 2739 / 2739, `patra_reset` 41 / 41, `patra_uninit` 24 / 24, 9 / 9, 3 / 3, the first three on pi too; at v1.17.5 the same, and on pi; at v1.17.4 under 6.8.0: 2534 / 2534, `patra_uninit` 24 / 24, 8 / 8, 3 / 3; at v1.17.3 under 6.7.21: 2502 / 2502, `patra_uninit` 24 / 24, 8 / 8, 3 / 3; at v1.17.1 under 6.7.18: 2497 / 2497, `patra_uninit` 24 / 24, 8 / 8; at v1.17.0 2224 / 2224, 24 / 24, 8 / 8, 3 / 3; at v1.16.3 under 6.7.10: 1645 / 1645, `patra_uninit` 18 / 18, 8 / 8, 3 / 3; at v1.16.5, built by a cyrius 6.7.15 lane tree, 1752 / 1752 there and on pi, every harness and the bench passing; at v1.16.6 under 6.7.10, 2075 / 2075 and `patra_uninit` 18 / 18 under `qemu-aarch64`). Before 1.15.0 most of them did not compile there.
- **agnos, macOS (x86_64 + arm64 Mach-O)**: cross-built (agnos in CI since v1.17.3, macOS by hand), never run in this repo (the cyrius 6.7.14 stdlib lane ran the suite on ecb and ach at v1.16.4: 1,566 / 1,567, one fixture row, recorded in CHANGELOG [1.16.4]; the cyrius 6.7.15 lanes at v1.16.5: 1,675 / 1,675, every other harness passing). **Windows PE**: cross-built by hand; the suite run on Windows hardware (cass) at v1.16.3, built by cyrius 6.7.12, and at v1.16.4, built by the cyrius 6.7.14 release tree (1,565 / 1,565); at v1.16.5 1,672 / 1,672 and every other harness, `fuzz_bytes` included (CHANGELOG [1.16.5]) — not in CI. Per-target gaps: [`roadmap.md` *Platforms*](roadmap.md#platforms--what-patra-guarantees-where).

## Known footguns / latent issues

- **Windows (PE): treat it as single-writer.** Since cyrius 6.6.9 writes are flushed (`FlushFileBuffers`) and `O_NOFOLLOW` / `O_EXCL` have their POSIX meaning. Built by a cyrius before 6.7.12 (the pin was 6.7.10 until v1.17.0; it is now 6.8.8, which has every fix below) `flock` returns -1: no cross-process locking, and WAL recovery never runs (it replays only under an acquired `LOCK_EX`). Built by 6.7.12 or later, `xflock` is `LockFileEx` and recovery runs, and v1.16.3 reads a contended open correctly (run on cass) — **but** `_xflock_win` drops and re-takes a lock a handle already holds, and every statement inside a transaction re-takes `LOCK_EX`, so a writer waiting on another handle runs in the middle of the transaction: on cass 20 of 60 rows were lost, each INSERT returning `PATRA_OK`. A cyrius stdlib defect, reported (`roadmap.md` *To file upstream*) and fixed in cyrius 6.7.13 (a re-taken lock stays held); built by it, the row passes on cass (v1.16.4's run).
- **agnos before 1.57.7: contended `flock` did not wait**, so locks did not hold across processes, and since v1.16.0 a process whose `BEGIN` did not get its lock could have its live WAL replayed by another. agnos 1.57.7 made `#59` block (patra's v1.15.0 filing, resolved and archived in agnos). Not run by patra.
- **The per-statement WAL probe** (v1.16.0) costs one failed `open(2)`, about 2.5 us here — the largest share on the smallest statements (+26 % on `dedup_insert_row_or_ignore_500`). A free alternative is in `roadmap.md`.
- **A file in which a named index has been created cannot be opened by patra before 1.17.0** (header version 2, by design: an older patra would not maintain the index), and it stays version 2 after the index's table or column is dropped. A file no named index was ever created in is unchanged. There is no `DROP INDEX`, and no rebuild of a live named index (see the autocommit item below).
- **Outside a transaction a multi-row UPDATE / DELETE refused part-way, or killed, keeps what it did** (the rows it reached). The statement fails, the file keeps a well-formed free list and readable values, every row stays findable, and running it again completes it (v1.17.1); autocommit has no undo, and this holds for a kill, not for a power loss, which can reorder writes not yet synced. Inside a transaction COMMIT rolls such a statement back. An ALTER is whole or not at all since v1.17.1. An index left out of step with its rows still gives right answers (the lookup scans), slowly, until `CREATE INDEX` rebuilds the primary or an ALTER ADD / DROP COLUMN a named one. Recorded in `roadmap.md`.
- **ALTER ADD / DROP COLUMN needs room in the file for a second copy of the table** while it runs (v1.17.1); the old pages go to the free list.
- **An autocommit statement whose sync fails has been applied.** It returns `PATRA_ERR_IO` but is not undone (autocommit has no undo); retrying an `INSERT` on that error inserts it twice. The handle then reports the failure from `patra_flush` / `patra_close` until reopened (`DB_SYNC_ERR`).
- **The opt-in page cache serves one path per database** (v1.17.1): a second handle that opened the same file by another spelling of its path reads without the cache, since the stdlib names no device / inode to prove they are one file. Recorded in `roadmap.md`.
- **An index that lost an entry under 1.17.1 to 1.17.4 stays short of it.** A process killed inside an autocommit statement, or a write that failed in one, followed by an `INSERT` or `UPDATE` to the same key, could leave two rows with one entry; a lookup cannot tell. `CREATE INDEX ON t (col)` rebuilds the primary, ALTER ADD / DROP COLUMN every index (v1.17.5 stops it happening).
- **Two equal index entries make every lookup of that key read the table** (v1.17.5). A killed `INSERT` run again leaves such a pair; right, and slow until the index is rebuilt.
- **A thread that ends without `patra_thread_release()` leaves about 37 KB allocated for the life of the process** (v1.17.4 added the call; the stdlib runs nothing at a thread's end, so patra cannot do it unasked). A fixed pool is unaffected.
- **A handle whose pointer went with `alloc_reset()` cannot be closed** (v1.17.6 made the rest survive one). The handle is good and its descriptor open; a transaction left on it keeps the file's lock, and the next statement on another handle waits for good. Close it first (README, architecture note 007).
- **`patra_init` in a loop, once a thread has been started, still installs a new TLS block at each call on Linux** and loses the old one, 46 KB. Once is enough, a reset between or not.
- **A program whose other libraries claim more than 99 of the 112 thread-local slots cannot use patra** (v1.17.7 refuses in `patra_init`, where it crashed). Nothing gives a slot back, so the order of the first calls decides who goes without; call `patra_init` early.
- **`patra_initialized()` is process-wide; a TLS block is per thread.** A foreign thread that skipped `thread_local_init()`, or a main thread after `patra_init` ran only on a worker, still faults in `patra_open`. Both break the documented contract.
- **A refused WAL left on disk** (foreign, bad magic) is re-checked by every statement and makes every reader take the exclusive lock until an operator removes it. Recorded in `roadmap.md`.

## Resolved (archived)

- **`jsonl_append` to a pipe on macOS returned `PATRA_ERR_IO`** — **resolved in patra 1.17.5** without the errno name this file said it needed: an fd with no position has nothing to sync. It was the Intel Mac only (an arm64 one answers `EINVAL`), and a Windows console.
- **A `STR` holding a NUL matched its prefix and not itself** (bhava, 2026-12-09) — **resolved in patra 1.17.1**: refused, `PATRA_ERR_PARAM`, wherever a `STR` is stored or compared. Moved to [`issues/archive/2026-12-09-str-value-holding-a-nul-matches-its-prefix.md`](issues/archive/2026-12-09-str-value-holding-a-nul-matches-its-prefix.md).
- **Footguns this file carried that v1.17.1 fixed**: a failed page read in a read-modify-write path not reported; `patra_rollback`'s false `PATRA_ERR_FULL`; two copies of one database under the page cache; an ALTER that kept half its rows. CHANGELOG [1.17.1].
- **The seven consumer-filed issues open at v1.16.6** — **resolved in patra 1.17.0**: descriptors not close-on-exec
  and the WAL path leaked per open (sit 1.12.2), a failed before-image read logged as zeros (majra 2.12.3), files
  created `0644`, an INSERT whose page write failed reporting success (with the ~20 other discarded `page_write`
  results), an over-length STR literal clamped, and the newest-rows listing reading every row (agnostic). All moved to
  [`issues/archive/`](issues/archive/), each with its resolution block; CHANGELOG [1.17.0].
- **A header re-read by a statement was never verified, and a 0 handle or result set was dereferenced** — **resolved in patra 1.16.2** (both found by the 1.16.1 review). Every statement verifies its re-read header after WAL recovery; handle calls refuse a 0 handle, result accessors a 0 result set or an out-of-range cell. See CHANGELOG [1.16.2] for the rest of that release's fixes.
- **`patra_open` died with SIGSEGV without `patra_init`** — **resolved in patra 1.16.1** (filed from libro 2.10.8). Fails closed: `patra_open` and `patra_cache_enable(1)` refuse until `patra_init` has succeeded, and `patra_init` itself fails closed on a refused allocation; `patra_initialized()` is public. Moved to [`issues/archive/2026-10-14-patra-open-faults-without-patra-init.md`](issues/archive/2026-10-14-patra-open-faults-without-patra-init.md).
- **`CREATE TABLE` answered `PATRA_ERR_FULL` for an existing table at 63 tables** — **resolved in patra 1.16.1** (filed from libro 2.10.8), with the `ADD COLUMN` twin at 32 columns, and `tbl_find` bounded to 63 slots so the reorder cannot walk an unverified count. Moved to [`issues/archive/2026-10-14-create-table-full-masks-exists.md`](issues/archive/2026-10-14-create-table-full-masks-exists.md).
- **WAL recovery ran only at `patra_open`** — **resolved in patra 1.16.0.** A process dying mid-transaction while another held the database open left the survivor reading its uncommitted rows, making them permanent with a `BEGIN`, or losing an autocommit write to a later replay. Every locked statement and every `BEGIN` now replays an orphaned WAL under `LOCK_EX` first (a reader converts its shared lock), bumping `HDR_COMMITGEN` and flushing the page cache. Moved to [`issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md`](issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md).
- **Raw `syscall(…)` sweep + CI gate** — **resolved in patra 1.15.0.** 346 calls on 345 lines, each hard-coding one target's ABI, replaced by stdlib wrappers; `file.cyr`'s private `SYS_*` / `LOCK_*` gone; a CI gate against raw syscalls and numeric open flags. Found three platform defects the filing did not list (macOS create/truncate flags, macOS CSPRNG never used, Windows transactions failing on an unrouted fdatasync). Moved to [`issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md`](issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md).
- **agnos cross-target ABI — no positional I/O (`lseek`/`pread`/`flock`)** — **resolved; overtaken by events (agnos 1.46 + patra 1.12.2–1.12.5).** The 2026-06-18 issue demanded an architecture call (mmap-backed page store vs. kernel positional-I/O ask vs. defer-and-guard). agnos 1.46 added `lseek` #58 / `flock` #59 via the syscall peer — the issue's "path 2" — so patra's existing seek engine works behind per-target `#ifdef` guards, adopted across 1.12.2 (flock/fdatasync/getrandom), 1.12.3 (`time_unix`), and 1.12.5 (WAL `sys_unlink` → `io.cyr` `xunlink`). `cyrius build --agnos src/lib.cyr` cross-builds and produces a valid image; no mmap backend needed. The "warning-free" claim recorded here failed under 6.6.0 (re-measured v1.13.12: `--agnos` emitted `undefined function '_agnos_getenv'`, `--aarch64` a false-positive `raw syscall 32 is x86_64 dup`) and **holds again under 6.6.6** (re-measured v1.15.0; the aarch64 warning was fixed upstream at 6.6.4, the agnos one only at 6.6.6). CI still does not cross-build. Moved to [`issues/archive/2026-06-18-agnos-cross-target-abi.md`](issues/archive/2026-06-18-agnos-cross-target-abi.md).
- **`cyrius distlib` scanned for named deps unanchored** — **resolved upstream in cyrius 6.5.28 (2026-08-18)**, the same day it was filed; archived at **v1.13.12**. A bracketed deps header written in *comment prose* registered as a named dep and deleted a real leaf from the sidecar — `dist/patra.deps` shipped **11 leaves against 12**, missing `sakshi`, from ≤1.12.11 through 1.13.1. The scan is now anchored to a line start and comment-aware. ⚠ **Stale for three shipped cuts** (1.13.9 / 1.13.10 / 1.13.11 each bumped the pin past the fix without re-triaging it). Mutation-verified under 6.6.0 rather than taken on the CHANGELOG's word; the backtick convention and the v1.13.7 CI leaf-count gate both stay as defence in depth, and two narrow residual parser holes are recorded in the archived file. Moved to [`issues/archive/2026-08-18-cyrius-distlib-named-deps-unanchored-scan.md`](issues/archive/2026-08-18-cyrius-distlib-named-deps-unanchored-scan.md).
- **`cyrius distlib` consecutive blank lines** — **resolved upstream (confirmed cyrius 6.2.44).** distlib now collapses the blank runs it used to leave (4-line-header separator + `include`-strip residue); regenerating `dist/patra.cyr` under 6.2.44 and running `cyrius lint dist/patra.cyr` reports 0 warnings (was 3). The deliberately-skipped source workaround was never needed. Moved to [`issues/archive/2026-05-27-cyrius-distlib-blank-lines.md`](issues/archive/2026-05-27-cyrius-distlib-blank-lines.md).
- **`cyrius deps --lock` 0-byte lockfile (cyrius 6.0.1)** — **resolved in cyrius 6.0.3.** `cyrius deps` now serializes the full lock (`cyrius.lock` 81-byte stub → 6595 bytes / 81 deps) instead of the empty stub 6.0.1 emitted. Confirmed during the v1.10.0 pin bump; the regenerated lock ships with v1.10.0.
- **`cyrfmt` / `cyrlint` 128 KB buffer cap** — **resolved upstream in cyrius 6.0.1.** Internal buffer raised 131,072 → 524,288 bytes (4× bump, verified by feeding a 6.6 MB input to `cyrfmt`: output now caps at 524,289 bytes, not 131,072). Patra's largest source file (`tests/tcyr/patra.tcyr`) was 130,692 bytes then, ~4× under the new cap; at v1.15.0 it was 273,279 bytes, and at v1.17.1 it is 539,792, past that cap — but 6.7.18's `cyrfmt` and `cyrlint` both read it to its last line (checked with a defect planted there; `cyrlint` refuses a file over 1,028 KB by name). Issue moved to [`issues/archive/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md`](issues/archive/2026-04-30-cyrius-cyrfmt-cyrlint-buffer-truncation.md). Re-check if a patra test file ever nears 1 MB.

## Refresh procedure

This file is bumped every release. Touch the **Current** block (version, pin, binary size, status / next-line), append a row to **Recent shipped releases**, and re-anchor any drifted lines/test/bench numbers from the actual `cyrius test` / `cyrius bench` output. The release post-hook should bump this file — if it doesn't, fix the hook.
