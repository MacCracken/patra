# Patra Security & Correctness Audit — 2026-12-11

> **Scope**: all of patra **v1.17.0** (`src/`, 11,148 lines in 12 modules), as the P(-1) sweep of v1.17.1.
> **Baseline**: 2,224 tests, 8 / 8 fuzz, lint 0-warn, libro and vidya green — on the tree that had every defect below.
> **Outcome**: everything listed is fixed in **v1.17.1** with a test that fails on the 1.17.0 code, except the
> residual items at the end.
>
> Frozen by date, per `docs/audit/` convention. Prior reports: [2026-08-18](../2026-08-18/security-review.md),
> [2026-04-21](../2026-04-21/security-review.md).

Grades are those of the 2026-08-18 report: **S0** ordinary API use on a healthy file; **S1** a malformed or hostile
file, or a crash; **S2** a wrong answer, or an unusual but legitimate sequence; **S3** hygiene. Each item was
reproduced on 1.17.0 before it was fixed. Details and migration notes are in CHANGELOG [1.17.1].

## Method

Every line of `src/` read against four questions: what happens if this write, read or allocation fails; if the
process dies here; if this page is not what the pointer says it is; if the input is at the limit. Then seams and
sweeps rather than single cases — a refused read at every page read, a kill before every page write of 15
statements, random damage to a B-tree, random statements against an unindexed twin and against sqlite3's answers —
and mutation of each fix. Three independent reviewers attacked the result, each on its own copy, and found five more
defects, most of them in the fixes themselves; their fuzzers pass on the final code.

## S0 — ordinary use, healthy file

| | Was | Now |
|---|---|---|
| S0-1 | An `INSERT` after a `ROLLBACK` went to a remembered page that was free by then, or another table's. `PATRA_OK`. | The memory is dropped with the rollback, and a page must be stamped with its table to be appended to. |
| S0-2 | Tokens after the last clause were dropped: `DELETE FROM t WEHRE id = 2` emptied `t`. | `PATRA_ERR_SYNTAX`. |
| S0-3 | `DROP COLUMN` left the `AUTOINCREMENT` marker on a neighbour: an `INSERT` wrote the id over a `TEXT` value's page number, so a row named another row's text and freed it. | The marker moves or goes with its column. |
| S0-4 | 34 placeholders fit the parser and 32 the handle: `patra_bind_*` wrote past its end. | `patra_prepare` refuses more than 32. |
| S0-5 | The next `AUTOINCREMENT` id after the largest i64, and a `SUM` past it, wrapped. | `PATRA_ERR_FULL`; the query fails. |

## S1 — hostile or damaged file, crash, failing disk

| | Was | Now |
|---|---|---|
| S1-1 | A negative key count in a B-tree page was clamped from above only: an `INSERT` wrote its key at an offset the file chose, before the buffer. | Nodes are read through one function that checks type, count and owner. |
| S1-2 | A crafted index root let `DROP TABLE` free another table's pages; a tree naming a page twice freed it twice, or kept the walk going 64¹⁰ times under the lock. | Owner checked, every walk has a budget. |
| S1-3 | A free-list link out of range reached the header; the file could not be opened again. | Refused at allocation. |
| S1-4 | A page that could not be read was taken for the one read before it, at some twenty sites: rows returned twice, written over the page, or another table's pages freed. | One checked walk ([note 006](../../architecture/006-data-page-chains.md)); the failure is reported. |
| S1-5 | `COMMIT` answered `PATRA_OK` when its WAL could not be removed, and the next statement replayed it. | The WAL is emptied, or the commit fails. |
| S1-6 | A WAL that was there but could not be opened was taken for none. | The statement fails. |
| S1-7 | A WAL record cut short by a full disk put the later ones out of step; the rollback stopped there. | Each record has its own offset; an incomplete rollback says so. |
| S1-8 | A kill inside an autocommit statement could lose index entries, or give one page to two owners. | Write order, and a B-tree split that is one write to the tree ([note 005](../../architecture/005-failed-statement-free-list.md)). |
| S1-9 | An ALTER that failed part-way lost the rows it had not reached. | Built beside, switched with one write. |

## S2 — wrong answers

A `STR` holding a NUL matched its prefix and not itself (bhava). An index out of step with its rows silently left
rows out. The opt-in page cache kept one generation for all databases, and served stale pages with two open. A lock
wait cut short by a signal went ahead without the lock. `jsonl_get_*` took a value for a key, so data chose which
field was read. `patra_rollback` reported a complete restore as failed. Two processes creating one database: one
could be refused.

## S3 — hygiene

A 0 statement or path faulted. A failed `BEGIN` left an empty WAL. A WAL slot kept its largest page list for the life
of the process.

## Residual risk

- **Power loss in autocommit.** The orders above hold for a killed process. A power loss can keep a later write and
  lose an earlier one; only a transaction is safe against it. (`SECURITY.md`, roadmap)
- **A crafted file can still hold wrong rows.** Owners and counts are checked; content has no checksum.
- **Not run on hardware other than Linux x86_64.** aarch64 ran under qemu, the Windows build under wine; macOS and
  agnos were compiled only.
