> **SHIPPED v1.17.1 (2026-12-11)** — by the request's "narrower step", taken one further: a page a
> transaction *adds* to the file is not logged at all. The header that rollback and recovery restore does
> not count it, so nothing reads it, and `page_alloc` clears it before it is used again; its record was
> 4 KB of zeros and a sync. What is left is one sync for each page that was in the file at `BEGIN` and
> that the transaction changes — for an append, the header, the last data page and the index nodes it
> touches — so 1,000 inserts into sit's table make fewer than 8 WAL syncs where they made about 170.
> `COMMIT` also syncs the database once instead of twice, and the WAL not at all. Holding a transaction's
> dirty pages in memory, the request's first suggestion, was not needed for this workload and is recorded
> in the roadmap for one that rewrites existing pages.
>
> sit's table, ext4 on an SSD: 10,000 inserts in one transaction **3,534 → 201 ms**; 1,000, 347 → 34 ms.
> The dedup scan the request mentions is a hash set now. `test_wal_skips_added_pages` counts the syncs,
> rolls back, reuses the pages, and kills a process after each of 0 to 39 statements of a transaction.

# A transaction syncs its WAL once per page it touches — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-10-30, from sit 1.13.0. Measured on patra 1.16.6 (the cyrius 6.7.18 fold); read in the 1.16.6 source (`efa2e34`).
**Consumer:** sit, staging index (`.sit/index.patra`): `sit add` of a whole tree stages every file in one transaction, so that an add lands whole or not at all.
**Blocker it removes:** the largest remaining cost of a large `sit add`.

## Summary

Inside a transaction, `wal_log_page` writes each page's before-image to the WAL and `fdatasync`s the WAL before the page may be modified (`src/wal.cyr:450`), once per distinct page. Freshly allocated pages are included: their before-image is zeros, past the old end of file (a *short* read of the page; since patra 1.17.0 a *failed* read is refused and fails the transaction rather than being logged as zeros — `../../issues/archive/2026-10-31-wal-before-image-read-error-logged-as-zeros.md`). The comment at that line notes the bound: "at most one sync per distinct page per transaction". That is correct: it is the write-ahead property the 1.13.4 fix restored.

But the number of distinct pages grows with the transaction, so a large transaction costs about one sync per page. A `STR` column stores 256 bytes per string, so a table like sit's index fits about seven rows to a 4 KiB page. 10,000 rows fill about 1,660 pages, and one transaction that inserts them makes about as many syncs.

Measured on ext4, on an SSD, with the same `entries(path STR, hash_hex STR)` table indexed on `path`:

| | time |
|---|---:|
| 1,000 inserts, autocommit (one header sync each) | 2,202 ms |
| 1,000 inserts, one transaction | 689 ms |
| 10,000 inserts, one transaction | 6,767 ms |
| 10,000 inserts, a transaction per 1,000 | 10,938 ms |

On tmpfs, where a sync costs nothing, the same 4,000 inserts in one transaction take 88 ms. The difference is the syncs.

## How sit meets it

sit 1.13.0 writes a large add's objects in `PATRA_SYNC_BATCH`, flushed and checked before anything names them. Those rows need no atomicity: an object nothing names is only dangling. The index update has to be atomic, so it stays one transaction, and pays this cost.

10,000 new files, under load:

| `sit add .` phase | time |
|---|---:|
| walk and checks | 0.1 s |
| objects (BATCH mode) | 2.5 s |
| index transaction | 3.7 s |
| total | 6.3 s |

`git add .` takes 0.6 s on the same tree. sit cannot remove this cost on its side without giving up the all-or-nothing add.

## Suggested direction

Keep write-ahead, sync less often. The before-images only have to be durable before the data pages they protect reach the disk. If a transaction's modified pages stayed in memory until `COMMIT`, the sequence would be:
1. write the before-images;
2. sync the WAL once;
3. write the data pages;
4. sync the database once;
5. unlink the WAL.

That is two syncs per transaction instead of one per page.

The cost is holding a transaction's dirty pages, with a spill to the current per-page path past some size. That is a transaction-local set, not the shared buffer pool v0.10.0 reverted. A narrower step that may be enough for append-heavy transactions: a page past the old end of file has no prior content to protect, so its record could be written without its own sync, ordered behind the next synced record or the commit.

Related, but not this request: the WAL dedup scan (O(n) per page, `src/wal.cyr:396`) is the CPU half of the same growth. It is on the roadmap's "Deferred — genuinely open, no consumer yet" list with the trigger "a consumer running very large transactions", which sit's `add` now is: about 1,660 logged pages for 10,000 rows.

## Acceptance

- One transaction of N inserts makes O(1) WAL syncs, not O(pages): 10,000 index-sized rows on a real disk within a small factor of the same rows on tmpfs.
- Crash recovery is unchanged:
  - a crash at any point before the WAL is unlinked restores the database as it was before `BEGIN`;
  - after the unlink, the database is as committed.
  - Existing torn-write and recovery tests pass, and a kill-at-each-step test covers the new ordering.
- Mutation-verified: syncing per page again fails the timing row; dropping the WAL sync fails the crash rows.
