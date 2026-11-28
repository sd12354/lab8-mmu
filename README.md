# Lab 8: Memory Management Simulation

A simulation of a memory management unit (MMU). Memory is modelled as two
linked lists — one of free blocks and one of allocated blocks — and the
program services allocation and deallocation requests from an input file
under one of three placement policies.

## Build and run

```
make
./mmu <input file> -{F|B|W}
```

| Flag | Policy | Chooses |
|---|---|---|
| `-F` | first fit | the first free block large enough |
| `-B` | best fit | the smallest free block large enough |
| `-W` | worst fit | the largest free block |

For example:

```
./mmu input0.txt -F
```

## Input format

The first line is the total size of memory. Each line after that is a
request:

```
<pid> <size>     allocate <size> units to process <pid>
<pid> 0          free everything held by process <pid>
-99999 0         stop
```

`input0.txt` is the sample input included with the lab.

## How it works

`list.h` defines a block as a `pid` plus an inclusive `start` and `end`
address, so a block's size is `end - start + 1`. That expression is wrapped
in `block_size()` in `list.c` and used everywhere a size is needed, which
keeps the convention in one place.

- **`allocate_memory()`** walks the free list under the chosen policy. If
  the block found is larger than the request, it is split: the request is
  added to the allocated list and the remainder stays free. If the block
  fits exactly there is no remainder, and no zero-size fragment is added.
- **`deallocate_memory()`** moves every block belonging to a PID back to the
  free list, and reports an error if the PID holds nothing.
- **`coalese_memory()`** sorts the free list by address and merges blocks
  that are physically adjacent. It returns a **new** list and frees the old
  one, so callers must reassign: `FREE_LIST = coalese_memory(FREE_LIST);`

## Files

| File | Contents |
|---|---|
| `mmu.c` | input parsing, allocation, deallocation, coalescing, `main()` |
| `list.c` / `list.h` | linked list of blocks and the list operations |
| `util.c` / `util.h` | input file helpers |
| `input0.txt` | sample input |
| `Makefile` | build rule |
