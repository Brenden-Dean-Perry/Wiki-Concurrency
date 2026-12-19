# Thread flavors

Beyond the kernel/user distinction, these are the named kinds of thread you meet in practice.

| Flavor                                          | What it is                                                                                 | Seen in                                   |
|-------------------------------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------|
| **Green / virtual threads, goroutines, fibers** | Lightweight, runtime-scheduled threads you can have millions of                            | Go, Java (Loom), Erlang                   |
| **Coroutines / async tasks**                    | Cooperative: they *yield* control explicitly (`await`, `yield`) instead of being preempted | Python `asyncio`, JS promises, C# `async` |
| **Daemon vs user threads**                      | A daemon (background) thread does not keep the program alive once the main work ends       | Java, .NET, Python                        |
| **Worker threads in a pool**                    | A fixed set of reusable threads pulling tasks from a queue                                 | Thread pools / executors everywhere       |
| **Hardware threads**                            | The CPU's own concurrency — SMT / hyper-threading presents one core as two logical cores   | The silicon itself                        |

> **Not every flavor is a thread:** Coroutines, async tasks and generators are ways to *structure* overlapping work, and they often run on a single thread, taking turns at points the code marks (`await`, `yield`). They belong on this page because they solve the same problem as threads, and in practice they're often layered on top of real threads.

## Stackful vs. stackless

Lightweight threads come in two designs, and the difference explains why some languages can do things others can't:

- **Stackful** (goroutines, Java virtual threads, fibers): each one gets its own small stack, so it can pause *anywhere*, even deep inside nested function calls. Ordinary blocking-style code just works.
- **Stackless** (C# `async`, Python `asyncio`, generators): the compiler rewrites the function into a small state machine that can pause *only* at the marked points. That's cheaper, but every function on the path has to be marked `async`.

---

← [Mapping models](03-mapping-models.md) · [Index](README.md) · [How threads work](05-how-threads-work.md) →
