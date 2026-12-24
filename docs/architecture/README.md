# Architecture Notes

> Index of patra architecture documents. Conventions per [first-party-documentation § Architecture Notes](https://github.com/MacCracken/agnosticos/blob/main/docs/development/planning/first-party-documentation.md#architecture-notes).

Architecture documents capture invariants, constraints, and quirks a reader **cannot derive from the code alone**. These are *how the world is*, not *what we chose* (that's an ADR) and not *how to do X* (that's a guide).

## Conventions

- **System overview**: [`overview.md`](overview.md) — module map, file format, page layouts, SQL pipeline. The whole-system view; the place to start.
- **Numbered notes**: `NNN-kebab-case-title.md`, zero-padded to three digits. **Never renumber.** Numbered chronologically in order of discovery.

## What belongs here

- File-format invariants beyond what the code self-documents
- Cross-module invariants enforced by convention, not by the compiler (e.g. include order, page-type tagging)
- Lifetime / memory-layout assumptions
- "Don't touch X without reading Y first" warnings

## What does NOT belong here

- Bug reports — use [`../development/issues/`](../development/issues/)
- TODOs — use [`../development/roadmap.md`](../development/roadmap.md)
- Decision rationale — use [`../adr/`](../adr/)

## Index

| # | Title | Affects | Hook |
|---|---|---|---|
| — | [overview.md](overview.md) | All of `src/` | System-level: `.patra` file format header, page layouts (B-tree leaf / internal / JSONL / BYTES chain) + page-slab allocator, TEXT/BYTES chain storage, AUTOINCREMENT, B-tree shape + STR-keyed hashing, SQL pipeline + prepared/bind dispatch, concurrency (flock + in-process futex mutex), durability sync modes, write-readback. |
| 001 | [thread-local-scratch.md](001-thread-local-scratch.md) | `sql.cyr`, `file.cyr`, `lib.cyr` | P2: the per-thread TLS scratch model + the canonical map of the 14 slots; `thread_local_init` contract for main / worker / foreign threads. **1.17.4:** nothing frees a thread's slots at its end — `patra_thread_release`, and what a new slot must do for it. **1.17.7:** `patra_init` refuses when too few are left. |
| 002 | [flock-non-counted.md](002-flock-non-counted.md) | `file.cyr`, `lib.cyr` | P2: flock conflicts across fds/processes (connection-per-thread arbiter) and is NON-counted (a nested lock is a no-op, one `LOCK_UN` fully releases) — why reader/writer mutual exclusion lets the cache skip live-writer coherence. **1.17.5:** the order of the handle's mutex, the file's lock and the statement mutex — a writer never waits for a file with the last one held. |
| 003 | [page-cache-coherence.md](003-page-cache-coherence.md) | `pcache.cyr`, `page.cyr`, `lib.cyr` | P2: the opt-in page cache's coherence — invalidate-on-write (Variant I), the `HDR_COMMITGEN` gen gate, the publish-inside-`LOCK_EX` invariant, and the BYTES/TEXT lazy-read TOCTOU caveat (**closed in v1.12.8** — `_rs_materialize` snapshots under the flock; dated update in the note). **1.17.5:** the generation goes out before a statement's first page, for a writer killed in another process. |
| 004 | [test-fault-seams.md](004-test-fault-seams.md) | `file.cyr`, `tests/tcyr/patra.tcyr` | v1.16.2: the test-only `_pt_sync_fail_*` / `_pt_alloc_fail_*` globals that make a sync or an allocation fail on demand — why they exist (no other way to reach the durability and refused-allocation paths), and the rules: never armed outside tests/, a countdown not a filter, not thread-safe, don't move the checks; `_pt_alloc_fail_pages` to reach page buffers; a sweep's checks must look past the query layer. **1.17.0:** a read seam and a write seam (`_pt_read_fail_*` / `_pt_write_fail_*`) behind the WAL's before-image read and `page_write`'s write, and the write-failure sweep. |
| 005 | [failed-statement-free-list.md](005-failed-statement-free-list.md) | `page.cyr`, `bytes.cyr`, `btree.cyr`, `table.cyr`, `lib.cyr` | v1.16.2: every statement re-reads the header, so a failed statement must leave the on-disk free list naming only free pages — commit the header anyway, or give every written page back; giving back cannot allocate (reserved pages, claimed by CAS); a B-tree split reserves its pages first; UPDATE inserts the new index entry before removing the old. **1.17.0:** a failed page *write* — never reported as success (`_pt_wfail_*`), new before pointer and old freed after, and a failure that moved the free list commits the header. **1.17.5:** the list a *killed* statement leaves can start with a page in use, or be a cycle already: what `page_free` and `page_alloc` ask. |
| 006 | [data-page-chains.md](006-data-page-chains.md) | `table.cyr`, `lib.cyr` | v1.17.1: every statement walks a table's data pages through `_dp_step`; a link to a page that is not the table's ends the chain when every counted row has been seen and is `PATRA_ERR_PAGE` when not; the order INSERT / UPDATE / DELETE write a row and its index entries in, so that a process killed between two writes leaves every row findable, and how a reader tells an index out of step; a DELETE by index empties a page without knowing the one before it; a writer follows an index entry only to a page stamped as its own. **1.17.5:** it is the number of a key's entries that must not run short, and what `btree_insert`, a removal and the ordered walk owe to that. |
| 007 | [memory-kept-across-alloc-reset.md](007-memory-kept-across-alloc-reset.md) | `file.cyr`, `pcache.cyr`, `lib.cyr` | v1.17.6: a program may take back every byte `alloc()` gave (`alloc_reset()`, an `alloc_push` scope's reset), so nothing patra keeps is there: the mutexes are words of its own data, and the reserved pages, the page cache's registry and its pool are blocks of the freelist's (`_pt_keep`). What a new global that names memory must do, what `patra_init` called again keeps, and what a reset leaves the caller to do. |
