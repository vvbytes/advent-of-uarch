# Advent of Microarchitecture

Notes from Matt Godbolt's ["Advent of µarchitecture 2026"](https://www.youtube.com/playlist?list=PLN7owJBX-Fcc) series.
*(**µ** is the Greek letter mu, representing the metric prefix "micro".)*

## [Day 1: Fetch](https://www.youtube.com/watch?v=CItAQQs33Ys)

Before executing commands, the processor needs to fetch them from memory.
Because instructions on x86_64 CPUs have variable lengths, the processor grabs memory in aligned **16-byte chunks** (or 32-byte chunks on AMD's Zen) rather than one instruction at a time.

### What the CPU Gets

Memory is an array of bytes, where each byte has a consecutive 64-bit address.

* **First  chunk (Bytes  0-15):** `0x0000` .. `0x000F`
* **Second chunk (Bytes 16-31):** `0x0010` .. `0x001F`
* **Third  chunk (Bytes 32-47):** `0x0020` .. `0x002F`

The CPU uses a register called the **Program Counter (PC)** to track the starting address of the next instruction.
If the CPU requests address `0x002A` (42 in decimal), it fetches the entire third chunk (`0x0020` .. `0x002F`).

### Compiler Optimizations

Compilers can pad and align loops and functions to 16-byte boundaries so the CPU fetches useful instructions.

### Cache Lookup

1. **L1i (Level 1 Instruction Cache):** The CPU checks this tiny, ultra-fast cache dedicated solely to instructions. *(L1 is split into **L1i** for instructions and **L1d** for data.)*
2. **L2 Cache:** On an L1i "cache miss", the CPU checks L2, which is larger and stores both instructions and data for that core.
3. **L3 Cache:** If it misses L2, it checks L3, which is much larger and shared by all cores.

### How to See It in Assembly

Look for "do nothing" padding instructions right before loops or functions:

* `nop`
* `xchg ax, ax`
* `nop DWORD PTR [rax+rax*1+0x0]`