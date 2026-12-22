# Security Policy

## Reporting

Report vulnerabilities to **robert.maccracken@gmail.com**. Include reproduction
steps and the Patra version from `VERSION`. Expect an initial response within
one week. Coordinated disclosure is appreciated — do not open a public GitHub
issue with exploit details.

## Threat model

Patra is an embedded, single-process database engine. A realistic attacker
is assumed able to:

- submit arbitrary SQL through the hosting application (libro, vidya,
  daimon, agnoshi, mela, hoosh, sit),
- hand-craft a `.patra` file or `.wal` file placed at the path Patra will
  open, and/or
- race Patra on the local filesystem (planting symlinks, swapping files).

Patra *does not* defend against:

- an attacker with arbitrary code execution in the host process (trivially
  owns the whole address space),
- remote network attacks (Patra has no networking),
- side channels (timing, cache), and
- an attacker who can read the `.patra` file — the database is unencrypted
  at rest and contains everything needed to forge a valid WAL. Encryption
  is the consumer's responsibility if that threat matters (see
  [sigil](https://github.com/MacCracken/sigil) for a crypto primitive).

## Attack surfaces & mitigations

| Surface | Mitigation |
|---|---|
| **SQL tokenizer / parser** | Iterative parsers (no recursion); `WH_MAX=32` condition cap; `MAX_COLS=32` value-count cap on INSERT; `MAX_SET_ITEMS=15` on `UPDATE … SET` (the parse region's true capacity — `MAX_COLS` would still overrun it); strict byte-range validation in `_classify_ident`. Since v1.13.6 the tokenizer **reports** rather than silently truncating: hitting `MAX_TOKENS`, an unterminated string literal, a dangling `AND`/`OR`, and an out-of-range integer literal all return `PATRA_ERR_SYNTAX`. Each of those previously turned a truncated statement into a *valid-looking narrower* one — most dangerously an `UPDATE` that kept its SET list and lost its `WHERE`. Since v1.17.1 a statement must also *end* where its last clause does: what followed was dropped, so `DELETE FROM t WEHRE id = 2` emptied the table and a second statement in the string was ignored. A prepared statement is refused past 32 placeholders, the room its handle has (34 could be parsed, and binding the last two wrote past it). |
| **Row / column geometry** | `tbl_create` rejects a schema whose row cannot fit a data page (v1.13.2 — `MAX_COLS` caps the column *count*, but 16 STR columns is a legal count and an impossible 4096-byte row that overflowed the page buffer on first insert). `UPDATE SET` and `INSERT` type-check values against their column and reject an over-long `STR` rather than truncating it. WHERE conditions are type-checked once per statement (v1.13.8). |
| **`.patra` file format** | `patra_hdr_verify` checks magic, version (1, or since v1.17.0 2 — a file in which a table has a named index, which earlier versions refuse), page count ≥ 1, table count ≤ 63, free-list head within bounds, and each directory entry's column count, root and schema page. It runs at `patra_open` (since v1.16.2 under its lock, after WAL recovery) and, since v1.16.2, on every statement's re-read of the header, after WAL recovery — until then a header written after the open (by another process, or corruption) was trusted, and `DROP TABLE` walked a bad table count past the header page. A directory or FIFO at the WAL path is refused as no WAL (a FIFO used to hang `patra_open` under `LOCK_EX`). `page_read_checked` rejects `num ≤ 0` or `num ≥ HDR_PGCOUNT`. `page_offset` clamps to `num ≤ 2^50` to defeat multiply overflow. Since v1.17.1 a table's pages are read only through one walk (`_dp_step`, [architecture note 006](docs/architecture/006-data-page-chains.md)) that checks each belongs to the table and ends on a cycle, and a free-list link out of range ends the list instead of reaching the header, which then failed verification for good. A BYTES / TEXT chain is walked through `page_read_checked` with its marker, each page's length and its hop count checked, and since v1.16.5 its pages must add up to the row's length exactly; a malformed chain reads as `PATRA_ERR_PAGE` (from v1.12.8 to v1.16.4 it read as an empty value, and a chain looping back as the wrong bytes, both `PATRA_OK`). A row's ref longer than every page of the file is never allocated for (v1.14.0; since v1.17.5 the pages the file has, not the count in its own header, which let 24 KB claim 2 GB), and a chain that comes back on itself is malformed even when its pages add up; since v1.16.5 its length reads -1 and the read `PATRA_ERR_PAGE` (it read as an empty value, `PATRA_OK`), and since v1.16.6 so does a ref with a negative length (its getters answered the stored value), which `patra_insert_row` now refuses to write and `patra_bind_text` to bind (`PATRA_ERR_PARAM`, nothing stored). Since v1.17.5 a `STR` slot or a name with no NUL ends where its slot does; `LIKE`, `<`, `>` and `ORDER BY` read on past it, out of the page buffer from a slot at its end. |
| **`.wal` file (WAL format v4)** | 32-byte header: magic `"PTWA"` + version 4 + two 8-byte salts drawn from the OS CSPRNG via `random_bytes` (time+counter fallback, which every macOS build took until v1.15.0 — see CHANGELOG) + the **owning database's `HDR_DBID`**. Each record carries a djb2-derived hash seeded with both salts. Bare / mis-versioned / mis-checksummed WALs are refused; the file is left on disk for operator inspection. **v1.13.8 added the database binding**: the salts only ever authenticated a WAL against *its own header*, so an orphaned `.wal` was replayed into whatever file later took that path — a fresh database that should hold 1 row came back holding 30 from a *different* database's abandoned transaction. Recovery now refuses a v4 WAL whose id does not match. v2/v3 WALs predate the id and cannot be bound, so they replay **best-effort**, requiring every record to name a page this database actually has. |
| **WAL ordering** | Before-images are `fdatasync`ed before the pages they protect are modified, and `page_write` refuses to touch a page whose before-image is not durable (v1.13.4 — previously the log was not write-ahead at all). The header page is WAL-logged via a sentinel record, so a rollback restores it rather than leaving `TBL_NROWS` stale. Recovery runs under a non-blocking `LOCK_EX`, so opening a database cannot destroy another process's in-flight transaction. Since v1.16.0 it also runs before every locked statement and every `BEGIN`, under that statement's `LOCK_EX` (a reader that finds a WAL converts its shared lock), so a process that dies mid-transaction is recovered before anyone reads its pages or writes past them — not only at the next `patra_open`. |
| **Transactions** | `BEGIN` holds its exclusive `flock` for the whole span (v1.13.3). Previously `DB_TX` was consulted only by begin/commit/rollback, so the first statement inside a transaction released the lock outright — another process could then commit into the same file mid-transaction, and a later rollback would write before-images over its committed pages. Since v1.16.2 a statement that fails after writing marks its transaction, and COMMIT rolls it back; and two transactions on two databases, on two threads, no longer share the writer's working state (they destroyed each other's indexes before — [ADR-0005](docs/adr/0005-writer-state-per-call-or-thread.md)). |
| **B-tree traversal** | Since v1.17.1 every node is read through `_bt_load`: the page number in range, the page a B-tree node, its key count 0 to 63, and its owner the tree it was reached in ([ADR-0007](docs/adr/0007-data-page-owner.md)); a lookup that meets anything else scans the table, and a write fails. Before, the count was clamped from above at ten sites and from below at none — a negative one was written through, a crash or a heap write — and a child pointer naming another table's data page had `DROP TABLE` free it. `BT_MAX_DEPTH = 10` caps recursion and `BT_MAX_NODES` the nodes one walk visits, the mutating walks included; `btree_free_all` frees a node before its children, so a cyclic tree ends and no page is freed twice. Row refs are resolved through `page_read_checked` + `_bt_row_ptr`, which validates the slot against a clamped `DP_NROWS`; before v1.13.5 a crafted ref reached ~16 MB past the page buffer and its bytes were copied into the caller's result set. |
| **File permissions and inherited descriptors** | Since v1.17.0 a new database is created `0600` (it was `0644`, readable by every user on the host), and a WAL is created `0600` and then given exactly its database's permission bits on Linux (`fstat` + `fchmod` before a byte is written), `0600` elsewhere — page images are readable by exactly who can read the database. `patra_open` never changes the mode of a file it did not create: a database made before v1.17.0 keeps `0644` until its owner changes it. Every descriptor patra opens is close-on-exec (`O_CLOEXEC` on Linux and macOS; Windows handles are not inherited, agnos has no such bit), so a program the host `exec`s does not hold the database or its WAL open read-write — sit's `ssh` transport and `owl` did, before. |
| **Symlink / TOCTOU** | `O_NOFOLLOW` on `_pt_file_open`, `_pt_file_create`, `jsonl_open`, and (since v1.14.0) the WAL's `wal_start` / `wal_recover`. A symlinked target fails with `ELOOP` on Linux and macOS, and on Windows since cyrius 6.6.9, which gave `O_NOFOLLOW` and `O_EXCL` their POSIX meaning on PE (before it a planted link redirected the open, and `_pt_file_create`'s `O_EXCL` create over a *dangling* link created the link's target). |
| **Failed page writes** | Since v1.17.0 no write statement reports success over a `page_write` that failed (EIO, a full disk, a refused before-image): `tbl_insert` discarded all three of its results, so a lost row was reported stored, and about twenty other callers discarded theirs. Inside a transaction the failure marks it and COMMIT rolls back. Where a failed write left damage it is fixed: a new page is written before anything points at it, and a TEXT / BYTES chain or a data page is freed only after the write that stops naming it — before, a failed write could leave rows naming free-list nodes, a B-tree leaf truncated, or a table's rows in a layout its schema did not describe. A before-image whose read **fails** is refused rather than logged as zeros (a rollback or recovery wrote zeros over the live page, the header included). Swept by `test_statements_report_failed_writes` ([architecture note 005](docs/architecture/005-failed-statement-free-list.md)). |
| **Commit durability** | `wal_commit` issues `fdatasync` on the DB fd before unlinking the WAL, so the WAL only disappears once committed pages are on disk. Since v1.17.1 a WAL that cannot be unlinked is emptied, and the commit fails if it cannot be: one left behind was replayed, undoing a commit that had answered `PATRA_OK`. A WAL that is present but cannot be opened fails the statement rather than reading as none. Since v1.16.2 a failed sync is not ignored: `wal_commit` keeps the WAL, and `patra_commit` rolls the transaction back from it and returns `PATRA_ERR_IO` (before, it unlinked the WAL and reported the commit). A transaction with a write `wal_log_page` could not log (so `page_write` refused it) is likewise rolled back at COMMIT, not committed in part. A failed sync is likewise an error from an autocommit statement, `patra_flush`, `patra_set_sync_mode`, `patra_close` and `jsonl_append`, and a rollback or recovery whose restore cannot be synced keeps its WAL. |
| **Memory exhaustion** | Since v1.16.2 every allocation a statement makes is checked: a refusal fails the statement (`PATRA_ERR_IO` / `PATRA_ERR_FULL`) or the query (`0`) and leaves the file whole — no page it wrote stays on the free list, a B-tree split takes its pages before its first write, and giving a page back cannot itself be refused (reserved pages). A query never answers part-way (it returned rows unsorted, or a TEXT / BYTES value empty). Swept by `test_statements_survive_refused_allocations` over every allocation of every statement ([architecture note 005](docs/architecture/005-failed-statement-free-list.md)). Outside a transaction a multi-row statement refused part-way keeps the rows it reached. |
| **JSONL output** | `_json_escape` covers every control byte 0x00–0x1F (named shortcuts for `\b \t \n \f \r`; `\u00XX` for the rest). `jsonl_get_int` rejects i64-overflowing inputs and returns 0 (2^63 itself since v1.17.1). Since v1.17.1 `jsonl_get_*` match a key only where a key stands, in the line's own object: a *value* equal to the key used to match, so text a user supplied could choose which field was read. |

## Supported deployments

| Scenario | Support |
|---|---|
| Single process, local filesystem (ext4 / xfs / btrfs / zfs) | Supported |
| Multiple processes on the same host, cooperating via `flock` | Supported (advisory locking model). Since v1.16.0 a process that dies mid-transaction while others hold the database open is recovered before their next statement; until then it was recovered only at the next `patra_open`, and the survivors could read its uncommitted rows, make them permanent with a `BEGIN`, or lose an autocommit write to a later replay (`docs/development/issues/archive/2026-09-23-wal-recovery-runs-only-at-open.md`). |
| A `.patra` file on **NFS** | **Not supported.** Linux has emulated `flock` over NFS since 2.6.12 via lockd, but lockd flakiness is well-documented and silent lock loss is a real failure mode. If a consumer points Patra at an NFS share, expect data corruption. Use a local-FS sidecar and replicate at the application layer. |
| `fork(2)` while holding an open `patra_open` handle | **Not supported.** File descriptors are inherited; the child holds a reference to the lock. Releasing in the parent may still hold in the child, and dual-writer races become possible. If you must fork, `patra_close` before `fork` or `close(db_fd)` in the child immediately after fork. |
| Concurrent unrelated writers that do not use `flock` | **Not supported.** Patra's locks are advisory; any process that skips them can race with Patra. |
| Targets other than Linux x86_64 | Since v1.15.0 every kernel touch goes through a cyrius stdlib wrapper and every `open(2)` flag is an `O_*` symbol (CI-gated), so syscall numbers and flag values are per-target rather than x86_64 Linux. **Linux aarch64**: the full suite passes under `qemu-aarch64`, checked by hand, not in CI. **macOS**: cross-built; the suite ran on macOS hardware at v1.16.4 (one test-fixture row failing) and at v1.16.5 (every row passing). **agnos**: cross-built, never run. **Windows**: cross-built; the suite ran on Windows hardware at v1.16.3 (built by cyrius 6.7.12) and at v1.16.4 (built by the cyrius 6.7.14 release tree, every row passing). **Treat Windows as single-writer**: since cyrius 6.6.9 writes are flushed (`FlushFileBuffers`) and `O_NOFOLLOW` is enforced. Built by a cyrius before 6.7.12 `flock` is absent, so there is no cross-process locking and WAL recovery never runs — a transaction interrupted by a crash stays partly applied. Built by 6.7.12 or later `xflock` is `LockFileEx` and recovery runs (a contended open is read correctly since v1.16.3), but built by 6.7.12 alone a writer waiting on another handle can run in the middle of a transaction and lose its rows (a cyrius `_xflock_win` defect, measured on Windows 11, fixed in cyrius 6.7.13). Since v1.17.0 the pin is cyrius 6.7.18, which has both fixes. **On agnos, contended locks hold across processes only from agnos 1.57.7**, which made `flock`#59 wait (patra's v1.15.0 filing, resolved there); on an older agnos a contended lock returns -1 and patra proceeds without it. Details: `docs/development/roadmap.md` *Platforms*. |

## Known limitations

- **Unencrypted at rest.** Patra makes no attempt to encrypt `.patra` files.
  Consumers that need encryption should layer it (e.g., full-disk encryption
  or a filesystem-level crypto layer).
- **No audit log of who accessed what.** Tracing via `sakshi` captures
  structured events but not authentication context.
- **WAL salts protect against integrity and cross-WAL replay, not against
  a reader.** An attacker with read access to a running Patra DB can
  exfiltrate the full database; salts only prevent forgery by blind
  attackers.
- **An embedded NUL in a STR value** is refused by the database (v1.17.1), and
  silently truncated by the strlen-based `jsonl_append_obj` path. Use `jsonl_append_obj_lens` (added in 1.5.3)
  with explicit lengths if your data may contain NUL bytes.
- **A v2/v3 WAL cannot be bound to its database.** Those formats predate
  `HDR_DBID`, so recovery falls back to a page-existence sanity check rather
  than proof of ownership. A foreign WAL from a similarly-shaped database could
  still pass it. Refusing them outright was considered and rejected: it would
  drop undo for a database that genuinely crashed under an older binary,
  leaving its half-written pages in place. Databases created or opened by
  v1.13.8+ write v4 and are fully bound.
- **A failed write outside a transaction is reported, not undone.** Autocommit
  has no journal: a multi-page statement whose page write fails part-way keeps
  what it wrote, and an index can then disagree with its rows — the primary
  until `CREATE INDEX ON t (col)` rebuilds it, a named index until an `ALTER
  TABLE … ADD / DROP COLUMN` does (`CREATE INDEX name` on a live name is
  `PATRA_ERR_EXISTS`, and there is no `DROP INDEX`). The statement returns the error (v1.17.0); run writes that
  must be all-or-nothing inside `patra_begin` / `patra_commit`.
- **Cross-process page-cache coherence has no automated gate.** The multi-process
  invariants in the test suite are probed from a second open file description,
  which is exact for `flock` but does not exercise a second process's cache.

## Audit history

- **2026-04-21** — external CVE/bug-class review against SQLite /
  LMDB / LevelDB / MongoDB precedents. Full findings at
  [`docs/audit/2026-04-21/security-review.md`](docs/audit/2026-04-21/security-review.md).
  P0 (Patra 1.5.1) and P1 (Patra 1.5.2) and most P2 / P(-1) items
  (Patra 1.5.3) all landed; any deferred items are tracked in that
  document's §4 and in `CHANGELOG.md` "Known" sections.
- **2026-08-18** — full source audit of 1.13.1 across 16 dimensions, 26 defects:
  [`docs/audit/2026-08-18/security-review.md`](docs/audit/2026-08-18/security-review.md).
  Fixed in 1.13.2 – 1.13.8.
- **2026-12-11** — full source audit of 1.17.0, with failure, kill and damage
  sweeps: [`docs/audit/2026-12-11/security-review.md`](docs/audit/2026-12-11/security-review.md).
  Fixed in 1.17.1 but for the residual risks it lists.
