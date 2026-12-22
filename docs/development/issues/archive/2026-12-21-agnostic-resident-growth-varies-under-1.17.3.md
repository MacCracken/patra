> **ARCHIVED 2026-12-21 — RESOLVED: the spread is not patra's.** It is the kernel's transparent huge pages, and 1.16.6
> has it too. No patra change was needed; a test now holds what a pool of threads keeps (patra 1.17.4).
>
> **The cause.** With `/sys/kernel/mm/transparent_hugepage/enabled` at `always`, as on the machine this was measured on,
> the kernel backs the server's own heaps 2 MiB at a time, so the resident set moves in 2 MiB steps. One step between
> the 4,500th and the 9,000th crew is 466 B a crew. The rest of the growth came to 448 B in the lowest run, and
> 448 + 466 is the 914 B taken for 1.16.6's own figure. How many steps land in the window is chance.
>
> **The measurement.** agnostic 0.4.6 (`009b911`) on cyrius 6.7.24, step 8 alone, x86_64, Linux 7.3, the versions
> interleaved, four to six servers at a time:
>
> | huge pages | patra | runs | B a crew |
> |---|---|---|---|
> | on | 1.17.3 | 4 | 448, 494, 912, 1,449 |
> | on | 1.16.6 | 4 | 938, 941, 955, 1,444 |
> | off for the server | 1.17.3 | 16 | 692 to 916, median 715 |
> | off for the server | 1.16.6 | 16 | 695 to 986, median 714 |
>
> In 24 of the runs with huge pages off, patra's own allocations were counted in the server. From 4,500 to 9,000 crews
> its live memory moved by at most 7 KiB and its slabs by at most 2 pages, under either version. The runs that still
> read high (858 under 1.17.3; 818, 901 and 986 under 1.16.6) grew in the server's bump heap, which patra does not
> allocate from while it runs statements.
>
> **What 1.17.x does keep that 1.16.6 did not:** about 36 more slab pages over all the server's threads (105 against
> 69), 590 KiB live against 445. Both are reached within the first 2,500 crews and stay there. The two suspects of this
> filing are cleared: the slabs do not grow, and cyrius 6.7.22's cache of large blocks held 28 KiB at most.
>
> **For agnostic.** Turn huge pages off for the measured server and one run reads the cost: in `load-test.py`'s
> `start()`, `subprocess.Popen(..., preexec_fn=lambda: ctypes.CDLL(None).prctl(41, 1, 0, 0, 0))` (`PR_SET_THP_DISABLE`,
> inherited by the server; Linux). About 450 B of the 700 is the freelist's arenas growing, the rest mostly the bump
> heap, and neither is patra's.
>
> **Acceptance:** the first point, met. The second asked for a fix only if it was patra's; its test is in all the same:
> `test_pool_retention_bounded` runs this workload's statements and holds a pool thread to 10 pages, and 2,000 more
> statements to no bump byte and at most 4 blocks.

# A long-running consumer's resident memory grows by a different amount each run under 1.17.3 — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-12-21, from agnostic 0.4.6 (prepared that day, not yet tagged). Measured on patra 1.17.3, the cyrius 6.7.24
fold (`8b02436`), against patra 1.16.6 (`efa2e34`) in the same build.
**Severity:** Low. Nothing is lost and nothing grows without bound: agnostic's load test checks that resident memory stops
growing, and that check passed in every run. What changed is that the growth is no longer steady, so a consumer cannot tell
a leak from noise by measuring it, which is the measurement agnostic uses to hold a crew's cost down.

## Summary

agnostic's load test, step 8, pushes 9,000 crews through a server and reads the process's resident set at 4,500 and at
9,000 crews; the difference over 4,500 is "what a crew keeps". Through patra 1.16.6 it read **914 B a crew** in every run.
With patra 1.17.3 it reads anything from **448 to 1,682 B**. Putting patra 1.16.6 back into the same agnostic build, with
nothing else changed, brings it back to 914 B.

| build | patra | run | resident at 4,500 → 9,000 crews | a crew |
|---|---|---|---|---|
| agnostic 0.4.5, cyrius 6.7.18 | 1.16.6 | step 8 alone | 196,856 → 200,876 KiB | 914 B |
| agnostic 0.4.5, cyrius 6.7.18 | 1.16.6 | steps 1 to 8 | 194,804 → 198,824 KiB | 914 B |
| agnostic 0.4.6, cyrius 6.7.24 | 1.17.3 | step 8 alone | 127,444 → 131,676 KiB | 963 B |
| agnostic 0.4.6, cyrius 6.7.24 | 1.17.3 | steps 1 to 9 | 127,396 → 134,788 KiB | 1,682 B |
| agnostic 0.4.6, cyrius 6.7.24 | 1.17.3 | steps 1 to 9 | 127,384 → 132,644 KiB | 1,196 B |
| agnostic 0.4.6, cyrius 6.7.24 | 1.17.3 | steps 1 to 8 | 129,756 → 131,728 KiB | 448 B |
| agnostic 0.4.6, cyrius 6.7.24 | **1.16.6** | steps 1 to 8 | 127,456 → 131,556 KiB | 932 B |
| agnostic 0.4.6, cyrius 6.7.24 | **1.16.6** | steps 1 to 8 | 129,456 → 133,476 KiB | 914 B |

All on one machine (x86_64, Linux 7.3), the same day, one run at a time with nothing else running. Step 8 starts a server
of its own on a fresh database in every row, so the runs differ only in what ran on the machine before it, in other
processes: nothing, or steps 1 to 7. The 0.4.5 rows are its tag rebuilt from source, at the binary size and the 914 B its
release recorded, so the machine is not what moved.

**What the evidence does and does not show.** Two runs with 1.16.6 against four with 1.17.3 is suggestive, not proof: the
two 1.16.6 runs could be lucky. But both land on the 914 B that 1.16.6 gave in every run before, and the four 1.17.3 runs
land both above and below it, so the growth seems to come in lumps whose timing differs from run to run, rather than as a
steady cost a crew. The sampled series hint at it, though they are rounded to the MiB: one 1.17.3 run grew about 2.6 MiB
over its last 500 crews, where two others grew about half a MiB.

## What agnostic does with patra, a crew at a time

One database, opened once, `patra_init` once, and one agnostic lock around every patra call. The calls come from many
threads: the server's request workers (16 clients in the test) insert at submit and read on every poll, and a crew's outcome
is written by whichever thread refreshes it first, the collector thread or a worker serving a poll. Each crew runs, with `?`
bound by prepared statements:

- `INSERT INTO agnostic_crew_inflight (...) VALUES (...)` at submit, and `DELETE FROM agnostic_crew_inflight WHERE crew_id = ?`
  once its outcome is stored;
- `INSERT INTO agnostic_crews (crew_id, cname, cstatus, doc) VALUES (?, ?, ?, ?)`, where `doc` is the crew's outcome as a
  TEXT, and `CREATE INDEX ON agnostic_crews (crew_id)` exists;
- `INSERT INTO agnostic_crew_index (...)`, with `CREATE INDEX ON agnostic_crew_index (scope)`;
- `SELECT ... WHERE crew_id = ?` on each table to check what is stored, and step 8's readers fetching `doc` by `crew_id`.

The tables and statements are in agnostic's `src/engine/crewstore.cyr`.

## Where to look (unverified)

Read from the 1.17.0 and 1.17.1 CHANGELOG entries, not tested:

- **The per-thread page slab** (`src/file.cyr`, `PG_SLAB_MAX = 32` 4 KB buffers a thread). Each thread that calls patra keeps
  what it freed, up to the cap, so the total depends on how many threads called and how many pages each had out at its peak.
  If 1.17.x holds more pages at once per statement (the index walks for `UPDATE` / `DELETE` of 1.17.1, the checked page walk
  of architecture note 006, the B-tree split rebuilt as one write), then which threads reach their cap, and when, varies
  with the scheduling from run to run, which would look like this. A count of slab-held buffers summed over threads at the end
  of a run would confirm it or clear it.
  Measured since, in [`2026-12-21-agnostic-thread-keeps-slab-and-scratch-after-exit.md`](2026-12-21-agnostic-thread-keeps-slab-and-scratch-after-exit.md):
  after one `INSERT`, a thread's slab holds about 3 pages under 1.17.3 and 2 under 1.16.6, so 1.17.3 does have more pages
  out at once, and each thread that has called patra keeps them.
- **Anything else that grows in steps inside one process,** where the step that lands before or after the 9,000th crew
  decides the reading.

agnostic also keeps an unfiled note that the per-thread slab is never given back when a thread ends, so a thread that wrote
once keeps its slab for good. agnostic's tool journal works around that with one writer thread (its ADR 0040: written from
each crew's own threads, it kept about 18 KB a crew). It is the same mechanism, and may be part of the same answer.

## Reproducing

From an agnostic checkout at 0.4.6 (cyrius 6.7.24) with Python 3:

```sh
CYRIUS_DCE=1 cyrius build src/main.cyr build/agnostic
python3 scripts/load-test.py build/agnostic --steps 1-8     # the last lines: "resident ... a crew"
```

For the 1.16.6 side, in a copy of the tree: remove `"patra"` from `[deps] stdlib` in `cyrius.cyml`, then
`cyrius lib sync --full && cyrius deps`. libro 2.11.3's `[deps.patra]` then vendors 1.16.6 into `lib/patra.cyr` (check the
header's `# Version:` line), and the same build and run read 1.16.6. Each run takes about eight minutes; run them one at a
time, as several at once share the machine's memory.

## Acceptance

- The cause is named: which structure 1.17.x keeps that 1.16.6 did not, or that the spread is not patra's after all, with the
  measurement that shows it.
- If it is patra's, agnostic's step 8 reads a steady figure a crew under the fix, within a run or two of each other, at or
  near 1.16.6's 914 B, and a patra test or bench holds the retained memory of a many-threaded workload to a bound.
