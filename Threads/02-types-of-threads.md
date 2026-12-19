# Types of threads

The most fundamental split is *who manages the thread*: the operating-system kernel, or a library running in your program. A few terms first:

- **Kernel**: The core of the operating system. It controls the hardware and decides which program runs on which CPU core, and when.
- **User space**: Everywhere outside the kernel: where your program and its libraries run. Code here can't touch hardware directly; it has to ask the kernel.
- **System call**: That request to the kernel, such as "read this file" or "send this over the network."

> **What "blocking" means:** A call **blocks** when the thread that made it stops and waits, doing nothing, until the result is ready. Reading a file waits for the disk; reading from a network connection waits for data to arrive. A blocked thread can't do anything else. Much of what follows is about who notices that a thread is waiting (the kernel or a runtime) and what they do with the idle time.

## Kernel-level (OS) threads

Created and scheduled by the operating system. The kernel knows about each one, so it can place them on different CPU cores and run them truly simultaneously. A blocking system call (reading a file, waiting on a socket) blocks only that one thread. The trade-off is cost: creating a thread and switching between threads both go through the kernel, which is relatively expensive. POSIX threads (`pthreads`), Windows threads and Java platform threads are kernel threads.

## User-level threads

Created and scheduled by a runtime or library in user space; the kernel sees only one thread. Switching is very cheap because it never enters the kernel, but a single blocking call can stall *every* thread in the process, and on their own they cannot use more than one core. The early "green threads" worked this way.

|                            | Kernel threads   | User threads       |
|----------------------------|------------------|--------------------|
| Scheduled by               | OS kernel        | User-space runtime |
| True multicore parallelism | Yes              | No (alone)         |
| Cost to create / switch    | Higher           | Very low           |
| One blocking call blocks…  | just that thread | all of them        |

---

← [Overview](01-overview.md) · [Index](README.md) · [Mapping models](03-mapping-models.md) →
