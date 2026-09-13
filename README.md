# Wiki-Concurrency

\# Concurrency \& Parallelism Wiki



A reference for concepts that are commonly confused. Examples are mostly C#/.NET, with Go used where it clarifies a concept better.



\---



\## 1. Process vs Thread



| | Process | Thread |

|---|---|---|

| Definition | An OS-level instance of a running program, with its own memory space | A unit of execution \*within\* a process; shares that process's memory |

| Isolation | Isolated — one process can't directly read another's memory | Not isolated — all threads in a process share heap, statics, open handles |

| Cost | Expensive to create/switch | Cheap(er) to create/switch, but still has OS overhead (stack, kernel scheduling) |

| Communication | Needs IPC (pipes, sockets, shared memory, files) | Direct — shared variables (which is also the danger) |



\*\*Rule of thumb:\*\* processes give you safety through isolation; threads give you speed through shared memory (at the cost of needing synchronization).



\---



\## 2. Threads vs Tasks (.NET)



\- \*\*`Thread`\*\* = a literal OS thread. Creating one (`new Thread(...)`) reserves a real OS resource (\~1MB stack by default). You rarely create these directly in modern .NET.

\- \*\*`Task`\*\* = a higher-level abstraction representing "some work that will produce a result eventually." It does \*\*not\*\* necessarily mean a new thread.

&#x20; - CPU-bound `Task.Run(...)` → scheduled onto a \*\*thread pool\*\* thread.

&#x20; - `async` I/O (e.g. `HttpClient.GetAsync`) → no thread is occupied while waiting at all; the OS notifies .NET when the I/O completes.



```csharp

// A real OS thread — expensive, rarely needed

var t = new Thread(() => DoWork());

t.Start();



// A Task — uses the thread pool, cheap, composable

Task task = Task.Run(() => DoCpuBoundWork());



// An async Task — may use NO thread while awaiting I/O

async Task<string> FetchAsync() =>

&#x20;   await httpClient.GetStringAsync("https://example.com");

```



\*\*Key insight:\*\* `Task` is a \*promise/future\*. `Thread` is an \*execution resource\*. Tasks are scheduled onto threads (or onto nothing, while awaiting I/O).



\---



\## 3. Thread Pool



A pre-allocated, reused set of worker threads managed by the runtime, so you don't pay thread-creation cost per unit of work.



\- .NET's `ThreadPool` backs `Task.Run`, async continuations, timers, etc.

\- Pool size is elastic (grows/shrinks based on demand) but grows \*slowly\* to avoid oversubscription.

\- \*\*Pitfall:\*\* blocking a thread-pool thread (e.g. `.Result`, `.Wait()`, `Thread.Sleep`) starves the pool — it can't be used for other queued work. This is one of the most common causes of "async deadlock" or app-wide slowness.



Go analogy: goroutines are scheduled (M:N) onto OS threads by the Go runtime scheduler automatically — conceptually similar to how Tasks ride the .NET thread pool.



\---



\## 4. Concurrency vs Parallelism



\- \*\*Concurrency\*\*: \*dealing with\* multiple things at once — structuring code so multiple tasks can make progress in overlapping time periods. Doesn't require multiple cores. A single-threaded event loop (like async/await on one thread) is concurrent.

\- \*\*Parallelism\*\*: \*doing\* multiple things at the exact same instant — requires multiple cores/CPUs actually executing simultaneously.



> "Concurrency is about structure, parallelism is about execution." — Rob Pike (Go's designer)



```csharp

// Concurrent, not necessarily parallel: awaiting I/O interleaves work on one thread

await Task.WhenAll(FetchAsync(url1), FetchAsync(url2));



// Parallel: CPU-bound work explicitly spread across cores

Parallel.For(0, 1000, i => HeavyComputation(i));

```



You can have concurrency without parallelism (single core, interleaved), and in theory parallelism without much "concurrency design" (e.g. SIMD on one instruction stream).



\---



\## 5. Distributed Computation



Concurrency/parallelism happen \*\*within one machine's memory space\*\*. Distributed computation spreads work \*\*across multiple machines\*\* that don't share memory and communicate only over a network.



\- Failure modes are different: a thread doesn't "partially fail" or experience network partitions; a remote node can.

\- Requires explicit coordination: message passing, consensus (Raft/Paxos), retries, idempotency, timeouts.

\- Examples: microservices calling each other over HTTP/gRPC, a Kubernetes cluster, Kafka consumers, MapReduce/Spark jobs.



\*\*Rule of thumb:\*\* threads/tasks solve "how do I use my machine's cores efficiently"; distributed computation solves "how do I use many machines together when any one of them might vanish."



\---



\## 6. Asynchronism / Colored Functions



"\*\*Colored functions\*\*" (a term popularized by Bob Nystrom's blog post \*"What Color is Your Function?"\*) describes how `async` functions and normal (sync) functions form two incompatible "colors":



\- An `async` function can only be properly awaited by another `async` function.

\- Calling async code from sync code forces awkward workarounds (`.Result`, `.GetAwaiter().GetResult()`) that risk deadlocks.

\- The "color" tends to infect your whole call stack — once one method needs to be async, callers often need to become async too.



```csharp

// "red" function — async

async Task<int> GetValueAsync() { ... }



// "blue" function — sync

int GetValue() { ... }



// Calling red from blue is the awkward, risky case:

int v = GetValueAsync().GetAwaiter().GetResult(); // can deadlock in some contexts (e.g. UI threads)

```



Go deliberately avoids this problem: goroutines + blocking-looking channel operations mean there's no separate "async" keyword or infectious function color — any function can call any function.



\---



\## 7. State Machine (and how async relates to it)



A \*\*state machine\*\* is a model where a system is always in exactly one of a finite set of \*states\*, and \*transitions\* between states happen in response to events/inputs.



Why it's here: `async`/`await` in C# is literally compiled into a state machine under the hood. Each `await` becomes a state; the compiler generates a class implementing `IAsyncStateMachine` with a `MoveNext()` method and a numeric `\_state` field tracking "where execution paused."



```csharp

// You write this:

async Task<int> ComputeAsync()

{

&#x20;   var a = await StepOneAsync();   // state 0 -> 1

&#x20;   var b = await StepTwoAsync(a);  // state 1 -> 2

&#x20;   return b;

}



// The compiler generates (conceptually):

class ComputeAsyncStateMachine : IAsyncStateMachine

{

&#x20;   int \_state;

&#x20;   // fields to hold 'a', 'b', awaiters...

&#x20;   public void MoveNext()

&#x20;   {

&#x20;       switch (\_state)

&#x20;       {

&#x20;           case 0: /\* start StepOneAsync, schedule continuation, set \_state = 1 \*/ break;

&#x20;           case 1: /\* resume with 'a', start StepTwoAsync, set \_state = 2 \*/ break;

&#x20;           case 2: /\* resume with 'b', set Result \*/ break;

&#x20;       }

&#x20;   }

}

```



This is why `await` "pauses and resumes" without blocking a thread — it's just jumping into the right `case` of a switch statement when the awaited operation completes.



\---



\## 8. Lock vs Mutex vs Semaphore



All three restrict access to a shared resource by making threads \*\*wait their turn\*\*, but they differ in scope and counting.



The shared shape is always: \*\*acquire (wait) → do the protected work → release\*\*. The difference between the three is \*who\* is allowed to wait, \*how many\* are allowed in at once, and \*who\* is allowed to let them back out.



| | Scope | Count | Ownership | .NET type |

|---|---|---|---|---|

| \*\*Lock\*\* | In-process only | 1 (binary) | Yes — tied to the acquiring thread | `Lock` (new in .NET 9) / `lock` keyword |

| \*\*Mutex\*\* | Can be \*\*system-wide\*\* (across processes) | 1 (binary) | Yes — only the acquiring thread/process can release it | `System.Threading.Mutex` |

| \*\*Semaphore\*\* | In-process or system-wide | N (configurable) | No — any thread can release, even one that never acquired | `SemaphoreSlim` (in-process, fast), `Semaphore` (cross-process) |



\### Lock — one room, one key, same building



Think of a \*\*single-occupancy bathroom inside your own house\*\*. Only people already inside your house (your process) can use it. One person goes in, locks the door; everyone else in the house queues up outside. Whoever locked the door is the only one who can unlock it.



.NET 9 introduced a dedicated `Lock` type that replaces using a plain `object` with `lock`. It's purpose-built for mutual exclusion (rather than repurposing any object as a monitor), and it's faster and clearer about intent. The `lock` keyword automatically uses `Lock`'s efficient API when the variable's type is `Lock`.



```csharp

private readonly Lock \_sync = new();

private int \_counter;



public void Increment()

{

&#x20;   lock (\_sync)          // Enter(): wait here until no other thread holds \_sync

&#x20;   {

&#x20;       \_counter++;        // only one thread can be executing this line at a time

&#x20;   }                       // Exit() happens automatically when the block ends,

&#x20;                           // even if an exception is thrown — the next waiting

&#x20;                           // thread (if any) is woken up and allowed in

}

```



\*\*What actually happens between acquire and release:\*\* when a thread hits `lock (\_sync)`, it asks "is anyone inside?" If no, it enters and marks itself as the owner. If yes, the thread is suspended (parked, not spinning forever — the runtime may spin briefly then block) until the owner exits. On exit, the runtime hands ownership to the next waiting thread (or leaves it free). Only the \*owning thread\* can trigger that hand-off — another thread cannot release a lock it doesn't hold.



\### Mutex — one room, one key, but across separate buildings



A `Mutex` is the same one-at-a-time idea as `Lock`, but the "room" can be recognized \*\*across process boundaries\*\* — like a single portable toilet shared by several separate houses on a street, each house being a different process. Because it's backed by the OS kernel rather than purely in-process runtime state, it's heavier to acquire/release than `Lock`, but it can coordinate machine-wide.



```csharp

// "Global\\" makes this visible across all sessions/processes on the machine

using var mutex = new Mutex(initiallyOwned: false, name: "Global\\\\MyAppSingleInstance");



// WaitOne = acquire. Blocks the calling thread until it owns the mutex,

// or returns false immediately/after timeout if it can't get in.

if (mutex.WaitOne(TimeSpan.Zero))

{

&#x20;   try

&#x20;   {

&#x20;       // only one process on the whole machine reaches this block

&#x20;       RunSingleInstanceLogic();

&#x20;   }

&#x20;   finally

&#x20;   {

&#x20;       mutex.ReleaseMutex(); // must be called by the SAME thread that called WaitOne

&#x20;   }

}

else

{

&#x20;   Console.WriteLine("Another instance is already running.");

}

```



\*\*Between `WaitOne` and `ReleaseMutex`:\*\* the calling thread is registered as the mutex's owner at the OS level. Any other thread — in this process or another process entirely — that calls `WaitOne` on a mutex with the same name blocks until `ReleaseMutex` is called. If the owning process crashes without releasing, the OS marks the mutex "abandoned" so waiters aren't stuck forever (you'll see an `AbandonedMutexException` on `.NET Framework`/on some platforms as a signal something went wrong).



A very common real use: preventing two instances of a desktop app from running at once, even if the user double-clicks the icon twice.



\### Semaphore — a parking garage with a fixed number of spots



A `Semaphore`/`SemaphoreSlim` is like a \*\*parking garage with N spots and a gate arm\*\*. Cars (threads) queue at the gate. As long as there's an open spot, the gate lets a car through and decrements the "spots available" counter. When a car leaves, it increments the counter and the gate lets the next waiting car in. Critically: \*\*any car can "return a spot"\*\* — the semaphore doesn't care who took which car in; it just tracks a count. That's the key structural difference from `Lock`/`Mutex`, which have a strict owner.



```csharp

// SemaphoreSlim — in-process, allows up to 3 concurrent callers through at once

private readonly SemaphoreSlim \_throttle = new(initialCount: 3, maxCount: 3);



public async Task CallExternalApiThrottledAsync()

{

&#x20;   await \_throttle.WaitAsync();   // decrement the count; wait (asynchronously) if it's 0

&#x20;   try

&#x20;   {

&#x20;       await CallExternalApiAsync(); // up to 3 of these can be in flight at once

&#x20;   }

&#x20;   finally

&#x20;   {

&#x20;       \_throttle.Release();       // increment the count; wakes one waiter if any are queued

&#x20;   }

}

```



\*\*Between `WaitAsync`/`Wait` and `Release`:\*\* the semaphore just holds an internal counter starting at `initialCount`. `Wait`/`WaitAsync` atomically checks-and-decrements that counter (blocking/suspending if it's already 0), and `Release` atomically increments it back up (never above `maxCount`) and signals one waiting thread to proceed. There's no bookkeeping of \*which\* thread "owns" a slot — it's pure counting, which is why, unlike a `Mutex`, one thread can call `Wait` and a completely different thread can legally call `Release` for it.



\### Semaphore(1) — "a mutex, but without ownership"



A `SemaphoreSlim(1, 1)` behaves like a lock/mutex in that only one caller gets through at a time — but without the ownership restriction. This unlocks a few patterns that `lock`/`Mutex` can't do:



1\. \*\*Async-friendly mutual exclusion.\*\* You cannot `await` inside a C# `lock` block (the compiler forbids it), because a lock is tied to the \*thread\* that acquired it, and `await` can resume on a different thread. `SemaphoreSlim(1,1)` has `WaitAsync()`, so it gives you "only one at a time" semantics around `await`-ing code:



&#x20;  ```csharp

&#x20;  private readonly SemaphoreSlim \_mutexLike = new(1, 1);



&#x20;  public async Task UpdateSharedStateAsync()

&#x20;  {

&#x20;      await \_mutexLike.WaitAsync();

&#x20;      try

&#x20;      {

&#x20;          await SomeAsyncWork();  // fine — not allowed inside a real `lock`

&#x20;          \_sharedState++;

&#x20;      }

&#x20;      finally

&#x20;      {

&#x20;          \_mutexLike.Release();

&#x20;      }

&#x20;  }

&#x20;  ```



2\. \*\*Release from a different thread/method than the one that acquired it.\*\* Useful for patterns like "acquire on request-start, release on a callback/event that may fire on a different thread" — something a true `Mutex` explicitly disallows (it throws if you try to release from a non-owning thread).



3\. \*\*Cheaper than `Mutex` when you don't need cross-process reach.\*\* `SemaphoreSlim` is purely in-process and optimized for it (spins briefly before falling back to a real wait), so it's faster than a kernel-backed `Mutex` for same-process "one at a time" needs.



\*\*Rule of thumb:\*\* use `Lock` for simple in-process mutual exclusion around synchronous code; reach for `SemaphoreSlim(1,1)` instead of `Lock` the moment you need to `await` inside the protected section; use `Mutex` only when you need exclusivity across separate processes; use `Semaphore`/`SemaphoreSlim` with count > 1 when you want to cap concurrency at N rather than restrict to a single caller.



\---



\## 9. Simple Data Structures vs Concurrent Data Structures



\- \*\*Simple/"plain" data structures\*\* (`List<T>`, `Dictionary<K,V>`, `Queue<T>`) are \*\*not thread-safe\*\*. Concurrent reads are usually fine; any concurrent write, or a write mixed with a read, can corrupt internal state or throw (`InvalidOperationException: Collection was modified`).

\- \*\*Concurrent data structures\*\* are designed so multiple threads can safely read/write without external synchronization.



\### With locks (the "manual" approach)

You can make a plain structure safe by guarding every access with a lock yourself:



```csharp

private readonly List<int> \_items = new();

private readonly object \_sync = new();



public void Add(int item)

{

&#x20;   lock (\_sync) { \_items.Add(item); }

}



public int\[] Snapshot()

{

&#x20;   lock (\_sync) { return \_items.ToArray(); }

}

```



This works, but: every access pays lock overhead, it's easy to forget a lock somewhere, and it can become a contention bottleneck under heavy load.



\### Built-in concurrent collections (.NET)

`System.Collections.Concurrent` provides collections that use finer-grained locking or lock-free (interlocked/CAS-based) techniques internally:



\- `ConcurrentDictionary<K,V>`

\- `ConcurrentQueue<T>` (FIFO)

\- `ConcurrentStack<T>` (LIFO)

\- `ConcurrentBag<T>` (unordered, optimized for same-thread-produces-and-consumes)

\- `BlockingCollection<T>` (adds blocking/bounding on top of any of the above)



```csharp

var dict = new ConcurrentDictionary<string, int>();

dict.AddOrUpdate("hits", 1, (\_, old) => old + 1); // safe from any thread, no lock keyword needed

```



\*\*Rule of thumb:\*\* reach for `System.Collections.Concurrent` first. Only hand-roll a locked wrapper when you need an operation that isn't exposed atomically by the built-in types (e.g. "add only if total count < N").



\---



\## 10. Channels



A \*\*channel\*\* is a typed pipe used to pass messages/data between concurrent producers and consumers, instead of sharing memory directly.



> "Do not communicate by sharing memory; instead, share memory by communicating." — Go proverb



\- Go has channels as a first-class language primitive (`chan T`, `<-`).

\- .NET has `System.Threading.Channels` (`Channel<T>`), which offers the same idea: a producer/consumer pipe with optional bounded capacity and backpressure.



```csharp

// .NET

var channel = Channel.CreateBounded<int>(capacity: 100);



// Producer

await channel.Writer.WriteAsync(42);

channel.Writer.Complete();



// Consumer

await foreach (var item in channel.Reader.ReadAllAsync())

{

&#x20;   Process(item);

}

```



```go

// Go — same concept, native syntax

ch := make(chan int, 100)



go func() {

&#x20;   ch <- 42

&#x20;   close(ch)

}()



for item := range ch {

&#x20;   process(item)

}

```



Channels are especially good for \*\*pipelines\*\* (stage A produces → channel → stage B consumes → channel → stage C consumes) and for decoupling producer speed from consumer speed via bounded capacity (backpressure).



\---



\## 11. ConcurrentQueue vs Channel



Both let multiple threads push/pop items safely, but they solve different problems:



| | `ConcurrentQueue<T>` | `Channel<T>` |

|---|---|---|

| Nature | A thread-safe \*\*data structure\*\* | A thread-safe \*\*communication primitive\*\* (async-first) |

| Waiting for an item | No built-in wait — `TryDequeue` returns `false` immediately if empty; you must poll or build your own signaling | Built-in async waiting — `await reader.ReadAsync()` or `await foreach` suspends until an item arrives, with no thread blocked/polling |

| Backpressure | None — unbounded, producers never wait | `CreateBounded(n)` makes writers `await` (asynchronously block) when full |

| Completion signal | No concept of "no more items are coming" | `Writer.Complete()` lets consumers know the stream ended, so `ReadAllAsync` can end cleanly |

| Best for | A shared collection you dip in and out of (e.g. an object pool, a work-stealing bag) | Producer/consumer pipelines, especially with `async`/`await`, where you want to \*wait efficiently\* for the next item and/or apply backpressure |



```csharp

// ConcurrentQueue: you'd have to poll or pair it with a signal (e.g. SemaphoreSlim) to "wait" for items

var queue = new ConcurrentQueue<int>();

queue.Enqueue(1);

if (queue.TryDequeue(out var value)) { /\* got it \*/ }

// If empty: TryDequeue just returns false — no way to "await the next item" natively



// Channel: waiting and backpressure come for free

var channel = Channel.CreateUnbounded<int>();

await channel.Writer.WriteAsync(1);

var value = await channel.Reader.ReadAsync(); // suspends efficiently until something arrives

```



\*\*Rule of thumb:\*\* if you just need a thread-safe bag of items you actively poll, `ConcurrentQueue<T>` is simpler and faster. If you're building a producer/consumer pipeline and want async waiting and/or backpressure, use `Channel<T>` — it's the modern .NET equivalent of a Go channel.



\---



\## Quick Mental Model Summary



\- \*\*Process/Thread\*\* — units of OS execution and isolation.

\- \*\*Task\*\* — a promise of future work; may or may not use a thread.

\- \*\*Thread pool\*\* — reuse of threads to avoid creation cost; don't block its threads.

\- \*\*Concurrency\*\* — structuring overlapping work; \*\*Parallelism\*\* — literally simultaneous execution.

\- \*\*Distributed computation\*\* — concurrency/parallelism across machines with no shared memory.

\- \*\*Colored functions\*\* — async/sync don't mix cleanly; the async-ness "infects" callers.

\- \*\*State machine\*\* — the actual compiled shape of an `async` method.

\- \*\*Lock/Mutex/Semaphore\*\* — mutual exclusion (1 holder) vs. cross-process exclusion vs. N-holder throttling.

\- \*\*Concurrent collections\*\* — prebuilt thread safety, prefer over hand-rolled locking.

\- \*\*Channels\*\* — communicate by message-passing, not shared memory; `Channel<T>` in .NET, `chan` in Go.

\- \*\*ConcurrentQueue vs Channel\*\* — a data structure you poll, vs. a pipe you can `await` and apply backpressure to.



