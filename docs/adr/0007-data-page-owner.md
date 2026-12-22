# 0007 — A data page records its table, and a B-tree node its tree

> **Status**: Accepted (2026-12-10, v1.17.1)
> **Consumer**: sit 1.13.0 (`DELETE` / `UPDATE … WHERE <indexed column> = …`)

## Context

`SELECT` has used a table's B-trees since 0.3.0; `UPDATE` and `DELETE` walked
every data page of the table and tested every row. sit stages a file with a
`DELETE` by path and an `INSERT`, so re-adding N files cost N table scans
(requests/archive/2026-10-30-sit-delete-update-by-index.md).

Letting the index name the pages is a few lines. What it changes is who is
trusted. An index entry is a `(page, slot)` pair, and one can outlive its row:
an autocommit statement whose page write failed after its index changed, a power
loss in autocommit that kept a B-tree leaf and lost the header, a file written
by a patra from before 1.13.5, whose `DELETE` left entries behind. The page
such an entry names may since have been freed and given to another table.

A `SELECT` that follows it reads a page that is not its table's, finds (almost
always) nothing there that meets the `WHERE`, and moves on. An `UPDATE` or
`DELETE` that follows it **writes**: the row it changes or removes can be another
table's. Scanning the chain never had that failure, because the chain can only
lead to the table's own pages.

## Decision

**A data page carries the number of its table's schema page, in the upper half of
its type word** (`DP_OWNER`, offset 4). `_dp_stamp` writes it on every data page
patra writes; `_dp_owned` answers *yes*, *no* or *maybe* — *maybe* for a page from
before 1.17.1, which says nothing.

- **`UPDATE` and `DELETE` by an index** read every page the index names first
  and go ahead only if each is *yes*. Anything else and the statement scans, as
  it always did. A table written by an older patra takes the fast path once its
  pages have been written once. (Since 1.17.5 each entry must also lead to a row
  in the range asked for: architecture note 006.)
- **`SELECT`, aggregates and `INSERT OR IGNORE`'s probe** treat a *no* as an index
  out of step with its rows: the query scans, the probe ignores the entry.
- **A chain walk** (`_dp_step`) uses it to tell where a chain ends — architecture
  note 006.

**A B-tree node carries the page number of its tree's root**, in the same place
(`BT_OWNER`), and `_bt_load` refuses a node that names another. The case is the
same one step over: a power loss that kept an index node's link and lost the
header that counted the page it names, after which the page was given to another
index. A node that records none is accepted, and so is every node of a tree whose
root records none: a patra before 1.17.1 moves the root when it splits, to a page
it does not stamp, and the tree must go on working.

The schema page is a data page's owner because it is unique to the table, fixed for
as long as the pages are (ALTER, the one statement that moves it, writes every
page again), and already at hand wherever a data page is written.

## Alternatives rejected

- **Trust the index, as `SELECT` does.** The failure above: one stale entry, and
  a `DELETE` removes another table's row and answers `PATRA_OK`.
- **Prove membership by walking the chain to the page.** Correct, and it is the
  scan the change set out to remove.
- **A back link from each page to the one before it.** `DP_NROWS`, `DP_NEXT` and
  the type word are the whole 24-byte header, and a table of one `INT` column
  fills the other 4,072 bytes exactly (509 rows), so a new word is a new format:
  version 3, which no older patra opens. It would also have served the
  empty-page unlink, which `_tbl_pull` does without one.
- **A new file version for the stamp.** Not needed. Nothing before 1.17.1 reads
  the upper half: the type word is compared with `PAGE_FREE` (0) and nothing
  else, and an older patra that rewrites a page carries the word along.

## Consequences

- Both directions of sharing a file work. An older patra reads and writes stamped
  pages; pages it adds are unstamped, and cost the first statement by index a
  scan. An index root it moves records no owner, and a tree without one is not
  checked. Run at v1.17.1: 448 alternating turns of 1.17.0 and 1.17.1 on 32 files,
  three indexes against an unindexed twin, no disagreement.
- A page number above 2³¹ − 1 (an 8 TB file) is recorded by its low 31 bits. Two
  tables whose schema pages are 2³¹ pages apart would share an owner.
- Cross-linked chains and trees, which nothing could see before, are now detected.
- Two indexes of one table have different owners, but a node given back to the
  *same* tree is not told apart. The kill that produced that is closed another way
  (`_page_count_first`); a power loss still can.
