# 007 — What patra keeps, and why none of it is `alloc()`'s

> v1.17.6. *What can't I derive from the code alone?* That a program may take
> back every byte `alloc()` ever gave, patra's too, and that no test which never
> does so can notice a block kept there.

## The heap that is not patra's

`alloc()` hands out the program's bump heap. `alloc_reset()` gives all of it to
the program again, and the reset of an allocation scope (`alloc_push` …
`alloc_pop`) does the same for what was taken while the scope was open. A pointer
the *caller* got before the reset is the caller's to drop. A pointer patra keeps in
a global is patra's, and until 1.17.6 patra had fourteen of them there:

| Kept | Filled by | After a reset |
|---|---|---|
| `_patra_mtx`, `_pt_alloc_mtx`, `_pc_mtx` | `patra_init` | the program's bytes read as a lock somebody holds; the next statement never returned |
| `_pt_zero_page` | `patra_init` | the program's bytes went into the database, as the page of zeros a file grows by |
| `_pt_spare_free`, `_pt_spare_scratch`, `_bt_spare` | `patra_init` | a statement short of memory wrote free-list and index pages into the program's data |
| `_pc_reg_fd`, `_pc_reg_id`, `_pc_reg_gen`, `_pc_reg_path` | the first `patra_open`, cache on or off | a handle's entry was gone, and an open wrote four words wherever the program's read as a free one |
| `_pc_keys`, `_pc_owns`, `_pc_bufs` and 1,024 pages | the first `patra_cache_enable(1)` | a page copied to or from wherever the program's bytes pointed: a crash |

`patra_init` called again put none of it right: each was filled once, behind a test
of itself, but for two of the mutexes, which it made anew whoever held them.

## Where it is now

Nothing is rebuilt after a reset, because nothing patra keeps is on that heap:

- **The mutexes are words of patra's own data** (`_patra_mtx_cell` and the other
  two). The names are set by `patra_init`, always to the same cells, so a second
  call cannot put a free lock in the place of one another thread holds. A cell of
  0 is a free lock on every target. A fork child's `patra_init` frees them
  (`_patra_locks_init`): a lock a thread of the parent held at the fork has nobody
  in the child to give it back.
- **The pages, the registry and the pool are three blocks of the freelist's**, taken
  by `_pt_keep` (`src/file.cyr`) and never given back. The freelist maps its own
  memory, which neither kind of reset touches, on agnos either. `patra_init` takes
  the first, before the program has threads that call patra. The other two are taken
  with `_pc_mtx` held: two threads can be in their first `patra_open` at once, and
  until 1.17.6 each built a registry, the later in the place of the earlier, whose
  handle then went without the page cache.
- **The rest was there already**: the WAL slots, handles, prepared statements,
  result sets, and each thread's parse scratch and page slab, by `_pt_alloc`.

`_pt_keep` is `fl_alloc`, not `_pt_alloc`: `_pc_mtx`, held for two of the three, must
not nest with `_pt_alloc_mtx`, and an armed allocation seam
([note 004](004-test-fault-seams.md)) means a statement's allocations. It honours
`ALLOC_MAX`, as `alloc()` does, which is how a test refuses it one.

## Adding something patra keeps

**No `alloc()` in `src/`, and nothing that calls it**: `mutex_new`, `vec_new`,
`map_new`, `str_new` and most of the stdlib's constructors do. Kept for the
process: `_pt_keep`, or a word of data when a word will do; under a lock, if two
threads can come to it first. For a thread or a caller: `_pt_alloc`.
`patra keeps nothing on alloc()'s heap`, a row of `tests/tcyr/patra_reset.tcyr`,
runs most of patra and fails on the first byte.

That file is where a new kept block gets its own row. Its rows run in a process
each, because the first call in a process is what fills a global, and a program
must be free to reset the heap under the test.

## `patra_init` after a reset

Not needed, and harmless. A program that calls it before each round of work goes on
with the calling thread's scratch: on Linux `thread_local_init` would install a new
TLS block at every call and lose the old one with what its slots named, about
46 KB, so `patra_init` marks the block it has set up (`TLS_MINE`,
[note 001](001-thread-local-scratch.md)) and keeps it. It can look only while no
thread has been started (`_threads_active`): after that the caller may be a thread
with no block, where a read faults, and `patra_init` installs one as it always did.

It does what it always did to the page cache, too: it leaves it off.

## What a reset leaves the caller to do

- **Close a handle before losing it.** A handle is not in the heap that was reset,
  so it stays good, transaction and all, if the program still has the pointer. If
  the pointer was in that heap, nothing can close the database: its descriptor
  stays open until the process ends, and a transaction left open on it keeps the
  file's exclusive lock, so the next statement on another handle waits for good.
- **Bind text again.** `patra_bind_text` stores the pointer it is given, and reads it
  when the statement runs.
