# Consumer Requests

Patra is **consumer-driven** — it has no speculative feature backlog. Work lands
when a consumer hits a concrete limit. This folder is where those requests live:
**one file per request**, each naming the consumer and the specific blocker it
removes. (Contrast [`../issues/`](../issues/), which tracks *upstream cyrius bugs*
surfaced during patra dev — a different thing from "a consumer wants patra to do
X".)

## Lifecycle

1. **Open** — a request file sits here while the work is unstarted or in flight.
2. **Shipped** — when the work lands, move the file to [`archive/`](archive/)
   with a `SHIPPED vX.Y.Z` header (mirrors [`../issues/archive/`](../issues/archive/)).
   The per-version detail also lands in [`../../../CHANGELOG.md`](../../../CHANGELOG.md);
   the phase-level summary in [`../completed-phases.md`](../completed-phases.md).
3. **Rejected / deferred** — keep the file with a dated rationale, or fold the
   decision into `completed-phases.md` § Investigated / rejected.

[`../roadmap.md`](../roadmap.md) is the thin **backlog index** across everything
open (these requests + any internal/toolchain items); it points here for detail.

## Naming

`YYYY-MM-DD-consumer-topic.md` (filing date + consumer + short topic), matching
the `issues/` convention.

## Open requests

- [`2026-12-25-yeo-cy-test-ordered-walk-starts-at-the-where-bound.md`](2026-12-25-yeo-cy-test-ordered-walk-starts-at-the-where-bound.md):
  an `ORDER BY … LIMIT` below a cursor reads the index from its end, not from the cursor.

Every shipped request is indexed in [`archive/`](archive/): sit's `DELETE` /
`UPDATE` by index and its transaction that synced per page (both v1.17.1), the
yeo-cy-test concurrent-readers P2 (v1.12.0) and insert-returning-id (v1.11.5),
sit's BYTES `OR IGNORE` (v1.12.6), the argonaut audit-value escaping P1
(v1.12.10), and sit's whole-table result-buffer report (v1.13.1).

**Partially-shipped work does not stay here.** When a request's blocker is gone and
part of what it asked for is not done, the request is archived and the rest goes
to [`../roadmap.md`](../roadmap.md) under Deferred, where an item without a live
consumer belongs; leaving it open would mis-state the consumer's position. (The
last such half, scan-path `LIMIT` sizing from sit's v1.13.1 request, shipped in
v1.17.1.)
