# FindFast — High-Performance C++17 Word-Indexing Engine

A fast, memory-tracked word-indexing and document search engine developed in C++17 as part of the **Data Structures & Algorithms (CMP2003)** coursework at Bahçeşehir University.

## Overview
While the search engine wrapper, memory tracking utilities, and test/benchmark harness are part of the project framework, the core indexing data structure (`StudentIndex`) was designed and implemented from scratch without using standard library containers (`std::unordered_map`, `std::vector`, etc.).

## Key Technical Highlights (`StudentIndex`)
* **Custom Separate-Chaining Hash Table:** Built using dynamic bucket arrays (`Node**`) and singly-linked collision chains to achieve $O(1)$ average-case time complexity for `put`, `find`, and `erase` operations.
* **64-Bit Mixing Hash Function:** Implemented a custom bit-mixing hash function processing 8-byte chunks with golden-ratio constants to minimize hash collisions on similar strings and long prefixes.
* **Dynamic Rehashing:** Automatically doubles bucket capacity (`kFirstCap = 8`) when the load factor reaches `kMaxLoad = 2`, redistributing existing nodes in-place without extra node allocations.
* **Zero-Leak Memory Management:** Integrated directly with the custom `memory::allocate` / `memory::deallocate` tracking layer and move-only `Key` ownership semantics, passing all 20 correctness and stress tests (`T01`–`T20`) with zero memory leaks.

## Build & Run
Compile with any C++17 compatible compiler (GCC/Clang/MSVC):
```bash
g++ -std=c++17 -O2 findfast.cpp -o findfast
