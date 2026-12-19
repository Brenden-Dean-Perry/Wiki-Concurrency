# Synchronization

Because memory is shared, threads need to coordinate who touches what, and when. The core primitives:

- **Mutex / lock** — grants exclusive access to a *critical section* so only one thread is inside at a time.
- **Semaphore** — allows up to *N* threads through at once; used to cap concurrency or model a pool of resources.
- **Condition variable** — lets a thread sleep until another signals that some condition is now true (e.g. "the queue is no longer empty").
- **Atomics / lock-free structures** — single operations the hardware guarantees are indivisible, avoiding a lock entirely for simple counters and flags.

> **Key idea:** Memory written by one thread is *not* automatically visible to another. The value may sit in a CPU cache or a register, and the compiler and CPU may reorder instructions for speed. Locks and atomics establish a **happens-before** relationship: a guarantee that everything thread A did before releasing a lock is visible to thread B after it takes that lock. Synchronization is about *visibility and ordering*, not just keeping threads out of each other's way.

The classic visibility bug, in C#:

```csharp
class Worker
{
    private bool _stop;                      // FIX: private volatile bool _stop;

    public void Run()  { while (!_stop) { /* keep working */ } }
    public void Stop() { _stop = true; }     // called from another thread
}
```

In an optimized (Release) build, the compiler may read `_stop` once, keep it in a register and never look at memory again, so `Run` can loop forever even after `Stop` is called. Marking the field `volatile` (or reading it with `Volatile.Read`) forces a fresh read every time. In real code, a `CancellationToken` is the idiomatic way to ask a thread to stop.

---

← [How threads work](05-how-threads-work.md) · [Index](README.md) · [Hazards](07-hazards.md) →
