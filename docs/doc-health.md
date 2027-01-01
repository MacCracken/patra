---
name: patra-doc-health
description: Living state of doc currency in the patra repo — fresh / stale / archive / open-question, refreshed as docs are touched
type: state
---

# Documentation Health — patra

> **Last refresh**: 2027-01-01 (v1.17.10 — ground truth and the rows the release touched). Before it, 2026-12-29 (v1.17.9), 2026-12-28 (v1.17.8), 2026-12-24 (v1.17.7), 2026-12-23 (v1.17.6), 2026-12-22 (v1.17.5) and 2026-12-21 (v1.17.4), the same. Before it, 2026-12-11 (v1.17.1 — **targeted release refresh** after a P(-1) audit:
> ground truth re-measured, every row this cut touched, and `overview.md`,
> `requests/README.md` and its archive index, all three on the known-stale list
> below since v1.13.12, corrected). Prior: 2026-12-07 (v1.17.0 — the same kind of refresh: every
> ground-truth cell re-measured — the pin moved, `src/` grew, the file format gained
> a version — and every row this cut touched; the other rows are carried). Prior:
> 2026-10-19 (v1.16.6, the same kind of refresh; the
> source changed in `_patra_insert_row_impl`,
> `_rs_materialize` and `patra_bind_text`), 2026-10-18 (v1.16.5, the same kind of refresh; the
> read path: `_bytes_read_chain`, `_rs_materialize`, `patra_result_read_bytes`
> and `patra_result_read_text`), 2026-10-17 (v1.16.4, the same kind of refresh), 2026-10-15 (v1.16.3, the
> ground-truth table re-measured cell by cell), 2026-10-14 (v1.16.2, v1.16.1)
> and 2026-10-08 (v1.16.0), the same kind of refresh.
> ⚠ **Not a full sweep.** One known-stale doc is left under *In-flight*
> (`completed-phases.md`). ⚠ **This file was not opened by
> 1.15.1 or 1.15.2**, so it described 1.15.0 on cyrius 6.6.6 for two cuts —
> `roadmap.md` likewise. Prior refresh 2026-09-23 (v1.15.0); prior full sweep
> 2026-08-18 (v1.13.8). See [Why this went stale](#why-this-went-stale).
> | **Refresh cadence**: when docs are touched, update the affected row.
>
> **Scope**: This repo only (`patra`) — root-level files plus the entire `docs/`
> tree. Cross-repo cyrius pin / version drift lives in
> [`development/state.md`](development/state.md), not here.

## Ground truth at this refresh

Everything below was **measured**, not copied forward:

| Fact | Value | How |
|---|---|---|
| Version | **1.17.10** | `cat VERSION` |
| Cyrius pin | **6.8.8** | `cyrius.cyml [package].cyrius`; `cyrius --version` reports `manifest-pin: 6.8.8` |
| Unit tests | **2787 / 2787** (1.17.10, plain and in the optimized build, and plain under `qemu-aarch64` and `qemu-riscv64`; 1.17.9, and under `qemu-aarch64` and `qemu-riscv64`; 1.17.8; the same on aarch64 and riscv64 under qemu and on pi and rv, 2465 / 2465 on ecb and ach, 2456 / 2456 on cass, all by hand; 2739 / 2739 at 1.17.7, and 8 / 8 in `patra_slots.tcyr`; the same on aarch64 under `qemu-aarch64` and on pi and on riscv64, rv, 2417 / 2417 on ecb and ach, 2408 / 2408 on cass, all by hand; 1.17.6, and 41 / 41 in `patra_reset.tcyr`; the hosts and counts of 1.17.5 but wine: the same on aarch64 under `qemu-aarch64` and on pi, 2417 / 2417 on macOS, ecb and ach, and 2408 / 2408 for the Windows build under wine and on cass, all by hand), plus 16 / 16 in `tests/agnos_flush.cyr`; 2534 / 2534 at 1.17.4 (the same on aarch64 under `qemu-aarch64`, 2366 / 2366 for the Windows build under wine, both by hand), plus 16 / 16 in `tests/agnos_flush.cyr`; 2502 / 2502 at 1.17.3; 2497 / 2497 at 1.17.1 (and 2497 / 2497 on aarch64 under `qemu-aarch64`, by hand, at 1.17.1; under wine, the Windows build, 2329 / 2329; 2224 / 2224 and 2108 / 2108 at 1.17.0; 2075 / 2075 there at 1.16.6; 1752 / 1752 there and on pi at 1.16.5; on Windows hardware, cass: 1.16.3 built by cyrius 6.7.12, 1,556 / 1,565 — nine pre-existing failures, CHANGELOG [1.16.3]; 1.16.4 built by the cyrius 6.7.14 release tree, **1,565 / 1,565**, and 1.16.5 built by cyrius 6.7.15 lane trees, **1,672 / 1,672**; on macOS hardware, ecb and ach: 1.16.4 1,566 / 1,567, 1.16.5 **1,675 / 1,675** — the macOS arm's premise row); plus raw-include **6 / 6** and the no-`patra_init` process **24 / 24** (18 / 18 before 1.17.0) (also 18 / 18 on aarch64, ecb and ach, and on cass since 1.16.5) | `cyrius test tests/tcyr/patra.tcyr`, `…/patra_raw_include.tcyr` (staging dir), `…/patra_uninit.tcyr` |
| Fuzz harnesses | **9 / 9** (`fuzz_kill` new at 1.17.5; every one re-run at 1.17.10, in the optimized build too, at 1.17.9 and at 1.17.8 on Linux x86_64 and under `qemu-aarch64` and `qemu-riscv64`, at 1.17.7 on Linux x86_64 alone, at 1.17.6 on Linux x86_64, under `qemu-aarch64`, on ecb, ach and cass, and at 1.17.5 on Linux x86_64, under `qemu-aarch64` and wine, and on pi, ecb, ach and cass; 8 / 8 re-run at 1.17.4 on Linux x86_64, under `qemu-aarch64` and under wine; at 1.17.1 on Linux x86_64 and under `qemu-aarch64`, `fuzz_btree` gaining random tree damage; at 1.17.0 `fuzz_sql` and `fuzz_stmtseq` gain the named index and the ordered walk, every binary under 2 s against CI's 10; 8 / 8 on aarch64 under qemu and on pi, on ecb, ach and cass at 1.16.5 — `fuzz_bytes` reaching the BYTES chain since 1.16.5; before, it corrupted a heap address, and on cass wrote a 50 GB file, CHANGELOG [1.16.5]) | each `fuzz/*.fcyr` built with `CYRIUS_DCE=1` and run, as CI does |
| Benchmarks | **47** (+1 at 1.17.8, +3 at 1.17.0; all measured at 1.17.10) | `grep -c 'bench_new(' tests/bcyr/patra.bcyr`, and the run |
| Demo binary | **158,160 B** DCE-on · **282,816 B** DCE-off (1.17.10 on 6.8.8; optimized 117,200 / 196,800; 186,832 / 327,872 at 1.17.9 on 6.8.6; 1.17.8, and 1.17.7, on 6.8.5; 186,736 / 319,552 at 1.17.7 on 6.8.2; 186,672 / 319,488 at 1.17.6 on 6.8.0; 186,672 / 319,480 at 1.17.5; 182,544 / 315,352 at 1.17.4 on the same pin; 178,448 / 302,960 at 1.17.3 on 6.7.21; 249,720 / 384,888 at 1.17.1 on 6.7.18; 1.17.0 was 232,768 / 372,032 on the same pin) | `CYRIUS_DCE=1 cyrius build programs/demo.cyr` vs. the same build with `CYRIUS_DCE=0` (without the variable before cyrius 6.8.6, whose default leaves dead code out). 1.16.6 rebuilt at this cut: 272,008 / 411,272 on 6.7.10, **207,904 / 351,264** on 6.7.18 (the toolchain −64,104 DCE-on); 1.17.0's code +24,864 / +20,768 |
| `dist/patra.cyr` | **11,615 lines** per `cyrius distlib`'s own report · **11,671** per `wc -l` | both run; the gap is the tool's count, not a stale figure — quote whichever the context needs and say which |
| `dist/patra.deps` | **14 leaves** (matches `[deps].stdlib`) | `cyrius distlib` |
| `src/` | **12 modules, 11,627 lines** | `wc -l src/*.cyr` |
| Integration | libro **15/15**, vidya **19/19** | `programs/test_*.cyr` |
| WAL format | **v4** (v2/v3 accepted best-effort on recovery) · database header version **1**, or **2** once a table has a named index (1.17.0) · a data page's owner in the upper half of its type word (1.17.1, no version change) | `src/wal.cyr`, `src/file.cyr` |

**Four of these are now CI-enforced** (added v1.13.7, each verified to fail when
it should): the test count against `state.md`, `dist/` sync plus the sidecar leaf
count, version consistency across `VERSION` / `cyrius.cyml` / CHANGELOG top entry
/ README `[deps.patra]` tag / dist header, and a per-file format check. That is
the structural answer to this ledger's recurring problem — the numbers that used
to drift by hand now fail the build.

---

## At a glance — inventory

**68 markdown files** (root + `docs/`, measured `git ls-files '*.md' | wc -l`, 2027-01-01; 64 on 2026-12-11, 45 on 2026-09-23), up from ~21 at the 2026-06-17 baseline
(the 1.13.x arc added a second audit report and this sweep did not add files, but
the archives have grown).

| Bucket | Count | What it means |
|---|---|---|
| ✅ **Fresh** | ~22 | Swept 2026-08-18 against measured output. Per-file rows below are authoritative. |
| 🟡 **Stale — refresh in place** | 0 | None outstanding *at this refresh*. Read that as a timestamp, not a property — it was also "0" while seven cuts of drift accumulated. |
| 🔵 **Probably evergreen** | 2 | `CODE_OF_CONDUCT.md`, `LICENSE`. |
| 📦 **Archive / frozen by design** | **34** | Three dated audits, **21** archived issues, **9** archived consumer requests, ADR-0001 (now superseded). Counts re-measured 2026-12-11 (v1.17.0: +7 issues; archived-issue count was eleven at 2026-10-08, thirteen after 1.16.1). |
| ❓ **Open strategic question** | 2 | BENCHMARKS placement; `docs/guides/` scaffolding. Unchanged. |

---

## Tier 1 — Root files

| File | Last touched | Status | Notes |
|---|---|---|---|
| `README.md` | 2027-01-01 | ✅ Fresh | v1.17.10: the tag; *The optimized build*. Before: v1.17.9: the tag. Before: v1.17.8: the tag; what bounds an ordered walk, and what still ends in a scan. Before: v1.17.7: the tag; when `patra_init` refuses. Before: v1.17.6: the tag; *A program that resets its heap*. Before: v1.17.5: the tag; what a kill leaves. Before: v1.17.4: the tag; *Threads that come and go*. Before: v1.17.1: the tag; indexes used by `UPDATE` / `DELETE` / aggregates; one statement per call; a `STR` holds no NUL; what a kill leaves. v1.17.0: the tag; the *Indexes* and new *Private files* bullets; *SQL Supported* gains the named form and two notes (one primary index and named ones beside it, file version 2; an over-length STR literal refused). `[deps.patra]` tag at **1.17.0**, CI-gated (v1.16.4 and v1.16.3: only the tag). v1.16.6: the tag; the column-type paragraph says `patra_insert_row` refuses a negative BYTES / TEXT length (`PATRA_ERR_PARAM`), the bind paragraph that `patra_bind_text` refuses a negative length (`PATRA_ERR_PARAM`, nothing stored) and binds 0 as an empty value, and the snapshot paragraph that a stored negative length reads as length -1 and `PATRA_ERR_PAGE`. v1.16.5: the tag, and the snapshot paragraph says a malformed chain reads as `PATRA_ERR_PAGE`, and a ref longer than the file answers length -1 and `PATRA_ERR_PAGE`. v1.16.2 (sweep): the failure contract gains refused memory (statement fails, file whole, no partial query) and the transaction roll-back; *Thread-safety* says two transactions on two databases on two threads are independent. v1.16.2: *Usage* states the failure-reporting contract (sync errors sticky per handle, an autocommit statement that fails its sync has been applied, a failed commit is rolled back, the 0 handle); *SQL Supported* notes `CREATE TABLE` needs a column and distinct names. v1.16.1: *Usage* says `patra_init` is required and names `patra_initialized()`; the page-cache note says call it after `patra_init`; a note under *SQL Supported* says `PATRA_ERR_EXISTS` does not depend on the table / column count. v1.16.0: the storage bullet no longer names an open multi-process recovery gap, the aggregates bullet says `INT` columns, and a new note under *SQL Supported* states the five 1.16.0 behaviours (`LIMIT 0`, `INT`-only aggregates, 31-byte identifiers, `ORDER BY` refusals). |
| `CHANGELOG.md` | 2027-01-01 | ✅ Fresh | Current through **1.17.10**. Before: Current through **1.17.9**. Before: Current through **1.17.8**. Before: Current through **1.17.7**. Before: Current through **1.17.6**. Before: Current through **1.17.5**. Before: Current through **1.17.4**. Before: Current through **1.17.1** (*Breaking*, *Security*, instruction counts). Before: Current through **1.17.0** (with a *Breaking* section and migration paragraph). Source of truth for shipped work. Earlier: current through 1.16.6 (1.16.0 has a *Breaking* section and migration paragraph); top entry CI-gated against `VERSION`. |
| `CLAUDE.md` | 2026-12-18 | ✅ Fresh | 2026-12-18: the toolchain facts re-tested on cyrius 6.7.21 (x86_64, aarch64, PE) and the outdated ones removed — `break` beside a `var`, negative literals, mixed `&&` / `\|\|`, bare `return;`, function-scoped `var`, the 4,096 / 1,024 limits, the release post-hook that never existed. v1.17.1: three rules — data pages only through `_dp_walk` / `_dp_step` and written only stamped; a row's index entries before the row and out after the page; `_pt_zero` / `_pt_copy`. v1.17.0: the SQL-subset line names the named form; two rules (every write maintains every index slot; new before pointer, old freed after the write that stops naming it). Durable rules only. v1.16.2: two rules added — no mutable process global on a writer path (ADR-0005), and a failure path that wrote a page commits the header or gives the page back (note 005). v1.16.1: *Quick Start* lists the no-`patra_init` test (`tests/tcyr/patra_uninit.tcyr`). v1.15.0 added two DO-NOT rules: no raw `syscall(…)` or numeric `open(2)` flags, which CI enforces, and no private copies of stdlib ABI constants, which nothing enforces. |
| `CONTRIBUTING.md` | 2027-01-01 | ✅ Fresh | v1.17.10: the tests in the optimized build. Pointer-only on the toolchain pin; no version numbers to rot. |
| `SECURITY.md` | 2026-12-22 | ✅ Fresh | v1.17.5: a value's length held to the file, a chain that turns back, slots with no NUL; the line that said patra had not run on Windows, gone. Before: **v1.17.1:** rows for crafted B-tree pages, page ownership, failed reads and the autocommit write order. **v1.17.0:** rows for file permissions / inherited descriptors and failed page writes; the file-format row's version 2; the targets row's pin; a known limitation (a failed autocommit write is reported, not undone). **v1.16.6:** the file-format row — a ref with a negative length reads -1 / `PATRA_ERR_PAGE`, `patra_insert_row` refuses to write one and `patra_bind_text` to bind one. **v1.16.5:** the targets row's macOS run (every row passing); the file-format row's BYTES / TEXT chain checks and answer, and the answer for a ref longer than the file. **v1.16.4:** the targets row says the suite ran on macOS (one fixture row) and on Windows hardware again (every row passing, a cyrius 6.7.14 build), and that cyrius 6.7.13 fixed the `_xflock_win` re-lock. **v1.16.3:** the targets row says what Windows does by toolchain (no flock before cyrius 6.7.12; `LockFileEx` and recovery from it, a contended open read correctly since v1.16.3, and the re-lock defect that lets a waiting writer into a transaction), and that the suite ran once on Windows hardware. **v1.16.2 (sweep):** a *Memory exhaustion* row (every allocation checked, the file left whole, no partial query answer, swept by test), and the transactions row notes the COMMIT roll-back and ADR-0005. **v1.16.2:** the file-format row says the header is verified per statement and at open after recovery (and a directory / FIFO WAL path is refused); the commit-durability row says a failed sync or an unloggable write rolls the transaction back. **v1.16.0:** the WAL row says recovery runs before every statement; the multi-process row loses its open gap; the symlink and targets rows say what cyrius 6.6.9 changed on Windows (flush, `O_NOFOLLOW`) and that agnos 1.57.7 made `flock` wait. Earlier (v1.15.0): the cross-platform row was corrected. |
| `CODE_OF_CONDUCT.md` | 2026-04-30 | 🔵 Evergreen | Standard. |
| `LICENSE` | (initial) | 🔵 Evergreen | GPL-3.0-only. |
| `VERSION` | 2027-01-01 | ✅ Fresh | `1.17.10`; CI-gated against four other anchors. |

---

## Tier 2 — Project state (`docs/development/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `state.md` | 2027-01-01 | ✅ Fresh | **v1.17.10:** the current block, version, pin, binary, line counts, benchmark anchors, platforms, CI, the release row. Before: **v1.17.9:** the current block, version, pin, binary, platforms, the release row. Before: **v1.17.8:** the current block, version, pin, binary, line counts, tests, benchmarks, platforms, the release row. Before: **v1.17.7:** the current block, version, pin, binary, line counts, tests, platforms, the release row, one footgun. Before: **v1.17.6:** the current block, version, binary, line counts, tests, platforms, the release row, two footguns. Before: **v1.17.5:** the current block, version, binary, line counts, tests, fuzz, platforms, the release row, two footguns in and one out. Before: **v1.17.4:** the current block, version, pin, binary, line counts, tests, platforms, the release row, the footgun a thread's end is. Before: **v1.17.1:** Current block, *Version*, *Binary*, *Status*, source table (every line count), tests, *Benchmarks* (re-anchored), storage layout, bhava, the release row, footguns (four fixed ones gone, two added), CI counts. Before: **v1.17.0:** Current block, *Version*, *Cyrius toolchain* (6.7.18), *sakshi* (2.5.10, both bullets), *Binary* (step by step from 1.16.6 on 6.7.10), the cross-build paragraph, *Status*, the aarch64 and Windows pin lines, assertion count **2224** and its delta note, *Fuzz*, *Benchmarks* (46), the CI line's count, the release row, footguns (the `page_write` item closed; version 2 and `wal_rollback`'s false `PATRA_ERR_FULL` added), *Resolved*. **v1.16.6:** Current block, *Version*, *Status*, assertion count **2075**, the aarch64 lines (`qemu-aarch64` only), the CI line's count, the test-delta note, the release row. **v1.16.5:** Current block, *Version*, *Status*, assertion count **1752**, the aarch64, macOS and Windows lines (ecb / ach 1,675 / 1,675; cass 1,672 / 1,672 and every harness; pi), *Fuzz* (`fuzz_bytes` reaches the chain), the release row. **v1.16.4:** Current block, *Version*, *Status*, the Windows lines (1,565 / 1,565 on cass), the macOS run, the re-lock footgun's fix, the release row. **v1.16.3:** Current block, assertion count **1645**, source layout (9,967 lines), the Windows platform line and footgun (by toolchain; the cass run; the re-lock defect), the release row. Before: current block at **v1.16.2**. Assertion count **1631** (the allocation sweep, the TEXT free-list test, the two-database transaction test); source layout re-measured (9,952 lines); footguns: the allocation half closed, the autocommit multi-row limitation added. Earlier in the cut: assertion count 1594; footguns rewritten (two closed, four added). At v1.16.1: assertion count 1413 (the value CI compares the suite against). Footguns gain three v1.16.1-review items (unverified header re-read, 0-handle calls, the process-wide flag). v1.16.1 also fixed three interior bullets the v1.16.0 cut left stale: *Version* (said 1.15.2), *Cyrius toolchain* (said 6.6.18) and *Status* (said v1.15.2), plus *Primary target*'s Windows / agnos gaps (both closed in 1.15.x / agnos 1.57.7), the *sakshi* bullet (said 2.5.2) and the cross-build paragraph's 6.6.6-era warning counts. At v1.16.0: Footguns: Windows single-process, agnos before 1.57.7, the per-statement probe, a refused WAL; the recovery issue moved to *Resolved*. Binary, source layout, sakshi (2.5.7 in 6.7.5) and the bench count re-measured. |
| `roadmap.md` | 2027-01-01 | ✅ Fresh | **v1.17.10:** the *Current* block, the shipped entry, the platform rows, *To file upstream* checked against 6.8.8. Before: **v1.17.9:** the *Current* block, the shipped entry, the platform rows, *To file upstream* checked against 6.8.6. Before: **v1.17.8:** the *Current* block, the shipped entry, the platform rows. Before: **v1.17.7:** the *Current* block, the shipped entry, the platform rows, riscv64 new. Before: **v1.17.6:** the *Current* block, the shipped entry, the platform rows. Before: **v1.17.5:** the *Current* block, the shipped entry, *To file upstream* checked against 6.8.0 (one shipped, one not wanted), the release-hook item gone, the platform rows. Before: **v1.17.4:** the *Current* block, the shipped entry, the platform rows. Before: **v1.17.1:** the *Current* block cut to the current release (older ones are in the CHANGELOG and `state.md`); ten items closed; sit's requests and bhava's issue moved to shipped. Before: **v1.17.0:** Current block; *Open backlog* — consumer-filed bugs none open, sit's DELETE / UPDATE request noted against named indexes; *Recently shipped*; *Open — patra's own* — the `page_write` item closed, `wal_rollback`'s false `PATRA_ERR_FULL`, the byte-loop `memset` / `memcpy` (not filed) and no `DROP INDEX` added, the autocommit item widened to failed writes. **v1.16.6:** Current block; *Deferred* — *a row ref with a negative length answers it* closed; *Platforms* — the preface and the aarch64 row. **v1.16.5:** Current block; *Deferred* — *the fixtures outside `patra.tcyr`* closed, *`fuzz_bytes` corrupts a heap address* and *a row ref longer than the file reads empty* each added and closed in the same cut, *a row ref with a negative length answers it* added; *Platforms* — the aarch64, macOS and Windows rows. **v1.16.4:** Current block; *To file upstream* — the `_xflock_win` re-lock (request 2) shipped in cyrius 6.7.13, two requests remain; *Deferred* — *the rest of the cass run* closed, *the fixtures outside `patra.tcyr`* (macOS, the other harnesses) added; *Platforms* — the macOS and Windows rows and the Windows bullet. **v1.16.3:** Current block; *To file upstream* — `LockFileEx` shipped in cyrius 6.7.12, request 2 is now the `_xflock_win` re-lock defect; *Deferred* — *Windows crash recovery* replaced by *the rest of the cass run*; *Platforms* — the Windows row and bullet by toolchain, the first-run checklist passed on cass. Before: current block at **v1.16.2**; *Open — patra's own* six items: the unchecked-allocations item, opened and closed within the cut, removed; the autocommit multi-row limitation added; the `page_write` item notes splits now reserve first. Earlier in the cut: four closed, `page_write` narrowed to autocommit, allocations, copied identities, the zero-column file added; a third cyrius request written up (ENOTSUP / ESPIPE). At v1.16.1: the two libro 2.10.8 bugs moved from *Open backlog* to *Recently shipped*; *Open — patra's own* gains two items from the release review (header re-read unverified, 0-handle calls); *Platforms* re-run under 6.7.10. At v1.16.0 (it read v1.15.0 on 6.6.6 through 1.15.1 and 1.15.2): Both of patra's own items and the five v1.14.0 wrong answers shipped; four new items, each with a trigger. Three of the five cyrius requests shipped upstream (6.6.9), `fl_alloc` in 6.6.7; two remain unfiled. Platforms re-stated for recovery-per-statement, Windows (cyrius 6.6.9) and agnos 1.57.7. |
| `BENCHMARKS.md` | 2027-01-01 | ✅ Fresh | **v1.17.10: one table, all 47 rows, 1.17.9 beside 1.17.10 plain and optimized, in instructions and in time**; how to count a row in instructions. Before: v1.17.8: a history note for the new row, by pages and instructions; the table is v1.17.1's still. Before: **v1.17.1: one table, all 46 rows, 1.17.0 beside 1.17.1**; the v1.9.5 tables are gone (git has them). Before: v1.17.0: currency note — instruction counts per operation against 1.16.6 on 6.7.18 and the three new rows (agnostic's listing, 306×), wall clock taken at load 25–30 and read as ratios. Currency note brought to v1.16.2: flat, `insert_2k_in_txn` bimodal on this disk, +240 instructions per INSERT; then the sweep's instruction counts (+345 per INSERT in a transaction, a 1,000-row UPDATE −0.59 %) and a discarded run at load 12. v1.16.1 / 6.7.10: flat, with the one +7 % row shown to be placement by instruction count. Before that, v1.16.0 / 6.7.5 / 43 benchmarks, with the per-statement WAL probe priced (about 2.5 us; +12 % to +26 % on the smallest statements). Earlier: v1.15.0 / 6.6.6 / 41, with the finding that sub-10 µs rows move ±20 % on code placement alone. The table itself is still the v1.9.5 baseline. |
| `completed-phases.md` | 2026-12-11 | ✅ Fresh (append-only) | v1.17.1 phase added. Before: v1.17.0 phase added, with a one-line pointer for the still-unrecorded v1.13.9–1.16.6 tail (see *In-flight*). Extended from v1.12.6 through **v1.13.8** — the v1.12.7–1.13.1 patch tail plus a per-release breakdown of the repair arc. It had been carrying a promise to "fold into a 1.12.x phase row at the next phase rewrite" since v1.12.6; that promise is now kept. |
| `requests/README.md` | 2026-12-28 | ✅ Fresh | v1.17.8: none open; yeo-cy-test's page below a cursor among the shipped. Before: v1.17.1: none open; the archived list complete. Before: v1.17.0: two open — sit's 2026-10-30 DELETE / UPDATE-by-index and per-page-sync requests, listed. (At 2026-08-18 the open list was empty, verified against the folder.) Rewritten this sweep to name all five archived requests and to state the partial-ship rule explicitly: sit's v1.13.1 request archived with its second half (scan-path `LIMIT`) carried to the roadmap's Deferred list, because the *consumer's* blocker is gone and leaving the request open would mis-state their position. |
| `requests/archive/README.md` | 2026-12-28 | ✅ Fresh | v1.17.8: yeo-cy-test's request of 2026-12-25 added. Before: v1.17.1: sit's two requests added, with the two that had been missing. Before: **Index was incomplete** — it listed 3 of the 5 archived requests, missing the argonaut escaping P1 (v1.12.10) and sit's result-buffer report (v1.13.1). Both rows added. |
| `requests/archive/2026-08-18-sit-result-buffer-sized-by-table.md` | 2026-08-18 | 📦 Archived + corrected | Recorded "894 tests" for v1.13.1 when the suite reported **893**, and no test was added by that release. Annotated with a correction rather than rewritten, since it is the archived record. The same error reached the CHANGELOG and was fixed at v1.13.2. |
| `requests/archive/*` (4 others) | various | 📦 Shipped — archived | yeo-cy-test concurrent readers, insert-returning-id, sit OR IGNORE, argonaut escaping. All verified shipped. |
| `issues/` (open) | 2026-12-21 | ✅ **0 open** | agnostic's two filings of 2026-12-21 were archived at 1.17.4, one repaired and one found not to be patra's; the repro of the first stays in `issues/repros/`. bhava's filing of 2026-12-09 shipped in 1.17.1 and was archived; its repro stays in `issues/repros/`. The seven filings of 2026-10-20 → 2026-11-06 (sit 1.12.2 ×2, majra 2.12.3, agnostic ×4) shipped in 1.17.0 and were archived with resolution blocks. |
| `issues/archive/*` (23) | 2026-12-21 | 📦 Frozen — RESOLVED | cyrfmt buffer truncation, distlib blank lines, no-portable-mutex, agnos cross-target ABI, table-lookup cache race, TEXT/BLOB readback, distlib named-deps scan, pcache publish order, schema-load prologue (1.14.1), raw-syscall sweep (1.15.0), WAL recovery only at open (1.16.0), `patra_open` without `patra_init` and `CREATE TABLE` FULL-masks-EXISTS (both 1.16.1); the seven 1.17.0 filings (close-on-exec, the WAL path, the before-image read, file modes, page writes, the over-length literal, the newest-rows listing); bhava's of 1.17.1; the two 1.17.4 filings (what an ended thread keeps, resident growth). Index rows added. |

---

## Tier 3 — Architecture (`docs/architecture/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `README.md` | 2026-12-24 | ✅ Fresh | v1.17.7: row 001. Before: v1.17.6: note 007. Before: v1.17.4: row 001 extended. Before: v1.17.0: rows 004 and 005 extended. Index + conventions. v1.16.2: indexes notes 004 and 005, and no longer says there are no numbered notes. |
| `001-thread-local-scratch.md` | 2026-12-24 | ✅ Fresh | v1.17.7: what happens with too few slots left; 128 slots a thread and 112 to claim, not 16. Before: v1.17.6: a fourteenth slot; `patra_init` called again. Before: v1.17.5: four slots added, thirteen; the platform note corrected (macOS and Windows have threads and per-thread slots). Before: v1.17.4: nothing gives a thread's blocks back at its end; `patra_thread_release`. Before: v1.17.1: `TLS_LASTREF` gone, nine slots. Before: v1.16.2: three slots added (`TLS_BTERR`, `TLS_LASTREF`, `TLS_AFFECTED`) with why the writer's results are per-thread, and how a refused first-touch allocation is handled. ⚠ The title and opening still say "16-slot namespace"; the allocator has 112 slots (16–127) since cyrius 6.4.65. Earlier: **Slot map was wrong twice over.** It listed hardcoded indices 0–4, but v1.12.12 moved the slots to runtime `thread_local_alloc()` claiming, and v1.13.6 added a sixth (`TLS_LEXERR`). Table rewritten as *claim order* with the new slot, plus why the lexer flag must be per-thread (readers parse concurrently since v1.12.0, so a global would cross-contaminate parses). |
| `002-flock-non-counted.md` | 2026-12-22 | ✅ Fresh | v1.17.5: waiting for the lock without the statement mutex, and the handle's own. Before: Extended with the v1.13.3 transaction defect, which is the sharpest illustration this note has: property (1) — one unlock releases regardless of nesting — is *exactly* what made a transaction drop its lock at the first statement. Includes the measured before/after lock-state table. |
| `003-page-cache-coherence.md` | 2026-12-23 | ✅ Fresh | v1.17.6: the pool is one block, out of `alloc()`'s heap. Before: v1.17.5: the sixth invariant, the generation before the first page. Before: v1.17.1: a generation per database, and a copy told apart by its path. Before: v1.16.0 added point (4b): a recovery replay flushes the cache and moves `HDR_COMMITGEN` past the restored and the dead transaction's values. Cross-process cache coherence remains ungated (SECURITY.md limitations). |
| `004-test-fault-seams.md` | 2026-12-23 | ✅ Fresh | v1.17.6: a kept block is refused through `ALLOC_MAX`. Before: v1.17.1: the page-read seam, the short write and the kill; the read and kill sweeps. Before: v1.17.0: the read and write seams and the write-failure sweep. New at v1.16.2: the test-only sync and allocation seams in `src/file.cyr` — why they exist, never armed outside `tests/`, a countdown not a filter, the refuse-once mode, the slab drain the ALTER sweep needs; then `_pt_alloc_fail_hits` / `_pages`, the statement sweep, and the blind spots mutation testing found in a sweep's checks. |
| `006-data-page-chains.md` | 2026-12-22 | ✅ Fresh | v1.17.5: the number of a key's entries, and what keeps it. Before: New at v1.17.1: how a table's pages are walked, what each check is for, who may write a page, the order an autocommit statement writes in. |
| `007-memory-kept-across-alloc-reset.md` | 2026-12-23 | ✅ Fresh | New at v1.17.6: a program may take back every byte `alloc()` gave, so nothing patra keeps is there; what a new global that names memory must do; who takes the registry when two threads open first at once. |
| `005-failed-statement-free-list.md` | 2026-12-22 | ✅ Fresh | v1.17.5: the list a killed statement leaves, and one that is a cycle already. Before: v1.17.1: build beside, switch with one write (ALTER, a B-tree split); what a kill leaves. Before: v1.17.0: a failed page *write* — reported, new before pointer, old freed after, the moved-free-list commit. New at v1.16.2: a failed statement must leave the on-disk free list naming only free pages (commit the header, or give every written page back); the reserved pages and their CAS claim; the split reservation; UPDATE's insert-before-remove. |
| `overview.md` | 2026-12-28 | ✅ Fresh | v1.17.8: what bounds the ordered walk. Before: v1.17.1: brought to the code — concurrency, page reclaim, sorting, free list, the *In-flight* defects of v1.13.12 included. Before: v1.17.0: header version 2; named indexes and the ordered walk under *B-tree*. v1.16.6: the BYTES *Read* bullet (a negative length reads as the oversized ref does) and *Consumer API* bullet (`patra_insert_row` refuses a negative length); the prepared-statement paragraph (`patra_bind_text` refuses a negative length). v1.16.5: the BYTES *Read* bullet — a chain whose pages add up past the row's length is refused, a malformed cell reads as `PATRA_ERR_PAGE`, and a ref longer than the file answers length -1 and `PATRA_ERR_PAGE`. **Had zero awareness of the entire 1.13.x arc** — no `_idx_plan`, `_tx_unlock`, `HDR_DBID`, `_bt_mut_walk`, or `TLS_LEXERR`. Added a section covering the durable shape changes, and corrected the concurrency section's transaction caveat, which said a `begin…commit` span is not protected — true across threads, false across processes since v1.13.3. |

---

## Tier 4 — ADRs (`docs/adr/`)

| File | Last touched | Status | Notes |
|---|---|---|---|
| `README.md` | 2026-12-07 | ✅ Fresh | 0006 added at v1.17.0. ADR index; 0005 added at v1.16.2. |
| `template.md` | 2026-05-21 | ✅ Fresh | Version-agnostic. |
| `0001-cyrius-5-5-dce-toolchain-limitation.md` | 2026-09-07 | 📦 **Superseded** | **Superseded at v1.13.12.** For four and a half months (2026-04-21 → 2026-09-07) the ADR's conclusion was "DCE never shrinks the binary"; cyrius **6.5.72** made it eliminate, measured here as a same-tree A/B under 6.6.0: 302,856 → **212,744 B**, −90,112 (−29.75 %). The *decision* (keep `CYRIUS_DCE=1`) is unchanged — only its rationale — so nothing migrates. The standing per-pin-bump re-check (open action 3) retires with it. ⚠ The 6.5.72 attribution is upstream's, not a local A/B: every `cyrius` entry point on this host then ran the installed `cycc` regardless of the manifest pin (no longer true: dispatch honours the pin, re-verified at v1.15.0, and the ADR carries a dated note). |
| `0002-connection-per-thread-concurrency.md` | 2026-12-22 | ✅ Fresh | v1.17.5: an *Update* note, macOS and Windows have threads. Before: v1.17.4: an *Update* note on threads that end. Before: v1.16.1: an *Update* note under *Consequences* says the no-op lock contract before `patra_init` is not a supported mode (`patra_open` refuses). Decision still honoured. The v1.13.3 transaction fix strengthens it (a transaction now holds its lock cross-process) without changing the connection-per-thread model. |
| `0003-opt-in-page-cache.md` | 2026-12-23 | ✅ Fresh | v1.17.6: an *Update* note, "`alloc()` only" superseded. Before: Cache still default-OFF; no consumer has adopted it. |
| `0005-writer-state-per-call-or-thread.md` | 2026-10-14 | ✅ Fresh | New at v1.16.2: a writer's working state is per call or per thread — statements inside a transaction skip the statement mutex, so process globals in the B-tree insert destroyed two databases' indexes under two threads. No new lock. |
| `0004-per-database-wal-and-cache-identity.md` | 2026-09-07 | ✅ Fresh | WAL state and page-cache keys are per-database (1.14.0). No ledger row existed until v1.15.0. Still matches `src/wal.cyr`'s `WalSlot` table and `pcache.cyr`'s `(HDR_DBID, page)` keys. The 2026-09-23 recovery issue it sat beside shipped in 1.16.0 without changing either structure. |
| `0007-data-page-owner.md` | 2026-12-11 | ✅ Fresh | New at v1.17.1: a data page names its table and a B-tree node its tree, in bytes older versions do not read; why not a checksum or a format bump. |
| `0006-named-indexes-beside-the-primary.md` | 2026-12-07 | ✅ Fresh | New at v1.17.0: named indexes beside the unchanged primary, file version 2, and why not a composite key or an additive unnamed `CREATE INDEX`. |

**ADR posture**: the series is at 7 entries (0001 superseded); 0006 crossed the old re-evaluate mark at v1.17.0 — the posture holds (one decision per ADR, each with a live consumer trigger). Re-evaluate at 10.

---

## Tier 5 — Audit reports (`docs/audit/`)

Date-stamped, frozen by design.

| File | Date | Status | Notes |
|---|---|---|---|
| `2026-04-21/security-review.md` | 2026-04-21 | 📦 Frozen + annotated | Pre-1.5 hardening. **§3.5 annotated 2026-08-18**: its never-dispositioned action ("audit every call site of `patra_lock_ex` to confirm lock span covers all `page_write` calls in the tx") was finally executed and found the v1.13.3 transaction defect. An action written down and never run is worth more than a finding closed on paper. |
| `2026-08-18/security-review.md` | 2026-08-18 | 📦 Frozen | Full 16-dimension audit of v1.13.1. **26 distinct defects in a tree where every gate passed** — the report's central finding, and the reason the arc ended with a gates batch. Includes **S1-8**, added after the fact: the WAL/database binding defect that the audit itself missed and that the gate written to close its gap then found. |
| `2026-12-11/security-review.md` | 2026-12-11 | 📦 Frozen | The P(-1) sweep behind v1.17.1, graded on the 2026-08-18 scale; all fixed but the residual items it names. |

**Next audit slot**: before v2.0, or sooner on a CVE pattern in patra's
input-handling paths.

---

## Why this went stale

Worth recording plainly, because the ledger's own header asserted freshness it
did not have for seven cuts.

1. **The ledger is a hand-maintained document inside the set it audits.** When a
   release skips doc-sync, the instrument that would report the skip is skipped
   too. That is not carelessness; it is a structural property.
2. **Facts were duplicated with no single source.** The cyrius pin was asserted
   in 8+ places, the binary size in 5, the test count in 4 — and at v1.13.1 those
   four disagreed (893 vs 894).
3. **The promised automation never existed.** `CLAUDE.md` has asserted a release
   post-hook since `state.md` was created; `release.yml` never touched these
   files, and after v1.13.8 there is no `scripts/` directory at all — its only
   occupant, `version-bump.sh`, was removed as redundant (`VERSION` is the single
   source of truth) and partly dead (its `cyrius.cyml` `sed` stopped matching
   when that field became `${file:VERSION}`).

**What changed at v1.13.7**: four CI gates now derive the load-bearing numbers
from the build and fail when a doc disagrees. That does not make this ledger
self-maintaining — prose still rots — but the *numbers* can no longer drift
silently, which is what actually caused every recurrence above.

---

## Open strategic questions

1. **`docs/development/BENCHMARKS.md` placement.** First-party-documentation
   prescribes `docs/benchmarks.md` or root `BENCHMARKS.md`. **Still deferred.**
   The re-baseline that used to be deferred with it was done at v1.17.1.
2. **`docs/guides/` and `docs/examples/` scaffolding.** `programs/` satisfies the
   examples role, which the standard permits. Guides are not yet earned. **Hold.**

## In-flight (blocked, not stale)

**`completed-phases.md` has no record of v1.13.9 – v1.16.6** (it says so in its
header; v1.17.0 and v1.17.1 are in). It also carries a 1059-vs-1061
assertion-count contradiction to settle against the v1.13.8 CHANGELOG entry. The
other three documents found defective at the v1.13.12 sweep and listed here since
— `architecture/overview.md`, `architecture/README.md`, the two `requests/`
indexes — were corrected at v1.17.1.

**Four dangling internal links**, all pre-existing and all left alone because
fixing them means editing historical records:

| In | Points at | Should be |
|---|---|---|
| `CHANGELOG.md` [1.12.7] | `docs/development/issues/2026-06-28-concurrent-read-table-lookup-cache-race.md` | the file moved to `issues/archive/` — but this is a shipped CHANGELOG entry, and rewriting one to chase a later move is worse than the dead link |
| `CHANGELOG.md` [1.15.0] | `docs/development/issues/2026-09-23-wal-recovery-runs-only-at-open.md` | the same: archived at v1.16.0 (this row added at v1.16.2) |
| `issues/archive/2026-06-28-…` | `../adr/0002-connection-per-thread-concurrency.md` | `../../../adr/…` — the file is three levels below `docs/` since it was archived (this row said `../../adr/`, which is also wrong; corrected v1.16.2) |
| `requests/archive/2026-06-18-yeo-cy-test-insert-returning-id.md` | `../2026-06-09-yeo-cy-test-concurrent-readers.md` | that request is also archived, so the sibling path is now `./` |

**CI checks links since v1.16.2** (*No dangling links between the repo's docs*,
in the docs job): every relative link in a tracked `.md` file must name a file
that exists, with exactly these four allowlisted. Anchors are not checked. Mutation-verified with a planted link.

Also unresolved, and **not** a documentation problem: `state.md`'s release table
has no **1.13.1** row. It was not back-filled because no summary for it exists to
copy — writing one would mean inventing it.

---

## Forward doc-policy commitments

| # | Commitment | Trigger | Notes |
|---|---|---|---|
| 1 | **Build `scripts/release-doc-sync.sh`, or delete the promise.** | Next release | The v1.13.7 CI gates cover the *numbers* (test count, version anchors, dist/sidecar). What remains hand-maintained is prose: this ledger's header, `roadmap.md`'s Current block, `state.md`'s narrative. Either automate those or stop claiming a hook exists — **a documented mechanism that does not exist is worse than none**, because each miss gets attributed to human error instead of to a missing gate. **Evidence since:** 1.14.2 and 1.14.3 skipped `state.md`, `roadmap.md` and this file entirely. |
| 2 | ~~**Architecture-overview refresh**~~ | — | ✅ **DONE 2026-08-18.** Covered through v1.13.8. Previously closed on 2026-06-17 and silently reopened by the 1.13.x arc — which is why it is listed again rather than deleted. |
| 3 | ~~**ADR-0001 DCE re-verification at every pin bump.**~~ | — | ✅ **CLOSED 2026-09-07.** Re-verified under 6.6.0 and the conclusion finally changed: DCE eliminates (302,856 → **212,744 B**, −29.75 %), so the ADR is **Superseded** and the standing re-check retires with it. |
| 5 | ~~**Decide the two unfiled cross-build warnings.**~~ | — | ✅ **CLOSED 2026-09-23 — overtaken upstream.** Neither was filed; both are gone. `--aarch64` builds of `src/lib.cyr` are warning-free since cyrius 6.6.4 and `--agnos` since 6.6.6 (re-measured at v1.15.0; 1.14.3 on 6.6.4 still emitted the agnos one). |
| 4 | **Check whether any deferral's trigger has fired — including whether it has already shipped.** | Every Closeout Pass | New at v1.13.7. This is the check that would have caught "drop the statement mutex on the read path" sitting on the deferred list for thirteen releases after it shipped, and BENCHMARKS' re-baseline slipping past two perf cuts. |

---

## Refresh procedure

1. Find the affected row in the relevant tier table.
2. Update **Last touched**, **Status**, and **Notes**.
3. Re-anchor the header's "Last refresh".
4. **Re-measure the ground-truth table** — do not copy it forward. Every
   recurrence of drift in this repo's history came from copying a number.
5. When bucket counts drift by more than ~3 in any cell, refresh the at-a-glance
   table.

## What this file is NOT

- Not a substitute for [`development/state.md`](development/state.md) (live
  version / size / test / consumer state).
- Not a CHANGELOG (what shipped, not what is stale).
- Not a roadmap (forward work).
- Not a per-doc review log.

---

*Last refresh: 2026-12-21 (v1.17.4 — ground truth and the rows this release touched). Prior: 2026-12-18 (v1.17.3 — the ground-truth rows that release moved); 2026-12-11 (v1.17.1 — targeted release refresh after a P(-1) audit); 2026-12-07 (v1.17.0 — targeted release refresh: ground truth and the rows this cut touched, then corrected against the cut's adversarial docs review). Prior: 2026-10-19 (v1.16.6), 2026-10-18 (v1.16.5), 2026-10-17 (v1.16.4), 2026-10-15 (v1.16.3), 2026-10-14 (v1.16.2); 2026-10-14 (v1.16.1); 2026-10-08 (v1.16.0, the same); 2026-09-23 (v1.15.0 — targeted release sweep, then corrected against the cut's adversarial docs review: agnos cross-build dating, README thread-safety, `fl_alloc` scope, bench spread, inventory counts, ADR rows); 2026-09-07, v1.13.12.*

