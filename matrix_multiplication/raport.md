# cpp_performance_lab

Step-by-step optimization of dense matrix multiplication (`C = A · B`, single-precision floats) in C++, from a naive triple loop to a cache-blocked, multithreaded version. Each step changes one thing, is measured, and explains why it helped.

**Best result so far:** N = 2048 in **81 ms (~212 GFLOPS)** on 8 threads, about **1800× faster** than the naive version (145 s).

Next stage: the same problem on the GPU with CUDA (naive → coalesced → shared-memory tiling → register blocking), compared against cuBLAS. See [Roadmap](#roadmap).

## Results

Times are for one multiplication of two N × N matrices. GFLOPS = 2·N³ / time.

| # | Version | N=512 | N=1024 | N=2048 | GFLOPS (2048) | Speedup vs #2 |
|---|---------|------:|-------:|-------:|--------------:|--------------:|
| 1 | Naive, arrays on the stack | 604 ms | segfault¹ | — | — | — |
| 2 | Naive, arrays on the heap | 604 ms | 5 546 ms | 145 224 ms | 0.12 | 1× |
| 3 | + compiler flags (`-O3 -march=native -ffast-math -funroll-loops`) | 32 ms | 236 ms | 7 896 ms | 2.2 | 18× |
| 4 | + transposed B | 13 ms | 113 ms | 1 436 ms | 12.0 | 101× |
| 5 | + cache blocking (BLOCK = 128) | 9 ms | 110 ms | 874 ms | 19.7 | 166× |
| 6 | + OpenMP, 1 thread² | — | — | 534 ms | 32.2 | 272× |
| 7 | + OpenMP, 2 threads | — | — | TODO | | |
| 8 | + OpenMP, 4 threads | — | — | TODO | | |
| 9 | + OpenMP, 8 threads | — | — | 81 ms | 212.1 | 1793× |

¹ Three 1024 × 1024 float matrices (~12 MB) exceed the default stack size.
² Rows 6–9 were built with a different command than rows 1–5 (see [Build](#build)), which is why the single-threaded time differs from row 5. Compare rows 6–9 with each other.

**Hardware:** `<CPU model, e.g. Apple M2 Pro>`, `<P cores> performance + <E cores> efficiency cores`, `<RAM>`, macOS `<version>`.
**Compiler:** `<clang++ --version>`.

## What each step does

1. **Naive.** Three nested loops `i, j, k`. The inner loop walks B down a column, jumping N floats between consecutive reads, so almost every access misses the cache.
2. **Heap allocation.** Same algorithm; moving the matrices off the stack only removes the crash at N = 1024.
3. **Compiler flags.** `-O3` plus `-march=native` lets the compiler vectorize the inner loop with SIMD instructions; `-ffast-math` allows it to reorder the floating-point sum, which vectorization needs.
4. **Transposed B.** After transposing B, the inner loop reads both A and B row by row, so consecutive iterations use consecutive memory and each cache line is fully used.
5. **Cache blocking.** The matrices are processed in 128 × 128 tiles. A tile of A and a tile of B stay in cache while they are reused BLOCK times, instead of being reloaded from main memory.
6. **OpenMP.** The loop over row-blocks (`ii`) is split across threads with `#pragma omp parallel for`. Each thread writes a different set of rows of C, so there are no data races. Parallelizing the `kk` loop instead would be wrong: different `kk` iterations add into the same elements of C.

Scaling from 1 to 8 threads is 6.6× (82% efficiency). Likely limits: `<fill in after measuring: efficiency cores, memory bandwidth, uneven work in the transpose loop>`.

## Methodology

- Matrices are filled with random floats in [0, 1].
- The measured time includes the in-place transposition of B (versions 4+).
- Correctness: the OpenMP version prints a checksum (sum of all elements of C) that must be identical for 1 and 8 threads (fixed seed `srand(42)`).
- Each number is the median of 3 runs. `<update if you measured differently>`

## Build

Linux (GCC):

```bash
g++ -O3 -march=native -ffast-math -funroll-loops -fopenmp cache_blocking_omp.cpp -o cached_omp
```

macOS (Apple clang + Homebrew `libomp`):

```bash
brew install libomp
clang++ -std=c++17 -O3 -ffast-math -funroll-loops \
  -Xpreprocessor -fopenmp \
  -I"$(brew --prefix libomp)/include" -L"$(brew --prefix libomp)/lib" -lomp \
  cache_blocking_omp.cpp -o cached_omp
```

Run:

```bash
OMP_NUM_THREADS=8 ./cached_omp
```

## Repository layout

```
matrix_multiplication/
  naive.cpp               # 1. naive, stack arrays
  naive_heap.cpp          # 2. naive, heap arrays
  transposed.cpp          # 4. transposed B
  cache_blocking.cpp      # 5. cache blocking
  cache_blocking_omp.cpp  # 6–9. cache blocking + OpenMP
  raport.md               # original measurement notes
```

## Roadmap

- [ ] OpenMP: `collapse(2)` over the `ii`/`jj` loops, `schedule(dynamic)` for the transpose
- [ ] Explicit SIMD (NEON / AVX2) micro-kernel
- [ ] `gpu/`: CUDA kernels — naive, coalesced, shared-memory tiling, 1D/2D register blocking, `float4` loads — profiled with Nsight Compute and compared with cuBLAS