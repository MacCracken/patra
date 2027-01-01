# Patra Development Roadmap

> **Last refreshed**: 2027-01-01 (v1.17.10)
>
> Thin **backlog index**, **forward-looking only**. Nothing shipped belongs here —
> per-release detail lives in [`../../CHANGELOG.md`](../../CHANGELOG.md), the
> phase narrative in [`completed-phases.md`](completed-phases.md), and live state
> in [`state.md`](state.md). Open consumer requests live one-file-each in
> [`requests/`](requests/); upstream cyrius bugs in [`issues/`](issues/).

> **Current**: **v1.17.10**, cyrius pin **6.8.8**, zero `[deps.*]` git blocks.
> Gates green: **2787 tests** (+ 41 across `alloc_reset()`, + 8 with few thread-local slots left, + 6 raw-include, + 24 in
> the no-`patra_init` process, + 16 on the agnos arms), **9/9 fuzz**, 47 benchmarks, lint 0-warn, fmt clean, libro 15/15,
> vidya 19/19, `dist/` in sync (**14** sidecar leaves), no raw syscalls or
> numeric open flags, no bare `/tmp` literal, no dangling doc links. Binary
> **158,160 B** DCE-on / 282,816 B DCE-off. The tests, fuzz, libro and vidya pass in cyrius's optimized
> build too (117,200 B).
>
> **No consumer-filed item is open**, and nothing patra filed upstream is. What
> remains is below, each item with its trigger: patra's own open items, the
> deferred ones, and three cyrius requests written up but **not filed** (*To file
> upstream*). What each earlier release closed is in the CHANGELOG and
> [`state.md`](state.md).

## Driven by consumer needs — with one standing exception

Patra has no speculative feature backlog. **Features** land when a consumer hits
a concrete limit, and every open feature item names the consumer and the blocker
it removes. **Correctness and memory-safety defects are not features** and do not
wait for a consumer to be bitten — CLAUDE.md's *"Correctness is the optimum
sovereignty"*.

## Open backlog

**Consumer requests**: none open — yeo-cy-test's of 2026-12-25 shipped in v1.17.8,
sit's two from 2026-10-30 (all three performance) in v1.17.1.
**Consumer-filed bugs**: none open — agnostic's two of 2026-12-21 closed in v1.17.4
(one was not patra's), bhava's, filed 2026-12-09, shipped in
v1.17.1, the seven filed between 2026-10-20 and 2026-11-06 in v1.17.0, the two
from libro 2.10.8 in v1.16.1.
**Upstream cyrius issues filed by patra**: none open. **Upstream agnos issues**:
none open — the one filed at v1.15.0 (contended `flock` never waited) was
resolved in agnos **1.57.7** and archived there
(`agnos/docs/development/issues/archived/2026-09-23-flock-never-waits-and-no-caller-spins.md`).

### Recently shipped

- **v1.17.10** — cyrius 6.8.6 → 6.8.8, no line of code changed; CI runs the tests in the optimized build too, and
  every benchmark is measured in both. CHANGELOG [1.17.10].
- **v1.17.9** — cyrius 6.8.5 → 6.8.6, no source line changed. CHANGELOG [1.17.9].
- **v1.17.8** — `ORDER BY c … LIMIT n` below a cursor on `c` starts its index walk at the
  cursor, not at the end of the index, and stops at a deleted row's entry as at a live
  one's ([the request](requests/archive/2026-12-25-yeo-cy-test-ordered-walk-starts-at-the-where-bound.md));
  cyrius 6.8.2 → 6.8.5. CHANGELOG [1.17.8].
- **v1.17.7** — `patra_init` answers `PATRA_ERR_IO` when the process has fewer than 13
  thread-local slots left for it, where it crashed or used slot -1
  ([note 001](../architecture/001-thread-local-scratch.md)); cyrius 6.8.0 → 6.8.2.
  CHANGELOG [1.17.7].
- **v1.17.6** — patra keeps nothing on `alloc()`'s heap, so a program may call
  `alloc_reset()`, or have opened an `alloc_push` scope, and go on
  ([note 007](../architecture/007-memory-kept-across-alloc-reset.md)); `patra_init`
  called again frees no lock and loses no scratch; two first opens at once take one
  page-cache registry. Reported from cyrius. CHANGELOG [1.17.6].
- **v1.17.5** — a second reading of all twelve modules: an index never holds fewer
  entries than a key has rows, and `UPDATE` / `DELETE` check the rows they plan on
  (a kill, then an ordinary statement, lost a row to every lookup); the free list
  closes no cycle and survives one; no writer waits for a file's lock with the
  statement mutex held; a writer killed in another process reaches this one's page
  cache; `jsonl_append` to a pipe on an Intel Mac and a console on Windows; three
  bounds a crafted file chose for itself. `fuzz_kill`. CHANGELOG [1.17.5].
- **v1.17.4** — `patra_thread_release()`, for a thread that ends (agnostic 0.4.6,
  [the issue](issues/archive/2026-12-21-agnostic-thread-keeps-slab-and-scratch-after-exit.md));
  its other filing, resident growth that varied by run, is
  [transparent huge pages](issues/archive/2026-12-21-agnostic-resident-growth-varies-under-1.17.3.md);
  cyrius 6.7.21 → 6.8.0. CHANGELOG [1.17.4].
- **v1.17.3** — on agnos 1.57.18 (cyrius 6.7.22) a flush's -1 for the console, a
  pipe or a socket is not read as a failed flush; cyrius 6.7.18 → 6.7.21.
  CHANGELOG [1.17.3].
- **v1.17.1** — a P(-1) sweep of all twelve modules, bhava's STR-with-a-NUL issue,
  both sit requests (`DELETE` / `UPDATE` by index; a transaction's syncs), and the
  ten items this file carried that it found due: the read-modify-write paths that
  discarded `page_read`'s result, `patra_rollback`'s false `PATRA_ERR_FULL`, byte
  loops on patra's own pages and rows, `_idx_plan` taking the first index rather
  than the narrowest, the index root moved by a split, two copies of a database
  under the page cache, and, from *Deferred*, the `AUTOINCREMENT` id scan, the
  scan buffer that ignored `LIMIT`, the WAL's O(n) page list, and half of the
  multi-row autocommit item (an ALTER is whole or not at all). CHANGELOG [1.17.1].
- **v1.17.0** — all seven consumer filings, each moved to [`issues/archive/`](issues/archive/):
  named indexes and the ordered index walk (agnostic, [ADR-0006](../adr/0006-named-indexes-beside-the-primary.md)),
  failed page writes reported everywhere and the damaging write orders fixed
  (agnostic), a failed before-image read refused (majra), `0600` files and
  close-on-exec descriptors (agnostic, sit), the WAL path freed (sit), an
  over-length STR literal refused (agnostic). cyrius 6.7.10 → 6.7.18.
  CHANGELOG [1.17.0].
- **v1.16.3** — `_pt_flock_contended` reads -11 as contended on Windows
  (cyrius ≥ 6.7.12's `LockFileEx`); the fork-free contended-open test, run on
  cass. CHANGELOG [1.16.3].
- **v1.16.2** — failures reported, headers verified per statement, the 0
  handle; `wal_rollback` keeps a WAL it cannot read; the first writer assigns a
  missing identity; every statement survives a refused allocation anywhere
  (the item opened at the start of the cut); concurrent transactions on two
  databases keep their indexes. CHANGELOG [1.16.2].
- **v1.16.1** — [`issues/archive/2026-10-14-patra-open-faults-without-patra-init.md`](issues/archive/2026-10-14-patra-open-faults-without-patra-init.md)
  (`patra_open` / `patra_cache_enable(1)` refuse before `patra_init`, which
  fails closed; new `patra_initialized()`) and
  [`issues/archive/2026-10-14-create-table-full-masks-exists.md`](issues/archive/2026-10-14-create-table-full-masks-exists.md)
  (`EXISTS` before the cap in `CREATE TABLE` and `ADD COLUMN`; `tbl_find`
  bounded to 63 slots). cyrius 6.7.5 → 6.7.10. CHANGELOG [1.16.1].
- **v1.16.0** — [`issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md`](issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md)
  (WAL recovery before every locked statement; the per-statement probe costs
  about 2.5 us), `_pc_alloc` / `_pc_reg_init` checking their allocations, and
  the five deliberately-unfixed wrong answers of v1.14.0. CHANGELOG [1.16.0].
- **v1.15.0** — the raw-syscall sweep and gate,
  [`issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md`](issues/archive/2026-09-21-raw-syscall-sweep-and-gate.md).

### Open — patra's own

**None scheduled.** Each states its trigger.

- **No `DROP INDEX`, and no rebuild of a live named index** (v1.17.0). A named
  index goes with its column (`ALTER … DROP COLUMN`) or its table, and only an
  ALTER ADD / DROP COLUMN rebuilds one — `CREATE INDEX name` on a live name is
  `PATRA_ERR_EXISTS` on purpose, so it can be issued on every start. A named
  index that a failed or killed autocommit statement left out of step with its
  rows still gives right answers (a statement that meets the disagreement scans:
  v1.17.1, and in every case since v1.17.5), but has no direct repair, and that
  key's lookups stay slow. Nor has one that lost an entry under 1.17.1 to 1.17.4,
  which nothing notices (CHANGELOG [1.17.5]); an ALTER builds it again. Nor does a file go back to header version 1 once its last named index
  is gone. *Trigger*: a consumer that needs to drop or rebuild one. *Small (the
  slot table compacts as DROP COLUMN already does it).*
- **Outside a transaction, a multi-row UPDATE or DELETE refused part-way keeps
  what it did** (v1.16.2, by design for now). One that meets a refused
  allocation, a failed write or read, or a kill keeps the rows it reached; the
  statement fails, the file keeps a well-formed free list and readable values,
  every row stays findable, and running it again completes it (v1.17.1) — but
  autocommit has no undo. Inside a transaction COMMIT rolls such a statement
  back. Running each autocommit statement under the WAL would make it atomic, and
  safe against a power loss as well as a kill, at the cost of the WAL's syncs.
  *Trigger*: a consumer that needs autocommit statements all-or-nothing.
  *Medium.*
- **A transaction syncs its WAL once for each existing page it changes** (what is
  left of sit's request after v1.17.1, which stopped logging the pages it adds).
  Holding the transaction's dirty pages in memory until COMMIT, spilling to the
  present path past some size, would make it two syncs in all. *Trigger*: a
  consumer whose large transactions rewrite existing rows — sit re-adding
  thousands of modified files is the nearest. *Large.*
- **The page cache turns off for the second spelling of one path** (v1.17.1).
  Two handles whose `HDR_DBID` is the same are one file only if their paths are
  equal strings, because the stdlib names no `st_dev` / `st_ino` (*To file
  upstream*). Correct, but a consumer that opens one database by two paths loses
  the cache on the second. *Trigger*: one that does, with the cache on. *Small.*
- **After a power loss in autocommit, an index node can have been given to the
  same index twice** (v1.17.1 review). A node records its tree, so another tree's
  is refused; its own cannot be. A kill cannot produce it (the page count is
  written first), a transaction neither. *Trigger*: the WAL item above closes it.
- **The per-statement WAL probe costs one failed `open(2)`** — about 2.5 us
  where one clock read costs 1.3 us; +12 % on `select_point_10k`, +26 % on
  `dedup_insert_row_or_ignore_500`. It can be made free: a header flag that a
  transaction sets (with a plain write, which a surviving process sees) before
  its first page write and clears after the WAL is gone, read by the
  `_pc_refresh` every statement already does. The ordering has to hold across
  commit, rollback, a refused WAL and an older binary that does not know the
  flag, so it was not taken as part of the fix. *Trigger*: a consumer that
  measures the probe. *Medium.*
- **A refused WAL left on disk costs every statement a header read, and every
  reader an exclusive lock**, until an operator removes it: refusal leaves it
  for inspection, as `patra_open` always has, and each statement re-checks it.
  *Trigger*: an operator who hits it. *Small (remember the refusal per handle,
  keyed on the file's identity).*
- **A file already holding a zero-column table does not open** (found at
  v1.16.2). `CREATE TABLE t ()` is refused since 1.16.2, but a file an older
  binary wrote one into fails `patra_hdr_verify` at `patra_open`. Nothing in
  the tree creates one. A repair path would let `patra_open` drop such an entry
  under `LOCK_EX`. *Trigger*: a consumer with such a file. *Small.*

### To file upstream (cyrius)

**Nothing filed and open.** Of the five requests written up at v1.15.0, three
shipped in cyrius without a filing, all in **6.6.9** (verified in the 6.7.5
sources at the v1.16.0 refresh):

- `FlushFileBuffers` on Windows: PE routes `fsync` / `fdatasync` to it, so
  `xfsync` — `_pt_fdatasync`'s Windows arm — flushes;
- `O_NOFOLLOW` on Windows has its POSIX meaning (`EOPEN_PE`; verified by cyrius
  on real Windows);
- `cyrius deps` locks every leaf it vendors, and `--verify` fails on a file the
  lock does not cover; `--relock` is in `cyrius help`.

The `fl_alloc` defect filed by kybernet that reached patra (a refused large
mapping faulted at address -12) was fixed in cyrius **6.6.7**: `fl_alloc`
returns 0 (`lib/freelist.cyr`, `blk <= 0`).

`xflock` on Windows via `LockFileEx` — written up here at v1.15.0 as request 2,
never filed — shipped in cyrius **6.7.12** (contended `LOCK_NB` is -11); patra
reads that since **1.16.3**. Its follow-up, **`_xflock_win` dropping a lock its
handle already holds** (found on cass at v1.16.3: a waiting handle wrote inside a
transaction, `test_no_mutex_flock_deadlock` kept 40 of 60 rows), was fixed in
cyrius **6.7.13**: a re-taken lock stays held. Built by it, the row passes on
cass (v1.16.4's run).

**Three requests remain written up, not filed** (checked against 6.8.8 at v1.17.10; the
fourth, word-at-a-time `memset` / `memcpy`, shipped in cyrius 6.7.19 — patra keeps
`_pt_zero` / `_pt_copy`, which clear 4 KB in 2,471 instructions to `memset`'s 5,684
and copy it in 4,009 to `memcpy`'s 6,709, counted at v1.17.10):

1. **`xfdatasync(fd)` in `lib/io.cyr`** — `sys_fdatasync` on Linux / macOS,
   `xfsync` on agnos (with the fd's kind asked on a -1, since 1.17.3), the `FlushFileBuffers` route on Windows. patra carries
   that dispatch as `_pt_fdatasync` in `src/file.cyr` and would delete it;
   libro and sigil sync too.
2. **`ESPIPE` in the errno tables** (written up at v1.16.2 with `ENOTSUP`). It would
   let `_wal_hdr_verify` name the FIFO case instead of inferring it from any failed
   seek. `ENOTSUP` is no longer wanted: `jsonl_append` needed it for the flush of a
   pipe, which an Intel Mac refuses with 45 (an arm64 one, like Linux, with
   `EINVAL`), and since v1.17.5 patra asks whether the fd has a position instead —
   which answers for a Windows console, too, whose flush fails with no errno to go by.
3. **`STAT_DEV` / `STAT_INO` in the `Stat` enums** — to tell whether two
   descriptors are one file (the page-cache item above). Only the agnos peer has
   `STAT_INO`.

## Deferred — genuinely open, no consumer yet

These stay deferred. None names a consumer with a live blocker; per policy they
are **not scheduled**. Each states the trigger that would move it.

- **`patra_bind_blob`** — binary values on the prepared-statement bind path.
  `patra_bind_text` covers all-TEXT rows and is the quote-proof path; sit and
  argonaut both approached this and were served by narrower ships. *Trigger*: a
  consumer that must write binary through a prepared statement and cannot use
  `patra_insert_row*`. *Medium.*
- **B-tree structural rebalancing (empty-leaf removal), and `VACUUM`.**
  *Data*-page reclamation shipped in **v1.13.9**: `tbl_delete` now unlinks an
  emptied data page and returns it to the free list (which already existed and
  was already used by `bytes.cyr` / `btree.cyr` — only the row-delete path never
  called it). A 200-live-row table churned through 8,000 inserts went
  **4,604 KB → 124 KB**, i.e. 0.62 KB per *live* row against a 0.576
  never-deleted baseline. Two pieces remain.

  **(a) Index pages.** `_bt_leaf_compact` reclaims within a leaf but never frees
  or merges one that empties. This is visible in the half of sit's workload that
  improved least: a targeted `DELETE … WHERE` + re-insert loop went
  5,516 KB → **952 KB**, against 124 KB for the bulk-delete pattern at the same
  live-row count. Single-row deletes rarely empty a data page, so most of what
  is left is index churn.

  **(b) `VACUUM`.** Freed pages are reused but never returned to the filesystem,
  so a file that once grew stays large on disk even with a long free list.
  Strictly less important than reuse, which is what bounds growth.

  *Trigger*: a delete-heavy consumer that measures index-page growth
  specifically, or one that needs the file itself to shrink. *Large.*
- **Sharded page-cache lock.** The opt-in cache's single global mutex
  re-serializes readers. *Trigger*: a cold/slow-disk read-heavy consumer that
  adopts the cache and profiles the lock. *Medium.*
- **Streaming / chunked BYTES + TEXT reads.** *Trigger*: a consumer that cannot
  hold a whole value in memory. sit pre-compresses and reads whole. *Large.*
- **Cross-process page-cache coherence has no automated gate.** The multi-process
  invariants in the suite are probed from a second open file description — exact
  for `flock`, but it does not exercise a second process's cache. *Trigger*: a
  consumer adopting the opt-in cache across processes. *Medium.*
- **aarch64 in CI.** Every harness builds and passes on aarch64 since 1.15.0,
  checked by hand under `qemu-aarch64`; CI does not run it. See *Platforms*.
  *Trigger*: an aarch64 consumer. *Low.*
- **`docs/guides/` scaffolding.** `programs/` satisfies the examples half, which
  the standard permits. *Trigger*: a consumer asking for an integration
  walkthrough. *Low.*
- **`docs/development/BENCHMARKS.md` placement.** The standard prescribes
  `docs/benchmarks.md` or root. (The other half of this item, the v1.9.5 tables,
  was re-baselined at v1.17.1.) *Trigger*: the standard being enforced. *Low.*

> **Trigger discipline.** Every item above names an event that actually occurs.
> Self-referential triggers ("at the next phase rewrite", "when the series
> crosses 5") never arrive — that is how a shipped item sat on this list for
> thirteen releases. The Closeout Pass now includes a step that checks whether
> any deferral's trigger has fired, **including whether it has already shipped**.

## v1.0 criteria — met since 1.0.0

Patra crossed v1.0 at 1.0.0 (2026-04-17). No v2.0 criteria are queued — the
surface is intentionally small, and no new SQL surface is planned.

## Platforms — what patra guarantees where

**Primary target: Linux x86_64, the only one CI builds or runs.** Every other
row below is a hand-run cross-build, and at most an emulated run. Each gap names
what would close it; the Windows one is in *To file upstream*. Refreshed at
v1.16.3 (cyrius 6.7.10): every build row re-run, all warning-free; the suite
built for Windows by cyrius 6.7.12 and run on Windows hardware (cass). At
v1.16.4 the suite ran on cass again (1,565 / 1,565) and on macOS (ecb, ach),
built by the cyrius 6.7.14 release tree; at v1.16.5 every harness ran on ecb,
ach, cass and pi, built by cyrius 6.7.15 lane trees, with no failure. v1.16.6
re-ran the suite under `qemu-aarch64` only (2,075 / 2,075). v1.17.0 (cyrius 6.7.18):
every build row re-run, warning-free; under `qemu-aarch64` the suite 2,224 / 2,224,
the no-`patra_init` test 24 / 24, 8/8 fuzz, 3/3 programs; the suite built for
Windows under wine on the verification host, 2,108 / 2,108 and 24 / 24. v1.17.1
(the same pin): the library built for every row; under `qemu-aarch64` 2,497 /
2,497, 24 / 24, 8/8 fuzz; under wine 2,329 / 2,329 and 24 / 24; no hardware run.

| Target | Built | Run | Flush | Writers serialized | WAL recovery (open and every statement) | `O_NOFOLLOW` |
|---|---|---|---|---|---|---|
| Linux x86_64 | CI | CI, full suite, since 1.17.10 in the optimized build too | fdatasync | yes (blocking `flock`) | yes | enforced |
| Linux aarch64 | by hand | full suite, the no-`patra_init` test, 8/8 fuzz, 3/3 programs under `qemu-aarch64` (1.16.2); every harness under `qemu-aarch64` and on pi, real hardware (1.16.5, cyrius 6.7.15 lane tree): the suite 1,752 / 1,752; the suite and the no-`patra_init` test under `qemu-aarch64` (1.16.6): 2,075 / 2,075, 18 / 18; under `qemu-aarch64` (1.17.0, the 6.7.18 pin): the suite 2,224 / 2,224, 24 / 24, 8/8 fuzz, 3/3 programs; (1.17.1) 2,497 / 2,497, 24 / 24, 8/8 fuzz; (1.17.3, the 6.7.21 pin) 2,502 / 2,502, 24 / 24, 8/8 fuzz, 3/3 programs; (1.17.4, the 6.8.0 pin) 2,534 / 2,534, 24 / 24, 8/8 fuzz, 3/3 programs; there and on pi (1.17.5, the same pin) 2,739 / 2,739, 24 / 24, 9/9 fuzz, 3/3 programs; 1.17.6 the same under `qemu-aarch64` and `patra_reset` 41 / 41, both suites and the no-`patra_init` test on pi; 1.17.7 (the 6.8.2 pin), there and on pi: the five test files, `patra_slots` 8 / 8 the new one; fuzz and programs not re-run; 1.17.8 (the 6.8.5 pin), there and on pi: the five test files, the suite 2,787 / 2,787, and under `qemu-aarch64` 9/9 fuzz, 3/3 programs; 1.17.9 (the 6.8.6 pin) and 1.17.10 (the 6.8.8 pin) under `qemu-aarch64` only: the same | fdatasync | yes | yes | enforced |
| Linux riscv64 | by hand (`cycc_riscv64`) | on rv, real hardware (1.17.7, the 6.8.2 pin): the suite 2,739 / 2,739, `patra_reset` 41 / 41, `patra_slots` 8 / 8, the no-`patra_init` test 24 / 24, raw-include 6 / 6; fuzz and programs not run; 1.17.8 (the 6.8.5 pin), there and under `qemu-riscv64`: the same five, the suite 2,787 / 2,787, and under `qemu-riscv64` 9/9 fuzz, 3/3 programs; 1.17.9 (the 6.8.6 pin) and 1.17.10 (the 6.8.8 pin) under `qemu-riscv64` only: the same | fdatasync | yes | yes | enforced |
| macOS x86_64 / arm64 | by hand (`CYRIUS_MACHO=1` / `CYRIUS_MACHO_ARM=1` to `cycc` / `cycc_aarch64`) | on ach and ecb: the suite at 1.16.4 (cyrius 6.7.14 release tree), 1,566 / 1,567, one fixture row; every harness at 1.16.5 (cyrius 6.7.15 lane tree): the suite 1,675 / 1,675, the no-`patra_init` test, raw-include, 8/8 fuzz, 3/3 programs, the benchmark; 1.17.5 (the 6.8.0 pin): 2,417 / 2,417, 24 / 24, raw-include, 9/9 fuzz, 3/3 programs, on both; 1.17.6 the same, and `patra_reset` 41 / 41; 1.17.7 (the 6.8.2 pin): the five test files, `patra_slots` 8 / 8; 1.17.8 (the 6.8.5 pin): the same five, the suite 2,465 / 2,465 | fdatasync (BSD 187) | yes (BSD `flock`) | yes | enforced |
| agnos x86_64 | CI (`--agnos`, the demo, 1.17.3) | **not run**; patra's agnos arms run in CI compiled for Linux (1.17.3) | fsync#115 of the one file, built by cyrius ≥ 6.7.22 on agnos ≥ 1.57.18; whole-filesystem sync before either | yes on agnos ≥ 1.57.7 (`flock`#59 waits); ⚠ **no** before | yes | bridged to `AO_NOFOLLOW` (cyrius 6.6.4) |
| Windows (PE) | by hand (`--win`) | the suite on cass: 1.16.3 built by cyrius 6.7.12, 1,556 / 1,565; 1.16.4 built by the cyrius 6.7.14 release tree, 1,565 / 1,565; 1.16.5 (cyrius 6.7.15 lane tree): the suite 1,672 / 1,672, the no-`patra_init` test 18 / 18, raw-include 6 / 6, 8/8 fuzz, 3/3 programs, the benchmark; 1.17.3 (the 6.7.21 pin): 2,334 / 2,334, 24 / 24, 8/8 fuzz, 3/3 programs; 1.17.4 (the 6.8.0 pin) under wine only: 2,366 / 2,366, 24 / 24, 8/8 fuzz, 3/3 programs; 1.17.5 (the same pin), on cass and under wine: 2,408 / 2,408, 24 / 24, raw-include 6 / 6, 9/9 fuzz, 3/3 programs; 1.17.6 the same on cass, and `patra_reset` 402 / 402; 1.17.7 (the 6.8.2 pin) on cass: the five test files, `patra_slots` 136 / 136; 1.17.8 (the 6.8.5 pin) there: the same five, the suite 2,456 / 2,456 | `FlushFileBuffers` (cyrius 6.6.9) | ⛔ **no** before cyrius 6.7.12; from 6.7.12 `LockFileEx`, ⚠ but before 6.7.13 a waiting handle can write mid-transaction | ⛔ **never** before cyrius 6.7.12; yes from 6.7.12 | enforced (cyrius 6.6.9) |

Two notes apply across the table. **Recovery replays a WAL only while the
replaying process holds `LOCK_EX`** — the flock call returned 0 — because only
then is every WAL on disk an orphan (a live transaction holds `LOCK_EX` for its
whole span). Since 1.16.0 that happens before every locked statement and every
`BEGIN`, not only at `patra_open`; where `flock` fails it does not happen at
all. **On macOS, the fsync family does not flush the drive's write cache**;
Apple documents `fcntl(F_FULLFSYNC)` for that, and patra does not issue it.
Durability there is weaker than on Linux.

- **Windows.** **The suite ran on Windows hardware at v1.16.3** (cass, Windows
  11, built by cyrius 6.7.12): 1,556 / 1,565, the nine failures in CHANGELOG
  [1.16.3] — and **at v1.16.4, built by the cyrius 6.7.14 release tree, 1,565 /
  1,565**: 6.7.13's re-lock fix, 6.7.14's PE seek fix and 1.16.4's fixtures
  closed all nine (CHANGELOG [1.16.4]). The
  rest of this bullet is from the cyrius sources and cyrius's own runs. The 6.6.6
  compiler fixed PE `open(2)` flag translation (before it, `jsonl_append` wrote
  every record at offset 0, and a rewritten `<db>.wal` kept the old file's
  tail). cyrius **6.6.9** routed `fsync` / `fdatasync` to `FlushFileBuffers`,
  so `_pt_fdatasync`'s `xfsync` arm now flushes, and gave `O_NOFOLLOW`,
  `O_DIRECTORY` and `O_EXCL` their POSIX meaning on PE, which closes the
  dangling-symlink create through `_pt_file_create`'s `O_EXCL` path that this
  section used to describe. What remains:
  - **Locking depends on the cyrius that builds patra.** Before 6.7.12 there is
    no `flock` (`xflock` returns -1): no cross-process locking, and WAL recovery
    and the database-identity assignment never run — `patra_open` takes them
    only under a non-blocking exclusive flock, statements only when their flock
    call succeeds — so a transaction interrupted by a crash stays partly
    applied, and the next `BEGIN`'s `O_TRUNC` discards its WAL. The pin was such
    a cyrius (6.7.10) until v1.17.0; it is now 6.7.21. From 6.7.12 `xflock` is `LockFileEx` on one sentinel byte:
    a blocking lock waits and a contended `LOCK_NB` is -11 (both measured on
    cass), recovery runs under it, and since 1.16.3 `patra_open` reads -11 as
    contended (the contended-open row passes on cass).
  - **Built by 6.7.12 alone, a waiting writer can run inside a transaction**:
    every statement in a transaction re-takes `LOCK_EX`, and 6.7.12's
    `_xflock_win` drops the lock to re-take it. On cass the second handle's rows
    were lost. cyrius 6.7.13 keeps a re-taken lock held; built by it the row
    passes on cass (v1.16.4's run).
  - **The first-run checklist this bullet carried since 1.15.0 passed on cass**
    (1.16.3): three `jsonl_append` calls read back as three lines
    (`test_jsonl_append_read`), `wal_start` truncates a longer leftover WAL
    (`test_open_flags`), and the WAL open refuses a planted symlink
    (`test_wal_symlink_refused`).

  **Treat patra on Windows as single-writer** when it is built by a cyrius
  before 6.7.12 (no locking, no recovery; the pin was 6.7.10 until v1.17.0).
  Built by cyrius 6.7.12 or later — the pin, 6.7.21, is — it has
  flushes and crash recovery, and from 6.7.13 a writer waiting on another
  handle no longer runs inside a transaction (the suite's two-handle row passes
  on cass, v1.16.4).
- **agnos: contended `flock` waits since agnos 1.57.7.** Before it, `#59`
  returned -1 at once for a contended `LOCK_SH` / `LOCK_EX` and expected the
  ring-3 caller to poll-spin; nothing did, and patra ignores the result at its
  lock sites, so two agnos processes could write one database at once. patra
  filed that with agnos at v1.15.0; agnos 1.57.7 (2026-09-25) made a contended
  `#59` without `LOCK_NB` block its caller, and archived the filing. **Not run
  by patra.** ⚠ Since 1.16.0 the statement-level recovery leans on the lock
  too: on an agnos older than 1.57.7, a process whose `BEGIN` did not get its
  lock could have its live WAL replayed by another.
- **macOS.** Both Mach-O targets compile warning-free under 6.7.18 (v1.17.0) and 6.7.10 (v1.16.1);
  under 6.6.x they carried stdlib-sourced "not routed" warnings
  (`thread_local.cyr`'s 158 on x86; five on arm64 that `lib/syscalls.cyr` alone
  reproduces). 1.15.0 fixed two macOS defects by
  inspection: a new database could not be created, and a WAL was not truncated.
  It also moved database identity and WAL salts onto the CSPRNG. Until v1.16.4
  none of it had been run on a Mac; the cyrius lanes ran the suite on ecb and
  ach at v1.16.4 and v1.16.5 (the table above). v1.17.0 is cross-built only.
- **aarch64 is verified by hand, not gated.** Before 1.15.0 most of the
  harnesses did not compile for it; now all pass under `qemu-aarch64`, but CI
  runs x86_64 only. A CI step doing the same under qemu-user is cheap.
  *Trigger*: an aarch64 consumer, or the next aarch64-only defect.
