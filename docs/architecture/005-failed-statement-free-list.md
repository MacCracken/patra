# 005 — A statement that fails part-way, and the on-disk free list

> v1.16.2. *What can't I derive from the code alone?* Every statement re-reads
> the header from disk before it runs (`_pc_refresh`), so what a failed
> statement did to the in-memory header is gone by the next one — but the pages
> it wrote are not. The failure paths are written around that, and around one
> rule that follows from it: a page given back must not need memory.

## The invariant

A page on the free list is a node: `FP_TYPE` = `PAGE_FREE` in word 0, the next
free page in `FP_NEXT`. `page_alloc` pops the head named by `HDR_FREEHEAD` and
takes `FP_NEXT` as the new head; `page_free` writes a node and pushes it.
Both change the **in-memory** header only. The header reaches the disk when
the statement commits (`_db_hdr_commit`).

So when an autocommit statement fails after popping a page and writing over
it, and returns without committing, the next statement re-reads the old header,
whose free list still starts at — or passes through — that page. The next
allocation reads `FP_NEXT` out of whatever the page now holds: a TEXT chain, a
B-tree node, a row. Before 1.16.2 this handed a live page out again, or cut the
rest of the list off (`test_insert_refusal_gives_text_back`: an INSERT refused
after its TEXT value was bound). `page_alloc` now also refuses a head whose
`FP_TYPE` is not `PAGE_FREE` (every page kind keeps its type in word 0), which
turns the damage into a leak, but the failure paths must not cause it.

**A failed statement leaves the on-disk free list well-formed** — every page on
it a free-list node — in one of two ways:

1. **Commit the header anyway.** The in-memory free list is always well-formed,
   and committing it makes every page the statement popped either used or
   leaked, never listed. `_exec_insert` (after an index refusal), `_exec_update`,
   `_exec_delete`, CREATE INDEX's failed build and ALTER do this. It costs a
   sync on a failure path only.
2. **Give back every page written**, as a node, before returning without a
   commit. Given back in the reverse of the order they were taken, the list is
   restored exactly; in any other order it stays well-formed and leaks some of
   them. `_bytes_write_chain` unwinds this way, the INSERT bind loop frees the
   row's chains, `_bt_reserve` returns its reserved pages in reverse.

A page **beyond the on-disk page count** (file growth) is never on the on-disk
list, so either way it is harmless.

Inside a transaction the header is WAL-logged like any page, and a statement
that fails after writing marks the transaction (`_stmt_tx_check` →
`wal_mark_failed`), so COMMIT rolls everything back from the before-images. The
rules above still hold there; the rollback is what makes the transaction
atomic.

## Giving a page back must not allocate

`page_free` needs a page-sized buffer to build the node. If that allocation
could be refused, a failure path — which runs exactly when memory is short —
would leave a written page listed. So:

- **`page_free` falls back to `_pt_spare_free`**, a page `patra_init` reserves,
  and `_bytes_free_chain` takes its scratch page from
  `_pt_scratch_page`, which falls back to `_pt_spare_scratch`
  (`src/file.cyr`).
- **`_bt_mut_walk`** (DELETE's and UPDATE's index removal and repointing) falls
  back to one reserved page per tree level, `_bt_spare` (`BT_MAX_DEPTH` pages).
  A removal therefore cannot be refused, which is why UPDATE inserts a row's
  new index entry *before* removing the old one: the insert is the step that
  can fail, and when it does the row is restored from a copy and nothing in the
  index has moved.
- **A B-tree split reserves everything first** (`_bt_reserve`): the push-up's
  buffers (one set, reused level by level) and exactly the pages the split will
  take — the leaf's right half, one per full ancestor, one more when the root
  itself splits. A refusal returns them and the tree is untouched. Before
  1.16.2 each level allocated after the level below had been written, so a
  refusal part-way up left a half-leaf no parent pointed to: other rows' index
  entries, lost by a failed INSERT.

## The spares are claimed, not shared

An autocommit statement holds the process-wide statement mutex, so two of them
never want a spare at once. A statement **inside a transaction does not take
that mutex** (`_stmt_lock`, lib.cyr: it would deadlock against `patra_begin`'s
flock), so two transactions on two databases, on two threads, can. Each spare
is therefore claimed with a CAS on its `_busy` word (`_pt_spare_claim`) and
released with a fence and a store. The loser of a race fails as if there were
no spare; inside a transaction that is safe, because the statement's error
marks the transaction and COMMIT rolls it back.

## Don't

- **Don't add a failure path that writes and then returns without either
  committing the header or giving the page back.** The statement sweep
  (`test_statements_survive_refused_allocations`) walks the on-disk free list
  after every refusal point and fails on a page that is not free.
- **Don't make a give-back path allocate**, or nest two users of the same spare:
  `_pt_scratch_free` the copy before freeing chains (`tbl_update` does).
- **Don't call `_bt_split` without `_bt_reserve`**: it takes its buffers and
  pages from the reservation.

## 1.17.0: a page write that fails

Everything above was written for a refused *allocation*. A failed *write*
(`page_write`: EIO, a full disk, or the WAL refusing its before-image) breaks
one more assumption — that giving a page back succeeds — and was mostly
ignored: about twenty callers discarded the result. Three rules now hold.

1. **A statement never reports success over a failed page write.**
   `page_write` records the statement's first failure in a per-thread slot
   (`_pt_wfail_*`, page.cyr); `_stmt_tx_mark` clears it and `_stmt_tx_check`
   turns a `PATRA_OK` over one into that error, in all six write entry points.
   Inside a transaction that marks it, and COMMIT rolls it back.
2. **Write the new thing before the thing that points at it, and free the old
   thing after.** `tbl_insert` writes a new tail page before linking it; both
   B-tree splits write the new right half before truncating the old node;
   `tbl_delete` frees an emptied page after its predecessor is relinked;
   `tbl_update` and `tbl_delete` free a row's old TEXT / BYTES chains only
   after the page that stops naming them is written (and UPDATE gives the new
   chains back if it is not); ALTER writes its new data root and schema before
   freeing a page. In each case the old order, failing between the two writes,
   left the file pointing at a free-list node or at a page in the wrong shape.
3. **A failure that leaves the in-memory free list moved commits the header**
   (`_db_hdr_commit_moved`, rule 1 above) in INSERT (both paths), CREATE TABLE
   and ALTER ADD / DROP COLUMN's aborts before anything is freed, which
   otherwise give their pages back and return. While writes fail, giving back
   fails too, and a page given back was written before it was taken; committing
   makes it leaked rather than listed.

Outside a transaction there is still no undo: a multi-page statement whose
write fails part-way keeps what it wrote, and an index can disagree with its
rows. What the rules guarantee is that the caller is told, and that the file
opens with a well-formed free list and readable values.
`test_statements_report_failed_writes` checks exactly that (note 004).

## 1.17.1: what no longer needs an undo

Some of the failures above are gone rather than handled.

- **ALTER ADD / DROP COLUMN** builds the whole new table — data pages, index
  trees, schema page — beside the old one, syncs it, and switches with one write
  of the header (`_alter_rebuild`). A failure before that write gives the new
  pages back (`_alter_undo`) and the table is as it was; after it, only frees
  remain. Rule 2 is satisfied by there being no old page written at all before
  the switch. If the switch's own commit fails, nothing is freed: whichever
  header the next statement reads, its table is whole.
- **A B-tree split** writes both halves of every node that splits to *new* pages,
  and the first ancestor with room — or the root, which keeps its page for the
  life of the index — over in place (`_bt_split`). That write is the only one to
  a page the tree already had, so before it the tree is the old one and after it
  the new one. `_bt_reserve` takes two pages for each node that splits; a failure
  gives them all back. The left half used to go back over the node itself, before
  the parent knew of the right one.
- **DROP TABLE** leaves the directory first, on disk, and frees its pages after.
- **INSERT** makes a row's index entries before it writes the row, so an index
  that refuses it has nothing to take back (`tbl_insert`; `tbl_unappend` is
  gone).

A page the file grows by is counted in the header on disk as it is taken
(`_page_count_first`, autocommit only), before anything names it. "A page beyond
the on-disk page count is harmless", above, held for a *failed* statement; for a
*killed* one the page was linked and uncounted, and the next statement was given
it. Now a kill leaks it.

## 1.17.5: the list a killed statement leaves

A statement that fails keeps the list well-formed; one that is **killed** cannot.
It takes the first page off the list, writes it, and never gets to the header,
which on disk goes on naming that page — in use by now, if the statement also
wrote what names it. `page_alloc` has checked the page it takes since 1.16.2, and
gives such a list up. `page_free` linked the page it freed to it all the same,
which was harmless until the page in use was freed too: it was linked to a page
that led back to it. The list was then a cycle, `page_alloc` found free pages all
the way round, and a statement that takes several before it writes them (ALTER,
CREATE TABLE, a B-tree split) was given one twice. ALTER answered `PATRA_OK` over a
table it had lost.

`page_free_buf` now reads the page the list starts with, and ends the list there
when it is not free. Only the start can be wrong: pages are taken from it in order,
and a page is written before anything names it, so one in use further down has one
in use in front of it. Within a statement the pages it freed itself need no
reading: the last one is kept per thread (`TLS_FREED`, cleared by `_stmt_tx_mark`),
so a statement that frees a thousand pages reads one more than it did.

That keeps a list from becoming a cycle. **A file can hold one already**, from a
patra before 1.17.5 or from a power loss, and nothing on such a list looks wrong:
every page of it is free. What goes wrong is handing one out twice before it is
written, so `page_alloc` keeps the numbers of the pages a statement has taken off the
list and not written (`_held_take`; `page_write` drops them, `_stmt_tx_mark` starts
afresh) and gives the list up when one comes round. A page taken twice with a write
between is caught by its type, as before.

A failed **read** is reported like a failed write (note 006):
`test_statements_report_failed_reads`, the third sweep. The fourth,
`test_killed_autocommit_statements`, ends the process before each page write.
