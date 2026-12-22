> **ARCHIVED 2026-12-21 — RESOLVED in patra 1.17.4** (cyrius 6.8.0). The suggested fix, as filed: a thread calls
> `patra_thread_release()` last, before it ends. It gives back every buffer in the thread's page slab, the slab's
> array, the token array and the parse record, and clears the slots, so a later statement on that thread sets them up
> again. It always answers `PATRA_OK`, does nothing on a thread that has nothing, and leaves handles, prepared
> statements, result sets and an open transaction usable. cyrius 6.8.0 still runs nothing at a thread's end, so it
> cannot happen unasked, and a thread that does not call it keeps what it kept.
>
> The slab's array comes from `_pt_alloc` now, for every thread: the 256 B a thread left on the bump heap, which
> nothing could free, are a freelist block.
>
> The repro on 1.17.4 and cyrius 6.8.0, as filed and with the release called at the end of each thread:
>
> | round | as filed: blocks / bump B / resident KiB | with the release |
> |---|---|---|
> | 100 threads that never call patra | 0 / 0 / 0 | 0 / 0 / 0 |
> | 100 threads, one `INSERT` each | 610 / 0 / 3,744 | 0 / 0 / 8 |
> | 1 thread, 100 `INSERT`s | 8 / 0 / 52 | 0 / 0 / 0 |
> | 100 more threads, one `INSERT` each | 613 / 0 / 3,764 | 0 / 0 / 0 |
>
> **Acceptance:** all three. `test_thread_release_keeps_nothing` counts live blocks in poison mode and bytes on the bump
> heap, and `test_thread_release_then_anything` runs every kind of call after a release, inside a transaction too, with
> no write to memory given back. Seven mutants of the change turn them red.

# A thread that runs one statement keeps its page slab and SQL scratch after it exits — OPEN

**Status:** 🟡 **OPEN.**
**Filed:** 2026-12-21, from agnostic 0.4.6 (prepared that day, not yet tagged). Measured on patra 1.17.3 (`8b02436`) and
1.16.6 (`efa2e34`), each from `dist/patra.cyr` at its tag, on cyrius 6.7.24, x86_64 Linux. Repro:
[`repros/2026-12-21-thread-keeps-slab-and-scratch-after-exit.cyr`](../repros/2026-12-21-thread-keeps-slab-and-scratch-after-exit.cyr).
**Severity:** Medium for a server that starts threads as it goes. Each thread that ever calls patra keeps about 37 KiB of
resident memory for the life of the process (28 KiB with 1.16.6), and nothing can give it back. A program with a fixed pool
of threads pays it once per thread and is not affected.

## Summary

patra keeps three things per thread, in `thread_local` slots: the page slab (`src/file.cyr`, `_pg_slab_init`: a stack array
of `PG_SLAB_MAX` = 32 words, `alloc`ed, and up to 32 freed 4 KB page buffers), and the SQL parse scratch (`src/sql.cyr`,
`_sql_ensure`: `MAX_TOKENS` × `TOK_SZ` = 3,072 B of tokens and a `PR_SZ` = 4,096 B parse record, both `_pt_alloc`ed). All
three are set up on a thread's first statement and are never released. cyrius's `thread_local` runs nothing when a thread
exits, and patra has no call a thread can make before it does, so when the thread ends its slots go and the memory stays
allocated, unreachable.

The repro runs threads one after another, each `thread_create`d, joined, and gone. Live freelist blocks are counted exactly
in the freelist's poison mode:

| round | patra 1.17.3: blocks / bump B / resident KiB | patra 1.16.6: blocks / bump B / resident KiB |
|---|---|---|
| 100 threads that never call patra | 0 / 0 / 0 | 0 / 0 / 0 |
| 100 threads, one `INSERT` each | 510 / 25,600 / 3,704 | 402 / 25,600 / 2,844 |
| 1 thread, 100 `INSERT`s | 7 / 256 / 52 | 5 / 256 / 36 |
| 100 more threads, one `INSERT` each | 513 / 25,600 / 3,732 | 403 / 25,600 / 2,852 |

Two runs of each gave the same figures. So a thread that calls patra once and exits keeps:

- **256 B on the bump heap:** the slab's stack array, `alloc(PG_SLAB_MAX * 8)`, which nothing can free;
- **about 5 freelist blocks under 1.17.3, 4 under 1.16.6:** the token array and the parse record, and the page buffers its
  slab held when the statement ended, about 3 under 1.17.3 and 2 under 1.16.6;
- **about 37 KiB resident under 1.17.3, 28 KiB under 1.16.6.**

Threads that never call patra keep nothing, so all of it is patra's. The same statements on one thread keep it once, which is
why a fixed pool is unaffected. The growth is linear: the second hundred threads cost what the first did.

## How agnostic meets it

agnostic runs each crew's tasks on threads it starts per crew. When a task's tool call wrote its journal entry to patra from
the task's own thread, every crew kept about 18 KB for the life of the server: 21.7 KB a crew against 3.5 KB once the writes
went through one long-lived writer thread instead (agnostic's ADR 0040). agnostic now hands every such write to that one
thread and waits for it, a context switch on every tool call, to keep patra off short-lived threads. Its request workers are
a fixed pool, so they pay once.

It may also be part of agnostic's other filing,
[`2026-12-21-agnostic-resident-growth-varies-under-1.17.3.md`](2026-12-21-agnostic-resident-growth-varies-under-1.17.3.md):
the table above shows 1.17.3 holding one more page a thread than 1.16.6 after one statement.

## Suggested fix

An explicit release a thread calls before it exits, as cyrius gives patra no hook to run at a thread's end. Something like
`patra_thread_release()`:

- hands each buffer in the calling thread's slab back (`_pt_free`) and frees the stack array, which means taking that array
  from `_pt_alloc` rather than `alloc`;
- frees the token array and the parse record;
- clears the thread's slots, so a later statement on the same thread sets them up again rather than reading freed memory.

Calling it with nothing set up does nothing. A consumer that does not call it keeps today's behaviour. A thread-exit hook in
cyrius's `thread_local` would let patra do this unasked; that would be a cyrius request, and is not filed.

## Acceptance

- The repro's short-lived threads, each calling the release before it returns, keep 0 freelist blocks and 0 bump bytes, and
  the resident set stops growing with the thread count.
- A thread that calls the release and then runs another statement works, and a second release is harmless.
- A patra test holds a thread's retained blocks to 0 after the release, with the freelist's poison-mode count, as the repro
  does.
