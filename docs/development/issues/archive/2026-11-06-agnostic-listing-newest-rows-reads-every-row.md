> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). The first ask, a second
> index on a table, as **named indexes**: `CREATE INDEX name ON t (col)` adds one beside the table's
> primary (up to seven), maintained by every write; the unnamed `CREATE INDEX ON t (col)` keeps its
> meaning — it sets the primary, which a second one replaces and OR IGNORE probes — because sit's
> object dedup depends on exactly that ([ADR-0006](../../../adr/0006-named-indexes-beside-the-primary.md)).
> `ORDER BY <indexed INT column> … LIMIT n` walks that index in the ORDER BY's direction, tests
> each row against the WHERE, and stops once n rows matched and the key moved past the last match's,
> so ties at the limit are kept and the sort and LIMIT that follow give what sorting every match
> would. It runs when the equality / range lookup declines (1,024 refs or more, or 128 or more covering
> half the table — so a lookup that narrows the rows is kept), and gives up — the query scans — after
> reading half the pages a scan would, plus 32. agnostic adds
> `CREATE INDEX <name> ON agnostic_crew_index (submitted)` and keeps its `scope` index. A file in
> which a named index has been created is header version 2 (and stays so), which a patra before
> 1.17.0 refuses rather than not maintain the index. Benchmarks and tests: CHANGELOG [1.17.0]. The top-k heap the filing mentions is not
> done: with the walk the sort is over about n rows.

# Reading the newest rows of a key reads every row of that key — OPEN

**Discovered:** agnostic, 2026-11-05 audit, measured 2026-11-06. **Severity:** Medium.
**Affects:** patra 1.16.6, a `WHERE`, `ORDER BY` and `LIMIT` on one table. **Status:** 🔴 OPEN.

agnostic's crew listing is `SELECT … WHERE scope = ? ORDER BY submitted DESC, crew_id DESC LIMIT n`.
One index per table goes on `scope`, so nothing can reach the newest rows without reading them all.
At 10,000 rows in one scope, on x86_64, each under the store lock that every other reader waits on:

| Query | Time |
|---|---:|
| `SELECT submitted … WHERE scope = ?` (one INT column) | 29 ms |
| Three columns | 39 ms |
| `… ORDER BY … LIMIT 51`, ten columns with one TEXT | 55 ms |
| All ten columns, every row | 64 ms |

`_sort_result_multi` sorts the whole result before `LIMIT` cuts it, and the base scan alone is 2.9 µs
a row. So one page costs the same at any `limit`, and it grows with the history of the scope. A
listing every 300 ms took another reader's p99 from 0.45 to 80 ms, and agnostic has done what a
consumer can (0.2.3: 82 to 55 ms a request).

**Ask, either of:**

- a second index on a table, so `submitted` can be walked newest-first and stop at `LIMIT`, with
  the `scope` filter applied as it goes;
- or an index on a composite key (`scope`, `submitted`), which serves the same query with one index.

A top-k heap for `ORDER BY … LIMIT` would save the sort (about 25 ms here) and not the scan, so it
is worth having and does not close this.
