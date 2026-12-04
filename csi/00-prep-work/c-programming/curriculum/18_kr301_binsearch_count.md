# Exercise 18 (K&R 3-1): C Fundamentals, Binary Search Invariants, and CPU Pipeline Optimisation

Teaches the C23 and systems fundamentals behind [18_kr301_binsearch_count.c](file:///Users/bradleyyeo/Documents/learn/csapp3e-brad/csi/00-prep-work/c-programming/curriculum/18_kr301_binsearch_count.c), then explains why sanitised `-O0` and optimised `-O2` benchmarks behave so differently on modern CPUs.

---

# Part 1: C23 and Systems Fundamentals in This Exercise

## Feature-Test Macros Must Precede Every `#include`
- Defining `#define _POSIX_C_SOURCE 200809L` exposes POSIX extensions such as `clock_gettime()` and `CLOCK_MONOTONIC` under strict `-std=c23`.
- Place `#define _POSIX_C_SOURCE 200809L` **above the very first `#include`** (in [18_kr301_binsearch_count.c](file:///Users/bradleyyeo/Documents/learn/csapp3e-brad/csi/00-prep-work/c-programming/curriculum/18_kr301_binsearch_count.c), `#include <stddef.h>` sits on line 20 above line 21 — move `_POSIX_C_SOURCE` to the top so internal feature macros in `<features.h>` never lock out POSIX declarations on Linux/glibc).

## Scoped Constants (`enum`), `const`, `static`, and `nullptr`
- **`enum` constants:** `enum { BENCH_N = 1 << 22, ... };` defines compile-time `int` constants without preprocessor macro side effects.
- **`const int a[]`:** Promises the function only reads `a`, letting `-O2` treat array elements as immutable across calls and catching accidental writes at compile time.
- **`static` linkage:** Restricts helper visibility to this `.c` file so `-O2` can inline `binarySearch`, `binarySearch_one_test`, and `binarySearch_branchless` directly into `main()` and remove function-call overhead.
- **`nullptr` (C23 §6.4.1):** Has type `nullptr_t`, which converts only to pointers or `bool` and never silently converts to `int`.

## Signed vs Unsigned Arithmetic and Midpoint Overflow
- **Midpoint overflow bug:** Computing `(low + high) / 2` with `int` invokes signed integer overflow undefined behaviour when `low + high > INT_MAX`.
- **Safe subtraction form:** Computing `low + (high - low) / 2` stays within `[0, high]` whenever `0 <= low <= high`.
- **Signed/unsigned boundary (`int` vs `size_t`):**
  - `size_t` is unsigned 64-bit; subtracting `1` from `(size_t)0` wraps to `SIZE_MAX` (`0xFFFFFFFFFFFFFFFF`).
  - Always guard `if (n <= 0 || a == nullptr)` **before** writing `size_t high = (size_t)n - 1;`.
  - Do not mix `int low`/`high` with `size_t mid` inside the same loop (as in `binarySearch` line 55), because `-Wsign-conversion` rejects silent signed-to-unsigned promotions.
- **Pointer subtraction scaling:** In `binarySearch_branchless`, `(int)(base - a)` divides the byte distance automatically by `sizeof(int)` (`4` bytes) and yields the element index.

## Stack Limits vs Heap Allocation (`malloc` / `free`)
- A local array `int big[1 << 22]` needs `4,194,304 * 4 = 16 MiB` on the call stack, which exceeds the default `8 MiB` stack limit and crashes immediately with `SIGSEGV`.
- Calling `malloc((size_t)BENCH_N * sizeof(int))` allocates `16 MiB` on the heap, where capacity scales with virtual memory.
- Always check `big != nullptr && queries != nullptr` after `malloc` and release every allocation with `free()` before exit so sanitizers and Valgrind report zero leaks.

## Callback Signatures and Test Harness Reuse
- `verify_basic_cases(int (*fn)(int, int, const int *), const char *name)` accepts a function pointer so all three search algorithms must pass the exact same core and edge-case assertions.
- Because `binarySearch_one_test` takes an extra `size_t *comparisons_out` parameter, `one_test_adapter` wraps it to match the three-argument callback signature without duplicating test assertions.

---

# Part 2: Algorithm Invariants Across the Three Drills

## Drill 1 (`binarySearch`): Closed Interval `[low, high]`
- **Invariant:** If `x` exists in `a`, its index lies inside `[low, high]`.
- **Loop guard:** `while (low <= high)` ensures single-element intervals (`low == high`) are checked before returning `-1`.
- **Progress:** Excluding `mid` via `low = mid + 1` or `high = mid - 1` guarantees `[low, high]` shrinks strictly on every iteration (fixing the `low = 3, high = 4` infinite-loop trap).
- **Cost:** Executes up to two element comparisons (`a[mid] == x` and `a[mid] < x`) and two conditional branches per step.

## Drill 2 (`binarySearch_one_test`): Converging Loop (K&R 3-1)
- **Why defer equality:** In a tree of `4,194,304` elements, over half of all elements sit at the deepest level, so checking `a[mid] == x` early almost never terminates before the end.
- **Invariant:** `while (low < high)` narrows `[low, high]` using only `if (x <= a[mid]) high = mid; else low = mid + 1;`.
- **Single final check:** When `low == high`, the loop exits and tests `a[low] == x` once outside the loop.
- **Proof of `23.0 cmps/query`:** For $N = 2^{22}$, the loop executes $\log_2(2^{22}) = 22$ iterations (1 comparison each) plus `1` final check outside the loop, totaling **exactly 23 comparisons** per query regardless of hit or miss.
- **Out-parameter rule:** Write `*comparisons_out = cmps;` **before** `if (a[low] == x) return (int)low;` so both hit and miss paths return the recorded count.

## Drill 3 (`binarySearch_branchless`): Pointer Window `[base, base + len)`
- **Invariant:** `len` tracks remaining window length starting at `(size_t)n`; while `len > 1`, `mid = len / 2`, `base` advances by `mid` iff `base[mid] <= x`, and `len -= mid`.
- **Why odd lengths work safely:** When `len = 5` and `mid = 2`, the left range `[0, 3)` (containing `0, 1, 2`) and the right range `[2, 5)` (containing `2, 3, 4`) both have length `3 = 5 - 2`, so `len -= mid` never drops `base[mid]`.
- **No jump instruction:** Writing `base += (base[mid] <= x) ? mid : 0;` expresses a conditional value rather than two control-flow paths, allowing the compiler to eliminate the branch at `-O2`.

---

# Part 3: Understanding Your Benchmark Numbers (`Sanitizers -O0` vs `-O2`)

## Observed Results on `4,194,304` `int`s (`16.0 MiB`), `500,000` Random Queries

```text
Configuration                         baseline    one_test (K&R 3-1)   branchless (CMOV/CSEL)
---------------------------------------------------------------------------------------------
-O0 + ASan + UBSan + -g               225.36 ms   195.90 ms (1.15x)    226.54 ms (0.99x)
-O2 (optimised, no sanitizers)        123.58 ms    90.51 ms (1.37x)     59.41 ms (2.08x)
```

## Why `branchless` Scored `0.99x` Under `-O0` + Sanitizers
- **No `cmov`/`csel` emitted at `-O0`:** Without `-O2`, Clang translates `(base[mid] <= x) ? mid : 0` literally into a conditional branch instruction, so `branchless` is **not** branchless at `-O0`.
- **ASan shadow-memory checks on every load:** `-fsanitize=address` instruments every `a[mid]` and `base[mid]` read with shadow-memory bounds checks; `one_test` (`195.90 ms`, `1.15x`) wins at `-O0` mainly because doing 1 load/check per step instead of 2 cuts instrumentation work.
- **UBSan + un-inlined stack spills:** `-fsanitize=undefined` adds runtime pointer/overflow checks and `-O0` keeps variables on the stack instead of in registers, erasing the branchless advantage (`226.54 ms`).
- **Rule of thumb:** Always use sanitizers for **correctness** (`SIGSEGV`/UB detection) and `-O2` for **performance** benchmarking.

## Why `-O2` Unlocked `1.37x` (`one_test`) and `2.08x` (`branchless`)

### 1. Eliminating Pipeline Flushes from Unpredictable Branches
- `xorshift32` generates `500,000` uniform pseudo-random queries (`50%` hits on even values, `50%` misses on odd values).
- At each of the ~22 binary search steps, `x <= a[mid]` is an unpredictable 50/50 coin flip, so the CPU branch predictor guesses wrong roughly half the time (~10–11 mispredictions per query).
- Every mispredicted branch flushes ~15–20 stages of speculatively fetched instructions from the CPU pipeline.

```text
Branching (one_test at -O2: 181.0 ns/query):
  Compare x <= a[mid] --> Guess left? --> [ WRONG GUESS! ] --> Flush ~15-20 pipeline cycles!

Branchless (branchless at -O2: 118.8 ns/query):
  Compare base[mid] <= x --> Compute both addresses --> csel/cmov picks base (0 flushes!)
```

- Notice the measured gap between `one_test` (`181.0 ns/query`) and `branchless` (`118.8 ns/query`): saving `62.2 ns` across ~10 mispredictions equals roughly **~6 ns (~18 clock cycles) per mispredicted branch**, matching modern out-of-order CPU pipeline penalties (and Part 4 shows how `branchless` also removes data-dependent loop bounds).
- See Part 4 below for exact commands to inspect the generated `csel` / `cmov` instructions.

### 2. Why `one_test` (`1.37x`) Still Beat `baseline` (`123.58 ms` vs `90.51 ms`)
- `baseline` tests two branches per iteration (`a[mid] == x` and `a[mid] < x`), generating larger branch-predictor pressure and extra compare/jump instructions on every iteration, whereas `one_test` reduces each loop step to one comparison (`23.0 cmps/query`).

### 3. Why `branchless` Stops at `118.8 ns/query` (Memory Latency Wall)
- A `16.0 MiB` array overflows L1 data cache and per-core L2 cache, pushing the lower search steps into L3/system cache or DRAM (~40–200 cycles per cache miss).

```text
16.0 MiB Dataset vs Memory Hierarchy:
  Top ~10 search steps    --> fit inside L1/L2 cache (~1-4 ns)
  Bottom ~12 search steps --> jump across 16 MiB in L3/DRAM (~10-60 ns on cold misses)
```

- Because step $k+1$ depends on `base` updated in step $k$, cache/DRAM latency limits total speed once branch mispredictions are gone.
- Even there, `csel`/`cmov` helps out-of-order CPUs speculate on the two possible child cache lines (`base[mid/2]` and `base[mid + mid/2]`) without waiting on pipeline recovery.
- **Next optimisation step (Level 4):** Use `__builtin_prefetch()` or an **Eytzinger (BFS) layout** so the first ~10 tree levels pack into contiguous cache lines and trigger fewer DRAM misses.

## How the Benchmark Harness Measures Real Work
- **`CLOCK_MONOTONIC`:** Reads steady nanosecond hardware time unaffected by wall-clock adjustments.
- **`volatile int64_t sink`:** Consumes `baseline_checksum`; without a side-effecting consumer, `-O2` can prove the query results are unused and delete the entire `500,000`-iteration loop via dead-code elimination.

---

# Part 4: Inspecting the Generated Assembly for Each Drill

## Why Plain `-O2 -S` Hides the Three Function Names
- All three helpers are `static`, so `-O2` inlines them directly into `main()` and removes their separate labels.
- Add `-fno-inline` so Clang keeps each drill as a named symbol while still applying full `-O2` loop optimisation.
- When filtering assembly, stop at `.cfi_endproc` rather than `ret`, because early `return -1;` guards emit an earlier `ret` before the loop body.

## Method 1: Interleaved C Source and Assembly (`objdump -d -S`)
- Compiling with `-g` lets `objdump -d -S` print each C line right above the machine instructions it emitted.
- **macOS (Apple Silicon ARM64 — symbol names carry a leading `_`):**
  ```bash
  clang -std=c23 -O2 -fno-inline -g 18_kr301_binsearch_count.c -o /tmp/18_noinline && \
    objdump -d -S --disassemble-symbols=_binarySearch,_binarySearch_one_test,_binarySearch_branchless /tmp/18_noinline && \
    rm -f /tmp/18_noinline
  ```
- **WSL / Linux (x86-64 — no leading `_`, add `-M intel` for Intel syntax):**
  ```bash
  clang -std=c23 -O2 -fno-inline -g 18_kr301_binsearch_count.c -o /tmp/18_noinline && \
    objdump -d -S -M intel --disassemble-symbols=binarySearch,binarySearch_one_test,binarySearch_branchless /tmp/18_noinline && \
    rm -f /tmp/18_noinline
  ```

## Method 2: Comparing `-O0` vs `-O2` Raw Assembly
- Inspect `-O0` vs `-O2` for any single drill by slicing from its label to `.cfi_endproc`:
  ```bash
  # Unoptimised (-O0): observe udiv division, stack spills (str/ldr [sp, #...]), and b.le branch
  clang -std=c23 -O0 -S 18_kr301_binsearch_count.c -o - | \
    awk '/^_?binarySearch_branchless:/{p=1} p{print} /\.cfi_endproc/{if(p){p=0}}'

  # Optimised (-O2 -fno-inline): observe lsr shift, register-only loop, and csel/cmov
  clang -std=c23 -O2 -fno-inline -S 18_kr301_binsearch_count.c -o - | \
    awk '/^_?binarySearch_branchless:/{p=1} p{print} /\.cfi_endproc/{if(p){p=0}}'
  ```

## Method 3: Verifying the Fully Inlined `-O2` Binary (`_main`)
- To confirm `-O2` still emits `csel`/`cmov` after inlining into `main()`, disassemble `main` directly:
  ```bash
  clang -std=c23 -O2 -g 18_kr301_binsearch_count.c -o /tmp/18_opt && \
    objdump -d -S --disassemble-symbols=_main /tmp/18_opt | grep -C 4 -E "csel|csinc|cmov" && \
    rm -f /tmp/18_opt
  ```
  *(On WSL/Linux, change `_main` to `main`.)*

## What to Look For in Each Drill's `-O2` Loop (Apple Silicon ARM64)
- **Drill 1 (`_binarySearch`):**
  - `ldr w11, [x2, w8, sxtw #2]`: sign-extends 32-bit `int` index (`sxtw`) on every load.
  - `cmp w11, w0` followed by `b.eq`: extra early-exit branch on every iteration before the `csel`/`csinc` bounds update and `b.le` loop branch.
- **Drill 2 (`_binarySearch_one_test`):**
  - Clang already if-converts `if (x <= a[mid])` into `csinc` + `csel`, removing the inner branch.
  - However, `sub` + `add ... lsr #1` sits on the critical path before `ldr`, `add x9, x9, #1` increments `cmps`, and `b.lo` exits on data-dependent `low < high`.
- **Drill 3 (`_binarySearch_branchless`):**
  - `lsr x10, x9, #1` computes `mid` using only `len`, with no `low + (high - low)` subtraction before `ldr w11, [x8, x10, lsl #2]`.
  - `csel x11, xzr, x10, gt` selects `0` or `mid` without jumping, and `add x8, x8, x11, lsl #2` shifts `base`.
  - `sub x9, x9, x10` + `cmp x9, #1` + `b.hi` depends **only on `len`**, so the loop always runs a fixed iteration count for a given `N` (~95%+ branch prediction accuracy) and ends with `sub` + `lsr #2` + `csinv` for `(base - a)`.

---

# Active Recall Questions

- Why must `#define _POSIX_C_SOURCE 200809L` appear before the first `#include`, and what breaks in strict `-std=c23` if it is missing?
- Why did `branchless` run at `0.99x` under `-O0` with ASan/UBSan yet jump to `2.08x` under `-O2`?
- Why does passing `-fno-inline` reveal `_binarySearch_branchless` in `objdump`, whereas plain `-O2` hides that symbol?
- In `objdump -d -S` for `_binarySearch_branchless`, what do `lsr #1`, `csel`, `lsr #2`, and `csinv` correspond to in C?
- Why does `binarySearch_one_test` consistently report `23.0 cmps/query` on $N = 2^{22}$ elements?
- In `binarySearch_branchless`, prove why `len -= mid;` never skips `base[mid]` when `len = 5` and `mid = 2`.
- Using your measured numbers (`181.0 ns/query` vs `118.8 ns/query`), estimate how many nanoseconds one branch misprediction costs on your CPU.
- Why does `volatile int64_t sink = baseline_checksum;` belong *outside* the timed loop rather than inside `binarySearch`?
- After eliminating branch mispredictions, what hardware bottleneck caps `branchless` at `118.8 ns/query` on a `16.0 MiB` array?
