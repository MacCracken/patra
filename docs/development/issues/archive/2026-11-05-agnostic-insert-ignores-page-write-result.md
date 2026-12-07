> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). `tbl_insert` checks all three
> writes and counts, caches and reports a row only once its page is written; a row that needs a new
> tail page writes that page **before** linking it (a failed second write in the old order left the
> chain naming a free-list node, read by every scan as a data page). Every other caller was checked,
> as asked — about twenty discarded the result — and **no write statement now reports success over a
> failed page write**: `page_write` records the statement's first failure (a per-thread slot,
> ADR-0005), and the six write entry points turn a `PATRA_OK` over one into the error, which inside a
> transaction marks it for COMMIT to roll back. Where a failed write left damage, the site was fixed:
> both B-tree splits write the new half before truncating the old; CREATE TABLE gives its pages back;
> UPDATE and DELETE free a row's old TEXT / BYTES chains only after the page that stops naming them
> is written (they freed them first, so a failed write left rows naming free-list nodes); DELETE
> frees an emptied page only after its predecessor is relinked; ALTER writes its new data root and
> schema before freeing anything (a failed last write left the whole table in the new row layout
> under the old schema); INSERT, CREATE TABLE and ALTER's early aborts commit the header when a
> failure left the free list moved. Swept: `test_statements_report_failed_writes` fails every page write of twelve
> statement scenarios, one forked child each, from the k-th on and only the k-th, in autocommit and
> in a transaction — with only `tbl_insert` fixed, 1,727 children found a write failure reported as
> success, a COMMIT that succeeded over one, or a damaged file; after, none.

# An INSERT whose page write fails reports success — OPEN

**Discovered:** agnostic, 2026-10-07, filed 2026-11-05. **Severity:** Medium.
**Affects:** patra 1.16.6, `tbl_insert`. **Status:** 🔴 OPEN.

`tbl_insert` calls `page_write` three times and ignores each result, though `page_write` answers
`PATRA_ERR_IO` or a WAL refusal. It returns `PATRA_OK`, and `_exec_insert` commits the header, so a full
disk or an I/O error loses the row while the caller is told it was stored. In agnostic an audit entry
is then counted appended, the chain's head moves to it, and the next start reports the trail `altered`.

**Ask:** propagate each `page_write` result out of `tbl_insert`, and check its other callers.
