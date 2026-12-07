# ADR 0006 — Named indexes are added beside the primary, and a file that has one is version 2

**Status**: Accepted
**Date**: 2026-12-07
**Affects**: v1.17.0 onward — `src/sql.cyr` (`_parse_create_index`), `src/btree.cyr` (`SchXidx`), `src/table.cyr` (the `_ix_*` slot helpers, `tbl_update`, `tbl_delete`, `tbl_drop`), `src/lib.cyr` (`_exec_create_index`, both INSERT paths, both ALTER rebuilds, VACUUM, `_idx_plan`, `_ord_plan`), `src/file.cyr` (`PATRA_VER_XIDX`, `patra_hdr_verify`)

## Context

A table had exactly one index: `SCH_IDX_COL` / `SCH_IDX_ROOT`, one slot on
its schema page. `CREATE INDEX ON t (c)` set it, a second `CREATE INDEX`
replaced it, `CREATE TABLE` filled it with the first INT column, and
`INSERT OR IGNORE` / `patra_insert_row_or_ignore` probe it for a conflict.

agnostic's crew listing is `SELECT … WHERE scope = ? ORDER BY submitted DESC,
crew_id DESC LIMIT n`. Its one index is on `scope`, so nothing could reach the
newest rows without reading the whole scope: 55–64 ms at 10,000 rows, under the
store lock every other reader waits on, growing with the scope's history
(issue `2026-11-06-agnostic-listing-newest-rows-reads-every-row`). The filing
asked for either a second index or a composite (`scope`, `submitted`) one.

Consumers rely on the one-index rules as written. sit's object store issues
`CREATE INDEX ON objects (hash)` on a table whose first column is INT, so the
auto-index is *replaced*, and its `patra_insert_row_or_ignore` dedup depends on
the conflict probe hitting `hash`. libro's opt-in source index replaces its
table's auto-index the same way. agnostic's comments say "a second
`CREATE INDEX` would silently replace it" and design around that.

## Decision

**The unnamed `CREATE INDEX ON t (c)` keeps its meaning — the table's primary
index — and the standard named form `CREATE INDEX name ON t (c)` adds an index
beside it.** Up to seven named indexes per table, names unique within the
table (31 bytes), any INT or STR column. A named index of a live name answers
`PATRA_ERR_EXISTS` without a rebuild, so a consumer can issue it on every
start. Every write maintains every index: INSERT (both paths), UPDATE (new
keys go in before old come out, all indexes or none), DELETE (tombstone and
repoint), ALTER ADD / DROP COLUMN (rebuilt over the new rows; DROP of an
indexed column takes its named indexes out), DROP TABLE, VACUUM. The planner
uses a named index for a `WHERE` lookup when the primary does not serve one,
and walks an indexed INT column for `ORDER BY … LIMIT` (`_ord_plan`) when no
lookup narrows the rows. `INSERT OR IGNORE` still probes the primary alone.

**A file in which a named index has been created carries header version 2
(`PATRA_VER_XIDX`), and keeps it** — dropping the index's table or column does
not write version 1 back. A file no named index was ever created in stays
version 1. patra ≥ 1.17.0 opens both; a patra before it refuses version 2 as
"invalid magic", as it refuses any version it does not know.

## Consequences

- **Positive** — agnostic's listing becomes a walk of the `submitted` index that
  stops after about 51 rows (benchmark `listing_10k_limit51_named_idx` against
  `listing_10k_limit51_scope_idx`, CHANGELOG [1.17.0]). No existing statement
  changes meaning: sit's and libro's `CREATE INDEX` still replace, OR IGNORE still
  probes the same index, and a file no named index is ever created in is
  byte-for-byte the format it was.
- **Negative** — each named index is another B-tree insert per INSERT and another
  removal per DELETE (`insert_1k_named_idx`). A file with a named index cannot be
  opened by an older patra — by design, because an older patra would not maintain
  the index and the newer one would then answer lookups and listings from it with
  rows missing. There is no `DROP INDEX`: a named index goes with its column
  (`ALTER … DROP COLUMN`) or its table.
- **Negative** — `ORDER BY … LIMIT` over an indexed `INT` column (the auto-index
  included) returns rows tied on every ORDER BY column in index order, where a
  scan returned them in insertion order; order among full ties was never
  specified, and every consumer query that sorts with a LIMIT ends with a unique
  column. The walk checks each row's value against its index key and falls back to
  the scan on a mismatch, so an index left out of step by a failed autocommit write
  cannot make it stop early on a wrong row.
- **Neutral** — the version-2 header is committed and synced before the schema
  page names the index, so no failure leaves a version-1 file holding one.
- **Neutral** — a named index ALTER could not rebuild keeps its entry with root 0
  (unused; `CREATE INDEX` of the same name builds it again). The schema page's
  named-index table sits at 3592–3935, a range a schema page has always zeroed and
  nothing else uses (column entries end at 1288, the primary's words start at 4072),
  so older schema pages read as having none.

## Alternatives considered

| Alternative | Why it lost |
|---|---|
| Make the unnamed `CREATE INDEX` add rather than replace | Changes a statement consumers already run: sit's `CREATE INDEX ON objects (hash)` would leave the INT auto-index primary, `patra_insert_row_or_ignore` would probe it instead of `hash`, and sit's object dedup would write duplicates. libro's and agnostic's files would also silently move to a format older binaries refuse. |
| A composite (`scope`, `submitted`) index | B-tree keys are one i64. A two-column key needs a 16-byte key format — a second node layout at half the fanout through every routine in `btree.cyr` — or packing two values into 64 bits, which loses `submitted`'s range or `scope`'s identity. A named index on `submitted` plus the walk serves the same query. |
| Only walk the primary for `ORDER BY … LIMIT` | agnostic would have to move its one index from `scope` to `submitted`, turning every `WHERE scope = ?` without an ORDER BY into a scan. |
| Keep version 1 for files with named indexes | An older patra would open the file and insert, update and delete without touching the named trees; the newer one would then trust them and answer with rows missing — silently. |
| A top-k heap for `ORDER BY … LIMIT` | The filing measured it: it saves the sort (about 25 ms of 55) and not the scan. Worth having later; it does not close this. |

## References

- [`issues/archive/2026-11-06-agnostic-listing-newest-rows-reads-every-row.md`](../development/issues/archive/2026-11-06-agnostic-listing-newest-rows-reads-every-row.md)
- CHANGELOG [1.17.0]
- [ADR-0005](0005-writer-state-per-call-or-thread.md) — the per-thread results the named-index maintenance reads (`_bt_err_get`)
