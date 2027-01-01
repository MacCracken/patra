# Patra Benchmarks

Run with `cyrius bench tests/bcyr/patra.bcyr`. The table below was captured on
**2027-01-01, in three builds: patra 1.17.9 by cyrius 6.8.6, 1.17.10 by 6.8.8, and
1.17.10 in cyrius's optimized build**, on Linux 7.3 / ext4 / NVMe / x86-64, pinned
to one core (the two `read_scan_4t` rows to four). The host was shared, load 6 to 8,
so the instructions are the figure to compare: six runs of a build gave the same
number, within 0.001 %. A time is the best of 30 runs, the three builds in turns;
two halves of those runs agree within 16 %, most rows within 8 %. Treat the times as
orders of magnitude, not hardware specs — re-run on your own box to compare.
Databases live under `/tmp` (tmpfs, where `fdatasync` is free) except the
group-commit rows and `insert_2k_in_txn`, which use a real disk.

> **History, newest first.** What each release measured when it shipped. v1.17.1 replaced the per-area
> tables that stood here since v1.9.5 / cyrius 6.0.1 with one table, and v1.17.10 measured that one again, every
> row of it; the suite stands at **47
> benchmarks** (`insert_2k_in_txn` added at v1.14.0; `select_point_10k` and `update_point_10k` at v1.16.0;
> `insert_1k_named_idx`, `listing_10k_limit51_scope_idx` and `listing_10k_limit51_named_idx` at v1.17.0;
> `listing_10k_limit51_half_way` at v1.17.8).
>
> - **v1.17.10: the same work in 58 % of the instructions, and in 33 % in an optimized build.** No line of code in
>   patra changed: cyrius 6.8.7 and 6.8.8 write better code. Over the 47 rows a plain build needs 42 to 74 % of
>   1.17.9's instructions and an optimized one 16 to 53 % (the two figures in the title are geometric means). The
>   times of the 44 rows that wait for no disk are 41 to 104 % and 25 to 104 %: an `INSERT` spends most of its own in
>   the kernel, a scan in patra. The table that stood here, 1.17.0 beside 1.17.1 on another host, is in git.
>
> - **v1.17.8: an ordered page costs about the same anywhere in the table.** The new row is the 51 rows half way
>   down agnostic's listing, below a cursor on `submitted`. By pages read and instructions per query (user space),
>   1.17.7 beside 1.17.8, both built by cyrius 6.8.5: 3,902 → 153 pages, 56,214,703 → 517,975 instructions
>   (**109×**). 200 of 40,000 rows half way down: 4,354 → 74 pages, 139,758,090 → 662,564 (**211×**). At the newest
>   end, where the walk had nothing to pass over, +1 %. The other rows were not measured again, and nothing was timed:
>   the host was shared.
>
> - **v1.17.1: 43 rows level or faster, three slower.** `jsonl_append_1k` 2.8 → 3.2 µs is real — an append
>   now checks that the last line is whole, one more system call; `jsonl_read_1k` +5 % and `delete_50` +1 % are
>   within the spread. Most of the gain is clearing and copying pages and rows eight bytes at a time
>   (`_pt_zero` / `_pt_copy`): the stdlib's `memset` / `memcpy` are byte loops, and one 4 KB clear cost 110,000
>   instructions. Instructions per operation, and sit's two workloads on a disk, are in CHANGELOG [1.17.1].
>
> - **v1.17.0: flat by instruction count; agnostic's listing 306×.** The host sat
>   at load 25–30 (other sessions) for the whole cut, which inflated every
>   wall-clock row three- to five-fold against the table below, so the A/B is by
>   instructions retired (`perf_event_open`, user space), 1.16.6 against 1.17.0,
>   both built by cyrius 6.7.18: prepared INSERT +563 per statement (+0.56 %), in
>   a transaction +550 (+0.40 %), point SELECT +397 (+0.50 %), point UPDATE over
>   3,000 rows +2,279 (+0.10 %). A named `INT` index costs 15,804 per INSERT
>   (101,930 → 117,734). agnostic's listing — the newest 51 of a 10,000-row scope,
>   eleven columns, ordered by `submitted DESC, crew_id DESC` — costs
>   **1,045,501,307** instructions with its scope index alone and **3,412,559** with
>   a named index on `submitted`, which the query walks and stops (**306×**); wall
>   clock under that load 262 ms → 1.39 ms (min 0.67 ms). The pin move alone made
>   the demo binary 64,104 B smaller (DCE-on). The first cut of the B-tree split
>   reorder cost 3,400 instructions per INSERT — a second 4 KB `memset`, a byte
>   loop in the stdlib — and was rebuilt without it before release.
>
> - **v1.16.2: flat, and `insert_2k_in_txn` is bimodal on this disk.** Six
>   interleaved runs each of 1.16.1 and 1.16.2 from a real-disk directory,
>   medians: every row within 4 % but `select_idx_eq_unique_500` +8.8 % (75 more
>   instructions per lookup, +0.04 %: placement) and `insert_2k_in_txn`
>   90.3 → 108.0 us, where both builds land at about 89 or about 128 us per run
>   (one slow run in six for 1.16.1, three for 1.16.2) with the same 70 WAL and
>   2 commit syncs — read that row as the disk's fsync latency, not the code.
>   +240 instructions per INSERT in a transaction (+0.13 %), mostly the header
>   verification every statement now does. The allocation sweep and the
>   writer-state fix that followed, against that first half, by instruction
>   count: INSERT in a transaction +345 (+0.16 %), indexed point SELECT +361
>   (+0.20 %), one-row UPDATE +524 (+0.10 %), a 1,000-row UPDATE −0.59 % (SET
>   columns resolved once per statement), parser +0.00 %. Wall clock on a quiet
>   host: within ±2.5 % but `update_where` +7.8 % before that last change and
>   `jsonl_append_1k` +5.7 % (unchanged code); a run at load 12 was discarded.
>
> - **v1.16.1: flat across the pin move and the code.** Three interleaved runs
>   each of 1.16.0 on 6.7.5, 1.16.0 on 6.7.10 and 1.16.1 on 6.7.10, medians,
>   from tmpfs — so the fdatasync rows there are meaningless, and were re-run
>   from a real disk: `insert_500_sync_full` 915.3 → 918.3 → 914.7 us,
>   `insert_500_sync_batch` 53.9 → 53.0 → 53.6, `insert_2k_in_txn`
>   87.9 → 89.0 → 94.7 (overlapping spreads). The later `tbl_find` clamp adds 21
>   instructions per INSERT (+0.012 %). On tmpfs, the pin move's largest rows,
>   `dedup_select_then_insert_row_500` +6.9 % and `select_idx_eq_unique_500`
>   +5.7 %, reverse at the next step (−7.0 %, −8.3 %). The code's one row past
>   4 % is `insert_2k_in_txn`, 20.8 → 22.3 us in all three runs, but the path
>   retires **178,787 user-space instructions per INSERT on both trees**
>   (`perf_event_open`, 2,000- and 4,000-insert drivers differenced): placement,
>   consistent with the v1.15.0 finding below. `select_point_10k` 26.5 → 26.0 us,
>   `update_point_10k` 20.6 → 20.6, `read_scan_4t_par` 147.9 → 142.3,
>   `order_by_200` 51.2 → 50.9.
>
> - **v1.16.0: one failed `open(2)` per locked statement, about 2.5 us here.**
>   WAL recovery now runs before every statement, which probes for an orphaned
>   `<db>.wal`. Three runs each of the 6.7.5-pinned tree before the fix and the
>   release, medians, tmpfs: `select_point_10k` 22.8 → 25.5 us (+12 %),
>   `update_point_10k` 18.0 → 20.7 us (+15 %), `insert_1k_prepared`
>   17.3 → 20.0 us, `dedup_insert_row_or_ignore_500` 8.9 → 11.2 us (+26 %, the
>   smallest statement in the suite), `insert_1k` 23.9 → 25.0 us, `select_1k`
>   997 → 1,008 us; `read_scan_4t_par` 143.8 → 142.3 us and the `parse_*` rows
>   within 0.5 %. The two new rows exist to price exactly this. One clock read
>   costs 1.3 us on this host, so syscalls are dear here; the roadmap records
>   how the probe could be made free.
>
> - **v1.15.0: flat, with one lesson about this suite.** Four interleaved rounds
>   of 1.14.3 on 6.6.4, 1.14.3 on 6.6.6, and 1.15.0, on a host shared with other
>   test load: no benchmark moved past its own spread at either step (medians in
>   `state.md`). But the five `parse_*` benchmarks (7–10 µs) read +2 % to +5 %
>   in that run and **+16 % to +22 %** in an earlier build of the same change
>   whose only difference was the bench harness's spelling of `close`. Counted
>   with `perf_event_open`, the parser retires exactly the same instructions
>   before and after (799,726 per five-parse iteration). **Sub-10 µs rows here
>   move ±20 % with code placement alone.** Read deltas there as noise unless an
>   instruction count agrees. Also: `lib/bench.cyr` was rewritten in cyrius 6.6.5
>   and its `min` / `max` changed meaning; compare `avg` across that boundary.
>
> - **v1.13.12 full run under cyrius 6.6.0: no regression.** The four
>   regression-sensitive benchmarks against their recorded figures —
>   `order_by_200` **43.4 µs** (vs 45.1 at v1.13.9, the hybrid-sort parity
>   number), `delete_50` **127.5 µs** (vs 132.7), `read_scan_4t_par`
>   **141.1 µs** (vs 143), `insert_1k` **21.7 µs**. A 38-release toolchain span
>   with a genuine codegen change (6.5.72's dead-code elimination) moved none of
>   them, which is the expected result: DCE removes *unreachable* code and the
>   benchmarks exercise reachable paths only.
> - ⚠ **`state.md`'s representative subset was an order of magnitude wrong on
>   several rows** until v1.13.12 — it had been carried forward from a
>   v1.9.5/v1.10.3-era copy without re-measurement
>   (`select_idx_eq_unique_500` read 239 µs against a measured 23.4 µs;
>   `insert_500_sync_full` 3.22 ms against 949 µs). Re-anchored there. **This
>   table's legacy rows have the same problem** and are the reason the
>   re-baseline below keeps mattering — treat any row not dated 2026-09-07 as
>   indicative, not current.
>
> Two spot re-runs from earlier cuts still matter:
>
> - **v1.13.1 changed the read path materially** — `_patra_query_exec` had sized
>   its result buffer by the *table's* row count rather than the query's, so an
>   indexed equality lookup allocated and zeroed a buffer for every row in the
>   table. Indexed lookups went **41× faster at 32 MB** (1,989,206 → 47,977 ns)
>   and the curve went **flat** across 1.2 / 4.8 / 32 MB. Scan-path queries are
>   unchanged. The legacy rows below predate this and understate the index path.
> - **The 1.13.2 – 1.13.8 repair arc did not move the benchmarks.** Full runs at
>   each cut stayed within noise (v1.13.8: `insert_1k_exec` 24.2 µs,
>   `read_scan_4t_par` 141.8 µs, `select_idx_eq_unique_500` 22.1 µs,
>   `btree_search_1k` 2.1 µs). That is expected rather than lucky: the added
>   bounds checks are O(1) per call, the type validation is once per statement
>   over ≤15 items, and the WAL's new `fdatasync` is bounded to explicit
>   transactions (`_wal_fd` is -1 outside one) — which is precisely why no
>   auto-commit benchmark sees it.
>
> No hot-path rewrite since v1.8.2 apart from v1.13.1's buffer sizing and
> v1.13.9's merge sort, until v1.17.1, which also did the full re-baseline this note kept deferring.

## The table

Each row is one operation. *1.17.9* is built by its pin, cyrius 6.8.6; *1.17.10* by 6.8.8; *optimized* is 1.17.10 with
`CYRIUS_RELEASE=1`.

| Benchmark | instructions, 1.17.9 | 1.17.10 | optimized | time, 1.17.9 | 1.17.10 | optimized | |
|---|---:|---:|---:|---:|---:|---:|---|
| `sql_tokenize` | 5,845 | 4,317 | 2,798 | 237 ns | 201 ns | 184 ns | `INSERT INTO users VALUES (42, 'hello world')` |
| `parse_insert` | 14,642 | 8,312 | 4,897 | 513 ns | 351 ns | 297 ns | tokenize + parse |
| `parse_select` | 11,202 | 5,718 | 3,189 | 375 ns | 229 ns | 193 ns |  |
| `parse_where` | 16,583 | 9,862 | 5,940 | 593 ns | 419 ns | 358 ns | `WHERE age > 25 AND id < 100` |
| `parse_update` | 16,221 | 9,530 | 5,774 | 595 ns | 410 ns | 349 ns |  |
| `parse_like` | 14,388 | 8,128 | 4,742 | 502 ns | 339 ns | 292 ns | `WHERE name LIKE '%ab_cd%'` |
| `row_encode_2col` | 1,491 | 742 | 305 | 45 ns | 21 ns | 11 ns | INT + STR |
| `page_alloc_1k` | 936 | 672 | 441 | 763 ns | 794 ns | 793 ns | no free-list reuse |
| `insert_1k` | 30,765 | 18,414 | 11,171 | 3.82 µs | 3.48 µs | 3.29 µs | per insert |
| `select_1k` | 827,302 | 383,084 | 172,012 | 63.1 µs | 51.1 µs | 43.5 µs | scan of 1,000 rows, 2 columns |
| `select_where_1k` | 1,025,972 | 509,112 | 239,939 | 74.6 µs | 59.3 µs | 50.0 µs | scan + WHERE |
| `update_where` | 1,278,823 | 706,717 | 383,056 | 72.1 µs | 54.1 µs | 43.1 µs | `UPDATE … WHERE id = 1`, no index |
| `delete_50` | 191,991 | 122,861 | 80,991 | 29.1 µs | 27.3 µs | 23.7 µs | `DELETE FROM del` |
| `roundtrip` | 210,303 | 122,114 | 73,609 | 28.0 µs | 24.6 µs | 23.0 µs | open, 2 inserts, select, update, delete, close |
| `jsonl_append_1k` | 877 | 619 | 428 | 444 ns | 435 ns | 417 ns | per line; one more system call since 1.17.1 |
| `jsonl_read_1k` | 498,316 | 315,979 | 150,699 | 15.1 µs | 11.3 µs | 5.77 µs | 1,000 lines |
| `btree_insert_1k` | 3,377 | 2,060 | 1,336 | 617 ns | 576 ns | 538 ns | per key |
| `btree_search_1k` | 2,218 | 1,635 | 1,172 | 398 ns | 385 ns | 355 ns | per lookup |
| `select_idx_eq_500` | 524,236 | 261,586 | 124,425 | 25.4 µs | 17.6 µs | 13.6 µs | all 500 rows match: the index is given up for a scan |
| `select_scan_500` | 422,153 | 196,473 | 89,094 | 19.5 µs | 12.9 µs | 9.85 µs | the same without an index |
| `select_idx_eq_unique_500` | 24,808 | 15,563 | 9,881 | 2.67 µs | 2.37 µs | 2.23 µs | one row of 500 |
| `select_idx_range_400_of_2000` | 543,654 | 292,194 | 153,287 | 26.1 µs | 17.7 µs | 14.3 µs | range, 400 of 2,000 rows |
| `select_idx_500_tombstones` | 24,356 | 15,227 | 9,662 | 2.52 µs | 2.30 µs | 2.08 µs | after 500 deletes |
| `select_idx_500_vacuumed` | 24,356 | 15,227 | 9,662 | 2.53 µs | 2.31 µs | 2.04 µs | the same after VACUUM |
| `order_by_200` | 213,107 | 127,469 | 76,045 | 9.02 µs | 5.58 µs | 4.23 µs | 200 rows, one key |
| `bytes_insert_2kb` | 20,154 | 11,172 | 6,516 | 3.58 µs | 3.23 µs | 3.02 µs | `patra_insert_row` |
| `bytes_read_2kb` | 5,231 | 2,201 | 844 | 150 ns | 73 ns | 37 ns | from the result set |
| `dedup_select_then_insert_500` | 27,582 | 17,329 | 10,968 | 2.76 µs | 2.49 µs | 2.20 µs | the workaround `OR IGNORE` replaced |
| `dedup_insert_or_ignore_500` | 29,022 | 18,414 | 11,629 | 2.89 µs | 2.57 µs | 2.41 µs | INT key |
| `dedup_select_then_insert_row_500` | 33,028 | 21,827 | 13,236 | 3.19 µs | 2.81 µs | 2.66 µs | BYTES row, the workaround |
| `dedup_insert_row_or_ignore_500` | 16,975 | 11,328 | 6,823 | 2.39 µs | 2.27 µs | 2.13 µs | BYTES row, key probed before the chain is written |
| `str_dedup_insert_or_ignore_500` | 36,181 | 22,776 | 13,528 | 3.15 µs | 2.74 µs | 2.56 µs | STR key |
| `select_str_idx_eq_500` | 28,526 | 18,893 | 11,334 | 2.78 µs | 2.49 µs | 2.43 µs | hashed key, verified on a hit |
| `select_str_scan_500` | 155,232 | 102,917 | 64,977 | 12.1 µs | 10.2 µs | 8.83 µs | the same without an index |
| `insert_500_sync_full` | 26,089 | 15,747 | 9,720 | 2.16 ms | 2.16 ms | 2.16 ms | real disk; one `fdatasync` per statement |
| `insert_500_sync_batch` | 26,052 | 15,717 | 9,709 | 48.1 µs | 47.3 µs | 50.2 µs | real disk; one per 64 writes: 45× faster than FULL here |
| `insert_2k_in_txn` | 25,408 | 15,172 | 9,247 | 11.4 µs | 11.1 µs | 10.9 µs | real disk; one transaction, two STR and an index |
| `insert_1k_exec` | 29,861 | 17,791 | 10,820 | 3.92 µs | 3.47 µs | 3.17 µs | `patra_exec` |
| `insert_1k_prepared` | 25,738 | 13,846 | 7,667 | 3.62 µs | 3.23 µs | 2.95 µs | `patra_exec_prepared` |
| `select_point_10k` | 24,585 | 15,542 | 9,961 | 2.52 µs | 2.27 µs | 2.10 µs | one row of 10,000 by index |
| `update_point_10k` | 24,778 | 15,814 | 10,025 | 2.91 µs | 2.64 µs | 2.49 µs | the same, `UPDATE` |
| `read_scan_4t_par` | 422,799 | 196,985 | 89,474 | 9.81 µs | 6.49 µs | 5.74 µs | 4 threads, a handle each, 500 rows; per scan |
| `read_scan_4t_cached` | 782,635 | 345,700 | 145,138 | 21.0 µs | 8.53 µs | 6.05 µs | the same with the opt-in page cache, which its lock makes slower on cached data ([ADR-0003](../adr/0003-opt-in-page-cache.md)) |
| `insert_1k_named_idx` | 42,850 | 25,500 | 14,677 | 4.98 µs | 4.31 µs | 4.01 µs | a primary and a named index |
| `listing_10k_limit51_scope_idx` | 98,972,145 | 48,625,565 | 25,083,631 | 4.41 ms | 2.82 ms | 2.23 ms | newest 51 of 10,000, scope index only |
| `listing_10k_limit51_named_idx` | 422,676 | 251,811 | 148,962 | 35.0 µs | 29.7 µs | 26.9 µs | the same, walking a named index |
| `listing_10k_limit51_half_way` | 510,893 | 301,899 | 177,250 | 43.6 µs | 37.5 µs | 34.3 µs | the same, half way down the listing, below a cursor |

`insert_500_sync_full` is the disk's `fdatasync` and nothing else, and so is most of `insert_500_sync_batch`. The
instructions are user space only: a row whose time hardly moves (`page_alloc_1k`, `jsonl_append_1k`) spends it in the
kernel.

## Perf arc — 1.6.0 → 1.8.1

Four-version sweep that cleared sit's v0.6.4 perf-review punch list.

| Version | Win | Bench evidence (re-baselined under cyrius 6.0.1) |
|---------|-----|----------------|
| **1.6.1** | Sized string accessor (`patra_result_get_str_len`) | Removes consumer-side `strnlen` defensive wrappers. No bench delta — accessor change. |
| **1.7.0** | `INSERT OR IGNORE` SQL syntax | `dedup_insert_or_ignore_500`: 14µs vs 250µs workaround (~18×) |
| **1.7.1** | STR-keyed B+ tree (hash + verify) | `select_str_idx_eq_500`: 243µs vs 315µs scan (~23%); `str_dedup_insert_or_ignore_500`: 15µs |
| **1.8.0** | Group commit / batched fsync | `insert_500_sync_batch`: 90µs vs 3.22ms FULL (~36× on real disk under cyrius 6.0.1; was ~64× on the original 5.6.39/btrfs measurement — see Re-baseline notes) |
| **1.8.1** | Cyrius pin → 5.6.39 (compatibility floor capturing the 5.6.21→5.6.39 compiler chain — regalloc, codebuf compaction, dead-store elim) | No code changes; perf gains are compiler-side and inherited automatically. |
| **1.8.2** | Page slab + word-at-a-time `_memeq256` + prepared statements | `insert_1k_prepared`: 13µs vs `insert_1k_exec`: 20µs (~35%). Slab + memeq256 are load-bearing — without them the 4KB stmt snapshot copy + 256-byte STR compares would dominate. |

## Re-baseline notes (2026-05-21)

*The v1.9.5 tables this section compares against were replaced at v1.17.1; git history has them.*

Re-ran the full 35-bench suite under cyrius 6.0.1 on the v1.9.5 source. Two runs;
medians taken where noise spanned >5%. Delta versus the 2026-04-24 / v1.8.1 /
cyrius 5.6.39 table:

| Class | Direction | Magnitude | Reading |
|---|---|---|---|
| tmpfs-bound parse / row / page / btree / select | flat-to-faster | 0% – 10% | Compiler-side wins from cyrius 5.6.39 → 6.0.1 (regalloc + DCE improvements compounding). Nothing source-side changed in patra's hot paths since 1.8.2 |
| `select_where_1k` | faster | ~22% (1.51ms → 1.18ms) | Largest tmpfs improvement. Likely from cyrius's WHERE-evaluator codegen improvements over the 5.6 → 6.0 arc; patra's `where.cyr` hasn't changed since 1.5.2 |
| `insert_500_sync_full` | faster | ~84% (19.7ms → 3.22ms) | **Hardware-class shift.** Disk-bound; the 2026-04 measurement was a slower NVMe / kernel-version combination. fdatasync latency, not compiler or source, dominates here. The 1.8.0 group-commit speedup ratio (FULL / BATCH) recomputes from ~64× to ~36× under the new hardware floor, but the absolute BATCH improvement (90µs/insert) is what consumers actually see — and that's flat to slightly faster |
| `insert_500_sync_batch` | faster | ~70% (300µs → 90µs) | Same hardware-class shift compounded by compiler wins. amortized fdatasync count is unchanged (~8 syncs / 500 inserts); per-fsync latency dropped |
| `bytes_read_2kb` | slightly slower | ~20% (5µs → 6µs) | Within noise (min/max range 4–16µs). Not real |
| Everything else | flat | within ±5% | No regression. |

**Bottom line**: cyrius 6.0.1 is faster than 5.6.39 on every bench (no regressions). The big disk-path numbers (`sync_full`, `sync_batch`) shifted dramatically because the underlying NVMe is faster on this measurement host — those numbers should be re-anchored on the consumer's hardware, not taken as a 6.0.1-vs-5.6.39 claim. The ratios that matter (BATCH vs FULL speedup, prepared vs exec speedup, OR-IGNORE vs workaround speedup) are within ±10% of the 1.8.x story; same ballpark, same recommendations.

## Methodology notes

- Each bench reports `avg (min/max) [iters]`. `cyrius bench` runs warm-up
  iterations before timing; numbers are wall-clock medians within the run.
- On a shared host, interleave the builds and compare minima, or count instructions
  (`perf_event_open`, user space): load cannot inflate either. To count them row by row, set `_bench_clock_fp`
  (`lib/bench.cyr`) to a function that reads such a counter: every figure of the suite is in instructions then, and
  with the counter's `inherit` bit the threads of the `read_scan_4t` rows count too.
- /tmp is tmpfs on most Linux distributions — `fdatasync` is a no-op there.
  Group-commit benches use a path in the working directory (`./bench_groupcommit.patra`)
  to avoid hiding the durability cost; run them from a real disk.
- patra has no consumer-facing tuning knobs other than `patra_set_sync_mode`
  (1.8.0). All numbers above are with default mode unless noted.
- For hardware-bound benches (`insert_500_sync_*`, anything touching real disk),
  re-run on your target hardware before quoting absolute numbers — the
  fdatasync latency floor varies by 5–10× across consumer NVMe / SATA SSD /
  enterprise NVMe / btrfs vs ext4.
