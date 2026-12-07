> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). A STR literal over 255
> bytes compared with a STR column — `=`, `!=`, `<`, `>`, `<=`, `>=`, written or bound — is
> `PATRA_ERR_ROWSZ` from UPDATE and DELETE and a failed query (0) from SELECT, checked once per
> statement in `where_validate_types`, as INSERT and UPDATE SET refuse the same value. LIKE is exempt:
> its operand is a pattern, and a pattern longer than the values it matches is well-formed. Reading
> the paths found where the clamp gave a **wrong answer**: `patra_insert_row_or_ignore` laid an
> over-length key into its probe cut to 255 bytes, so a stored row equal to the prefix matched and the
> call answered `PATRA_OK` as a duplicate, where `patra_insert_row` answered `PATRA_ERR_ROWSZ`; both
> now refuse it before the probe. (A WHERE lookup never answered wrongly — `where_eval` compares the
> whole literal — but did hash and probe the prefix.) `test_overlong_str_literal_refused`
> (15 assertions); mutation-verified: the WHERE check removed fails 6 rows, the insert_row check
> removed fails the OR IGNORE row with the old `PATRA_OK`.

# An over-length STR query literal is clamped — OPEN

**Discovered:** agnostic, 2026-10-04, filed 2026-11-05. **Severity:** Low.
**Affects:** patra 1.16.6, `row_write_str` and `_str_hash64`. **Status:** 🔴 OPEN.

Both cut a literal over 255 bytes to its 255-byte prefix, so a `WHERE` on a STR column given a longer
literal hashes and compares as that prefix. A write refuses the same value with `PATRA_ERR_ROWSZ`, so
the two paths disagree. Not reachable in agnostic, which caps every STR it queries.

**Ask:** refuse an over-length literal the way an over-length value is refused.
