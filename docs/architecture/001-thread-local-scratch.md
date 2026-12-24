# 001 — Per-thread TLS scratch (the shared slot namespace)

> v1.12.0 "P2 concurrent readers". *What can't I derive from the code alone?*
> The TLS slot map is a single shared namespace split across modules, and the
> init contract differs by how a thread was born.

Cyrius has no language-level thread-local variables. Patra leans on the
stdlib `lib/thread_local.cyr` slot API — 128 i64 slots per thread, addressed
through the thread-pointer register (`%fs` on x86_64, `TPIDR_EL0` on
aarch64). `thread_local_get(slot)` / `thread_local_set(slot, val)`. Slots 0 to 15
are for programs that number their own; the other 112 are claimed, once in a
process, by whoever calls `thread_local_alloc()`.

## The canonical slot map

All patra modules draw from **one** namespace, which they share with every other
library in the program. patra claims 14 slots. This is the authoritative map:

> **Indices are no longer hardcoded (v1.12.12).** The slots are claimed at
> runtime by `_patra_tls_ensure` (`src/file.cyr`) via `thread_local_alloc()`,
> in the order below, behind a CAS gate so exactly one thread publishes them.
> The numbers here are therefore the *claim order*, not literals in the source.

| Claim order | Owner | Meaning |
|---|---|---|
| 0 | `src/sql.cyr` (`TLS_TOKS`) | SQL token array ptr |
| 1 | `src/sql.cyr` (`TLS_PR`) | parse-result buffer ptr (4096 B) |
| 2 | `src/sql.cyr` (`TLS_NTOKS`) | token count (`ntoks`) |
| 3 | `src/file.cyr` (`TLS_LEXERR`) | lexer/parser error flag (**v1.13.6**) |
| 4 | `src/file.cyr` (`TLS_SLAB_STACK`) | page-slab LIFO array ptr |
| 5 | `src/file.cyr` (`TLS_SLAB_TOP`) | page-slab top index |
| 6 | `src/btree.cyr` (`TLS_BTERR`) | the last B-tree mutation could not apply (**v1.16.2**) |
| 7 | `src/table.cyr` (`TLS_AFFECTED`) | rows matched by the last UPDATE / DELETE (**v1.16.2**) |
| 8 | `src/file.cyr` (`TLS_WFAIL`) | the running statement's first failed page write (**v1.17.0**) |
| 9 | `src/file.cyr` (`TLS_FREED`) | the page the running statement freed last (**v1.17.5**) |
| 10 | `src/file.cyr` (`TLS_GENOUT`) | the generation the running statement has yet to write (**v1.17.5**) |
| 11 | `src/file.cyr` (`TLS_HELD`) | block ptr: the free-list pages it has taken and not written (**v1.17.5**) |
| 12 | `src/file.cyr` (`TLS_STMTMTX`) | 1 while the thread's statement holds the statement mutex (**v1.17.5**) |
| 13 | `src/file.cyr` (`TLS_MINE`) | `_PT_TLS_MINE` in a block `patra_init` has set up (**v1.17.6**) |

Accessors: `_stoks()` / `_spr()` / `_sntoks()` read the first three,
`_set_sntoks()` writes the third; `_lexerr()` / `_set_lexerr()` the fourth
(lexer error 2 means the parse scratch could not be allocated, v1.16.2). The
slab uses the next two directly. `_bt_err_get` / `_bt_err_set`,
`_tbl_rows_affected_get` / `_set`, `_pt_wfail_get` / `_set`,
`_pt_freed_get` / `_set`, `_pt_genout_set` / `_pt_gen_out` and the `_held_*`
functions the next, one each; `_stmt_lock`, `_stmt_unlock` and `_stmt_flock`
(`src/lib.cyr`) the next; `patra_init` and `_patra_tls_kept` the last.
(A slot for the row `tbl_insert` stored last went at v1.17.1: the function that
stores the row now indexes it.)

**When there are too few left (v1.17.7).** `thread_local_alloc()` answers -1 then,
and slot -1 is a word like any other to `thread_local_get` / `_set`: the one before
the thread's block, which is another variable's, the stdlib's own, or not mapped.
(From cyrius 6.8.3 on they end the program for it, with exit code 70.) So
`patra_init` claims all of them first of all, and answers `PATRA_ERR_IO` when
`TLS_STMTMTX`, claim 12, is -1: they are claimed in order, so it is there only if the
rest are. `patra_open` refuses from then on, and a later `patra_init` finds the same,
for nothing gives a slot back. Claiming needs no block, so a refusal comes before
`thread_local_init()`, which on Linux would put a new block in the place of the
thread's own and lose what other libraries keep there.
`TLS_MINE`, claim 13, is the one patra does without. **A new slot is claimed before
`TLS_STMTMTX`**, or it is not covered. `tests/tcyr/patra_slots.tcyr` checks it.

**Why the writer's results are per-thread (v1.16.2).** They were process
globals, along with the B-tree insert's path, on the assumption that writers
are serialized by the statement mutex. A statement **inside a transaction does
not take that mutex** (`_stmt_lock`, `src/lib.cyr`), so two threads each in a
transaction on its own database ran writers concurrently and destroyed each
other's indexes. The insert's path and split reservation now live on
`btree_insert`'s stack (`BtSplitCtx`, `src/btree.cyr`), and these
results here. [ADR-0005](../adr/0005-writer-state-per-call-or-thread.md).

**Why `TLS_LEXERR` is per-thread and not a global.** v1.12.0 dropped the
statement mutex on the read path, so readers tokenize and parse concurrently. A
shared flag would let one thread's truncated statement poison another's parse.
It is declared in `src/file.cyr` rather than `src/sql.cyr` only because
`_patra_tls_ensure` — which claims every slot — lives there and `file.cyr` is
included first.

## Why per-thread at all

The parse scratch (token array + parse-result buffer) and the page slab
**used to be process-global**. That is the reason every statement op had to
hold the process-global `_patra_mtx` for its whole tokenize+parse+exec span —
two threads parsing at once would clobber a shared buffer. Making both
per-thread is precisely what lets concurrent readers run without the
statement mutex (writers still take it; readers don't — see
`_patra_query_exec`, `src/lib.cyr:1285`).

## The init contract (differs by thread origin)

- `patra_init` calls `thread_local_init()` for the **calling** (main or
  foreign) thread (`src/lib.cyr`), after it has claimed the slots (v1.17.7) and
  before `_sql_init`. Called again before any thread has been started, it keeps the
  block it set up (v1.17.6, [note 007](007-memory-kept-across-alloc-reset.md)): on
  Linux a new one would lose the old, with everything its slots name.
- Worker threads spawned via `lib/thread.cyr` receive their TLS block for
  free via `CLONE_SETTLS` — they **must NOT** call `thread_local_init`
  (doing so would re-install the register over an already-valid block).
- A **foreign** (non-cyrius-spawned) thread that will call patra must call
  `thread_local_init()` exactly once before its first patra call.

Buffers are allocated **lazily per thread on first use** — `_sql_ensure`
(`src/sql.cyr`) and `_pg_slab_init` (`src/file.cyr`) each key off a
zero slot meaning "not yet". A fresh thread's slots all read 0. Since
v1.16.2 a refusal of either is handled: `_sql_ensure` returns
`PATRA_ERR_IO` (the parse buffer is taken only after the token array, so a
set `TLS_PR` still means both exist), and `pg_free` hands a buffer to the
allocator when the thread has no slab stack.

## Nothing gives it back at a thread's end (v1.17.4)

The stdlib runs nothing when a thread exits, so when its TLS block goes the
buffers its slots named stay allocated with nothing pointing at them: about
37 KB for each thread that ran one statement (agnostic 0.4.6). A thread that
ends calls `patra_thread_release()` (`src/lib.cyr`) last. It frees the slab's
buffers, the slab's array, the token array, the parse buffer and the block of held
pages (v1.17.5), and zeroes the six slots, which puts the thread back where a fresh one starts: "not yet". Two
things follow for anything added here.

- **A new slot that names memory is freed there too**, and by `_pt_free`, so it
  comes from `_pt_alloc`. The slab's array was `alloc()`'d until v1.17.4, from
  the bump heap, which has no free.
- **No statement may keep a pointer into the scratch or the slab past its end**:
  the caller can release between any two calls, inside a transaction too. A
  prepared statement, a result set and a handle own their memory already.

It is the one public call that reads a slot without a handle, so it asks first
whether a `patra_init` has had its slots and its block (`_patra_tls_set`, v1.17.7).
Until one has, there may be no slot, or no block to read: that the slots are claimed
(`_patra_tls_ready`, which it asked until then) says nothing of the block. `test_thread_release_keeps_nothing` and
`test_thread_release_then_anything` (`tests/tcyr/patra.tcyr`) check all of it.

## Platform note

Corrected at v1.17.5. Threads are real, and slots per thread, on **Linux**, **macOS**
(both architectures since cyrius 6.6.19: a registry keyed by the thread) and
**Windows** (a TLS index); the suite's thread tests run on all three. **agnos** runs
one thread, and its slots are one process-global array. This note used to say that
macOS shared one array too and that threads were `clone`-only; that was so when it
was written.

The stdlib's `fdlopen` ordering caveat (call `thread_local_init` *after*
`fdlopen_init_full`, which clobbers `%fs` on x86_64) is **N/A for patra** —
patra never uses `fdlopen`.
