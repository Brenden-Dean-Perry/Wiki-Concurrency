# Mapping models

Modern systems combine both ideas, mapping user threads onto kernel threads. Three models exist. The notation **M:N** means *M* user threads running on *N* kernel threads, where M is usually much larger than N. In the same notation, many-to-one is M:1 and one-to-one is 1:1.

![Three mapping models: many-to-one maps several user threads to one kernel thread, one-to-one gives each user thread its own kernel thread, and many-to-many multiplexes many user threads onto fewer kernel threads.](images/02-mapping-models.png)

*Circles are user threads, squares are kernel threads. The number of squares is how many things can truly run at once. M:N keeps threads cheap *and* uses every core, at the cost of a more complex runtime scheduler.*

- **Many-to-one** — many user threads on one kernel thread. Simple and fast to switch, but no parallelism and one blocking call stalls everything.
- **One-to-one** — each user thread gets its own kernel thread. The default on Linux, Windows and the JVM. True parallelism; the limit is that thousands of them get expensive.
- **Many-to-many (M:N)** — many user threads multiplexed onto a smaller pool of kernel threads. The model behind Go's goroutines, Erlang processes and Java's virtual threads.

---

← [Types of threads](02-types-of-threads.md) · [Index](README.md) · [Thread flavors](04-thread-flavors.md) →
