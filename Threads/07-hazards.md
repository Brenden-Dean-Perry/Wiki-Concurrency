# Hazards

- **Race condition** — the result depends on the timing of threads; the classic case is two threads doing `count++` (read, add, write) and losing one of the updates.
- **Deadlock** — threads wait on each other in a cycle, forever.
- **Starvation** — a thread never gets scheduled, or never wins a contended lock.

## A race condition, step by step

`count++` looks like one action but is really three: **read** the value, **add** one, **write** it back. This is called a *read-modify-write*. If two threads interleave those steps, one update disappears:

| Step | Thread 1         | Thread 2         | `count` in memory   |
|------|------------------|------------------|---------------------|
| 1    | reads 5          |                  | 5                   |
| 2    |                  | reads 5          | 5                   |
| 3    | adds 1, writes 6 |                  | 6                   |
| 4    |                  | adds 1, writes 6 | **6** (should be 7) |

Nothing crashes and no error is raised. The answer is just quietly wrong, and only sometimes, depending on timing. A lock fixes it by making the three steps happen as one unit that no other thread can interrupt. The [C# capstone](10-csharp-examples.md) shows this in real code.

## A deadlock

![Deadlock: Thread 1 holds Lock A and waits for Lock B, while Thread 2 holds Lock B and waits for Lock A, forming a cycle.](images/04-deadlock.png)

*A deadlock is a cycle in the "waits-for" graph. The red edges are the requests that can never be granted. Break the cycle by always acquiring locks in the same global order.*

---

← [Synchronization](06-synchronization.md) · [Index](README.md) · [Concurrency vs parallelism](08-concurrency-vs-parallelism.md) →
