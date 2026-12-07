> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). A new database is created
> **0600**. A WAL is created 0600 and then, on Linux, given exactly its database's permission bits
> (`_pt_match_mode`, `fstat` + `fchmod`, before a byte is written): it holds the database's pages, so
> it is readable by exactly who can read the database — a 0600 database gets a 0600 WAL, and a
> database shared through its group (0660) keeps a WAL its group can recover. Elsewhere, and if
> either call fails, the WAL stays 0600. `patra_open` never changes the mode of a file it did not
> create, so a database made before 1.17.0 keeps 0644 (and its WALs follow it) until its owner
> chmods it. `jsonl_open` keeps 0644: a JSONL file is an export the caller names.
> `test_files_created_owner_only` (9 assertions, Linux). Mutation-verified: the create back at 0644
> fails 2 rows, the mode match removed fails 2.

# Database and WAL files are created 0644 — OPEN

**Discovered:** 2026-11-05, by agnostic's 0.2.2 audit. **Severity:** Low.
**Affects:** patra 1.16.6, the database create and the WAL open (both mode 420). **Status:** 🔴 OPEN.

A store holds what its application put there, in agnostic's case Argon2 hashes and crew output, so a
default readable by every user on the host is the wrong way round. A WAL holds page images.

**Ask:** create both 0600, or take a mode. **agnostic meanwhile** sets its files to 0600 at mount. It
uses no transaction, so no WAL exists today, and a future one would be 0644 until this ships.
