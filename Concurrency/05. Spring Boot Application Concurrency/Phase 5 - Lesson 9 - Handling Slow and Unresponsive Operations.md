# Phase 5 — Lesson 9: Handling Slow and Unresponsive Operations

<br>

## 1. What You Will Learn

So far, you have learned how Spring Boot handles concurrent requests, how to use background threads, manage thread pools, and protect shared state.

Now let's look at a problem every real application eventually faces:

**What happens when an operation takes much longer than expected—or never responds at all?**

Imagine your Turf application needs to send an SMS, call a payment provider, fetch information from another service, or generate a report. What if one of those operations takes 30 seconds? What if the provider stops responding?

If you do not handle these situations, threads can remain occupied for too long, requests can become slow, and your application can run out of capacity.

In this lesson, you will learn:

- Why timeouts are essential.
- How to configure timeouts for blocking operations.
- What interruption means in Java.
- How to cancel tasks using `Future`.
- Why cancellation is cooperative.
- How to use timeouts with `CompletableFuture`.
- What graceful degradation means.
- How to avoid keeping threads occupied unnecessarily.

By the end, you will build a resilient external-service aggregator.

<br>

## 2. Why Are Slow Operations Dangerous?

Imagine your Spring Boot application has 100 request threads available.

Now 100 requests arrive. Each request calls an external service that takes 60 seconds.

```text
Request 1   -> waiting for external service
Request 2   -> waiting for external service
Request 3   -> waiting for external service
...
Request 100 -> waiting for external service
```

All 100 request threads are occupied. Another customer's request may have to wait because no request thread is available.

This is called **thread exhaustion**: too many threads are occupied, leaving insufficient capacity for new work.

The external service may be the problem, but your application is affected too.

One important way to reduce this risk is to use sensible timeouts.

<br>

## 3. What Is a Timeout?

A timeout is the maximum amount of time you are willing to wait for an operation.

```text
Call SMS provider
      |
      v
Wait up to 3 seconds
      |
      +---- Provider responds in 1 second
      |         -> Continue normally
      |
      +---- Provider does not respond in 3 seconds
                -> Stop waiting and handle timeout
```

A timeout does not guarantee that the remote service stops working. It means your application stops waiting according to the timeout behavior of the API or client you use.

Keep these concepts separate:

- **Waiting timeout:** your code stops waiting after a limit.
- **Operation cancellation:** your code asks the operation to stop.
- **Remote cancellation:** the remote system actually stops processing.

These are not automatically the same thing.

<br>

## 4. Configure Timeouts for Blocking Operations

When your application calls an external HTTP service, configure timeouts in the HTTP client.

For example, with Java's built-in `HttpClient`:

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

public class ExternalApiClient {

    private final HttpClient httpClient =
            HttpClient.newBuilder()
                    .connectTimeout(Duration.ofSeconds(2))
                    .build();

    public String callExternalService() throws Exception {

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://example.com/api"))
                .timeout(Duration.ofSeconds(3))
                .GET()
                .build();

        HttpResponse<String> response =
                httpClient.send(
                        request,
                        HttpResponse.BodyHandlers.ofString()
                );

        return response.body();
    }
}
```

Understand the two settings:

```java
.connectTimeout(Duration.ofSeconds(2))
```

Limits how long the client waits to establish a connection.

```java
.timeout(Duration.ofSeconds(3))
```

Sets a timeout for the HTTP request.

A connection timeout and a request timeout protect against different waiting situations. Exact options depend on the HTTP client you use.

<br>

## 5. What Is Interruption in Java?

Java provides a cooperative mechanism for asking a thread to stop what it is doing: **interruption**.

Another thread can request interruption:

```java
workerThread.interrupt();
```

This does not forcibly kill the thread. It sets the thread's interrupted status. Blocking methods such as `Thread.sleep()` may respond by throwing `InterruptedException`.

Example:

```java
public void performWork() throws InterruptedException {

    for (int i = 1; i <= 10; i++) {
        System.out.println("Working... " + i);
        Thread.sleep(1000);
    }
}
```

If another thread interrupts this thread while it is sleeping, `Thread.sleep()` throws `InterruptedException`.

Interruption is cooperative because your code must respond to the request. If a method is doing a long calculation without checking interruption, it may continue running.

<br>

## 6. How Should You Handle InterruptedException?

Consider this:

```java
public void process() {

    try {
        Thread.sleep(5000);

    } catch (InterruptedException exception) {
        exception.printStackTrace();
    }

    System.out.println("Processing continues...");
}
```

There is a problem. When `InterruptedException` is thrown, Java clears the thread's interrupted status. If you catch the exception and ignore it, you may lose the cancellation signal.

A common approach is to restore the interrupted status and exit:

```java
public void process() {

    try {
        Thread.sleep(5000);

    } catch (InterruptedException exception) {
        Thread.currentThread().interrupt();
        return;
    }

    System.out.println("Processing continues...");
}
```

Another valid approach is to let the exception propagate:

```java
public void process() throws InterruptedException {
    Thread.sleep(5000);
}
```

Choose the approach that fits the method's contract.

**Do not catch `InterruptedException` and silently continue as if nothing happened.**

<br>

## 7. Cancel a Background Task with Future

When you submit work using `ExecutorService.submit()`, you receive a `Future`.

A `Future` represents the result of work that may complete later. It also lets you request cancellation.

```java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<?> future = executor.submit(() -> {

    try {
        for (int i = 1; i <= 10; i++) {
            System.out.println("Working... " + i);
            Thread.sleep(1000);
        }

    } catch (InterruptedException exception) {
        Thread.currentThread().interrupt();
        System.out.println("Task was interrupted");
    }
});
```

Request cancellation:

```java
future.cancel(true);
```

`true` asks the executor to interrupt the thread executing the task, if the task has started.

It does not guarantee that the task stops immediately. The task must respond to interruption.

| Call | Meaning |
|---|---|
| `cancel(false)` | Request cancellation without interrupting a task that is already running |
| `cancel(true)` | Request cancellation and attempt to interrupt the running task |

Cancellation is a request, not a forceful kill.

<br>

## 8. A More Complete Cancellation Example

Let's build a service that starts a long-running report task.

```java
package com.example.springbootconcurrency.service;

import org.springframework.stereotype.Service;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

@Service
public class ReportService {

    private final ExecutorService executor =
            Executors.newSingleThreadExecutor();

    public Future<?> generateReport() {

        return executor.submit(() -> {

            try {
                for (int i = 1; i <= 20; i++) {

                    if (Thread.currentThread().isInterrupted()) {
                        System.out.println("Report generation cancelled");
                        return;
                    }

                    System.out.println("Generating report section " + i);
                    Thread.sleep(1000);
                }

                System.out.println("Report generated successfully");

            } catch (InterruptedException exception) {
                Thread.currentThread().interrupt();
                System.out.println("Report generation interrupted");
            }
        });
    }
}
```

The task checks:

```java
Thread.currentThread().isInterrupted()
```

This checks whether the current thread has an interruption request. The task also handles interruption from `Thread.sleep()`.

A controller could start the task and return a task identifier in a more complete design. For this lesson, you can test the service directly or add a small controller that stores the returned `Future` so another endpoint can request cancellation.

**Production design note:** Avoid creating unmanaged executors inside Spring services without a lifecycle plan. Prefer a configured Spring-managed executor, or provide proper shutdown handling for an executor you create yourself. We covered thread-pool configuration in Lesson 4.

<br>

## 9. Timeouts with CompletableFuture

You learned `CompletableFuture` in Lesson 5. It also provides useful timeout operations.

### 9.1 orTimeout

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            try {
                Thread.sleep(5000);
            } catch (InterruptedException exception) {
                Thread.currentThread().interrupt();
                throw new RuntimeException(exception);
            }

            return "Payment provider response";

        });

future.orTimeout(2, TimeUnit.SECONDS);
```

This completes the `CompletableFuture` exceptionally with a timeout if it has not completed within two seconds.

You can handle the result:

```java
future
    .thenAccept(System.out::println)
    .exceptionally(exception -> {
        System.out.println("Operation failed or timed out");
        return null;
    });
```

### 9.2 completeOnTimeout

Sometimes you want a fallback value instead of an exceptional timeout.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            try {
                Thread.sleep(5000);
            } catch (InterruptedException exception) {
                Thread.currentThread().interrupt();
                throw new RuntimeException(exception);
            }

            return "Live payment provider status";

        });

future.completeOnTimeout(
        "Payment provider temporarily unavailable",
        2,
        TimeUnit.SECONDS
);
```

If the original result is not ready within two seconds, the future is completed with the fallback value.

### Important distinction

`orTimeout()` and `completeOnTimeout()` control completion of the `CompletableFuture`.

They do not guarantee that the underlying blocking operation or remote request is stopped.

For example, the supplier may still be sleeping or waiting for an external service after the future has timed out. The worker thread may remain occupied.

To stop the underlying work, the operation itself needs a cancellation mechanism, such as a request timeout supported by the HTTP client or cooperative interruption in your task.

**A timeout on a future is not automatically cancellation of the work producing that future.**

<br>

## 10. Graceful Degradation

Sometimes an external service is unavailable, but you can still provide a useful response.

This is called **graceful degradation**.

Imagine your Turf dashboard needs three pieces of information:

1. Booking count.
2. Revenue summary.
3. Weather information.

The booking count and revenue summary are available, but the weather service is down.

Should the entire dashboard fail? Not necessarily.

You could return the available data and a fallback for weather:

```json
{
  "bookingCount": 42,
  "revenue": 85000,
  "weather": "Weather information temporarily unavailable"
}
```

The application still provides useful information.

Graceful degradation means that when one dependency fails, the whole feature does not necessarily have to fail.

The fallback must be honest. Do not present stale or unavailable data as if it were live and accurate.

<br>

## 11. Combining Parallel Work, Timeouts, and Fallbacks

Imagine a dashboard service that calls three independent services. For this example, we will simulate the calls.

```java
@Service
public class DashboardService {

    private final Executor dashboardExecutor;

    public DashboardService(
            @Qualifier("dashboardExecutor") Executor dashboardExecutor
    ) {
        this.dashboardExecutor = dashboardExecutor;
    }

    public CompletableFuture<String> getBookingSummary() {
        return CompletableFuture.supplyAsync(() -> {
            sleep(500);
            return "42 bookings";
        }, dashboardExecutor);
    }

    public CompletableFuture<String> getRevenueSummary() {
        return CompletableFuture.supplyAsync(() -> {
            sleep(700);
            return "Revenue: 85000";
        }, dashboardExecutor);
    }

    public CompletableFuture<String> getWeatherSummary() {
        return CompletableFuture.supplyAsync(() -> {
            sleep(5000);
            return "Sunny";
        }, dashboardExecutor)
        .completeOnTimeout(
                "Weather temporarily unavailable",
                2,
                TimeUnit.SECONDS
        );
    }

    private void sleep(long milliseconds) {
        try {
            Thread.sleep(milliseconds);
        } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(exception);
        }
    }
}
```

Combine the results:

```java
public CompletableFuture<List<String>> getDashboard() {

    CompletableFuture<String> bookings = getBookingSummary();
    CompletableFuture<String> revenue = getRevenueSummary();
    CompletableFuture<String> weather = getWeatherSummary();

    return CompletableFuture.allOf(bookings, revenue, weather)
            .thenApply(ignored -> List.of(
                    bookings.join(),
                    revenue.join(),
                    weather.join()
            ));
}
```

The weather result has a fallback if it takes too long. The other two results can still be returned.

For this simple example, the three tasks run using a dedicated executor.

**Remember:** the weather supplier may continue running after its future has completed with the fallback. The timeout does not automatically free the worker thread.

<br>

## 12. Practical Exercises

Complete these exercises before moving to the mini-project.

### Exercise 1 — Understand interruption

Create a method that sleeps for 10 seconds. Run it on a background thread and interrupt that thread after two seconds. Observe what happens.

### Exercise 2 — Handle InterruptedException

Modify your method so it restores the interrupted status and exits. Explain why silently ignoring `InterruptedException` is dangerous.

### Exercise 3 — Cancel a Future

Submit a long-running task to an executor. After two seconds, call `future.cancel(true)`. Make the task respond to interruption.

### Exercise 4 — CompletableFuture timeout

Create a future that takes five seconds to complete. Apply `orTimeout(2, TimeUnit.SECONDS)`. Observe the exceptional completion.

Then try `completeOnTimeout("Fallback", 2, TimeUnit.SECONDS)`. Compare the behavior.

### Exercise 5 — Timeout vs cancellation

Create a `CompletableFuture` whose supplier sleeps for five seconds. Apply a two-second timeout. Observe whether the supplier itself stops running when the future times out.

This exercise is important: understand the difference between stopping the wait and stopping the underlying work.

<br>

## 13. Mini-Project — Resilient External Service Aggregator

Build a Spring Boot service that simulates calls to three external providers:

- Payment provider.
- SMS provider.
- Weather provider.

Do not integrate real providers yet.

### Requirements

**1. Separate external-service methods**

Create methods that simulate each external call. Give each method a configurable delay so you can simulate fast and slow providers.

**2. Use a dedicated executor**

Use a Spring-managed `ThreadPoolTaskExecutor` for these background operations. Do not use the common ForkJoinPool for this exercise.

**3. Apply timeouts**

Give each simulated operation a reasonable timeout. Use the timeout mechanism appropriate to the operation.

**4. Handle interruption**

Make simulated blocking tasks respond to interruption where applicable. Restore the interrupted status when catching `InterruptedException`.

**5. Add fallback behavior**

If weather information is too slow, return a fallback message.

If an operation is essential, such as a payment authorization, do not pretend it succeeded when it timed out. Return an appropriate failure or pending status.

**6. Expose an API**

Create an endpoint such as:

```text
GET /api/dashboard/resilient
```

It should return available results and clearly identify unavailable information.

### Acceptance Criteria

Your project is complete when:

- Independent provider calls can run concurrently.
- A slow provider does not make every other result unavailable.
- Timeouts are applied.
- You understand whether each timeout stops waiting, cancels local work, or asks an HTTP client to stop a request.
- Interrupted tasks respond appropriately.
- Fallback values are clearly identified.
- The executor is configured and managed by Spring.
- Your API does not report a payment as successful merely because it timed out.

<br>

## 14. Common Mistakes to Avoid

1. **Making external calls without timeouts:** a slow dependency can occupy threads for too long.
2. **Confusing connection timeout with request timeout:** they protect different parts of the operation.
3. **Assuming interrupt forcibly kills a thread:** interruption is cooperative.
4. **Ignoring InterruptedException:** this can discard a cancellation signal.
5. **Assuming Future.cancel(true) guarantees immediate cancellation:** the task must respond to interruption.
6. **Assuming CompletableFuture.orTimeout stops its supplier:** it does not guarantee that the underlying work stops.
7. **Returning fake success after a timeout:** a timed-out payment request may have an unknown outcome.
8. **Using fallback values without identifying them:** users and downstream code should know when information is unavailable.
9. **Creating unmanaged executors:** make sure background executors have a clear lifecycle and shutdown strategy.

<br>

## 15. Interview Questions

**Q1. Why are timeouts important?**

They limit how long your application waits for an operation and help prevent threads from remaining occupied indefinitely.

**Q2. What is the difference between a connection timeout and a request timeout?**

A connection timeout limits how long it takes to establish a connection. A request timeout limits how long the client allows the request operation to take.

**Q3. Does Thread.interrupt() kill a thread?**

No. It requests interruption. The running code must respond to it.

**Q4. What does Future.cancel(true) do?**

It requests cancellation and attempts to interrupt the executing thread if the task is already running.

**Q5. What is the difference between cancel(false) and cancel(true)?**

`cancel(false)` does not interrupt a running task. `cancel(true)` attempts to interrupt it.

**Q6. What is the difference between orTimeout and completeOnTimeout?**

`orTimeout` completes the future exceptionally after the timeout. `completeOnTimeout` completes it with a fallback value.

**Q7. Does CompletableFuture timeout guarantee the underlying task stops?**

No. It controls the future's completion, not necessarily the underlying operation.

**Q8. What is graceful degradation?**

Providing useful partial functionality when one dependency or part of a feature is unavailable.

**Q9. Why is a payment timeout especially important to handle carefully?**

Because a timeout does not prove that the provider did not process the payment. The outcome may be unknown, so the application must not blindly treat it as a failure and repeat the charge.

<br>

## 16. What You Should Understand Before Moving On

- [ ] I understand why slow operations can exhaust request threads.
- [ ] I understand what a timeout does.
- [ ] I know the difference between connection and request timeouts.
- [ ] I understand Java thread interruption.
- [ ] I know how to handle InterruptedException.
- [ ] I can cancel a task using Future.
- [ ] I understand why cancellation is cooperative.
- [ ] I understand `CompletableFuture.orTimeout()`.
- [ ] I understand `CompletableFuture.completeOnTimeout()`.
- [ ] I know that a CompletableFuture timeout does not necessarily stop the underlying task.
- [ ] I understand graceful degradation.
- [ ] I know why payment timeouts can leave an unknown outcome.

<br>

## 17. What Comes Next?

In Lesson 10, we will study **Concurrency Testing and Load Testing**.

You will learn how to write tests that expose race conditions, send many requests concurrently, measure throughput and latency, and observe what happens when thread pools become saturated.

This will help you verify that your Spring Boot application behaves correctly under concurrent load—not just when one person uses it.
