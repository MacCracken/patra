> **SHIPPED v1.17.8 (2026-12-28).** The walk starts at the first index entry the `WHERE` leaves the ordered
> column, not at the end of the index, and ends with the last one, in both directions. Conditions joined by
> `AND` bound it; an `OR` does not. The patch below is the direction taken. It left one cost, which is gone
> too: with its rows found, the walk passed over the entries of deleted rows until it met a live one. With
> 7,999 rows deleted just before the last one wanted that was 256 of 545 pages, and an `INSERT` into an
> `AUTOINCREMENT` table, the walk's other caller, read 72 pages for its id after all rows but the newest had
> been deleted (10 now).
>
> The reproduction's table of 40,000 rows, pages read for 200 rows: at the newest rows 76, as before; at
> `seq < 32501` 851 → 74; at 25001, 17501, 10001 and 2501 4,354 → 74 or 75. Ascending the same, 74 to 78.
> `test_ordered_walk_starts_at_the_bound` counts pages, and fails when the walk starts at the end of the index
> again; `test_ordered_walk_from_a_bound_matches_a_scan` runs 1,000 random queries against a table with no
> index on the column. `README.md` says what bounds a walk and what still ends in a scan. Rows tied on every
> `ORDER BY` column come in the index's order where the walk answers now and a scan did: end the `ORDER BY` with
> a unique column, as `README.md` has said since 1.17.0. A walk by `seq` is not touched by that.

# `ORDER BY … LIMIT` on an indexed column should start its walk at the `WHERE`'s bound — OPEN

**Status:** 🟡 **OPEN.**
**Severity:** Low. The answers are correct; only the cost is wrong.
**Filed:** 2026-12-25, from yeo-cy-test (secureyeoman's Cyrius probe). Measured on patra 1.17.7 (`7d49b87`, the cyrius
6.8.3 fold) and 1.17.3 (the cyrius 6.7.24 fold). Line numbers are 1.17.7's, in `src/lib.cyr` where no file is named.
**Consumer:** yeo-cy-test, audit log: read newest first, 200 entries a page, below a cursor.
**Blocker it removes:** none that stops work. Without a workaround, the time to read a whole table by pages grows with
the square of its rows.

## Summary

`SELECT … WHERE seq < ? ORDER BY seq DESC LIMIT 200`, with `seq` an indexed `INT` column, is the next page below a
cursor. In a table of 40,000 rows on 1.17.7 it takes 0.3 ms at the newest rows. Once more than about a third of the
table is newer than the cursor it takes about 15-35 ms. That is longer than the same query without its `LIMIT`: 20
against 16 ms at `seq < 10001`. Ascending order (`seq > ? ORDER BY seq`) is slow in the same way. The cause, read in the
source:

- `_ord_plan` (3279) starts `_ow_walk` (3199) at the end of the index: the last entry when descending (3220, 3228), the
  first when ascending. It visits the rows between there and the cursor, and the `WHERE` turns each one down.
- After half as many pages as a scan reads, plus 32 (3302), the walk gives up. `_query_rows` then scans the table (3662)
  and sorts every match (3665) before it cuts them to 200. Such a page costs the scan and the sort, and up to about half
  a scan's pages on top. The comment at 3081-3085 accepts that for a `WHERE` that matches few of the walked rows.
- Here the condition is on the walked column itself, so the index could lead straight to the first match. `_idx_range`
  (3012) already works out that bound for the lookup plan. The walk is not given it.

A range of fewer than 1,024 rows, the last pages of the table included, does not reach the walk: the lookup plan serves
it (`IDX_PLAN_MAX`, 2865). The exception is a range of 128 rows or more that covers at least half the table (2871; read,
not run).

This is what 1.17.0 left over from the archived issue `2026-11-06-agnostic-listing-newest-rows-reads-every-row.md`,
which covered the first page. `README.md` 321-324 says the walk "stops once it has `n` rows (ties included), instead of
reading and sorting every match". For a cursor far from the end where the walk starts, that does not hold.

## Reproduction

In an empty directory, `cyrius.cyml`:

```toml
[package]
name = "page"
version = "0.1.0"
cyrius = "6.8.3"

[deps]
stdlib = ["syscalls", "string", "alloc", "freelist", "io", "fmt", "str", "vec", "atomic", "sync",
          "thread_local", "chrono", "random", "sakshi", "patra"]
```

and `page.cyr`:

```cyrius
fn say(s, v): i64 { print(s, strlen(s)); print_num(v); return 0; }

# Read up to `most` pages of `sql` from cursor `at`. A second '?' is bound to `wide` below the cursor.
fn read(d, sql, at, wide, most): i64 {
    var st = patra_prepare(d, sql);
    say("from ", at); say(" wide ", wide);
    var rows = 0;
    var n = 1;
    var t0 = clock_now_ns();
    for (var p = 0; n > 0 && p < most; p = p + 1) {
        patra_bind_int(st, 0, at);
        if (wide != 0) { patra_bind_int(st, 1, at - wide); }
        var rs = patra_query_prepared(d, st);
        n = patra_result_count(rs);
        if (n > 0) { at = patra_result_get_int(rs, n - 1, 0); }
        rows = rows + n;
        patra_result_free(rs);
    }
    say(" rows ", rows); say(" us ", (clock_now_ns() - t0) / 1000); println("");
    return patra_finalize(st);
}

fn main() {
    alloc_init(); fl_init(); patra_init();
    var down = "SELECT seq FROM t WHERE seq < ? ORDER BY seq DESC LIMIT 200";
    var range = "SELECT seq FROM t WHERE seq < ? AND seq >= ? ORDER BY seq DESC LIMIT 200";
    var up = "SELECT seq FROM t WHERE seq > ? ORDER BY seq LIMIT 200";
    for (var n = 10000; n <= 40000; n = n * 2) {
        xunlink("page.patra");
        var d = patra_open("page.patra");
        patra_exec(d, "CREATE TABLE t (seq INT, id STR, body TEXT)");     # seq gets the primary index
        var st = patra_prepare(d, "INSERT INTO t VALUES (?, 'an id', 'a body')");
        patra_begin(d);
        for (var i = 1; i <= n; i = i + 1) { patra_bind_int(st, 0, i); patra_exec_prepared(d, st); }
        patra_commit(d);
        read(d, down, n + 1, 0, 1000); read(d, range, n + 1, 1000, 1000); read(d, up, 0, 0, 1000);
        if (n == 40000) {
            for (var at = 40001; at > 1; at = at - 7500) { read(d, down, at, 0, 1); }
            read(d, "SELECT seq FROM t WHERE seq < ? ORDER BY seq DESC", 10001, 0, 1);
            read(d, range, 20001, 1000, 1); read(d, range, 20001, 1100, 1);
        }
        patra_close(d);
    }
    return 0;
}
var r = main();
sys_exit_group(r);
```

Run `cyrius build page.cyr page && ./page`. For 1.17.3, do the same in a second directory with `cyrius = "6.7.24"`. For
the patch below, name a 1.17.7 checkout in `$PATRA` and save the patch there as `order.patch`. Its `cyrius.cyml` pins
cyrius 6.8.2; we changed that line to 6.8.3. Then, in a third directory with the same two files:

```sh
(cd "$PATRA" && git apply order.patch && cyrius distlib)
cp "$PATRA/dist/patra.cyr" .
sed -i 's/, "patra"\]/]/' cyrius.cyml
sed -i '1i include "patra.cyr"' page.cyr
cyrius build page.cyr page && ./page
```

It prints lines such as `from 40001 wide 0 rows 40000 us 3135015`: three for each table size, then nine single queries.
Here they are in ms, in the order printed. One run each, x86_64 Linux, database on tmpfs, a busy machine (load about 30
on 16 cores), so small differences mean nothing. The row counts were the same in all three.

| The whole table, 1.17.3 / 1.17.7 / 1.17.7 with the patch | 10,000 rows | 20,000 rows | 40,000 rows |
|---|---:|---:|---:|
| `seq < ?`, descending | 184 / 200 / 18 | 808 / 809 / 28 | 3,077 / 3,135 / 53 |
| `seq < ? AND seq >= ?`, 1,000 wide | 87 / 59 / 65 | 129 / 135 / 135 | 253 / 247 / 266 |
| `seq > ?`, ascending | 139 / 138 / 14 | 605 / 638 / 27 | 2,326 / 2,312 / 51 |

| `seq <`, of 40,000 | 40001 | 32501 | 25001 | 17501 | 10001 | 2501 | 10001, no `LIMIT` | 20001, 1,000 wide | 20001, 1,100 wide |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1.17.3 | 0.3 | 2.5 | 42.6 | 31.5 | 23.8 | 15.2 | 19.3 | 1.4 | 14.2 |
| 1.17.7 | 0.3 | 2.6 | 33.2 | 27.2 | 20.4 | 14.6 | 16.2 | 1.4 | 13.3 |
| with the patch | 0.3 | 0.3 | 0.3 | 0.3 | 0.2 | 0.2 | 16.1 | 1.3 | 0.3 |

Without the patch, four times the rows take 16-17 times as long. The last two columns are either side of the 1,024
limit. `_ord_plan`, called directly on this table in 1.17.7, returns 200 refs at `seq < 27501` and -1, given up, at
`seq < 25001`.

## How yeo-cy-test meets it

Its audit log is a chain numbered by an `INT AUTOINCREMENT` column. Listing, verification and retention read it through
one function, 200 entries below a cursor. The function first asks with a lower bound 1,000 below the cursor, which the
lookup plan serves. Where gaps in the numbers leave less than a page, it asks again without that bound and pays the
cost.

We searched the other Cyrius projects at hand and found none that meets this today. agnostic 0.4.6 sends the shape
(`scope = ? AND submitted <= ? ORDER BY submitted DESC, crew_id DESC LIMIT n`) but has no index on `submitted`, so no
walk runs (read in its source). With the named index the archived issue proposes for it, its deeper pages would meet
this: on 1.17.7, a five-column table with that index and 10,000 rows in one scope gave 0.3-0.4 ms for the first page of
51 and 17-24 ms half way down, over several runs.

## Suggested direction

A suggestion, with a patch at the end: 22 lines added and 8 removed in `src/lib.cyr`.

- `_ord_plan` asks `_idx_range` for the bounds on the ordered column, for a single condition or an `AND`, never an `OR`.
- `_ow_walk` begins at `_bt_upper(hi)` when descending, at `_bt_lower(lo)` when ascending. `_ow_entry` ends the walk at
  the first key outside the bounds. `_ow_run`'s other caller, at 870, passes the full range and walks as before.

Built and tested on 1.17.7 with exactly this patch, under cyrius 6.8.3:

- `tests/tcyr/patra.tcyr` passes, 2739 of 2739.
- 9,000 random queries (three seeds, 3,000 each) gave the same rows as on a twin table with no index on the ordered
  column: `AND` and `OR`, one bound and two, both directions, repeated keys, deleted rows. So did 1,000 with `=` on the
  ordered column. With a deliberate mistake in the patch (`_bt_lower` for `_bt_upper`), two of the three seeds were run
  again and gave 77 and 88 differences, and the `=` queries 405.
- The reproduction: the figures above. The agnostic shape took 0.2-0.4 ms at every depth tried.

Missing: a regression test and a benchmark. The other test files and the fuzz harnesses were not run with the patch.

## Acceptance

- `WHERE seq < ? ORDER BY seq DESC LIMIT n` reads about as many pages in the middle of a table as at its newest end; the
  same for `seq > ? ORDER BY seq`. The suite's `_rd_on` / `_rd_off` count pages, so the test needs no clock.
- Results are unchanged: ties at the bound and at the limit, deleted rows, an `OR`, a second condition on another
  column, a range the lookup plan serves.
- Mutation-verified: the test fails when the walk starts at the end of the index again.
- If the walk stays as it is, `README.md` 321-324 says what a cursor away from its starting end costs.

## Patch

```diff
--- a/src/lib.cyr
+++ b/src/lib.cyr
@@ -866,9 +866,10 @@
     for (var k = 0; k < nslots; k = k + 1) {
         if (known == 0) {
             if (_ix_col(schema, ncols, k) == col) {
-                var ctx[232];                # OwOff (OW_SZ)
+                var ctx[248];                # OwOff (OW_SZ)
                 var n = _ow_run(fd, hdr, &ctx, load64(_ix_root_at(schema, k)), schema, ncols, rsz,
-                  load64(entry + TBL_SCHEMA), coff, 0, 1, 1, 64);
+                  load64(entry + TBL_SCHEMA), coff, 0, 1, 1, 64,
+                  0 - 0x7FFFFFFFFFFFFFFF - 1, 0x7FFFFFFFFFFFFFFF);
                 if (n > 0) { known = 1; mx = load64(&ctx + OW_LASTK); }
                 if (n == 0) { if (load64(entry + TBL_NROWS) == 0) { known = 1; } }
                 if (n >= 0) { _pt_free(load64(&ctx + OW_REFS)); }
@@ -3095,7 +3096,9 @@
     OW_TREFS = 152;     # first room, TIE_ROOM words here
     OW_TCAP = 160;
     OW_TROOM = 168;
-    OW_SZ = 232;
+    OW_LO = 232;        # the keys the WHERE allows the ordered column
+    OW_HI = 240;
+    OW_SZ = 248;
 }
 enum OwTie { TIE_ROOM = 8; }
 
@@ -3140,6 +3143,7 @@
 
 # Visit index entry (key, ref): the row it names, against the WHERE.
 fn _ow_entry(fd, hdr, ctx, key, ref): i64 {
+    if (key < load64(ctx + OW_LO) || key > load64(ctx + OW_HI)) { store64(ctx + OW_DONE, 1); return 0; }
     if (ref == (0 - 1)) { return 0; }                  # a tombstone
     var n = load64(ctx + OW_N);
     if (n >= load64(ctx + OW_LIM)) {
@@ -3212,8 +3216,10 @@
     var nk = load64(buf + BT_NKEYS);
     var desc = load64(ctx + OW_DESC);
     var at = 0;
+    var from = _bt_lower(buf, nk, load64(ctx + OW_LO));
+    if (desc != 0) { from = nk - _bt_upper(buf, nk, load64(ctx + OW_HI)); }
     if (load64(buf + BT_LEAF) != 0) {
-        for (var j = 0; j < nk; j = j + 1) {
+        for (var j = from; j < nk; j = j + 1) {
             if (load64(ctx + OW_DONE) == 0) {
                 if (load64(ctx + OW_FAIL) == 0) {
                     at = j;
@@ -3223,7 +3229,7 @@
             }
         }
     } else {
-        for (var c = 0; c <= nk; c = c + 1) {
+        for (var c = from; c <= nk; c = c + 1) {
             at = c;
             if (desc != 0) { at = nk - c; }
             _ow_walk(fd, hdr, load64(buf + BT_VALS + at * 8), ctx, depth + 1, own);
@@ -3239,7 +3245,7 @@
 # count, with the refs at OW_REFS (the caller frees them) and the last one's key
 # at OW_LASTK — or -1 when the walk gave up: more than `budget` pages read, or an
 # index that does not agree with the rows.
-fn _ow_run(fd, hdr, ctx, root, schema, ncols, rsz, owner, coff, pr, lim, desc, budget): i64 {
+fn _ow_run(fd, hdr, ctx, root, schema, ncols, rsz, owner, coff, pr, lim, desc, budget, lo, hi): i64 {
     _pt_zero(ctx, OW_SZ);
     var cap = 64;
     if (lim + 16 > cap) { if (lim < 1048576) { cap = lim + 16; } }
@@ -3260,6 +3266,8 @@
     store64(ctx + OW_PR, pr);
     store64(ctx + OW_OWNER, owner);
     store64(ctx + OW_DESC, desc);
+    store64(ctx + OW_LO, lo);
+    store64(ctx + OW_HI, hi);
     store64(ctx + OW_TREFS, ctx + OW_TROOM);
     store64(ctx + OW_TCAP, TIE_ROOM);
     _ow_walk(fd, hdr, root, ctx, 0, 0);
@@ -3301,9 +3309,15 @@
     if (per < 1) { per = 1; }
     var budget = (nrows / per + 1) / 2 + 32;
 
-    var ctx[232];                    # OwOff (OW_SZ)
+    var ctx[248];                    # OwOff (OW_SZ)
+    # Where an AND bounds the ordered column the walk begins and ends at the bound.
+    var cell[16];
+    store64(&cell, 0 - 0x7FFFFFFFFFFFFFFF - 1);
+    store64(&cell + 8, 0x7FFFFFFFFFFFFFFF);
+    var wn = load64(_spr() + PR_WHERE_N);
+    if (wn == 1 || (wn > 1 && load64(_spr() + PR_WHERE_JOIN) == WH_AND)) { _idx_range(schema, oc, &cell); }
     var n = _ow_run(fd, hdr, &ctx, root, schema, ncols, rsz, owner,
-      row_field_offset(schema, ncols, oc), _spr(), lim, load64(ob + OB_DIR), budget);
+      row_field_offset(schema, ncols, oc), _spr(), lim, load64(ob + OB_DIR), budget, load64(&cell), load64(&cell + 8));
     if (n >= 0) { store64(out, load64(&ctx + OW_REFS)); }
     return n;
 }
```
