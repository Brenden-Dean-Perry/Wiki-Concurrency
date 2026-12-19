# Go examples

Where C# can't express a flavor directly, Go does. C#/.NET has no user-facing *stackful green thread* scheduled M:N over the pool — its lightweight answer is Tasks + `async` (stackless; see [Thread flavors](04-thread-flavors.md) for the difference). Go's goroutines are the canonical M:N green thread, and channels are its "share by communicating" primitive (the nearest C# equivalent is `System.Threading.Channels`).

## 1. Goroutine (M:N green thread)

```go
package main

import (
    "fmt"
    "sync"
)

func main() {
    var wg sync.WaitGroup
    for i := 0; i < 3; i++ {
        wg.Add(1)
        go func(id int) {        // 'go' launches a goroutine
            defer wg.Done()
            fmt.Println("goroutine", id)
        }(i)
    }
    wg.Wait()
}
```

`wg` is a `WaitGroup`: a counter that `main` waits on until every goroutine has called `Done`. Passing `i` in as `id` used to be required, because all the goroutines shared one loop variable. Since Go 1.22 each loop iteration gets its own copy, so it's no longer needed, but you'll still see it often and it's harmless.

## 2. Channel (share by communicating)

```go
ch := make(chan int)
go func() { ch <- 42 }()   // send
v := <-ch                  // receive, blocks until a value arrives
fmt.Println(v)
```

> **Why this matters:** A channel moves ownership of a value from one goroutine to another, so no shared memory is touched concurrently and no lock is needed. This is the practical face of the best-practice rule to prefer message passing over shared state.

---

← [C# examples](10-csharp-examples.md) · [Index](README.md) · [Glossary](12-glossary.md) →
