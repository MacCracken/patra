# 006 — Walking a table's data pages, and where a chain ends

> v1.17.1. *What can't I derive from the code alone?* That a chain's last link is
> not always 0, why a link that leaves the table is sometimes the end and
> sometimes an error, and why nothing may read a data page except through the
> walk.

## One walk

A table's rows are in data pages linked by `DP_NEXT` from `TBL_ROOT`. Every
statement that reads them goes through `_dp_walk` / `_dp_step` (`src/table.cyr`).
Until 1.17.1 nine loops did it by hand, and none looked at `page_read`'s result.
`pg_alloc` recycles buffers without clearing them, so a page that could not be
read was the page before it, again: a `SELECT` returned its rows twice, an
`UPDATE` wrote them over the page it had failed to read, and `DROP TABLE` followed
a `DP_NEXT` out of whatever the buffer held, freeing pages of another table — each
answering `PATRA_OK`. The read sweep
(`test_statements_report_failed_reads`) fails each page read of each statement
in turn.

**The walk stops early only with `DW_ERR` set, and every caller must look at it**
— after the loop, not in it, since the first page can be the one that fails.

## Where a chain ends

`DP_NEXT` is 0 on the last page a statement finished writing. Autocommit has no
write-ahead log: a statement writes its pages and the header, then syncs them
together, and a power loss in between can keep any subset. One subset leaves the
old last page linked to a new one that the header never counted. That page is
past `HDR_PGCOUNT`; the next allocation, for any table, takes it; and the link
then leads into somebody else's data.

The rows behind such a link were never acknowledged, and every row the header
counts (`TBL_NROWS`) is in front of it. So:

| the link names | rows seen so far | the walk |
|---|---|---|
| 0 | — | ends |
| a page of this table | — | goes on |
| a page past the count, or not this table's ([ADR-0007](../adr/0007-data-page-owner.md)) | all that `TBL_NROWS` counts | ends (`DW_CUT`) |
| the same | fewer | **`PATRA_ERR_PAGE`**: rows are missing |
| a page that cannot be read | — | `PATRA_ERR_IO` |
| a page already visited | — | `PATRA_ERR_PAGE` |

`TBL_NROWS` can read low after a power loss (a page that reached the disk ahead
of the header), never high with a link left dangling, so the rule errs towards
ending. `tbl_insert` clears a dangling link before it writes the page, which
heals the chain.

The page count bounds the number of hops. It is read off the disk too, and a
crafted 2⁶⁰ bounds nothing, so a walk asks the file for its size every 65,536
pages.

## The order of a statement's writes

Autocommit has no undo, and a process can be killed between any two page writes.
While `UPDATE` and `DELETE` walked the whole table that cost little: run again,
the statement found its rows whatever the index said. They now go where an index
sends them, so what a killed statement leaves must still lead to every row. An
index may say too much, never too little — **a key has at least as many entries
as the table has rows with it**:

| | first | then | then |
|---|---|---|---|
| INSERT | the row's index entries | the row | |
| INSERT, new page | the page, empty; the link to it | the entries | the row |
| UPDATE | the new entries | the page | the old entries out |
| DELETE | the page without the rows | their entries out, the moved rows' over | an emptied page out of the chain, then free |

Every statement that goes by an index scans the table instead when the index
cannot be right (`_query_ref_row`, `_plan_stale`, `_refs_dup`, `_dml_plan`,
`_ow_entry` in lib.cyr). Three signs are enough: an entry that names no row of this table, one
whose row is outside the range asked for, and two entries that name one row. A
range holds at least as many entries as the table has rows in it; if they are all
different and each leads to a row in the range, they are also no more than those
rows — they lead to every one of them, once.

So it is the **number** of entries that must not run short, not that each names
its own row (1.17.5). A `DELETE` killed before it repointed the rows that moved
down leaves a row R whose only entry names the slot it was in, and the next row
that takes that slot under R's key makes a second entry equal to the first. Both
have to be there:

- `btree_insert` adds its entry whether or not an equal one exists. From 1.17.1
  to 1.17.4 it did not, and R was lost to every lookup, silently.
- A removal takes out one entry of the equal ones, and a statement that failed
  takes back only the entries it made — none in the index that refused it.
- Two equal entries make every lookup of that key scan, which is slow and right.
  The ordered walk (`ORDER BY` an indexed column with a `LIMIT`) stops part-way,
  so it asks key by key, of all of a key's entries, those whose rows the `WHERE`
  turns down too (`_ow_tie`). Until 1.17.5 it did not ask.

An `UPDATE` or `DELETE` checks the rows too, before it writes (1.17.5). It went by
the page alone, on the argument that a row which has moved is still on the page
its entry names. A pull (below) moves rows between pages and repoints them by the
slots they are in, so an entry a kill had left naming another slot stayed on the
page they came from, and the statement visited that page and missed the row.

A power loss is not a kill: the kernel writes pages in any order. The page owner
(ADR-0007) and the rule above on where a chain ends are for that, and only a
transaction is safe from it whole.

## An emptied page, without its predecessor

A `DELETE` that walks the chain knows the page before the one it empties and
unlinks it there. One that visits only the pages an index names does not, and
there is no back link. In **autocommit** it walks the chain to find it
(`_tbl_before`), once for each page it empties. In a **transaction** it moves the
next page's rows into the emptied one instead and frees the next (`_tbl_pull`):
one write carries the rows and the link past the page they came from, and their
index entries are repointed after it. It is not for autocommit: killed between
the two, it would leave one set of rows on two pages that both say they are the
table's, and the next `DELETE` by index would go to the wrong one.

Two things follow from a pull. The freed page can be on the statement's own list,
so it is struck off and the page that took its rows visited again. And the
handle's tail-page cache may name it (`_lp_move`).

## Don't

- **Don't read a data page with `page_read`** and go on as if it worked.
- **Don't write a data page without `_dp_stamp`.** An unstamped one costs every
  later `UPDATE` / `DELETE` by index a scan of the table.
- **Don't write a row before its index entries, or take an entry out before the
  page that stops holding its row is written.** The kill sweep
  (`test_killed_autocommit_statements`) fails either.
- **Don't let an index choose a page to write** without `_dp_owned` answering 1.
  `SELECT` may accept 2 (a page that does not say); a writer may not.
