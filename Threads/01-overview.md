# Overview

A **thread** is an independent sequence of instructions that runs inside a process and shares that process's memory with its sibling threads.

A process is a running program with its own private address space. A thread is a unit of execution *within* that space. One process can hold many threads, and because they share the same memory they can cooperate cheaply — but that same sharing is the source of nearly every concurrency bug. The different "types" of thread mostly come down to three questions: who creates and schedules them, how they map onto the hardware, and how they hand control to one another.

> **An analogy to hold onto:** Think of a process as a restaurant kitchen and threads as the cooks working in it. The cooks share the fridge and pantry (the *heap*), so passing ingredients around is easy. Each cook has their own cutting board and their own memory of which recipe step they're on (their *stack* and *program counter*). Trouble starts when two cooks grab the same pan at once (a *race*), or when each holds one pan while waiting for the other's (a *deadlock*).

![A process contains shared memory used by all its threads, while each thread keeps its own private stack, registers and program counter.](images/01-process-vs-thread.png)

*Threads in one process share the heap, globals and handles, but each owns a private call stack and CPU state. Sharing is what makes threads cheap to coordinate — and what makes them dangerous.*

## The terms in that picture

- **Address space**: The range of memory a process is allowed to see. Each process gets its own, so one program can't read or overwrite another's memory by accident.
- **Heap**: The area where a program keeps data that outlives a single function call, such as objects, lists and buffers. All threads in the process share it.
- **Stack**: Each thread's private scratchpad: the local variables of the function it's running, plus the chain of calls that led there. When a function returns, its part of the stack is thrown away.
- **Registers**: A handful of tiny, extremely fast storage slots inside the CPU itself, holding the values it's computing with right now.
- **Program counter**: A special register holding the address of the next instruction to run: the thread's bookmark. Swapping bookmarks is how a CPU switches from one thread to another.

---

[Index](README.md) · [Types of threads](02-types-of-threads.md) →
