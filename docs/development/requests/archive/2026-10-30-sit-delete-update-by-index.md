> **SHIPPED v1.17.1 (2026-12-11).** `DELETE` and `UPDATE` plan their `WHERE` through the indexes as
> `SELECT` does — one `=`, a range, an `AND` with either, or an `OR` of `=` — and visit only the data
> pages the index names. Both of the request's concerns shaped it. *Compaction*: a page is compacted and
> its survivors' entries repointed exactly as before; what a walk of the chain knew and a visit by index
> does not is the page *before* one that empties, so in a transaction the emptied page takes its successor's
> rows instead (`_tbl_pull`); an autocommit statement, which a kill can cut short, finds that page by walking. *Trust*: an index entry that outlived its row could lead a `DELETE` into another table,
> so data pages now record their owner and a writer follows an entry only to its own table's
> ([ADR-0007](../../../adr/0007-data-page-owner.md)). A table written by an older patra takes the fast
> path once its pages have been written once. A `DELETE` or `UPDATE` that matches nothing no longer
> writes or syncs the header, and a `DELETE` no longer costs the next `INSERT` a walk to the table's end.
>
> Measured with sit's table, ext4 on an SSD, N inserts then N statements in one transaction: `DELETE`
> 4,000 rows **3,636 → 296 ms**, `UPDATE` **5,497 → 184 ms**. Instructions per statement are flat:
> `DELETE` 132,970 at 500 rows and 142,812 at 4,000 (1.17.0: 703,262 and 3,623,520); `UPDATE` 62,976 and
> 64,898 (995,140 and 6,597,388).
> `test_dml_through_an_index` counts pages read (reverting the plan fails it) and runs 1,900 random
> statements against an unindexed twin; `test_dml_never_follows_a_stale_entry` covers ownership.

# `DELETE` / `UPDATE … WHERE <indexed column> = <value>` scan the whole table — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-10-30, from sit 1.13.0. Measured on patra 1.16.6 (the cyrius 6.7.18 fold); read in the 1.16.6 source (`efa2e34`).
**Consumer:** sit, staging index (`.sit/index.patra`, `entries(path STR, hash_hex STR)` with `CREATE INDEX ON entries (path)`).
**Blocker it removes:** sit's index update is O(rows × paths). sit works around it, but a large re-add still spends seconds deleting.

## Summary

A `SELECT` with `WHERE <indexed column> = <value>` is planned through the B-tree (`_idx_plan`, `src/lib.cyr:2721`). `DELETE` and `UPDATE` with the same condition are not:
- `tbl_delete` (`src/table.cyr:773`) walks every data page of the table and runs `where_eval` on every row (`:813`).
- `tbl_update` (`:570`, the loop at `:668`) does the same.
- The index is maintained on both paths (entries invalidated or rewritten), but never used to find the rows.

Measured with a scratch program on tmpfs. A table of N rows `(path STR, hash_hex STR)` with an index on `path`, then N statements, one per row, inside one transaction:

| statement | N = 1,000 | N = 4,000 |
|---|---:|---:|
| `SELECT hash_hex FROM entries WHERE path = '…'` | 26 ms | 108 ms |
| `DELETE FROM entries WHERE path = '…'` | 159 ms | 2,084 ms |
| `UPDATE entries SET hash_hex = '…' WHERE path = '…'` | 259 ms | 3,809 ms |

`SELECT` grows linearly; `DELETE` and `UPDATE` grow quadratically, since each statement visits all N rows.

## How sit meets it

sit stages a file by deleting its old row and inserting the new one, in one transaction. Through sit 1.12.3 that was one `DELETE … WHERE path = '…'` per path. At 4,000 new files, 3.0 s of a 3.8 s `sit add` went on deletes that matched nothing.

sit 1.13.0 works around it (`index_stage`). It reads the index once, skips unchanged paths, and inserts new ones without a delete. The rows that do have to go are deleted 24 to a statement, `OR`-joined: the parser takes 32 conditions and 128 tokens per statement.

That bounds the cost but leaves it quadratic. Re-adding 10,000 modified files still issues 417 statements, each visiting all 10,000 rows: the index phase of that add took 8.4 s against 3.7 s for 10,000 new files, on an SSD under load. sit has the same shape wherever it deletes one path at a time: `rm`, `mv`, and the diff-based index rewrite on checkout.

## Suggested direction

When the `WHERE` is a single `=`, or an `OR` of `=`, on the indexed column, find the candidate rows through the B-tree as `SELECT` does (`_idx_plan` / `_idx_probe_refs`), and visit only their pages. STR keys are hash-keyed, so each candidate still needs `where_eval`, as on the select path.

The part needing care is what `tbl_delete` does after it finds a row. It compacts the page's surviving rows, which moves their refs, and the B-tree entries that name them must follow. The index-driven path has to keep that bookkeeping, or delete without compacting and leave the slot for reuse.

`UPDATE` of a non-indexed column (sit's `SET hash_hex = … WHERE path = …`) is the simpler half: the rows do not move, and nothing in the index changes.

## Acceptance

- N single-row `DELETE … WHERE <indexed column> = '…'` statements over N rows grow linearly: 4,000 within a small factor of the same `SELECT`s, not 20× them.
- The same for `UPDATE` of a non-indexed column with the same `WHERE`.
- Results are unchanged:
  - the rows deleted or updated, and `patra_rows_affected`;
  - rollback inside a transaction;
  - the index after compaction (every surviving row still found through it);
  - hash collisions on STR keys (a colliding row that does not match is untouched).
- Mutation-verified: putting the table walk back fails the timing row.
