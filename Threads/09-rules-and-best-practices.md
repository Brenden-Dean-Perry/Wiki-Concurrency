# Rules & best practices

## Protecting shared state

- **Guard every piece of shared mutable state.** If two threads can touch the same variable and at least one writes, you need synchronization.
- **Hold locks as briefly as possible.** Do expensive work (I/O, computation) outside the critical section; lock only around the actual shared access.
- **Prefer immutability and confinement over locking.** The cleanest concurrent code shares as little as possible — give each thread its own data, pass messages, or make shared objects immutable (unchangeable after creation). As the Go proverb from Rob Pike puts it: *"Don't communicate by sharing memory; share memory by communicating."*
- **Use the highest-level tool available.** Reach for a concurrent queue, a thread-safe collection, an atomic, or an executor before a raw mutex.

## Avoiding deadlock

- **Acquire multiple locks in a consistent global order.** If everyone takes A-then-B and never B-then-A, no cycle can form.
- **Don't call unknown code while holding a lock.** A callback might grab another lock and reintroduce a cycle you can't see.
- **Use timeouts** so a stuck thread fails loudly instead of hanging forever. In C# that's `Monitor.TryEnter(gate, timeout)`; Java and C++ call it `tryLock`.

## Correctness around visibility & ordering

- **Memory isn't automatically visible between threads.** Use the language's memory-model tools (`volatile`/`atomic`, locks, fences) to establish happens-before. There's a worked example under [Synchronization](06-synchronization.md).
- **Don't rely on `sleep()` for coordination.** Use condition variables, latches, futures or joins for real signaling.
- **Check conditions in a loop, not an `if`.** When a waiting thread wakes up, the thing it waited for may no longer be true: another thread may have grabbed the item first, and some platforms allow *spurious wakeups* (waking with no signal at all).

```csharp
lock (_gate)
{
    // WRONG: if (_queue.Count == 0) Monitor.Wait(_gate);
    while (_queue.Count == 0)      // RIGHT: re-check after every wake-up
        Monitor.Wait(_gate);       // releases the lock while waiting, retakes it on wake
    item = _queue.Dequeue();
}
```

## Lifecycle & resources

- **Prefer a thread pool to a thread per task.** Creation is expensive and unbounded thread counts exhaust memory and thrash the scheduler.
- **Always have a way to stop a thread** by asking it politely: a cancellation flag or token, an interrupt, or a *poison pill* (a special "stop now" item placed on the queue a worker reads from). Never kill a thread forcibly: it may die holding a lock, or halfway through updating shared data.
- **Join or await threads you start**, and shut pools down explicitly.

## Performance & design

- **More threads is not more speed.** For *CPU-bound* work (computing), threads beyond the number of cores just add switching and contention. For *I/O-bound* work (waiting on disk or network), more threads can help, because most of them are blocked at any moment. Size pools to the workload.
- **Watch for false sharing.** The CPU moves memory between RAM and its caches in fixed chunks called *cache lines* (typically 64 bytes). If two threads update different variables that happen to sit in the same chunk, each write forces the other core to reload the whole chunk, so they slow each other down without sharing any data.

> **The overarching mindset:** Concurrency bugs are non-deterministic — a race may appear once in a million runs and never in your tests. So **design so that incorrect interleavings are impossible rather than merely unlikely.** Minimize shared state, make what remains explicit and well-guarded, and lean on proven primitives and higher-level models (actors, message passing, async runtimes) instead of reasoning about raw interleavings yourself.

---

← [Concurrency vs parallelism](08-concurrency-vs-parallelism.md) · [Index](README.md) · [C# examples](10-csharp-examples.md) →
