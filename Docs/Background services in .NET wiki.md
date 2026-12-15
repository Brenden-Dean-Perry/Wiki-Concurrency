# Background services in .NET: wiki

Last updated: December 14, 2026

A background service is code that runs inside your app's host for the app's whole lifetime, outside any single request, and it is fire-and-forget by design: it reports outcomes through side effects, not return values. This wiki explains the built-in .NET options, shows a runnable example of each, and compares them with the alternatives (Hangfire, Quartz.NET, Azure Functions, separate workers). Examples target .NET 8 or later.

## How hosting works

The .NET Generic Host (`Host.CreateApplicationBuilder`, or `WebApplication.CreateBuilder` in ASP.NET Core) starts every registered `IHostedService` at startup, in registration order, and stops them in reverse order at shutdown.

- **`IHostedService`** has two methods, `StartAsync` and `StopAsync`. You own all the logic. Use it for short startup or shutdown work.
- **`BackgroundService`** is an abstract class that implements `IHostedService`. You override one method, `ExecuteAsync(CancellationToken)`, which runs for the life of the app. Use it for loops, timers and queue consumers.
- **`IHostedLifecycleService`** (.NET 8+) adds `StartingAsync`, `StartedAsync`, `StoppingAsync` and `StoppedAsync` hooks around the same lifecycle.

Register any of them with `services.AddHostedService<T>()`. The host creates one instance as a **singleton**, so it cannot take scoped dependencies such as `DbContext` directly.

## Fire-and-forget, not request/response

`ExecuteAsync` returns a `Task` that represents the service's lifetime. Nobody awaits it for a value, so a background service has no return value for callers. Results leave the service in one of four ways:

1. **Side effects:** write to a database, publish a message, send an email, call an API.
2. **Shared state:** update a thread-safe singleton (a cache or a status object) that other code reads.
3. **Job records:** the caller gets a job ID, the service updates the job's status row, and the client polls or is notified (webhook, SignalR).
4. **In-process completion signals:** a work item carries a `TaskCompletionSource`, so the producer can await the outcome. This works only inside one process and loses the result on restart.

If a caller needs the answer before it can continue, do the work in the request instead.

## Lifecycle at a glance

| Phase | What happens | What you must do |
| --- | --- | --- |
| Startup | The host calls `StartAsync` on each service in order. For `BackgroundService`, `ExecuteAsync` is started and the host moves on at its first `await`. | Do slow setup before the first `await` only if it must finish before the next service starts. |
| Running | Your loop runs on the thread pool. | Catch exceptions inside the loop. Respect the cancellation token. |
| Shutdown | The host cancels the token, then waits for `StopAsync` to finish, up to `HostOptions.ShutdownTimeout` (30 seconds by default). | Stop pulling new work, finish or abandon in-flight work, and return before the timeout. |
| Unhandled exception | Since .NET 6 the default `BackgroundServiceExceptionBehavior` is `StopHost`, so the whole app stops. | Handle errors yourself, or set the behavior to `Ignore` deliberately. |

## Decision guide

Pick the simplest approach that survives the failures you care about: work down the list and stop at the first yes.

| # | Question | If yes, use |
| --- | --- | --- |
| 1 | Does the caller need the answer before it can continue? | Do it inside the request. No background service needed. |
| 2 | Must it run once, when the app starts or stops? | Startup or shutdown task: `IHostedLifecycleService` (Pattern 4) |
| 3 | Is it message-driven, and must the work survive restarts? | Broker consumer: Service Bus, RabbitMQ, Kafka (Pattern 3) |
| 4 | Is it on a cron or calendar schedule, or must it run once across instances? | External scheduler: Hangfire, Quartz.NET, Kubernetes CronJob |
| 5 | Is it triggered by a request, with the result stored for later? | Channel queue worker: `BackgroundService` + `Channel<T>` (Pattern 2) |
| 6 | Otherwise, does it repeat at a fixed interval? | Timed service: `PeriodicTimer` (Pattern 1) |

Questions 3 and 4 are the durability checks. If you answer yes to either, the built-in in-memory patterns are not enough on their own, and the Comparison table below shows what each external option adds.

## Pattern 1: timed job

A timed job runs the same work at a fixed interval, such as expiring sessions every 5 minutes, refreshing a cache, or polling an external API. Use a `BackgroundService` with a `PeriodicTimer`.

```csharp
public sealed class SessionCleanupService(
    IServiceScopeFactory scopeFactory,
    ILogger<SessionCleanupService> logger) : BackgroundService
{
    private static readonly TimeSpan Interval = TimeSpan.FromMinutes(5);

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // Run once at startup, then on every tick.
        using var timer = new PeriodicTimer(Interval);
        do
        {
            try
            {
                // The service is a singleton, so create a scope per run.
                await using var scope = scopeFactory.CreateAsyncScope();
                var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

                var removed = await db.Sessions
                    .Where(s => s.ExpiresAt < DateTime.UtcNow)
                    .ExecuteDeleteAsync(stoppingToken);

                logger.LogInformation("Removed {Count} expired sessions", removed);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                // One bad run must not kill the loop (or the host).
                logger.LogError(ex, "Session cleanup failed");
            }
        }
        while (await timer.WaitForNextTickAsync(stoppingToken));
    }
}

// Program.cs
builder.Services.AddHostedService<SessionCleanupService>();
```

Three details make this version safe:

- **`PeriodicTimer` waits for the previous tick.** `WaitForNextTickAsync` is only called after the work finishes, so runs never overlap. A slow run delays the next one instead of stacking up.
- **The catch filter excludes `OperationCanceledException`.** Shutdown cancels the token. Letting that exception escape ends the loop cleanly instead of logging a false error.
- **A scope is created per run.** This gives you fresh scoped services (`DbContext`) and disposes them after each run.

**Use it for:** cleanup, cache warming, polling, heartbeats, periodic reports where missing a run is harmless.

| Pros | Cons |
| --- | --- |
| No extra packages, a few lines of code | Interval only: no cron expressions, no calendar rules ("weekdays at 08:00") |
| No overlapping runs by default | The timer resets on every restart, so a missed run is not made up |
| Runs in-process with full access to your DI container | Runs on every instance, so scaling out to 5 pods runs it 5 times |
| Cancellation and shutdown are built in | No retry, history or dashboard unless you build them |

## Pattern 2: in-memory queue worker

An in-memory queue lets a request hand off slow work and return immediately. The endpoint writes a work item into a `Channel<T>`, and a `BackgroundService` reads items and processes them. Use it when the work is slow (report generation, image resizing, sending email) and losing a few items on a crash is acceptable.

```csharp
public sealed record ReportJob(Guid Id, string CustomerId);

public interface IJobQueue
{
    ValueTask EnqueueAsync(ReportJob job, CancellationToken ct = default);
    IAsyncEnumerable<ReportJob> DequeueAllAsync(CancellationToken ct);
}

public sealed class JobQueue : IJobQueue
{
    // Bounded: a full queue makes producers wait instead of exhausting memory.
    private readonly Channel<ReportJob> _channel =
        Channel.CreateBounded<ReportJob>(new BoundedChannelOptions(100)
        {
            FullMode = BoundedChannelFullMode.Wait,
            SingleReader = true
        });

    public ValueTask EnqueueAsync(ReportJob job, CancellationToken ct = default)
        => _channel.Writer.WriteAsync(job, ct);

    public IAsyncEnumerable<ReportJob> DequeueAllAsync(CancellationToken ct)
        => _channel.Reader.ReadAllAsync(ct);
}

public sealed class ReportWorker(
    IJobQueue queue,
    IServiceScopeFactory scopeFactory,
    ILogger<ReportWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var job in queue.DequeueAllAsync(stoppingToken))
        {
            try
            {
                await using var scope = scopeFactory.CreateAsyncScope();
                var jobs = scope.ServiceProvider.GetRequiredService<IJobStore>();
                var reports = scope.ServiceProvider.GetRequiredService<IReportBuilder>();

                await jobs.SetStatusAsync(job.Id, JobStatus.Running);
                var url = await reports.BuildAsync(job.CustomerId, stoppingToken);
                await jobs.CompleteAsync(job.Id, url);   // the "result" lives here
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                logger.LogError(ex, "Report job {JobId} failed", job.Id);
                // record failure so the client can see it
            }
        }
    }
}

// Program.cs
builder.Services.AddSingleton<IJobQueue, JobQueue>();
builder.Services.AddHostedService<ReportWorker>();

app.MapPost("/reports", async (ReportRequest req, IJobQueue queue, IJobStore jobs) =>
{
    var id = await jobs.CreateAsync(req.CustomerId);          // status = Queued
    await queue.EnqueueAsync(new ReportJob(id, req.CustomerId));
    return Results.Accepted($"/reports/{id}", new { id });     // 202 + status URL
});

app.MapGet("/reports/{id:guid}", async (Guid id, IJobStore jobs) =>
    await jobs.GetAsync(id) is { } job ? Results.Ok(job) : Results.NotFound());
```

This is how a fire-and-forget service still gives callers a result: the POST returns `202 Accepted` with a status URL, the worker updates a job record, and the client polls the GET endpoint. `IJobStore` is any persistent store, such as a table with `Id`, `Status`, `ResultUrl` and `Error` columns.

**Use it for:** offloading slow work from requests, smoothing traffic bursts, single-process pipelines.

| Pros | Cons |
| --- | --- |
| Fast to build, no infrastructure | Queue contents are lost on restart or crash |
| Bounded channel gives natural back-pressure | One process only: with several instances, each has its own queue |
| Typed, async, allocation-friendly | No retries, dead-letter queue or visibility into queue depth unless you add them |
| Request returns in milliseconds | In-flight jobs are cut off at shutdown unless they finish within the timeout |

The jobs table above is what makes polling possible, and it also lets you re-enqueue unfinished jobs at startup. If you need that for correctness, move to Pattern 3.

## Pattern 3: durable message consumer

A durable consumer reads work from an external broker (Azure Service Bus, RabbitMQ, Kafka, SQS). The broker stores messages, so they survive restarts, and it redelivers a message when a consumer fails. Use it when work must not be lost or must be shared across several instances.

The example uses the Azure Service Bus SDK (`Azure.Messaging.ServiceBus`). The shape is the same for other brokers: connect, handle messages, acknowledge on success, and release on failure.

```csharp
public sealed class OrderConsumer(
    ServiceBusClient client,
    IServiceScopeFactory scopeFactory,
    ILogger<OrderConsumer> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await using var processor = client.CreateProcessor("orders", new ServiceBusProcessorOptions
        {
            MaxConcurrentCalls = 4,          // parallel handlers per instance
            AutoCompleteMessages = false     // we acknowledge explicitly
        });

        processor.ProcessMessageAsync += async args =>
        {
            var order = args.Message.Body.ToObjectFromJson<OrderPlaced>();

            await using var scope = scopeFactory.CreateAsyncScope();
            var handler = scope.ServiceProvider.GetRequiredService<IOrderHandler>();

            await handler.HandleAsync(order, args.CancellationToken);   // must be idempotent
            await args.CompleteMessageAsync(args.Message, args.CancellationToken);
        };

        processor.ProcessErrorAsync += args =>
        {
            logger.LogError(args.Exception, "Service Bus error from {Source}", args.ErrorSource);
            return Task.CompletedTask;
        };

        await processor.StartProcessingAsync(stoppingToken);

        try { await Task.Delay(Timeout.Infinite, stoppingToken); }
        catch (OperationCanceledException) { }

        await processor.StopProcessingAsync();   // waits for in-flight handlers
    }
}

// Program.cs
builder.Services.AddSingleton(_ => new ServiceBusClient(
    builder.Configuration.GetConnectionString("ServiceBus")));
builder.Services.AddHostedService<OrderConsumer>();
```

If the handler throws, the SDK abandons the message, the broker delivers it again, and after the maximum delivery count (10 by default) it moves to the dead-letter queue for inspection. That is why the handler must be **idempotent**: the same message can arrive more than once.

Results still do not flow back to a caller. The usual pattern is for the handler to write to a database and publish a follow-up event (for example `OrderConfirmed`), which other consumers or a notification service pick up.

**Use it for:** order processing, integrations between services, anything with a cost for lost or duplicated work, and anything that must scale across instances.

| Pros | Cons |
| --- | --- |
| Messages survive restarts and crashes | Requires and pays for a broker, plus operations and monitoring |
| Built-in retries, dead-lettering, delayed delivery | At-least-once delivery, so handlers must be idempotent |
| Competing consumers: add instances to add throughput | Ordering is limited (sessions or partitions needed) |
| Decouples producers from consumers | Local development and testing take more setup |

## Pattern 4: startup and shutdown tasks

Some background work is not a loop: it runs once when the app starts or once when it stops. Implement `IHostedService` (or `IHostedLifecycleService` on .NET 8+) and finish the work inside `StartAsync` or `StopAsync`.

```csharp
public sealed class StartupTasks(
    IServiceScopeFactory scopeFactory,
    ILogger<StartupTasks> logger) : IHostedLifecycleService
{
    // Runs before any other service's StartAsync.
    public async Task StartingAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        await db.Database.MigrateAsync(ct);
        logger.LogInformation("Migrations applied");
    }

    public Task StartAsync(CancellationToken ct) => Task.CompletedTask;
    public Task StartedAsync(CancellationToken ct) => Task.CompletedTask;
    public Task StoppingAsync(CancellationToken ct) => Task.CompletedTask;

    public async Task StopAsync(CancellationToken ct)
    {
        // Flush buffers, deregister from service discovery, and so on.
        await Task.CompletedTask;
    }

    public Task StoppedAsync(CancellationToken ct) => Task.CompletedTask;
}

// Program.cs: register it before the services that depend on its work.
builder.Services.AddHostedService<StartupTasks>();
```

`StartAsync` blocks startup until it returns, so the app does not accept traffic until the work is done. That is the point for migrations or cache warming, and a trap for anything slow or flaky. Put a timeout on external calls, or move the work into a `BackgroundService` and expose readiness through a health check.

**Use it for:** database migrations, warming caches, loading configuration, registering with a service registry, flushing buffers at shutdown.

| Pros | Cons |
| --- | --- |
| Ordered, predictable start and stop | A slow or failing `StartAsync` delays or prevents startup |
| Simple, no loop or timer to reason about | With several instances, every instance runs the work (migrations need a lock or a separate job) |
| Runs inside the app, so DI works as usual | Shutdown work is limited by `ShutdownTimeout`; a crash skips it |

## Shared rules for every hosted service

These four rules apply to all patterns above.

**1. Create a scope per unit of work.** Hosted services are singletons. Injecting a scoped service such as `DbContext` fails at startup in development (scope validation) or causes a long-lived, non-thread-safe instance in production. Inject `IServiceScopeFactory` and create a scope per run or per message.

**2. Never let an exception escape the loop.** An unhandled exception in `ExecuteAsync` stops the service, and by default stops the whole host. Wrap each unit of work in `try`/`catch`, log, and continue. Exclude `OperationCanceledException` so shutdown stays quiet. If you want a failed service to leave the host running, set the behavior explicitly:

```csharp
builder.Services.Configure<HostOptions>(o =>
    o.BackgroundServiceExceptionBehavior = BackgroundServiceExceptionBehavior.Ignore);
```

**3. Honor the cancellation token everywhere.** Pass `stoppingToken` to every awaited call (database, HTTP, delays). On shutdown the host waits `ShutdownTimeout` (30 seconds by default) and then abandons whatever is still running. Raise it if your jobs legitimately take longer:

```csharp
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(60));
```

**4. Do not block the start of the host.** For a `BackgroundService`, everything before the first real `await` in `ExecuteAsync` runs synchronously during startup. Heavy synchronous setup delays the app. Start the loop with `await Task.Yield()` first if you need to do slow setup that should not block other services.

### Observability

A background service has no HTTP response to show success or failure, so build visibility in from the start:

- Log the start, the end and the outcome of each run, with the duration and a count of items processed.
- Add a health check that reports the time of the last successful run, so an orchestrator can tell a stuck service from a healthy one.
- Emit metrics for queue depth and processing latency if there is a queue.

### Testing

`BackgroundService` is easiest to test when the work is in a separate class. Keep `ExecuteAsync` as a thin loop that calls an `IReportBuilder`-style dependency, and unit test that dependency directly. For the loop itself, start the service with a fake `TimeProvider` (`new PeriodicTimer(interval, timeProvider)` is supported since .NET 8), call `StartAsync`, advance the clock, and assert on what the fakes received.

## Alternatives and when they beat a hosted service

The built-in services cover in-process loops and queues. Reach for one of these when you need durability, scheduling rules, or independent scaling.

### Hangfire

A library that stores jobs in a database (SQL Server, PostgreSQL and others) and runs them on worker threads in your app. It supports fire-and-forget jobs, delayed jobs, recurring jobs with cron expressions, and continuations, and it ships a dashboard.

```csharp
BackgroundJob.Enqueue<IReportBuilder>(x => x.BuildAsync(customerId, CancellationToken.None));
RecurringJob.AddOrUpdate<ICleanup>("cleanup", x => x.RunAsync(), Cron.Hourly);
```

- **Pros:** persistent jobs, automatic retries, dashboard, cron, runs once across many instances.
- **Cons:** needs a database and a package, job arguments must be serializable, and some features (batches, extra dashboard tools) are in the paid edition.

### Quartz.NET

A full scheduler with cron triggers, calendars (skip holidays), misfire handling and clustering through a database job store.

- **Pros:** the most expressive scheduling rules, clustered execution with a persistent store, mature.
- **Cons:** more concepts to learn (jobs, triggers, listeners), more configuration, no built-in dashboard. It schedules work, but it is not a work queue.

### Azure Functions or AWS Lambda

Serverless functions triggered by a timer, a queue message, or an HTTP call. The platform handles scaling, retries and hosting.

- **Pros:** no worker process to run, scales to zero, billing per execution, queue and timer triggers built in.
- **Cons:** cold starts, execution time limits on some plans, a different deployment and debugging model, and vendor lock-in.

### A separate Worker Service

The same `BackgroundService` code in its own project (`dotnet new worker`), deployed as its own process, container or Windows service.

- **Pros:** scales and deploys independently of the web app, so a heavy job cannot starve request handling, and it can restart without dropping web traffic.
- **Cons:** one more deployable to build, monitor and secure.

### Kubernetes CronJob or OS scheduler

The platform starts a short-lived process on a schedule, runs it to completion, and exits.

- **Pros:** exactly one run per schedule regardless of app instances, resource limits per job, no idle process.
- **Cons:** process start-up cost on every run, and you handle overlap, retries and alerting through the platform.

### `Task.Run` or an unawaited call in a request

Starting work with `_ = Task.Run(...)` inside a controller looks like a background service but is not one.

- **Pros:** one line.
- **Cons:** the host does not know about the work, so it is killed without warning at shutdown. Exceptions are swallowed, scoped services have been disposed when the request ends, and there is no cancellation or back-pressure. Use Pattern 2 instead.

## Comparison

The built-in patterns win on simplicity, the external options win on durability and scheduling. "Survives restart" means queued or scheduled work is not lost when the process stops.

| Approach | Survives restart | Extra infrastructure | Scheduling rules | Retries | Safe with multiple instances | Best for |
| --- | --- | --- | --- | --- | --- | --- |
| `BackgroundService` + `PeriodicTimer` | No | None | Fixed interval | Manual | No, runs on each instance | Cleanup, polling, cache refresh |
| `BackgroundService` + `Channel<T>` | No | None | None | Manual | No, queue per instance | Offloading slow work from requests |
| Broker consumer (Service Bus, RabbitMQ, Kafka) | Yes | Message broker | Broker-dependent | Built in | Yes, competing consumers | Critical or high-volume work |
| `IHostedService` start/stop | Not applicable | None | Once per start or stop | Manual | Runs on each instance | Migrations, warm-up, flush |
| Hangfire | Yes | Database | Cron, delay, continuation | Built in | Yes | Jobs with a dashboard and retries |
| Quartz.NET | Yes (with a job store) | Database for clustering | Cron, calendars | Configurable | Yes (clustered) | Complex schedules |
| Azure Functions / Lambda | Yes | Cloud platform | Timer, queue and HTTP triggers | Platform-provided | Yes | Event-driven work, no servers to manage |
| Separate Worker Service | Depends on its pattern | Another deployable | Same as the patterns above | Same as above | Depends on its pattern | Heavy or independently scaled work |
| Kubernetes CronJob | Yes | Kubernetes | Cron | Platform-provided | Yes, one run per schedule | Periodic batch jobs |
| `Task.Run` in a request | No | None | None | None | Not applicable | Nothing: avoid it |

## Checklist and common mistakes

Before shipping a background service, confirm each item:

- [ ] Scoped dependencies are resolved through `IServiceScopeFactory`, one scope per unit of work.
- [ ] Every unit of work is wrapped in `try`/`catch` that logs and continues, and excludes `OperationCanceledException`.
- [ ] `stoppingToken` is passed to every awaited call.
- [ ] The longest job finishes within `ShutdownTimeout`, or the timeout is raised on purpose.
- [ ] Handlers are idempotent if delivery can repeat (brokers, retries after a crash).
- [ ] Work that must not be lost is stored durably (broker or database), not only in memory.
- [ ] The service is safe if three instances run it at once, or it is deliberately restricted to one.
- [ ] Queues are bounded, so a slow consumer cannot exhaust memory.
- [ ] Each run logs its outcome, and a health check or metric shows when the service has stalled.

The mistakes below account for most production incidents with background services:

| Mistake | What happens | Fix |
| --- | --- | --- |
| Injecting `DbContext` into the constructor | Startup error, or one shared context used from many threads | Create a scope per run |
| `Thread.Sleep` or `.Result` in `ExecuteAsync` | Startup hangs and shutdown cannot cancel | Use `await Task.Delay(..., ct)` or `PeriodicTimer` |
| `while (true)` with no token | The service ignores shutdown and is killed after the timeout | `while (!stoppingToken.IsCancellationRequested)` or `await foreach` with the token |
| Exception in the loop | The host stops (default behavior since .NET 6) | Catch inside the loop |
| Unbounded `Channel` or list | Memory grows when producers outpace the consumer | Use `CreateBounded` |
| Assuming one instance | Timers fire N times, queues split across instances | Use a broker, a distributed lock, or a CronJob |
| Awaiting slow work in `StartAsync` | The app does not start serving traffic | Move it into a `BackgroundService` and expose a readiness check |
