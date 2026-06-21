# Fortran — Data Structures & Algorithms

![Fortran](https://img.shields.io/badge/Fortran-734F96?style=flat-square&logo=fortran&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

Implementations of sorting algorithms and data structures in Fortran, built as a progressive exercise set. Programs are numbered sequentially — each introduces a new concept on top of the previous. Shared logic lives in `modules/`, C interop in `c_interop/`, and timing plots in `plots/`.

## Structure

```
fortran/
├── src/           numbered programs (01–23)
├── modules/       shared Fortran modules
├── c_interop/     C integer hash function (called via ISO_C_BINDING)
├── plots/         Python scripts for timing visualisation
└── CMakeLists.txt
```

## Sorting Algorithms

| File | Algorithm |
|---|---|
| `09_simplesort.f90` | Selection sort |
| `10_bubblesort.f90` | Bubble sort |
| `11_insertionsort.f90` | Insertion sort |
| `12_quicksort.f90` | Quicksort |
| `13_mergesort.f90` | Bottom-up merge sort |
| `14_hybridsort.f90` | Hybrid — insertion sort on 32-element chunks, then merge |
| `15_sortingbenchmarks.f90` | Head-to-head benchmark across all variants |

All variants validated with `is_sorted()` and timed with `CPU_TIME`.

## Data Structures

| File | Structure |
|---|---|
| `16_array_lookup.f90` | Dynamic array with key lookup |
| `17_hashtable.f90` | Hash table — chained buckets, C hash function via `ISO_C_BINDING` |
| `18_stack_with_arr.f90` | Stack backed by array |
| `19_stack_with_ll.f90` | Stack backed by linked list |
| `21_bst.f90` | Binary search tree — insert, lookup, in-order traversal |
| `22_bst_features.f90` | BST with depth stats |
| `23_bst_rebalance.f90` | BST with rebalancing |

## Modules

| Module | Purpose |
|---|---|
| `sorting.f90` | All sorting algorithm implementations |
| `BSTModule.f90` | BST node types and operations |
| `StackOps.f90` | Stack operations |
| `list_types.f90` / `list_tools.f90` | Linked list types and utilities |
| `nodes.f90` | Generic node type |
| `hash_map_helpers.f90` | Hash table bucket and dictionary types |
| `hashfunc.f90` | Fortran wrapper around `inthash.c` via `ISO_C_BINDING` |

`c_interop/inthash.c` provides the integer hash function. It is compiled as a C object and linked into the `modules` static library.

## Build

**CMake (recommended — builds everything):**
```bash
cmake -B build
cmake --build build
./build/12_quicksort
```

**Manual (single program):**
```bash
gfortran -c modules/sorting.f90
gfortran -o build/09_simplesort src/09_simplesort.f90 sorting.o
./build/09_simplesort
```

**Hash table programs require C interop:**
```bash
gcc -c c_interop/inthash.c
gfortran -c modules/hashfunc.f90 modules/hash_map_helpers.f90
gfortran -o build/17_hashtable src/17_hashtable.f90 inthash.o hashfunc.o hash_map_helpers.o
./build/17_hashtable < data.dat
```
