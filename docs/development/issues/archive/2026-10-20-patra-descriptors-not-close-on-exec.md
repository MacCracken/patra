> **ARCHIVED 2026-12-07 — RESOLVED in patra 1.17.0** (cyrius 6.7.18). Fixed as suggested: every
> open patra makes passes `_pt_cloexec()` (`src/file.cyr`), shaped like `_wal_open_nb()` — the
> stdlib's `O_CLOEXEC` on Linux (both arches) and macOS, 0 on Windows (handles are not inherited
> unless asked) and agnos (no such open bit). That is the database create and open, the WAL's create
> and both of its read-only probes, the directory open of `_pt_sync_dir`, and `jsonl_open` (whose
> descriptor goes to the caller; nothing patra does needs it inherited either).
> `test_descriptors_close_on_exec` (11 assertions, Linux): `FD_CLOEXEC` on a created and an opened
> database, the transaction's WAL and a JSONL file, and a child that execs `/bin/sh` holds neither
> the database nor the WAL — with the premise checked that the probe sees a descriptor that *is*
> inherited. Mutation-verified: `_pt_cloexec` returning 0 fails 5 rows. The agnos, Windows and both
> macOS cross-builds compile.

# patra's file descriptors are not close-on-exec: a child process inherits the database open read-write — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-10-20, from sit 1.12.2. Measured on patra 1.16.5 (the cyrius 6.7.15 fold). Read unchanged in the 1.16.6 source (`efa2e34`).
**Severity:** Low. Nothing patra does goes wrong. But any program the consumer starts holds the database, and its WAL while one exists, open read-write for as long as it runs. A child that lives longer than the parent keeps the file's locks and its inode in use.

## Summary

None of patra's opens passes `O_CLOEXEC`:

| file | site | flags |
|---|---|---|
| database, existing | `src/file.cyr:406` (`_pt_file_open`) | `O_RDWR \| O_NOFOLLOW` |
| database, new | `src/file.cyr:381` | `O_RDWR \| O_CREAT \| O_EXCL \| O_NOFOLLOW` |
| WAL | `src/wal.cyr:269` | `O_RDWR \| O_CREAT \| O_TRUNC \| O_NOFOLLOW \| _wal_open_nb()` |
| WAL, read | `src/wal.cyr:687`, `:727` | `O_RDONLY \| O_NOFOLLOW \| _wal_open_nb()` |
| directory (sync) | `src/file.cyr:445` | `O_RDONLY \| O_DIRECTORY` |

`O_CLOEXEC` appears nowhere in `src/`.

Measured with sit 1.12.2, which opens its object store through `patra_open` and then runs `owl` (`sit owl-file`) and `ssh` (`sit fetch` over ssh) through `exec_vec`. A stand-in for each that lists its own `/proc/$$/fd` shows the same entry:

```
4 …/.sit/objects.patra flags: 0500002
```

That is `O_RDWR | O_LARGEFILE | O_NOFOLLOW` (octal 0500002), with no `O_CLOEXEC` (02000000). sit's own lock file, which sit opens with `O_CLOEXEC`, is absent from the same listings.

## How sit meets it

sit runs `ssh` for its ssh transport, and `owl` for `sit owl-file`. sit's ADR 0008 puts its ssh transport behind a process boundary, and the process on the other side of it receives the object store writable. sit made its own store lock close-on-exec (sit architecture note 008) so that no child outlives sit holding it, but sit cannot reach patra's descriptors without reading `DB_FD` out of the handle.

## Suggested fix

Add `O_CLOEXEC` to each open above, through a per-target helper shaped like `_wal_open_nb()`, since the flag's value differs between targets and agnos's stdlib may not name it. Descriptors are not shared across `exec` by any patra path, so nothing patra does depends on inheriting them.

## Acceptance

- After `patra_open`, and after a `patra_begin` has created the WAL, a child started with `exec_vec` has neither the database nor the WAL among its descriptors.
- `/proc/self/fdinfo/<fd>` for each of patra's descriptors shows the close-on-exec bit (Linux), and the agnos and Windows builds still compile.
