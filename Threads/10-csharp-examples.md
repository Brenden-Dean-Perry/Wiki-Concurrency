# C# examples

Each snippet maps a thread flavor onto C# / .NET. These are minimal and illustrative, not production-ready. Names like `DoWork` and `DoThingAsync` are placeholders for any method of your own.

## 1. OS thread (one-to-one / kernel thread)

The most literal "thread": each `Thread` maps to one OS thread.

```csharp
using System.Threading;

var t = new Thread(() =>
    Console.WriteLine($"Hi from thread {Environment.CurrentManagedThreadId}"));
t.Start();
t.Join();   // block until it finishes
```

## 2. Daemon vs. foreground thread

C# calls daemon threads "background". Foreground is the default, and the process stays alive until every foreground thread completes; background threads are torn down when the last foreground thread exits.

```csharp
var t = new Thread(DoWork) { IsBackground = true };
t.Start();
```

## 3. Thread-pool worker

```csharp
ThreadPool.QueueUserWorkItem(_ => Console.WriteLine("ran on a pooled worker"));
```

## 4. Task — the everyday high-level unit

A `Task` is a future that usually runs on a pool thread.

```csharp
Task<int> t = Task.Run(() => 2 + 2);
int result = await t;   // 4
```

## 5. Cooperative / async (the coroutine-style flavor)

The important one: `await` *releases* the thread while waiting rather than blocking it, so one thread can have many operations in flight.

```csharp
async Task FetchAsync()
{
    Console.WriteLine("before");
    await Task.Delay(1000);   // the thread is released while waiting; nothing is blocked
    Console.WriteLine("after");
}
```

> **Contrast:** `Thread.Sleep(1000)` would hold a whole thread hostage doing nothing; `await Task.Delay(1000)` frees it to do other work.

![With Thread.Sleep the thread sits blocked and idle for the whole wait. With await Task.Delay the thread is released during the wait and runs other tasks, then the method continues afterwards.](images/06-blocking-vs-async.png)

*Both versions wait one second. Only the blocking one wastes a thread while it waits, which is why `async` code can handle thousands of slow operations with a few threads.*

**Where does the code after `await` run?** In a console app or ASP.NET Core, on whichever pool thread is free, which may not be the one that started. In a UI app (WPF, WinForms, MAUI), it comes back to the UI thread, so you can update the screen safely.

## 6. Generator / stackless coroutine (`yield return`)

It suspends at the `yield` and resumes when the consumer asks for the next value.

```csharp
IEnumerable<int> Naturals()
{
    int n = 0;
    while (true)
        yield return n++;   // suspend here, resume on next MoveNext()
}
```

Nothing here involves a second thread: the generator and the code reading from it take turns on the same thread. It's included because it shows the core coroutine idea of pausing and resuming a function.

## 7. Data parallelism

The runtime fans a loop across pool threads for you.

```csharp
Parallel.For(0, 10, i => Console.WriteLine(i));
```

## 8. Synchronization primitives

Mutual exclusion with `lock`:

```csharp
private readonly Lock _gate = new();   // .NET 9+ (System.Threading.Lock)
private int _count;

void Increment()
{
    lock (_gate) { _count++; }   // one thread inside at a time
}
```

Before .NET 9 the convention was `private readonly object _gate = new();`. You'll see it in most existing code and it still works; the dedicated `Lock` type states the intent more clearly and is slightly faster.

Bounded concurrency with a semaphore:

```csharp
var sem = new SemaphoreSlim(3);   // at most 3 at once

async Task LimitedAsync()
{
    await sem.WaitAsync();
    try { await DoThingAsync(); }
    finally { sem.Release(); }    // always release, even on exception
}
```

Lock-free atomic:

```csharp
int counter = 0;
Interlocked.Increment(ref counter);
```

## ★ Capstone: a race condition and two fixes

This is the bug the rules exist to prevent. `total++` is really read-modify-write, so concurrent increments lose updates.

```csharp
int total = 0;
Parallel.For(0, 100_000, _ => total++);   // BUG: lost updates
Console.WriteLine(total);                  // prints < 100000, and varies each run
```

Fix A — atomic (cheapest for a counter):

```csharp
int total = 0;
Parallel.For(0, 100_000, _ => Interlocked.Increment(ref total));   // always 100000
```

Fix B — lock (when the critical section is more than one op):

```csharp
int total = 0;
var gate = new Lock();
Parallel.For(0, 100_000, _ => { lock (gate) total++; });           // always 100000
```

---

← [Rules & best practices](09-rules-and-best-practices.md) · [Index](README.md) · [Go examples](11-go-examples.md) →
