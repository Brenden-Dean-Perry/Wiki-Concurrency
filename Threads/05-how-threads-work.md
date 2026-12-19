# How threads work

## Shared vs private state

Threads in one process share the heap, global variables and open files. Each thread has its own **stack**, **registers** and **program counter**. That is why a local variable is naturally thread-safe while a shared object is not.

## Scheduling

The **scheduler** is the part of the kernel that decides which thread runs on which core next. It hands each runnable thread (one that isn't blocked) short slices of CPU time — *preemptive* multitasking, where the scheduler can interrupt a thread at almost any instruction. On multiple cores, threads run in parallel; on a single core they interleave so fast it looks parallel.

## Context switch

To switch threads, the scheduler saves the current thread's registers and program counter and loads another's. This is cheaper than a full *process* switch because the memory map does not change — the threads share one address space.

![A single core timeline alternating between Thread A and Thread B, with a context-switch gap between runs where one thread's state is saved and the other's is restored.](images/03-context-switch.png)

*On one core, the scheduler slices time between threads. Each dashed gap is a context switch — pure overhead, which is why spawning far more threads than cores hurts throughput.*

---

← [Thread flavors](04-thread-flavors.md) · [Index](README.md) · [Synchronization](06-synchronization.md) →
