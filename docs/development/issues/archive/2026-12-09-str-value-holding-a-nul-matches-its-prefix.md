> **ARCHIVED 2026-12-11 — RESOLVED in patra 1.17.1** (cyrius 6.7.18). The first of the two proposed
> fixes: a `STR` value holding a NUL is refused, `PATRA_ERR_PARAM`, wherever one is stored or compared —
> prepared `INSERT`, `UPDATE SET`, a `WHERE` value (a `SELECT` returns 0), `patra_insert_row` and its OR
> IGNORE form — before anything is written. Comparing by length is not available: a STR slot is 256
> zero-padded bytes with no length in it, so `"n\0x"` and `"n\0x\0"` are the same slot, and every
> reader (`ORDER BY`, `patra_result_get_str_len`, the caller's own `strlen`) ends at the NUL. A `LIKE`
> pattern is exempt, as it is from the length check; `TEXT` and `BYTES` keep their length and take any
> byte. A row stored by an earlier patra still reads, and is found by its prefix where its column has no
> index, as before. SQL text cannot carry a NUL, so only binds and `patra_insert_row` are affected. The reproduction below now
> prints `insert = 11` and `-9` for its three-byte queries.
>
> **Also, both taken.** A WAL slot frees its page list when the transaction ends
> (`_wal_release`), so nothing is retained; and `_pt_sync_dir`'s comment names Windows.
> `test_bind_and_value_limits`, `test_wal_skips_added_pages`.

# A `STR` value holding a NUL is stored whole but compared up to its NUL — open

**Status:** 🟡 **OPEN** — reproduced on patra 1.17.0 (and 1.16.6), cyrius 6.7.18, 2026-12-09.
**Placement:** Unplaced — filed by bhava for triage.
**Discovered:** 2026-12-09, bhava's store probe P10 (bhava `scripts/probes/p10_store.cyr`, port-parity.md §14.8).
**Severity:** Low.

## Summary

A `STR` value bound with its length can hold a NUL. It is stored with its bytes, but `WHERE` compares it by `strlen`
(`_streq_pl`, `src/where.cyr:26–29`). So `WHERE id = <its 3 bytes "n\0x">` matches nothing, and `WHERE id = "n"`, the
prefix before the NUL, matches it.

## Reproduction

`../repros/2026-12-09-str-value-holding-a-nul-matches-its-prefix.cyr` (run from the repository root): the bound 3 bytes
select 0 rows, `"n"` selects 1. bhava pins the same at 1.16.6 (P10-03.32–.34, three targets).

## Proposed fix

Refuse a `STR` value or literal that holds a NUL, or compare by length.

## Also

- `_wal_release`'s comment says the slot's dedup list "is freed with the handle in `patra_close`" (`src/wal.cyr:149–150`),
  but `patra_close` never frees it, so each of the 8 slots keeps its largest list (512 B at `WAL_INIT_PAGES`; bhava
  P3-04.02 counts it). Free it at close, or correct the comment.
- `_pt_sync_dir`'s best-effort comment names agnos; Windows also refuses to flush a directory handle, so name it too.
