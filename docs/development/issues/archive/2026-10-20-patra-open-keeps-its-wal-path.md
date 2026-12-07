> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). Fixed as suggested: the WAL
> path comes from `_pt_alloc` and `patra_close` frees it with the handle, after the rollback that is
> its last user; every failure in `patra_open` past its allocation (a header that does not verify,
> a refused handle or header buffer) frees it too. `test_open_close_keeps_nothing` (14 assertions):
> 100 rounds of open + close on a 107-byte path keep **0 bump bytes** (11,200 before — 112 a round)
> and carve nothing from the freelist's arena; 100 opens refused for a corrupt header carve nothing
> either; begin / rollback / commit find the WAL at the same path. Mutation-verified three ways:
> the bump allocation back (11,200 B), the free in `patra_close` removed (14,400 B of freelist
> arena), the free on the refused-open path removed (14,256 B).

# `patra_open` keeps its WAL path on the bump heap, and `patra_close` cannot return it — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-10-20, from sit 1.12.2. Measured on patra 1.16.5 (the cyrius 6.7.15 fold). Read unchanged in the 1.16.6 source (`src/lib.cyr:354`, `efa2e34`).
**Severity:** Low. Nothing is wrong on disk, and no answer changes. A process that opens and closes databases for as long as it runs grows by the path's length plus 5 bytes per open, without bound.

## Summary

`patra_open` builds the WAL path with the bump allocator and keeps it on the handle:

```cyrius
    # Build WAL path
    var plen = strlen(path);
    var wpath = alloc(plen + 5);
    ...
    # wpath is bump-allocated and cannot be returned.
    ...
    store64(db + DB_PATH, wpath);
```

`patra_close` frees the handle, the header page and the slab pages, but it cannot return `DB_PATH`, because bump memory is never returned. Every open therefore keeps `plen + 5` bytes, rounded to the allocator's alignment.

Measured on the 1.16.5 fold: 100 rounds of `patra_open` + `patra_close` on a 124-byte path keep **136 bytes per round**, the path and nothing else. `CREATE TABLE` on an existing table, run between the two, keeps none.

The [2026-08-18 security review](../../../audit/2026-08-18/security-review.md) (S3, hygiene) records the same leak ("an unbounded leak in an open/close-heavy consumer"). It is not on the roadmap or in `issues/`, which is why it is filed here.

## How sit meets it

`sit serve --repos` keeps up to 64 repositories' stores open and closes the least recently used to open another. A server cycling through more than 64 repositories reopens a store on most requests. The read API that owl and thoth run in-process opens a repository's store and index on every refresh. Both are open/close-heavy for as long as they run.

To be plain about the share: sit measured about 4.4 KB kept per store reopen, and the WAL path is 136 bytes of it. Nearly all the rest, 4,112 bytes per reopen, was sit's own doing: it called `patra_init()` on every open, against the README's "once, before use". sit fixes that on its side. This filing is the part sit cannot fix.

## Suggested fix

Allocate the path through patra's own allocator (`_pt_alloc`), and free it in `patra_close` with the handle. Or keep it inside the handle: `DB_SZ` plus the path, one allocation, freed together. Either way, the error paths in `patra_open` that now leave the bump allocation behind free it too.

## Acceptance

- `patra_open` + `patra_close` of an existing database, repeated, keeps 0 bump bytes per round (`alloc_used()` before and after N rounds).
- WAL use through the handle is unchanged: begin, commit, rollback and recovery after a crash find the WAL at the same path.
- Mutation-verified: putting the bump allocation back fails the first row.
