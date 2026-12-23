# 003 — Opt-in shared page cache: coherence model

> v1.12.0 "P2 concurrent readers". *What can't I derive from the code alone?*
> The shared page cache (`src/pcache.cyr`) is correct only because of six
> invariants wired in `page.cyr` / `lib.cyr`, not in the cache module itself —
> plus one pre-existing TOCTOU it did not fix (closed independently in
> v1.12.8 — see the dated update below).

The process-global shared page cache (`src/pcache.cyr`) is **OFF by
default**. Enable with `patra_cache_enable(1)` once at startup (process-wide,
one cache across all handles). It is off by default because it **regresses**
warm / RAM-resident workloads — it duplicates the OS page cache, and its
single global mutex (`_pc_mtx`) re-serializes the otherwise-lock-free
concurrent readers (measured ~3× slower on tmpfs; full rationale + numbers in
[ADR 0003](../adr/0003-opt-in-page-cache.md), summarized at the top of `src/pcache.cyr`).
It pays off only for cold / slow-disk read-heavy work.

The cache module is **mechanism only**. Coherence is the engine's job, and
rests on six invariants:

**(1) Invalidate-on-write (Variant I).** `page_write` calls `_pc_evict(num)`
**before** touching disk (`src/page.cyr`), so no cached page ever
outlives the disk bytes it mirrors — coherent-by-construction with committed,
half-written, *or* rolled-back content. The writer holds `LOCK_EX`, so no
reader observes the gap. This is the single invalidation hook (page_alloc /
page_free route through `page_write`).

**(2) HDR_COMMITGEN generation gate.** Every committed header write bumps an
on-disk monotonic counter at header byte 32 (`HDR_COMMITGEN`,
`src/file.cyr`) — formerly reserved, so old files read 0 and there is **no
format/version break** (`PATRA_VER` stays 1). Every locked op calls
`_pc_refresh` (`src/lib.cyr`), which re-reads the header and runs
`_pc_check`. So a commit by **another** handle or process — pages our process
can't reach to evict — drops that database's pages. `_pc_check` uses `!=` (not
`>`), so a WAL-recovery generation *rewind* also drops them.

**The label is per database (v1.17.1).** It was one number for the whole cache,
though each database counts its own commits from 0. With two databases open, a
commit to B through this process set the label to B's generation; if another
process had moved A to the same number meanwhile, A's next statement found the
label current and kept A's old pages — and the next `UPDATE` wrote them back over
the other process's commit. The registry that maps an fd to its database
(`_pc_reg_*`) now holds the generation too, the same for every handle of one
database.

**(3) Publish-inside-LOCK_EX invariant.** A same-process writer both evicts
its changed pages (via `page_write`) **and** calls `_pc_set_gen(fd, newgen)`
inside its `LOCK_EX` (`_db_hdr_commit`; `patra_commit`). So a subsequent
same-process reader finds the label current and does **not** needlessly flush —
only a cross-process bump (which can't reach our label) trips `_pc_check`.

**(4) Defensive rollback flush.** `patra_rollback` calls `_pc_flush()`
because `wal_rollback` restores before-images via raw
`sys_write`, bypassing `page_write`'s eviction. The txn's own writes already
evicted those pages, so this is belt-and-suspenders — but a stale page here
would be a silent correctness hole, so it flushes unconditionally.

**(4a) One id, one path (v1.17.1).** The key is `(HDR_DBID, page)`
([ADR-0004](../adr/0004-per-database-wal-and-cache-identity.md)), and `cp`
copies the id. A handle whose id is already registered under another path is left
unregistered: it never reads the cache, and its writes flush it
(`pc_register`, `_pc_evict`). The same file opened by two spellings of its path
loses the cache on the second, not correctness.

**(4b) Recovery replay (v1.16.0).** WAL recovery replays before-images with
raw writes too, and since 1.16.0 it runs before any locked statement, not only
at `patra_open` (`_pt_recover_held`, `src/lib.cyr`). After a replay it flushes
the cache and writes `HDR_COMMITGEN` as one past the larger of the restored
value and the dead transaction's last one, so neither this process's cache nor
another's — nor a handle's tail-page cache (`DB_LP_GEN`) — can keep labelling
the dead transaction's pages current. The restore alone would rewind the
generation, which (2)'s `!=` catches only if the cache had seen the newer value.

**(5) Batch / group-commit visibility.** In `PATRA_SYNC_BATCH`, the gen is
bumped on a **nosync** header write (`_db_hdr_commit`, the BATCH branch), so a
commit is **gen-VISIBLE before it is DURABLE**. Visibility is correct;
durability is unchanged from the no-cache baseline — a crash loses unsynced
commits *and* the in-memory cache together, so no committed-but-cached page
ever survives a write that didn't.

**(6) The generation goes out before the first page (v1.17.5).** In autocommit
`HDR_COMMITGEN` was written with the header, a statement's last write. One killed
before it had changed pages under a generation every other process's cache held for
current: they went on serving the old pages, and the next one they wrote back put
rows and chain references into the file that were gone from it. `page_write` now
puts the generation the statement will commit into the file before its first page
(`_pt_gen_out`; the number is kept per thread from `_db_lock_ex` to
`_stmt_tx_check`). Nobody reads it before the statement ends or dies, because the
statement holds `LOCK_EX` — but for `patra_open`, which reads the header unlocked
and then only empties the cache early. It costs an `lseek` and a `write` of 8 bytes
for a statement that changes a page, cache or no cache: the writer cannot know
whether another process has one. A transaction needs none of it: (4b) moves the
generation when its WAL is replayed.

**The pool is published last (v1.13.11).** `_pc_alloc` builds its three tables in
locals, under `_pc_mtx`, and assigns `_pc_keys` — the global its own guard tests —
after the others. (Tables and pages are one block since v1.17.6, out of `alloc()`'s
heap: [note 007](007-memory-kept-across-alloc-reset.md).) Assigned first, it let a second `patra_cache_enable(1)` arm the
cache over a pool that was still null.

## The BYTES/TEXT result caveat (pre-existing TOCTOU) — CLOSED in v1.12.8

*(Historical — as written at v1.12.0:)* A result set stored a BYTES/TEXT
column as a `(page, len)` reference and materialized the payload **lazily** in
`patra_result_read_bytes` / `patra_result_read_text`, which ran **after**
the query's `LOCK_SH` had been released (note 002). If a concurrent writer
deleted that row and freed+reused its chain pages in the window between query
completion and the lazy read, the read could return stale or foreign bytes.

**Update 2026-07-03 (v1.12.8, annotated 2026-07-16):** closed by
`_rs_materialize` (`src/lib.cyr`) — every BYTES/TEXT cell is snapshotted to an
owned heap buffer while the query's shared flock is held; the chain-ref's
`BR_PAGE` slot then holds a heap pointer and `read_bytes` / `read_text` are
pure memcpys, safe against any later writer. Non-breaking (no API change;
buffers freed by `patra_result_free`). See note 002's matching update and
CHANGELOG [1.12.8].

The race was **pre-existing** — the shared cache neither introduced nor
worsened it (invalidate-on-write keeps the *cache* coherent; the race was the
unlocked disk read of a reused page). The old contract — read a result set's
BYTES/TEXT values before yielding to a concurrent writer, or serialize — is
**obsolete** since v1.12.8's eager materialization (update above): no
read-ordering discipline is required anymore.
