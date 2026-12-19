# Glossary

| Term                      | Meaning                                                                                                                                        |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Address space**         | The range of memory a process can see; each process has its own.                                                                               |
| **Atomic**                | An operation the hardware performs as one indivisible step, without a lock.                                                                    |
| **Blocking**              | A thread stopping to wait, doing nothing, until something it needs is ready.                                                                   |
| **Cache line**            | The fixed-size chunk (typically 64 bytes) in which the CPU moves memory between RAM and its caches.                                            |
| **Condition variable**    | A way to sleep until another thread signals that a condition may now be true.                                                                  |
| **Context switch**        | Saving one thread's CPU state and loading another's.                                                                                           |
| **Coroutine**             | A function that can pause and later resume where it left off; not necessarily a separate thread.                                               |
| **Critical section**      | Code that must not run in more than one thread at once.                                                                                        |
| **Deadlock**              | A cycle of threads each waiting on the other, forever.                                                                                         |
| **False sharing**         | Threads slowing each other down because their separate variables sit on the same cache line.                                                   |
| **Future / Task**         | An object standing for a result that isn't ready yet; you can wait on it or attach work to run when it is.                                     |
| **GIL**                   | Global interpreter lock: lets only one thread run Python code at a time in standard CPython. Optional since Python 3.13's free-threaded build. |
| **Happens-before**        | A guarantee that one thread's earlier writes are visible to another thread, set up by locks, atomics or `volatile`.                            |
| **Heap**                  | Memory for data that outlives a single function call; shared by all threads.                                                                   |
| **I/O-bound / CPU-bound** | Work that spends most of its time waiting on disk or network, versus work that spends it computing.                                            |
| **Kernel**                | The core of the operating system, which controls hardware and schedules threads.                                                               |
| **M:N**                   | M user threads running on N kernel threads.                                                                                                    |
| **Mutex / lock**          | A primitive granting one thread at a time access to a critical section.                                                                        |
| **Poison pill**           | A special "stop" item put on a work queue to tell a worker to shut down.                                                                       |
| **Preemption**            | The scheduler interrupting a thread to run another.                                                                                            |
| **Process**               | A running program with its own private address space.                                                                                          |
| **Program counter**       | The register holding the address of the next instruction: a thread's bookmark.                                                                 |
| **Race condition**        | A bug where the outcome depends on thread timing.                                                                                              |
| **Read-modify-write**     | Reading a value, changing it, and writing it back: three steps that can interleave.                                                            |
| **Registers**             | Tiny, very fast storage slots inside the CPU.                                                                                                  |
| **Scheduler**             | The part of the kernel (or a runtime) that decides which thread runs next.                                                                     |
| **Semaphore**             | A counter allowing up to N threads in at once.                                                                                                 |
| **Spurious wakeup**       | A waiting thread waking up even though nobody signalled it.                                                                                    |
| **Stack**                 | A thread's private memory for its local variables and chain of function calls.                                                                 |
| **Stackful / stackless**  | Lightweight threads with their own stack (can pause anywhere) versus compiler-built state machines (pause only at marked points).              |
| **Starvation**            | A thread that never makes progress because it never gets scheduled or never wins a lock.                                                       |
| **System call**           | A request from a program to the kernel, such as reading a file.                                                                                |
| **Thread**                | A unit of execution inside a process, sharing its memory.                                                                                      |
| **Thread pool**           | A set of reusable threads that take work items from a queue.                                                                                   |
| **User space**            | Everything outside the kernel, where ordinary programs run.                                                                                    |
| **Volatile**              | A marker telling the compiler to read a variable fresh from memory every time.                                                                 |

---

← [Go examples](11-go-examples.md) · [Index](README.md)
