> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). Fixed as suggested: a failed
> before-image read (`nr < 0`) gives the record buffer back and returns `PATRA_ERR_IO`, so
> `wal_log_page` marks the transaction, `page_write` leaves the page alone and `patra_commit` rolls
> back with `PATRA_ERR_IO`; a short read is still a page past the old end of file and logs zeros.
> The read goes through a new test-only seam, `_pt_read` (`src/file.cyr`, the twin of the sync seam,
> with a write seam beside it). `test_before_image_read_failure_refused` (22 assertions): a failed
> data-page read fails the INSERT with the file byte-for-byte unchanged; COMMIT after it returns
> `PATRA_ERR_IO` with the file as before `BEGIN`; a failed header read, then a rollback, leaves a file
> that opens with its table and rows, byte for byte; a forked child that dies after the header's
> read failed leaves a WAL the next open replays to the same; a transaction that grows the file
> still rolls back. Mutation-verified: `if (nr < 0) { nr = 0; }` back fails 17 rows, the data-page,
> header and recovery ones among them. `wal_rollback` still answers `PATRA_ERR_FULL` for any
> transaction holding a refused write though its restore is complete — older than this, recorded in
> the roadmap, asserted by effect here.

# A failed before-image read is logged as a zero page, and rollback writes the zeros back — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-10-31, from majra 2.12.3. Found by reading the 1.16.6 fold while root-causing a CI failure under qemu 8.2.2. Read unchanged in the 1.16.6 source (`src/wal.cyr:434`–`438`, `efa2e34`). Not reproduced: no fault seam reaches a failed read (see Acceptance).
**Severity:** Medium. The trigger is rare: a `read` of an existing page failing inside a transaction. The damage is silent and permanent. The undo record holds zeros, so a rollback, or crash recovery, writes zeros over a live page. If the page is the header, the result is a database `patra_open` refuses as "invalid magic".

## Summary

`_wal_log_page_inner` reads the page's current contents into a zeroed record buffer, then logs it as the before-image:

```cyrius
    memset(buf, 0, WAL_REC_SZ);
    ...
    var nr = sys_read(db_fd, buf + 8, PAGE_SIZE);
    # A short/failed read means the page is past EOF (freshly allocated); the
    # zero-filled buffer is the correct before-image for a page that did not
    # exist, and rollback restoring zeros is right.
    if (nr < 0) { nr = 0; }
    store64(buf + 8 + PAGE_SIZE,
      _wal_hash(page_num, buf + 8, load64(slot + WS_SALT1), load64(slot + WS_SALT2)));
    if (sys_write(wfd, buf, WAL_REC_SZ) != WAL_REC_SZ) { ... }
```

The comment is right about a **short** read. A page past the old end of file reads 0 (or fewer than `PAGE_SIZE`) bytes, and zeros are its correct before-image. It is wrong about a **failed** read. A negative return (`-EIO`, or `-EFAULT` from an emulator, below) means the page exists and its contents are unknown. `nr < 0` is folded into the EOF case, so the record is logged as all zeros. The hash is computed over those zeros, so the record verifies.

Nothing reports it. `wal_log_page` returns `PATRA_OK` and `page_write` modifies the page. A transaction that commits is unharmed: the WAL is unlinked. A transaction that does not commit is where the zeros land:

- **`wal_rollback`** (`src/wal.cyr:624`) writes back every record whose hash verifies, including this one.
- **`wal_recover`** (`src/wal.cyr:791`), after a crash mid-transaction, does the same on the next open or statement. It accepts the header record (`pg == WAL_HDR_PAGE`, `:786`).

The page's committed contents are replaced by zeros. A zeroed data or B-tree page fails its type check on the next read. A zeroed header (`wal_log_hdr` logs offset 0 through this same function) destroys the magic, the table directory and the free list.

This also defeats a write-ahead guarantee patra already makes. `page_write` refuses to modify a page whose before-image could not be logged (audit 2026-08-18 S1-1, S1-3). A read that fails is a before-image that could not be logged, but this path reports success.

## How majra meets it

majra's durable job queue (`src/patra_queue.cyr`) wraps every enqueue in `patra_begin` … `patra_commit`. Inside are `SELECT MAX(id)` and a prepared `INSERT`, and `patra_rollback` runs when the INSERT fails. The INSERT logs the header and each page it touches. One failed read during that logging, followed by any refusal later in the same INSERT, makes majra's rollback zero that page. If it was the header, every job in the file is lost. The same follows from a process crash before the commit. The queue's one promise is that jobs survive.

It was found while chasing a CI-only failure. Under Ubuntu 24.04's qemu-user 8.2.2, a valid buffer handed to `read`/`write` can come back `EFAULT`. That is qemu's `page_check_range` racing another thread's `munmap` (qemu `e03b7dac65`, fixed in 11.1.0 and 11.0.4). The before-image buffer here is exactly the kind it hits: `WAL_REC_SZ` is 4,112 bytes, over `fl_alloc`'s 4,096 size-class cap, so each record is a fresh `mmap`. Under that emulator, this read can fail with `EFAULT`, and the transaction then carries a zero before-image without a word. The CI failure itself was the `sys_write` a few lines below, which does fail closed (majra CHANGELOG § [2.12.3]). On a real kernel the trigger is `EIO`: a failing disk, or a network or FUSE filesystem.

## Suggested fix

Treat a negative return as the failure it is, and keep the EOF case for a short read:

```cyrius
    var nr = sys_read(db_fd, buf + 8, PAGE_SIZE);
    # A short read is a page past the old EOF (freshly allocated): zeros are its
    # before-image. A failed read is a page whose contents are unknown, which
    # cannot be logged; page_write must not modify it.
    if (nr < 0) {
        _pt_free(buf);
        return PATRA_ERR_IO;
    }
```

`wal_log_page` then marks the slot (`WS_OVERFLOW = 2`), `page_write` refuses the write, and `patra_commit` rolls the transaction back with `PATRA_ERR_IO`. That is the path a refused record allocation already takes.

The comment at the site, and the one in `requests/2026-10-30-sit-transaction-syncs-per-page.md` about freshly allocated pages, should then distinguish *short* from *failed*.

## Acceptance

- A test-only read fault seam, the twin of `_pt_sync_fail_*` (`src/file.cyr:196`): while armed, a `sys_read` of a chosen fd returns `-5` once N reads have succeeded. Without one this path cannot be reached, which is why it was found by reading.
- Inside `BEGIN`, a statement whose before-image read of an existing data page fails returns `PATRA_ERR_IO`, and that page is not modified on disk.
- `patra_commit` then rolls back and returns `PATRA_ERR_IO`. The database reads back exactly as before the `BEGIN`.
- The same for the header record: the file still opens with its tables after the rollback, and after crash recovery (fork, fail the read, `_exit` before commit, reopen).
- A page past EOF still logs a zero before-image and rolls back to zeros; the existing freshly-allocated-page tests stay green.
- Mutation-verified: putting `if (nr < 0) { nr = 0; }` back fails the data-page, header and recovery rows.
