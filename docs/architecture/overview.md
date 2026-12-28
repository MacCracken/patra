# Patra Architecture

## File Format

```
.patra file layout:

Offset    Size     Content
0         4096     Header page
  0         4        Magic: "PTRA"
  4         4        Version: 1, or 2 once a table has a named index (v1.17.0)
  8         8        Page count (page numbers run from 1)
  16        8        Free list head (page number, 0 = none)
  24        8        Table count
  32        8        Commit generation, bumped by every committed change (v1.12.0)
  40        8        Database id, random, binds a WAL to its database (v1.13.8)
  48        16       Reserved
  64        4032     Table directory (up to 63 tables × 64 bytes each)
4096      4096     Not used (page number 0)
8192      4096     Page 1
12288     4096     Page 2 ...
```

Page `n` is at byte `4096 + n * 4096` (`page_offset`). A directory entry is the
table's name (32 bytes), column count, data root page, row count and schema page.

## Page Layout

Each page is 4KB (4096 bytes). Every kind but the schema page starts with its
type, and fields are 8 bytes unless noted:

```
Free page (type 0):
  [0]      Type
  [8]      Next free page (0 = end)

Data page (type 1), src/table.cyr:
  [0-3]    Type
  [4-7]    Owner: the table's schema page, 0 = not recorded (v1.17.1, ADR-0007)
  [8]      Row count
  [16]     Next data page of the table (0 = end; architecture note 006)
  [24+]    Rows, fixed width, packed

Schema page:
  [0]      Column count
  [8+]     Columns, 40 bytes each: name (32), type (8)
  [3592+]  Named indexes: count, then 48-byte entries (v1.17.0)
  [4072]   AUTOINCREMENT column + 1 (0 = none)
  [4080]   Primary index: column (-1 = none), then its root page at 4088

B-tree node (type 3), src/btree.cyr:
  [0-3]    Type
  [4-7]    Owner: the root page of its tree, 0 = not recorded (v1.17.1, ADR-0007)
  [8]      1 = leaf, 0 = internal
  [16]     Key count (63 at most)
  [24]     Keys, in order
  [528]    Leaf: one row ref (page * 65536 + slot) per key, -1 = deleted
           Internal: key count + 1 child pages

Bytes chain page (type 4), src/bytes.cyr:
  [0]      Type
  [8]      Payload length in *this* page (4072 max)
  [16]     Next chain page (0 = end)
  [24+]    Payload bytes
```

JSON Lines files are not `.patra` files: plain text, one object a line
(`src/jsonl.cyr`).

**Page-slab allocator (v1.8.2).** Scratch 4 KB page buffers come from a
per-thread LIFO slab (`pg_alloc` / `pg_free` in `file.cyr`, cap
`PG_SLAB_MAX = 32`, freelist fallback) instead of `fl_alloc(PAGE_SIZE)` per call.
They are **not cleared**. Pages, rows and result buffers are cleared and copied a
word at a time (`_pt_zero` / `_pt_copy`, v1.17.1): the stdlib's `memset` and
`memcpy` go byte by byte.

## BYTES columns

Variable-length binary column (`COL_BYTES`). The row field is 16 bytes —
`(first_page, length)` — and the payload lives in a chain of `PAGE_BYTES`
pages. `length` is the total payload, not per-page; a row ref of
`(0, 0)` is an empty blob with no pages allocated.

- **Write**: `_bytes_write_chain` emits the chain tail-first so the
  returned page is the head. Each page is WAL-logged like any other.
- **Read**: `_bytes_read_chain` walks the chain through
  `page_read_checked` (bounds-checks) and verifies each page's
  `BY_TYPE` marker; rejects a chain with oversized or negative
  per-page length, or (v1.16.5) one whose pages add up to more than
  the row's length — a `BY_NEXT` looping back. A query snapshots each
  cell (`_rs_materialize`); a cell whose chain is malformed keeps the
  row's length and reads as `PATRA_ERR_PAGE` (v1.16.5). A ref longer
  than every page of the file (`HDR_PGCOUNT * BY_DATA_MAX`) is not
  read: its length is stored as -1 (no valid length) and it reads as
  `PATRA_ERR_PAGE` too (v1.16.5; it read empty from v1.14.0), and so
  is a ref with a negative length (v1.16.6; the getters answered the
  stored value).
- **Free**: `_bytes_free_chain` walks and releases each page onto the
  free list. Invoked on DELETE, DROP TABLE, and ALTER TABLE DROP
  COLUMN (when the dropped column is BYTES).
- **Consumer API**: `patra_insert_row` (binds `bptrs[]` + `blens[]`;
  a negative length is `PATRA_ERR_PARAM`, nothing written, v1.16.6)
  and `patra_result_read_bytes(db, rs, row, col, out)`. SQL
  INSERT/UPDATE reject BYTES columns (`PATRA_ERR_TYPE`); SQL WHERE on
  BYTES never matches — filter in application code.

## TEXT columns (v1.10.2)

`COL_TEXT` is variable-length text that reuses the **same chain-page storage as
BYTES** (16-byte `(page, len)` row ref, payload spilled across `PAGE_BYTES`
pages), so it lifts the 256-byte `STR` cap. The difference is the SQL surface:
TEXT is written from a string literal in `INSERT` / `UPDATE` and read via
`patra_result_get_text_len` / `patra_result_read_text`, whereas BYTES is binary
and programmatic-only. Like BYTES, TEXT is not comparable in `WHERE` and not
indexable. Mirrors SQLite's TEXT vs BLOB. Chain cleanup for both is gated by
`_col_is_chain`.

## AUTOINCREMENT (v1.10.1)

One INT column per table may be `AUTOINCREMENT`, recorded as the additive
`SCH_AUTOINC_COL` schema marker (no format break). An INSERT that omits the
column (column-list) or supplies `0` (positional) gets `max + 1` (1 for an empty
table) via `_autoinc_next`, which takes the maximum from the column's index and
scans only without one (v1.17.1); an explicit non-zero value is honored. Past the
largest i64 the INSERT is `PATRA_ERR_FULL`. Deleting the highest row lets its id
be reused (derive-from-MAX semantics). Composes with `OR IGNORE` (an auto id
never collides, so OR IGNORE only dedups on an explicit id). The assigned id is
readable afterward via `patra_last_insert_id` (see Write readback).

## B-tree

Order-64 B+ tree. Each node fits in one 4KB page. Keys are i64; a leaf's values
are row refs, `page * 65536 + slot`. Every node is read through `_bt_load`, which
checks its type and key count.

- Insert: descend, recording the path; a full leaf splits, and full ancestors
  with it. Every page the split needs is reserved before its first write.
- A split is one write to the tree (v1.17.1): both halves go to new pages, and the
  write that puts them in their parent is the last. The root keeps its page for
  the life of the index, so the schema page is never rewritten for it.
- Search: binary search in a node, then every child that can hold the key —
  duplicates can span a split.
- Delete: the entry's ref becomes -1 (a tombstone); `VACUUM` removes them. Nodes
  are never merged.

**STR-keyed indexes (v1.7.1).** The B-tree is i64-keyed, but STR columns are
indexable too: the 256-byte STR slot is hashed to an i64 with **djb2-64** and
that hash is stored as the key. Because hashing is lossy, every read path
**verifies on hit** — `btree_search` returns candidates and the row's actual
256-byte slot is byte-compared (`_memeq256`) to drop hash collisions, so
collisions are correctness-neutral (only a small probe cost). This is what lets
`CREATE INDEX ON t (str_col)` and STR `INSERT OR IGNORE` ride the same machinery
as INT keys. TEXT / BYTES columns are **not** indexable (variable-length, no
fixed slot to hash).

**Named indexes (v1.17.0, [ADR-0006](../adr/0006-named-indexes-beside-the-primary.md)).**
A table has one *primary* index — `SCH_IDX_COL` / `SCH_IDX_ROOT` at schema-page
offsets 4080 / 4088, set by the auto-index on the first INT column or by
`CREATE INDEX ON t (c)`, replaced by a second such statement, and the one
`INSERT OR IGNORE` probes — and up to seven *named* ones, `CREATE INDEX name ON
t (c)`, in a table at schema-page offsets 3592 (count) and 3600 (48-byte entries:
a 32-byte name, the column, the root). Every write maintains every index; the
code numbers them as *slots* (`_ix_*`, table.cyr: slot 0 the primary). A named
entry with root 0 is one an ALTER could not rebuild: kept, unused, rebuilt by
`CREATE INDEX` of its name. A file in which any table has a named index is
header version 2, which patra before 1.17.0 refuses.

**Which statements use an index.** `_idx_plan` (lib.cyr) looks for an indexed
column the WHERE compares — an equality before a bound, and the next index when
one declines (v1.17.1) — and collects its refs, declining at 1,024 or when 128 or
more cover half the table. An `OR` qualifies when every side is an equality on an
indexed column. `SELECT` has used it since 0.3.0; the aggregates, `UPDATE` and
`DELETE` since v1.17.1. `UPDATE` and `DELETE` then visit only the pages those refs
name, once each page is shown to be the table's own
([ADR-0007](../adr/0007-data-page-owner.md), [note 006](006-data-page-chains.md)).
Every candidate row is still tested against the whole WHERE.

**Ordered index walk (v1.17.0).** `ORDER BY c … LIMIT n`, `c` an indexed INT
column, walks `c`'s index in the ORDER BY's direction, evaluating the WHERE on
each row, and stops once `n` rows matched and the key moved past the last
match's (ties at the limit are kept, so the sort and LIMIT after it are exact).
Conditions of an `AND` on `c` itself bound the walk (v1.17.8, `_idx_range`): it
starts at the first entry in their range, not at the end of the index, and ends
with the last. An `OR` leaves no bound. It is planned only when the lookup above
declines, and gives up — the query scans — after reading half the pages a scan
would plus 32, or on an entry that does not agree with its row (`_ow_run`,
lib.cyr).

## SQL Pipeline

```
SQL string
  → tokenize, parse (sql.cyr); anything after the statement's end is an error
    → CREATE / ALTER / DROP TABLE, CREATE INDEX, VACUUM → directory and schema
    → INSERT [OR IGNORE] → build the row → id → conflict probe → TEXT chains
                           → last data page → every index   (_row_insert)
    → SELECT → [index refs | ordered walk | scan], WHERE per row
               → ORDER BY → LIMIT → columns → TEXT / BYTES payloads (_query_rows)
               or an aggregate (_query_agg)
    → UPDATE / DELETE → [pages an index names | scan], WHERE per row
```

**Prepared statements + bind parameters (v1.8.2 / v1.10.3).** `patra_prepare`
tokenizes and parses once; `patra_exec_prepared` / `patra_query_prepared`
dispatch the cached parse many times. `?` placeholders mark `COL_PARAM` slots
that `patra_bind_int` / `patra_bind_text` fill via `_apply_binds` before exec —
bound values are written / compared as bytes and **never reparsed as SQL**, so
quotes and other metacharacters can't escape (the safe path for free text).
Direct `patra_exec` / `patra_query` reject a statement containing `?`
(`PATRA_ERR_PARAM`), and `patra_bind_text` a negative length, or a length with no
address (`PATRA_ERR_PARAM`, nothing stored: the placeholder keeps what it held). A
statement holds at most 32 placeholders.

## Concurrency

The model is [ADR-0002](../adr/0002-connection-per-thread-concurrency.md): **one
handle per thread**, and the file's lock arbitrates between handles, whether in
one process or several.

- **Across handles and processes: `flock`.** A statement takes `LOCK_SH` to read
  or `LOCK_EX` to write and releases it at its end; a transaction holds `LOCK_EX`
  from `patra_begin` to commit or rollback. Many readers, one writer. A statement
  that cannot have its lock fails (v1.17.1; on agnos it goes ahead).
  [Note 002](002-flock-non-counted.md).
- **Across threads: per-thread scratch and one writer mutex.** The token array,
  parse buffer and page slab are in thread-local slots
  ([note 001](001-thread-local-scratch.md)), so `SELECT`s run in parallel.
  Autocommit writes hold a process-wide mutex, though not while they wait for a
  file's lock (v1.17.5); statements inside a transaction do not hold it ([ADR-0005](../adr/0005-writer-state-per-call-or-thread.md)), which is why a
  writer's working state is per call or per thread.
- **A handle must not be shared between threads**: its header buffer and file
  offset are not protected. An explicit `patra_begin … patra_commit` belongs to
  one thread.

Result-set accessors touch only memory the caller owns.

## Durability (sync modes, v1.8.0)

Two per-handle modes via `patra_set_sync_mode`:

- `PATRA_SYNC_FULL` (default) — `fdatasync` after every mutating exec; durable
  on every call.
- `PATRA_SYNC_BATCH` — defers `fdatasync`, accumulating up to
  `PATRA_BATCH_FLUSH_N` (64) pending writes; auto-flushes on the threshold, on
  `patra_flush`, or on `patra_close`. ~64× faster on real-disk insert loops.

Explicit `patra_begin … patra_commit` always fsyncs at commit regardless of
mode: the database once, and the WAL once for each page the transaction changes
that was in the file before it (pages it adds need no before-image, v1.17.1). Tracked on the handle via `DB_SYNC_MODE` / `DB_BATCH_PENDING`.

## Write readback (v1.11.3)

The handle records the outcome of the last write for `sqlite3`-style readback:
`DB_LAST_ID` (`patra_last_insert_id` — AUTOINCREMENT id of the last successful
INSERT) and `DB_ROWS_AFFECTED` (`patra_rows_affected` — rows matched by the last
INSERT / UPDATE / DELETE). Captured at the `_exec_insert` / `_exec_update` /
`_exec_delete` choke points; UPDATE/DELETE counts flow up from `table.cyr` in a
per-thread slot (`TLS_AFFECTED`).


## The 1.13.x repair arc (v1.13.2 – v1.13.8)

A 16-dimension audit of v1.13.1 found 26 distinct defects in a tree where every
gate passed — that finding, more than any individual bug, is what shaped this
arc. Full report: [`../audit/2026-08-18/security-review.md`](../audit/2026-08-18/security-review.md).
The durable shape changes are below; per-release detail is in the CHANGELOG.

**Transactions own their lock (v1.13.3).** `DB_TX` was read only in
`patra_begin` / `patra_commit` / `patra_rollback`, so the first statement inside
a transaction ran its own unconditional `patra_unlock` — and flock being
non-counted, that released the transaction's lock outright. `_tx_unlock` and
`_tx_lock_sh` now no-op while `DB_TX` is set, across 47 unlock sites and the one
shared-lock site; commit/rollback own the lock end to end. The 13
`patra_lock_ex` sites are deliberately untouched — re-acquiring a held exclusive
lock is a harmless no-op, and leaving them keeps statements correct even if the
`DB_TX` bookkeeping were ever wrong.

**The WAL is actually write-ahead (v1.13.4).** Before-images are `fdatasync`ed
before `wal_log_page` returns, and `page_write` refuses to modify a page whose
before-image is not durable. Cost is bounded to explicit transactions (`_wal_fd`
is -1 outside one), which is why benchmarks did not move. The **header page**
now gets a WAL record of its own via a sentinel key (`WAL_HDR_PAGE = -1` →
file offset 0, since page N lives at `PAGE_SIZE + N*PAGE_SIZE` and offset 0 has
no page number) — without it, `BEGIN; DELETE; ROLLBACK` restored the rows but
left `TBL_NROWS` decremented. The WAL's dedup list **grows** rather than capping
at 64: refusing the write instead was tried (1.13.4) and was not viable then,
because callers ignored `page_write`'s return and a failed `page_alloc` left a
garbage page whose `DP_NEXT` spun `tbl_insert`'s tail-walk. Since v1.17.0 no
statement ignores a failed page write (architecture note 005), but growing the
list is still the right answer: a transaction should not fail for its size.

**A WAL belongs to a database (v1.13.8).** `HDR_DBID` (header reserved region,
assigned on first open) is carried in the WAL header — **format v4**,
`WAL_HDR_SZ` 24 → 32. The salts only ever authenticated a WAL against its own
header, so an orphaned `.wal` was replayed into whatever file later took that
path. v2/v3 carry no id and replay best-effort with a page-existence check.

**The `.patra` file is untrusted input (v1.13.5).** A B-tree node is used only if
its type and key count are ones a node can have (`_bt_load`, v1.17.1; the count
was clamped from above at ten sites, and a negative one was written through); row
refs resolve through `page_read_checked` + `_bt_row_ptr`, which
validates the slot against a clamped `DP_NROWS`; `tbl_scan_where` takes a row
capacity so the result buffer's size and its fill agree.

**Index mutations see every leaf a key can occupy (v1.13.5 / v1.13.6).** Two
coupled defects. `tbl_delete` compacts a page by shifting survivors into lower
slots, but a B-tree value is a `(page, slot)` pair and only the *deleted* rows'
refs were invalidated — so index correctness silently depended on reading past
`DP_NROWS`, and bounding the slot broke lookups until `btree_update_ref` landed
with it. Separately, `_bt_find_leaf`'s single-path descent could not reach
duplicate keys stranded on the far side of a leaf split, so `remove_ref` /
`update_ref` touched nothing; both now use `_bt_mut_walk`, whose descent mirrors
`_bt_rwalk` exactly, so reads and mutations agree on which leaves can hold a key.

**The parser rejects what it cannot represent (v1.13.6).** Token-limit
truncation, unterminated literals, dangling `AND`/`OR`, and integer overflow all
report through a **per-thread** `TLS_LEXERR` — per-thread because readers parse
concurrently since v1.12.0. `sql_parse` gates it on both sides of dispatch: the
tokenizer's failures are known up front, but an out-of-range literal is only
found when `_pt_atoi` converts it, inside the parser.

**Types are checked before rows are touched (v1.13.2 / v1.13.8).** `UPDATE SET`
values and `WHERE` conditions are validated against the schema once per
statement, so a mismatch returns `PATRA_ERR_TYPE` instead of writing 256 bytes
into an 8-byte slot or silently matching nothing. BYTES/TEXT in a `WHERE` keep
their documented match-nothing contract — that is a column-type boundary, not a
mismatch.
