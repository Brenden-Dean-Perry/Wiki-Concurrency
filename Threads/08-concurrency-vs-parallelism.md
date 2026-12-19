# Concurrency vs parallelism

These two words are constantly confused and they are not the same thing.

- **Concurrency** is *managing* multiple tasks that overlap in time — a structure of your program.
- **Parallelism** is *executing* multiple tasks at the same instant — a property of the hardware.

Threads give you concurrency everywhere, and parallelism only when the model and hardware allow it. Python's GIL (global interpreter lock) is the standard example of the gap: in the standard CPython build, threads run concurrently but only one at a time can execute Python code. Python 3.13 added an optional "free-threaded" build without the GIL, where threads can run in parallel.

![On one core, tasks A and B interleave over time — concurrency. On two cores, A runs on one core while B runs on the other at the same time — parallelism.](images/05-concurrency-vs-parallelism.png)

*Left: one core interleaves A and B (concurrent, not parallel). Right: two cores run A and B at the same instant (parallel). You can have concurrency on one core; parallelism needs several.*

---

← [Hazards](07-hazards.md) · [Index](README.md) · [Rules & best practices](09-rules-and-best-practices.md) →
