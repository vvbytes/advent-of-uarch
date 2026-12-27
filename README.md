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

## [Day 2: Pre-decode](https://www.youtube.com/watch?v=QlrGmQ86D2M)

Once a 16-byte chunk arrives, it's time to slice it into instructions.

### From Bytes to Instructions

Because x86_64 instructions range from 1 to 15 bytes, the pre-decoder examines fields such as the prefixes and opcode to determine each instruction's length. To speed this up, the CPU fires up ~15 pre-decoders simultaneously (the exact count is unconfirmed), each inspecting a different byte offset:
1. Pre-decoder 1 reads from the first byte to the end of the chunk.
2. Pre-decoder 2 reads from the second byte to the end of the chunk.
3. The last pre-decoder gets the final bytes.

Each pre-decoder uses fast lookup logic to guess the instruction's length and check whether enough bytes are present. Any incomplete leftover bytes at the end (up to 14 bytes) are saved in a buffer to be stitched onto the front of the next 16-byte chunk.

### Stitch Them Together

Once the pre-decoder knows where an instruction starts, it uses that instruction's length to find where the next one begins.
Starting from the PC, a selector picks a contiguous sequence of valid, non-overlapping instructions (up to 5, as measured by uiCA on modern Intel CPUs).

### Send Them to the Decoders

Finally, the pre-decoder tags each instruction by complexity, so the next stage knows whether to route it to the complex but slow decoder or the simple but fast decoder.

### What Could Slow Down Decoding

Pre-decoders occasionally guess wrong:

* **Length-changing prefixes.** The operand-size override `66h` and address-size override `67h` can alter instruction lengths, and the parallel guess fails, forcing a slow sequential re-decode.
* **Conservative complexity tagging.** The pre-decoder sometimes plays it safe and labels a single-µop instruction as "complex", slowing down throughput.

## [Day 3: Decoders and microcode](https://www.youtube.com/watch?v=vQG5fN6EIz0)

In this stage, the CPU decodes instructions into internal operations (micro-ops).

### Decoders

There are 4 decoders. One is a complex decoder capable of handling all types of instructions, from legacy 1970s instructions to modern SIMD ones.

1. **Decoder 0 (Complex):** Handles any instruction (up to 4 micro-ops).
2. **Decoders 1-3 (Simple):** Turn simple instructions into a single micro-op.

Each decoder receives the next instruction in program order, translates it into micro-ops, and sends them to the micro-op queue.
If a simple decoder encounters a complex instruction, it stays idle and waits for the complex decoder on the next clock cycle (and any decoders behind it wait as well).

### Sequencer and Microcode ROM

The output limit of the complex decoder is 4 micro-ops.
Some instructions require more, or even contain built-in loops (for example, `REP STOSB`, which can emit millions of micro-ops).
When the complex decoder encounters such an instruction, it transfers control to the **microcode sequencer**, which reads the pre-stored program from the **microcode ROM**.
The sequencer acts like a tiny CPU that handles conditional logic, repeating loops, and string comparisons, pumping the resulting micro-ops into the queue.

## [Day 4: Decode and instruction fusion](https://www.youtube.com/watch?v=k8qCvHUC2zs)

Maximizing instruction bandwidth per clock cycle.

## Cost of Microcode

Complex instructions that require the **microcode sequencer** are expensive because waking up the sequencer and switching back both take clock cycles.
Because of this penalty, compilers generally avoid them in favor of simpler instruction sequences.

### The Happy Path

In the best-case scenario, all four decoders work in parallel to decode **4 instructions in a single cycle**.
Some instructions (like memory-addressing operations) naturally require multiple steps, so the CPU uses **micro-fusion** (or **lamination**) to bundle each instruction’s steps into a single micro-op, allowing those instructions to be decoded in parallel.

# Squeezing in a 5th Instruction

Because a `compare + jump` pair is so common in code, the **pre-decoder** spots it ahead of time and combines the two instructions into one via **macro-fusion**.
Even though the fused instructions eventually split back into separate operations further down the pipeline, keeping them fused saves bandwidth.

### Micro-Fusion vs. Macro-Fusion

* **Micro-fusion** (lamination) packs multiple operations from one instruction into a single micro-op.
* **Macro-fusion** combines two separate instructions (like `cmp` followed by `jne`) into a single micro-op.

## [Day 5: Decoded Stream Buffer (µop cache)](https://www.youtube.com/watch?v=k8qCvHUC2zs)

Often, code executes in loops. Instead of repeating the expensive work of fetching, pre-decoding, and decoding raw bytes on every iteration, the CPU does it once and saves the resulting micro-ops in the cache.

### What is Cached

The DSB caches up to 18 micro-ops per 32-byte chunk (organized as 3 "ways" of 6 uops each on Sandy Bridge through Skylake).
On a cache hit, the DSB feeds up to **6 uops per cycle** directly into the micro-op queue, while the legacy decoders stay powered down to save energy.

### What is the Cache Key

The cache key is the starting memory address where decoding began (split into Tag, Set Index, and the exact byte offset inside the 32-byte block).
Because x86 instructions have variable lengths, jumping to a different byte offset inside the same block produces different instructions, so the DSB must match the exact start offset.

### Cache Misses

Entering the DSB is free.
Exiting the DSB incurs a penalty of 0-3 cycles while the sleeping legacy fetch-and-decode pipelines wake up and refill.

### What is Not Cached

If a 32-byte block produces more than 18 uops (or has more than 3 separate jump entry points), the DSB does not cache a partial tail. It rejects the entire 32-byte block and falls back to the 4 legacy decoders.
A single instruction's uops are never split between two 6-uop ways, which can leave unused slots and cause a block to hit the 3-way limit early.

## [Day 6: Instruction Decode Queue and Loop Stream Detector](https://www.youtube.com/watch?v=34UQZbqzwuI)

The IDQ collects uops from the front end and sends them further down the pipeline.

### Sources of Micro-Operations

1. **Legacy Decoders:** Read raw bytes from memory and decode them into uops.
2. **Microcode Sequencer:** A programmable system that reads sets of complex uops from a built-in ROM.
3. **Decoded Stream Buffer (DSB):** A specialized cache that stores already decoded ops for quick reuse.

### Instruction Decode Queue (IDQ)

The IDQ smooths out supply and demand spikes between fetching and execution. It buffers uops to handle bursts or droughts of uops from the front end, as well as slowdowns when the back end gets clogged by slow math operations or memory reads.
Although Intel doesn't officially document the hardware internals, researchers infer that the IDQ is structured as a ring buffer with head and tail pointers for incoming and outgoing uops.

### Loop Stream Detector (LSD)

When the branch predictor encounters a loop, it repeatedly predicts the loop will continue, filling the IDQ with a repeating sequence of uops.
Once the LSD spots this repeating pattern in small loops whose uops fit in the queue, it bets the loop will run forever, shuts down the front-end decoders to save power, and replays the uops directly from the queue.
The LSD eliminates wasted clock cycles ("fetch boundary gaps") by packing iterations back-to-back into a continuous stream:

**Before the LSD (Unaligned fetch boundaries):**
```
[   A   ][   B   ][   C   ][   D   ]
[  Jump ][ Empty ][ Empty ][ Empty ]
[   A   ][   B   ][   C   ][   D   ]
[  Jump ][ Empty ][ Empty ][ Empty ]
```

**With the LSD (Continuous packed stream):**
```
[   A   ][   B   ][   C   ][   D   ]
[  Jump ][   A   ][   B   ][   C   ]
[   D   ][  Jump ][   A   ][   B   ]
[   C   ][   D   ][  Jump ][   A   ]
```

When real execution in the back end finally reaches the end of the loop, it triggers a **branch misprediction**. The extra speculative iterations are flushed, the LSD turns off, and the front-end decoders wake back up.

### The Intel Skylake Bug

On Intel's Skylake, a severe hardware bug in the LSD caused unpredictable behavior in certain short loops using AH, BH, CH, or DH alongside the corresponding wider register while both sibling threads were active.
OCaml developers tracked down the issue, forcing Intel to disable the LSD on Skylake chips via a microcode update.

### Why Developers Care

A loop that exceeds the LSD’s capacity falls back to normal front-end delivery. On Skylake client, the original LSD could replay loops of up to 64 uops per logical processor.
A non-inlined function call inside a loop can therefore prevent the LSD from activating even when the loop is small.

## [Day 7: Register renaming](https://www.youtube.com/watch?v=gsAIazXVma8)

How a CPU processes billions of operations per second with a limited number of registers.

### Clash of Registers

The problem is that the x86 Instruction Set Architecture (ISA) exposes only **16 architectural registers** to software. Reusing these same register names across instructions creates false data dependencies, preventing the CPU from reordering instructions or executing them simultaneously.

### Dynamic Renaming

While the architecture defines only 16 logical registers, the physical silicon chip actually contains around **100 to 300 internal physical registers**.

To bridge the two, the CPU uses a **Register Alias Table (RAT)** to track which physical register currently holds the latest value for each architectural register. As decoded micro-operations arrive from the Instruction Decode Queue (IDQ), the renamer translates their architectural register names into physical register numbers:

1. **Reads:** Mapped to the physical register currently holding that value in the RAT.
2. **Writes:** Assigned a brand-new, unused physical register from a free list, updating the RAT to point to the new slot.

#### Single Instruction (`add RAX, RBX`)

For this example, we’ll track only the integer result. If RAX maps to P1 and RBX maps to P2, the add reads P1 and P2 and writes their sum to a new physical register, P3. The renamer updates the mapping for RAX to P3. The mapping for RBX stays at P2.

```
Initial RAT:
RAX -> P1
RBX -> P2

1. Read operands:   RAX (P1), RBX (P2)
2. Allocate write:  RAX -> P3 (fresh physical register)
3. Rewritten µop:   add P3, P1, P2 (dest, src1, src2)

Updated RAT:
RAX -> P3
RBX -> P2
```

By giving every new write its own physical storage, the CPU eliminates false register dependencies and unlocks parallel execution further down the pipeline.

#### Dynamic Loop Unrolling

In tight loops, compilers frequently reuse `RAX` as an accumulator register on every pass:

```
loop_start:
    mov rax, rdx
    mul rax, rcx
```

```
Initial RAT:
RAX -> P1
RDX -> P2
RCX -> P3

Iteration 1:
    mov rax, rdx  ->  mov P4, P2      (RAT: RAX -> P4)
    mul rax, rcx  ->  mul P5, P4, P3  (RAT: RAX -> P5)

Iteration 2:
    mov rax, rdx  ->  mov P6, P2      (RAT: RAX -> P6)
    mul rax, rcx  ->  mul P7, P6, P3  (RAT: RAX -> P7)
```

Because each iteration writes to completely separate physical registers (`P4`/`P5` vs. `P6`/`P7`), the CPU dynamically unrolls the loop in hardware and executes both iterations simultaneously:

```
Iteration 1
    P4 = P2
    P5 = P4 * P3

Iteration 2
    P6 = P2
    P7 = P6 * P3
```

### Static Single Assignment (SSA)

**SSA** is an intermediate representation used by compilers where every variable is assigned a value only once. When a variable is modified in the source code, the compiler creates a brand-new, numbered version instead of rewriting the original.

In standard code, variables are constantly overwritten, making it difficult to trace where a specific value came from or whether it is still needed.

| Standard Code | SSA Form |
| :--- | :--- |
| `x = 0`     | `x1 = 0` |
| `y = x + 1` | `y1 = x1 + 1` |
| `x = 2`     | `x2 = 2` |
| `z = x + y` | `z1 = x2 + y1` |

Because `x` is assigned twice, the compiler splits it into `x` and `x2`. It becomes immediately clear that `z1` depends only on `x2` and has nothing to do with `x1`, allowing the compiler to safely reorder or optimize instructions.

Register renaming is similar to SSA in that each write gets a distinct destination.

## [Day 8: Renamer tricks](https://www.youtube.com/watch?v=N1s2_1-1diM)

Because the renamer owns the **Register Alias Table (RAT)**, certain instructions finish completely in the renamer with **zero execution unit usage** (zero-cycle latency).

### Register-to-Register Move

Instead of actually copying a value from one register to another in an execution unit, the renamer simply updates the Register Alias Table (RAT) so both architectural registers point to the same physical register.
*(Requires extra hardware logic to track register liveness.)*

### Zeroing Trick

Instead of sending instructions like `XOR EAX, EAX` to an execution unit, the renamer recognizes there is no real dependency on the previous value. It handles setting registers to all zeros (or all ones) itself by assigning a fresh, pre-zeroed physical register in the RAT.

### Small Arithmetic Offsets

The renamer also handles simple arithmetic operations (roughly within a `-1024` to `1023` range). Instead of computing `EAX + 2` in an execution unit, it tags the physical register mapping in the RAT with the offset (`register 129 + 2`) and applies it later when the register is read. Researchers discovered this via subtle side effects in subsequent shift operations.

## [Day 9: Allocation](https://www.youtube.com/watch?v=OATo0FoNMmY)

Allocation is the stage where the renamer assigns hardware resources such as scheduler queue slots and execution ports to each micro-operation.

### Scheduler and Port Assignment

The renamer assigns micro-ops that need scheduling to a specific scheduler queue. It determines which type of hardware port the instruction will likely use later (e.g., integer, float, or arithmetic unit). The uiCA authors reverse-engineered how the renamer chooses among eligible ports. The choice can depend on how many micro-ops are already waiting for each port. Skylake can allocate up to 4 micro-ops per cycle, Ice Lake up to 5, and Golden Cove up to 6.

### Border Between In-Order and Out-of-Order

Up to this point, instructions flow through the pipeline in predicted program order. Allocation is the last step performed in sequence before instructions enter the out-of-order execution stage, where they can be executed in any order as soon as their dependencies are met.

## [Day 10: Micro-operations](https://www.youtube.com/watch?v=gzA0FabfH8w)

Why CPUs break complex instructions down into micro-operations.

### CISC

A single x86 instruction can specify several operations.
For example, `inc [mem]` (incrementing a value in memory) isn't a single step. It splits into 4 uops:

1. **Address calculation:** Figuring out the exact memory address (combining registers, offsets, and multipliers).
2. **Load:** Fetching the value from memory.
3. **Add:** Incrementing the value in the ALU.
4. **Store:** Writing the updated value back to memory.

### Why CPUs do this

1. **Parallelism and speed:** Different parts of the silicon handle loads, ALU math, and stores. Splitting lets each part run as soon as its unit is ready instead of scheduling the whole instruction as one block.
2. **Out-of-order execution:** Individual uops can run out of order so dependent work starts sooner. However, **retirement** still happens at the instruction boundary in program order.

### Types of uops

1. **Memory operations:** Address calculations, loads and stores.
2. **Simple ALU operations:** Basic arithmetic and logic operations include addition, subtraction, XOR, AND, and OR.
3. **Complex math:** Multiplications, shifts, and divisions that need dedicated circuitry.

Once decoded and renamed, uops sit in queues for their respective execution units.

## [Day 11: Out-of-order scheduling](https://www.youtube.com/watch?v=tWlo5BYe1Q0)

The renamer assigns uops to execution ports, and the scheduler tracks dependencies and decides when to issue each uop.

### Queue of micro-operations

It isn't a true queue because uops don't strictly follow FIFO (first in, first out) order. A uop can jump ahead once all its inputs are ready.
When that happens, the scheduler can send the uop and its operand values through a port to an execution unit even while older uops are still stuck.
FIFO-like behavior mostly shows up in tie-breaking: if two uops are both ready for the same port, schedulers commonly pick the oldest one.

### Execution ports

A queue holds waiting uops; a port launches at most one uop per cycle, while pipelined units behind it can keep several uops in flight.

### Broadcast and wakeup

When a uop finishes, it broadcasts its destination register tag.
Waiting uops that match the tag mark the corresponding source operand as ready.

### Dataflow graph (DAG)

An out-of-order scheduler turns a serial stream of instructions into a dataflow graph so independent work can run in parallel.

## [Day 12: Execution units](https://www.youtube.com/watch?v=g0Lx8IkaBjY)

Each execution unit acts as a little pipeline of its own.

### Execution Pipeline

It resembles a classic 1970s/80s CPU pipeline (fetch, execute, write-back):

1. **Operand read:** An issued micro-op gets its operands from the physical register file or the bypass network.
2. **Execute:** A functional unit performs the operation in one or more cycles. A fully pipelined unit can start a new operation every cycle even when each operation takes several cycles.
3. **Write-back:** A micro-op that produces a register result writes it to the physical register file.

*There is no decode stage here because instructions are already pre-decoded.*

### Result Forwarding

A bypass network forwards a result directly to a dependent micro-op so it can proceed without waiting for register write-back. Independent micro-ops can issue in the same cycle when their operands are ready and compatible execution ports are available.

### Key Takeaways

Forwarding a result between execution domains can add latency.
Micro-ops started in different cycles can finish in the same cycle if they have different latencies. If they share a write-back path that handles one result per cycle, the scheduler can delay one micro-op to avoid the conflict.

## [Day 13: The reorder buffer](https://www.youtube.com/watch?v=GHpiuT--DM0)

After a micro-operation finishes executing, the CPU needs to mark it as complete and eventually commit its results in the right order.

### Reorder Buffer (ROB)

The reorder buffer is a large list (a couple of hundred uops or more) where the renamer adds every instruction in its original (or predicted) program order.
It tracks which uops are still running and which ones have finished.

### Why Does the CPU Need It?

Once uops pass the renamer stage, the CPU can execute them out of order (as soon as their inputs and execution units are ready). Because instructions finish out of order, the ROB remembers the original order for two main reasons:

1. **Handling exceptions:** If an earlier instruction causes an error (such as dividing by zero or accessing invalid memory), the CPU must discard all the work done by uops that came after it. The ROB tells the CPU which uops followed the instruction that caused the error.
2. **Branch misprediction:** If the CPU guesses the wrong path through the program, the CPU discards wrong-path micro-ops and resumes fetching from the correct path.

## [Day 14: Retirement](https://www.youtube.com/watch?v=WN-A61D4pis)

It's time to commit execution results and free resources.

### Retire uops

The retirement unit sits logically at the end of the execution units, where all parallel execution pipelines rejoin.
Even though the CPU can execute uops out of order, the retirement unit checks the ROB in strict program order to see if all uops belonging to the next instruction have finished.
Once every uop for an instruction has finished, the instruction retires and its ROB entry is freed for reuse.
*Intel Skylake can retire up to four uops per cycle.*

### Commit State and Free Registers

The retirement unit commits the program's architectural state.
It performs hardware accounting (analogous to reference counting) to reclaim obsolete physical registers.

### Handling Exceptions

When a fault (such as a divide error or page fault) is detected, it is recorded in the ROB.
The fault is delivered only when the faulting instruction reaches the head of the ROB, ensuring that all preceding instructions have retired successfully.
The CPU discards the faulting instruction and all younger speculative instructions and transfers control to the appropriate exception handler.
Branch mispredictions are handled during branch execution, without waiting for retirement. The CPU discards wrong-path instructions and redirects instruction fetching to the correct path.

## [Day 15: Loads](https://www.youtube.com/watch?v=YgLrKM4Q9Zs) and [Day 16: Stores](https://www.youtube.com/watch?v=SBbN2xjly8k)

Loads and stores are closely related and are best understood together.

### Address Calculation

On x86 processors, a specialized *Address Generation Unit (AGU)* calculates effective addresses from expressions such as `RAX + 4 * RBX`.
For simple loads, address calculation and memory access are often handled as a single micro-operation.
Even when the load address is known, the CPU must still account for possible dependencies on earlier in-flight stores.

### Store Address and Data

The address and the data are tracked as two separate pieces of information.
Calculating the store address early allows later loads to check for memory dependencies even when the store data is not yet available.

### Memory Aliasing

It is not always obvious whether two memory operations access overlapping regions of memory:

```asm
mov [rbx + 8 * rsi], eax    ; Store
mov ecx, [1000000]          ; Load
```

Until the first address expression is calculated, the CPU cannot be certain that the load does not depend on the preceding store.

### Load and Store Queues

To track in-flight memory operations separately from the reorder buffer, the CPU uses a load queue and a store queue.

* The load queue tracks in-flight loads and helps detect memory ordering violations.
* The store queue tracks pending stores, including their addresses and data.

The store queue acts somewhat like a Level 0 cache. When executing a load, the CPU can check the store queue and the L1 data cache in parallel.

### Store-to-Load Forwarding

If an earlier store contains the requested data and the forwarding conditions are satisfied, the CPU can forward the data directly from the store queue to the load without waiting for the store to update the cache.
This mechanism is called store-to-load forwarding.

### Memory Disambiguation

If a load does not overlap with any earlier pending store, it can execute independently of those stores.
However, what happens if an earlier store hasn't finished calculating its address yet?
Waiting for every earlier store address to be calculated would be expensive.
To avoid this, modern CPUs use memory disambiguation to predict whether a load depends on an earlier store whose address is still unknown.
If the CPU predicts that there is no dependency, it can execute the load speculatively.
If the prediction turns out to be wrong, the CPU must re-execute the affected instructions.

### Retirement

On many Intel processors, a load occupies an entry in the load queue until it retires.
A store, however, can remain in the store queue even after retirement.
On Intel processors, such a store is referred to as a senior store.
Its queue entry is typically freed once the store commits its data to the cache.

## [Day 17: Memory disambiguation](https://www.youtube.com/watch?v=yeJGDCSHE4w)

These are tricks and safeguards the CPU uses to execute load operations as early as possible.

### Bottleneck

Load operations sit at the beginning of calculation dependency chains, so executing them early keeps the superscalar out-of-order pipeline running fast.
Because x86 CPUs constantly push, pop, load, and store data, proving that a load's address does not overlap (alias) with an earlier pending store allows the CPU to jump the queue and execute the load immediately.

### Predictor

The CPU maintains a table of counters (256 on Intel Skylake) indexed by a hash of the load instruction's address (its bottom 8 bits).
Every time a load passes through the pipeline without overlapping an earlier store, its counter increments.
Once a counter hits a threshold, the CPU predicts the load is always safe and dispatches it immediately without waiting for earlier store addresses to resolve.

### Mispredictions and Adaptive Safeguards

If the CPU discovers at retirement that a speculatively executed load actually overlapped with an earlier store, it triggers an internal **machine clear**, flushing all subsequent instructions in the reorder buffer and restarting from the load.
If too many mispredictions occur (3-4 within ~1,000 loads), a secondary predictor disables speculative disambiguation for the next ~65,000 loads.
Conversely, after 32,000 to 65,000 loads with zero mispredictions, a third mechanism turns off dependency tracking altogether; the CPU ignores the 256-entry counter table and assumes all loads and stores are independent until an inevitable misprediction occurs.

1. **Safe Mode:** Every load strictly waits until all earlier store addresses are known before running. Zero speculation happens, so zero mispredictions occur. It simply waits out ~65,000 load instructions and then switches to Normal Mode.
2. **Normal Mode:** The CPU uses the 256-entry counter table to judge each instruction individually. Loads with high counters jump the queue; loads with low numbers wait for earlier stores. If it guesses wrong too often, it drops to Safe Mode. If it runs 32,000-65,000 loads with zero mispredictions, it realizes the table isn't needed right now and switches to Full Trust Mode.
3. **Full Trust Mode:** The CPU ignores the 256-entry counter table and assumes every load is completely independent of earlier stores. Even brand-new load instructions with zero history jump the queue. As soon as one load overlaps with a store and causes a machine clear, it drops back down to Normal Mode.

### False Conflicts

To save hardware resources, the dependency tracker only compares the bottom bits of memory addresses rather than full 64-bit addresses.
If a load and a store access completely different memory regions that share the same lower address bits (e.g., on a 4K or 64K boundary), the CPU falsely assumes they overlap and stalls the load unnecessarily.

## [Day 18: Branch prediction](https://www.youtube.com/watch?v=FX_2hMrhyoU)

These are the mechanisms the CPU front end uses to guess where program control flow goes next before instructions are even decoded.

### Bottleneck

A jump instruction is only resolved in an execution unit tens of clock cycles after it is first fetched from memory. 
If the fetch unit simply reads consecutive 16-byte blocks linearly in the meantime, all work spent fetching, decoding, and speculatively executing those subsequent instructions must be thrown away once the jump executes. 
Because typical programs contain a branch every five to six instructions, stalling or discarding work this frequently would cripple out-of-order parallel execution.

### Zeroth Pipeline Stage

To avoid wasting cycles, the branch predictor acts as a "zeroth stage" before the fetch unit, rapidly predicting which instruction addresses to fetch next and verifying those guesses later in the pipeline.
Before decoding a fetched 16-byte block, the front end does not even know if a branch instruction exists inside it.
The predictor's first job is to identify whether a block contains a branch at all and determine its target address.

### Branch Target Buffer (BTB)

For unconditional branches (such as a direct jump to a fixed address), the CPU uses a hardware hash map called the **Branch Target Buffer (BTB)**.
Indexed by a hash of the fetched instruction addresses, the BTB stores metadata flags indicating whether a branch exists at that location and, if so, its destination address.

1. **First Pass (Cold):** The BTB has no record of the jump, so the fetch unit continues linearly, realizes the mistake cycles later, and flushes the wrong instructions.
2. **Subsequent Passes (Warm):** The BTB now remembers the branch location and target, allowing the fetch unit to immediately jump to the destination address on future iterations (such as inside a loop).

### Scope and Limitations

* **Limited Capacity:** Because the BTB is a finite hardware resource, it can only track a limited number of branch addresses at once.
* **Calls and Returns:** Subroutine calls and returns are technically branches, but they typically bypass the BTB in favor of a separate predictor backed by an internal hardware return stack.
* **Conditional and Indirect Branches:** The basic BTB only handles remembering fixed targets for unconditional jumps; predicting whether conditional branches are taken or resolving variable jump targets requires additional prediction mechanisms.

## [Day 19: Conditional branches](https://www.youtube.com/watch?v=3g8MyBYc6Rw)

These are hardware mechanisms the CPU uses to predict whether conditional branches will be taken or not so the out-of-order pipeline stays filled with useful work.

### Bottleneck

Unlike unconditional branches, conditional branches (such as "compare and branch if not equal") require answering two questions: whether a branch exists at that address and where it goes (handled by the Branch Target Buffer), and whether the branch is actually taken.
As CPU pipelines grow deeper and wider to execute more micro-operations out of order, branch mispredictions become heavily expensive because they stall the execution engine.

### Basic Counters

The simplest approach adds a conditional flag and a **1-bit history** inside the Branch Target Buffer that remembers the actual resolved outcome from the last execution and predicts the same result next time.
To handle branches that are almost always taken except on rare occasions without mispredicting twice in a row, CPUs upgrade this to a **2-bit saturating counter** (ranging from 0 to 3).
Values 0 and 1 predict "not taken," while 2 and 3 predict "taken," allowing a single outlier outcome to nudge the counter without immediately flipping the prediction.

### Loop and History-Based Predictors

Because program control flows are complex, modern processors combine multiple specialized subsystems rather than relying on a single counter:

1. **Loop Predictors:** Side subsystems detect backward branches that repeat a fixed number of times (e.g., 16 iterations) and track them with a counter so the CPU knows to take the branch 16 times and exit on the 17th.
2. **Global History & Branch History Table (BHT):** A shift register records a bit mask of recent conditional branch outcomes across the program. The CPU hashes this global history with the branch instruction's address to create a unique pattern ID, looking it up in a tagged BHT (to prevent aliasing) to see how the branch behaved the last time that exact path occurred.

### Multi-History Lookups and Vendor Differences

While AMD processors rely on neural-net-based approaches, modern Intel CPUs query multiple Branch History Tables with different history lengths (ranging from zero history up to very long histories) in parallel.
Longer histories capture complex patterns but require many program runs to train, so the CPU evaluates all parallel lookups and trusts the prediction from the **longest history length** that produces a valid tag match.

## [Day 20: TAGE and indirect branches](https://www.youtube.com/watch?v=-F47h_1aL5s)

These are the mechanisms modern x86 CPUs use to predict complex conditional branches and dynamic jump targets.

### TAGE Predictor

TAGE (**Tagged Geometric** predictors), used in modern Intel processors, predicts whether a conditional branch will be taken or not taken using multiple tables of progressively longer branch histories.
The history lengths grow in a geometric progression for mathematical efficiency, and the global history of *taken*/*not-taken* outcomes is hashed to select a prediction counter.
Each table entry includes a **tag** so the CPU can verify that the prediction actually belongs to the specific instruction being executed, replacing older designs that relied on untagged tables and trust flags in the Branch Target Buffer (BTB).

### Resource Allocation

To avoid wasting hardware resources on predictable code, the CPU escalates table usage only when necessary:

1. **Base Predictor:** Every branch starts with a simple, history-free 2-bit predictor. If the branch is trivial to predict, it stays here and consumes no extra table entries.
2. **Geometric Escalation:** Only when the simpler predictor starts mispredicting does the CPU allocate an entry in the next larger history table, repeating this process up the chain of tables as patterns become harder to predict.

### Indirect Branches

Unlike direct jumps that target a fixed constant address (e.g., `jmp 2000`), **indirect branches** jump to a dynamic destination stored in a register (e.g., `jmp rax`), which is common in virtual function dispatch and `switch` statement jump tables.
Because the target address can change at runtime, the CPU flags these instructions in the BTB as having variable destinations.
To predict where the jump will land, the CPU applies the same history-based lookup technique used for conditional branches, hashing the branch history into a separate set of target tables that store candidate destination addresses.

## [Day 21: Mispredictions and Spectre](https://www.youtube.com/watch?v=CWbDU8ii3vg)

These are the mechanisms the CPU uses to predict function returns, rapidly recover from branch mispredictions without stalling the pipeline, and the side-channel security vulnerabilities caused by speculative execution.

### Predicting Calls and Returns

Alongside standard branch predictors, the CPU uses a dedicated call-and-return predictor containing a small internal stack (typically ~16 entries deep).
When the CPU encounters a call instruction, it pushes the return address onto this internal stack; when it encounters a return instruction, it pops the address off.
Because most call chains do not exceed 16 levels of depth, function calls and returns are predicted almost perfectly and execute nearly for free.

### Handling Mispredictions

Waiting until a mispredicted branch reaches retirement to discard wrong instructions would create a massive pipeline bubble, forcing the CPU to stall until all prior instructions finish.
Instead, the CPU tracks multiple in-flight branches and takes immediate evasive action as soon as a branch is confirmed mispredicted, redirecting the pipeline early without waiting for unrelated earlier calculations to complete.

To rewind cleanly without flushing the entire machine, the CPU performs two main steps:
1. **Discarding Speculative Work:** Uncommitted instructions sitting after the mispredicted branch in the reorder buffer (ROB) are simply discarded, which is virtually free and leaves no architectural side effects.
2. **Rewinding Register Mappings:** Allocations in the load/store buffers are cleared, and the Register Alias Table (RAT) is rewound to its exact state at the point of the branch, either by restoring a "flash copy" of the RAT saved when the branch was dispatched, or by walking backward through the ROB to undo register renaming.

### Security and Side Channels

While throwing away uncommitted ROB entries leaves no architectural trace and speculative stores never reach main memory, speculative loads still pull data into the CPU cache.
When a mispredicted branch is rewound, the CPU cannot undo changes made to the cache, allowing attackers to use memory-access timing (side-channel attacks) to see which cache lines are "hot" and infer secret data.

* **Spectre:** Attackers mistrain the branch predictor (or indirect branch predictor in Spectre V2) to force the CPU down a mispredicted path past security checks (such as JavaScript sandboxes), leaving traces of protected data in the cache before the execution is rewound.
* **Meltdown:** Exploits a tiny timing window in the L1 cache where data is fetched before privilege/security checks finish, allowing unauthorized memory contents to be leaked into the cache and read via timing measurements.
* **The Performance Trade-off:** Modern CPU speed relies heavily on aggressive speculation and caching; disabling speculation or blocking speculative cache fills would eliminate these flaws at the cost of making processors drastically slower.

### Relative Cost

Although branch misprediction recovery requires complex rewinding logic, it is significantly cheaper than memory disambiguation errors (such as bad store-to-load forwarding predictions), which are caught at retirement and trigger a full **machine clear**.

## [Day 22: How do we know all this?](https://www.youtube.com/watch?v=W_n1Gz6V7yY)

Because CPU manufacturers keep exact microarchitectural designs proprietary so they can freely change future chip revisions, our understanding relies on piecing together clues from official releases, hardware counters, and community reverse engineering.

### Official Vendor Disclosures

* **Documentation and Talks:** Intel and AMD publish high-level block diagrams, marketing presentations, and software optimization guides that outline general pipeline behavior.
* **Compiler Models and Simulators:** Vendors contribute scheduling models to open-source compilers (like LLVM's `llvm-mca`) and older tools like Intel's IACA, revealing which execution ports handle specific instructions.
* **Patents:** Although written in broad legalese to cover wide use cases, patent filings often slip in concrete implementation numbers—such as a specific 238-entry reorder buffer size—that reflect actual hardware.

### Hardware Performance Counters

* **Fine-Grained Experiments:** Modern CPUs contain hundreds or thousands of configurable counters that track events like L1/L2/L3 cache misses or how many micro-operations (uops) dispatch to specific execution ports. Running a single instruction in a loop while watching these counters exposes its exact internal breakdown.
* **Leaked Counter Names:** Even when vendors omit documentation on what a counter does, its published name (e.g., *pipeline early resteer*) reveals internal mechanisms. Tracking when these counters increment allows researchers to deduce hidden structures like branch target buffer indexing.

### Community Reverse Engineering

1. **Microbenchmarking and Buffer Saturation:** Researchers like Agner Fog and Henry Wong write tiny, targeted programs to push hardware limits. Filling the pipeline until execution slows down reveals exact buffer sizes (like the reorder buffer), while running dependent versus independent instruction chains measures exact latency and throughput.
2. **Automated Port Mapping:** Researchers Andreas Abel and Jan Reineke (`uops.info`) systematically tested thousands of instructions against performance counters to map out execution port usage and build accurate CPU simulators.
3. **Physical Decapping:** Hardware researchers like Ken Shirriff physically remove the casing from older chips (such as the 486 or early Pentiums) and inspect the silicon logic gates under high-resolution microscopes, though modern nanometer-scale chips make this impractical for hobbyists.

## [Day 23: Hyperthreading](https://www.youtube.com/watch?v=slKHUAmwRTk)

Hyperthreading (simultaneous multithreading) allows a single physical CPU core to execute two independent instruction streams simultaneously by duplicating a small amount of architectural state and sharing the rest of the core's execution hardware.

### Bottleneck

Even with an aggressive out-of-order execution engine, a single thread frequently stalls on long dependency chains, memory fetches, or slow instructions like division.
When a single thread stalls, large portions of the processor's execution units sit idle.
Feeding a second, completely independent instruction stream (from another thread or process) into the same core guarantees instructions that do not depend on each other, allowing one thread to use the idle hardware while the other waits.

### Duplicated State

Rather than duplicating the entire core, the CPU duplicates only a small amount of state so the operating system sees two logical CPUs:

* **Architectural Registers:** Each logical CPU gets its own canonical Register Alias Table (RAT), storing the 16 general-purpose x86 registers, XMM registers, flags, and control state.
* **Front-End & Memory Tracking:** Each thread maintains its own program counter, virtual memory translation tables, and a small portion of branch prediction state.

### Shared Pipeline

Once past the duplicated state, both threads share the core's physical hardware across the pipeline:

* **Front End (Branch Predictor, Fetch, Decode):** The branch predictor shares lookup tables between both threads. The fetch unit and decoders alternate back and forth between the two instruction streams—for example, fetching 16 bytes for thread zero on one cycle and 16 bytes for thread one on the next.
* **Renamer:** As decoded micro-ops arrive, the renamer checks which logical CPU they belong to and maps them using that thread's respective RAT.
* **Execution Engine:** Once renamed to physical registers, the out-of-order engine treats all micro-ops identically regardless of origin. Instructions enter shared reservation stations (queues) and run on whichever execution units are available.
* **Retirement:** At the end of the pipeline, the Reorder Buffer (ROB) tracks instructions until completion, likely partitioned in half or alternating slots so each thread can retire its own instructions safely.

### Resource Contention and Trade-offs

Because both threads run on the same physical silicon, they compete for shared resources, including branch predictor entries, L1/L2 caches, execution units, and memory bandwidth.
While hyperthreading boosts throughput for general-purpose and interactive workloads without the silicon cost of a full second core, it is routinely disabled in ultra-low-latency or heavily tuned environments.
When code is already optimized to stay within L1/L2 caches and avoid stalls, sharing the front end and caches introduces contention; in those cases, adding more physical cores is preferred over hyperthreading.
