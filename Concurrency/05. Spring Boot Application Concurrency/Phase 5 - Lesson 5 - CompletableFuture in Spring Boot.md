# Phase 5 — Lesson 5: CompletableFuture in Spring Boot

<br>

## 1. What You Will Learn

In the earlier concurrency phase, you studied `CompletableFuture`. Now you will apply it inside Spring Boot services.

By the end of this lesson, you should understand:

- How to run independent service operations concurrently.
- How `thenApply`, `thenCompose`, and `thenCombine` differ.
- How to wait for multiple tasks with `allOf`.
- How to handle failures and timeouts.
- Why you should provide a dedicated executor.
- How to build a Turf Dashboard Aggregation API.

We will simulate service calls. No database is needed.

<br>

## 2. The Problem: Sequential Service Calls

Imagine your Turf dashboard needs three pieces of information:

1. Booking statistics.
2. Turf availability.
3. Notification statistics.

Suppose each operation takes two seconds.

A sequential implementation:

```java
public DashboardResponse getDashboard() {
    BookingStats bookings = bookingService.getStats();
    AvailabilityStats availability = availabilityService.getStats();
    NotificationStats notifications = notificationService.getStats();

    return new DashboardResponse(bookings, availability, notifications);
}
```

Each call waits for the previous one. The approximate total time is six seconds.

But these three operations are independent. We do not need booking statistics before requesting availability statistics.

We can start all three operations concurrently and combine their results afterward.

<br>

## 3. What Is CompletableFuture?

A `CompletableFuture<T>` represents a result that may become available later.

For example:

```java
CompletableFuture<BookingStats> bookingFuture =
        CompletableFuture.supplyAsync(
                () -> bookingService.getStats(),
                dashboardExecutor
        );
```

This submits the operation to `dashboardExecutor`. The variable `bookingFuture` does not contain the `BookingStats` object yet; it represents the future result.

Start the other operations in the same way:

```java
CompletableFuture<AvailabilityStats> availabilityFuture =
        CompletableFuture.supplyAsync(
                () -> availabilityService.getStats(),
                dashboardExecutor
        );

CompletableFuture<NotificationStats> notificationFuture =
        CompletableFuture.supplyAsync(
                () -> notificationService.getStats(),
                dashboardExecutor
        );
```

Now the three operations can run concurrently, assuming the executor has enough available worker threads.

If each takes two seconds, the total can be close to two seconds rather than six, plus overhead.

**Important:** `CompletableFuture` does not magically make an operation faster. It overlaps independent operations. The executor must have enough capacity, and the operations must actually be independent.

<br>

## 4. Configure a Dedicated Dashboard Executor

In Lesson 4, you learned to configure `ThreadPoolTaskExecutor`. Add this bean to your `AsyncConfig` class:

```java
@Bean(name = "dashboardExecutor")
public Executor dashboardExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();

    executor.setCorePoolSize(3);
    executor.setMaxPoolSize(5);
    executor.setQueueCapacity(20);
    executor.setThreadNamePrefix("dashboard-");

    executor.initialize();
    return executor;
}
```

This creates a dedicated pool for dashboard operations.

We will inject it using `@Qualifier`.

<br>

## 5. Create the Response Classes

Use Java records to keep the DTOs concise.

`BookingStats.java`:

```java
package com.example.springbootconcurrency.dto;

public record BookingStats(int totalBookings, int confirmedBookings) {
}
```

`AvailabilityStats.java`:

```java
package com.example.springbootconcurrency.dto;

public record AvailabilityStats(int availableTurfs, int occupiedTurfs) {
}
```

`NotificationStats.java`:

```java
package com.example.springbootconcurrency.dto;

public record NotificationStats(int sentNotifications, int pendingNotifications) {
}
```

`DashboardResponse.java`:

```java
package com.example.springbootconcurrency.dto;

public record DashboardResponse(
        BookingStats bookings,
        AvailabilityStats availability,
        NotificationStats notifications
) {
}
```

The final response contains all three results.

<br>

## 6. Create the Simulated Services

Each service simulates a slow operation with a two-second delay.

`BookingStatsService.java`:

```java
package com.example.springbootconcurrency.service;

import com.example.springbootconcurrency.dto.BookingStats;
import org.springframework.stereotype.Service;

@Service
public class BookingStatsService {

    public BookingStats getStats() {
        System.out.println("Loading booking stats on " +
                Thread.currentThread().getName());

        sleep();
        return new BookingStats(120, 95);
    }

    private void sleep() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Booking stats interrupted", e);
        }
    }
}
```

`AvailabilityStatsService.java`:

```java
package com.example.springbootconcurrency.service;

import com.example.springbootconcurrency.dto.AvailabilityStats;
import org.springframework.stereotype.Service;

@Service
public class AvailabilityStatsService {

    public AvailabilityStats getStats() {
        System.out.println("Loading availability stats on " +
                Thread.currentThread().getName());

        sleep();
        return new AvailabilityStats(8, 4);
    }

    private void sleep() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Availability operation interrupted", e);
        }
    }
}
```

`NotificationStatsService.java`:

```java
package com.example.springbootconcurrency.service;

import com.example.springbootconcurrency.dto.NotificationStats;
import org.springframework.stereotype.Service;

@Service
public class NotificationStatsService {

    public NotificationStats getStats() {
        System.out.println("Loading notification stats on " +
                Thread.currentThread().getName());

        sleep();
        return new NotificationStats(450, 12);
    }

    private void sleep() {
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Notification operation interrupted", e);
        }
    }
}
```

These methods are synchronous. That is intentional. We will run them concurrently by wrapping their calls in `supplyAsync`.

<br>

## 7. Build the Dashboard Aggregation Service

Create `DashboardService.java`:

```java
package com.example.springbootconcurrency.service;

import com.example.springbootconcurrency.dto.*;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executor;

@Service
public class DashboardService {

    private final BookingStatsService bookingStatsService;
    private final AvailabilityStatsService availabilityStatsService;
    private final NotificationStatsService notificationStatsService;
    private final Executor dashboardExecutor;

    public DashboardService(
            BookingStatsService bookingStatsService,
            AvailabilityStatsService availabilityStatsService,
            NotificationStatsService notificationStatsService,
            @Qualifier("dashboardExecutor") Executor dashboardExecutor
    ) {
        this.bookingStatsService = bookingStatsService;
        this.availabilityStatsService = availabilityStatsService;
        this.notificationStatsService = notificationStatsService;
        this.dashboardExecutor = dashboardExecutor;
    }

    public DashboardResponse getDashboard() {

        CompletableFuture<BookingStats> bookingFuture =
                CompletableFuture.supplyAsync(
                        () -> bookingStatsService.getStats(),
                        dashboardExecutor
                );

        CompletableFuture<AvailabilityStats> availabilityFuture =
                CompletableFuture.supplyAsync(
                        () -> availabilityStatsService.getStats(),
                        dashboardExecutor
                );

        CompletableFuture<NotificationStats> notificationFuture =
                CompletableFuture.supplyAsync(
                        () -> notificationStatsService.getStats(),
                        dashboardExecutor
                );

        CompletableFuture.allOf(
                bookingFuture,
                availabilityFuture,
                notificationFuture
        ).join();

        return new DashboardResponse(
                bookingFuture.join(),
                availabilityFuture.join(),
                notificationFuture.join()
        );
    }
}
```

### 7.1 Understanding `supplyAsync`

```java
CompletableFuture<BookingStats> bookingFuture =
        CompletableFuture.supplyAsync(
                () -> bookingStatsService.getStats(),
                dashboardExecutor
        );
```

This means:

1. Submit the task to `dashboardExecutor`.
2. Run `getStats()` on a worker thread.
3. Complete the future with the returned `BookingStats`.

We do not wait for the result at this line. We start the other futures immediately afterward.

### 7.2 Understanding `allOf`

```java
CompletableFuture.allOf(
        bookingFuture,
        availabilityFuture,
        notificationFuture
).join();
```

`allOf` creates a future that completes when all supplied futures complete. `join()` waits for that combined future.

In plain English: wait until all three dashboard operations have finished.

### 7.3 Understanding `join`

```java
bookingFuture.join()
```

This gets the result from the future. If it has not completed, `join()` waits.

`join()` can throw an unchecked `CompletionException` if the asynchronous operation failed.

<br>

## 8. Create the Controller

Create `DashboardController.java`:

```java
package com.example.springbootconcurrency.controller;

import com.example.springbootconcurrency.dto.DashboardResponse;
import com.example.springbootconcurrency.service.DashboardService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/dashboard")
public class DashboardController {

    private final DashboardService dashboardService;

    public DashboardController(DashboardService dashboardService) {
        this.dashboardService = dashboardService;
    }

    @GetMapping
    public DashboardResponse getDashboard() {
        return dashboardService.getDashboard();
    }
}
```

Start your application and call:

```bash
curl http://localhost:8080/api/dashboard
```

Expected JSON:

```json
{
  "bookings": {
    "totalBookings": 120,
    "confirmedBookings": 95
  },
  "availability": {
    "availableTurfs": 8,
    "occupiedTurfs": 4
  },
  "notifications": {
    "sentNotifications": 450,
    "pendingNotifications": 12
  }
}
```

Look at your console. You should see three different `dashboard-` worker thread names.

The total response time should be around two seconds rather than six, although actual timing depends on your machine and application.

<br>

## 9. Understanding `thenApply`

Sometimes you only need to transform a result.

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
                () -> "turf booking",
                dashboardExecutor
        ).thenApply(value -> value.toUpperCase());
```

The first operation produces `turf booking`. Then `thenApply` transforms it into `TURF BOOKING`.

Think of `thenApply` as: **When the previous operation finishes, transform its result.**

`thenApply` does not automatically create a new thread. There is also `thenApplyAsync`, which schedules the transformation asynchronously:

```java
.thenApplyAsync(
        value -> value.toUpperCase(),
        dashboardExecutor
);
```

Use the async version when you specifically want the transformation scheduled asynchronously.

<br>

## 10. Understanding `thenCompose`

Imagine one asynchronous operation returns a turf ID. After receiving that ID, you need another asynchronous operation to fetch the turf details.

```java
CompletableFuture<Turf> future =
        getTurfIdAsync()
                .thenCompose(turfId -> getTurfAsync(turfId));
```

The important detail is that `getTurfAsync(turfId)` already returns a `CompletableFuture<Turf>`.

`thenCompose` connects the two asynchronous operations and avoids a nested future.

Without `thenCompose`, using `thenApply` here would produce:

```java
CompletableFuture<CompletableFuture<Turf>>
```

With `thenCompose`, you get:

```java
CompletableFuture<Turf>
```

Remember:

- `thenApply`: transform a result.
- `thenCompose`: start another asynchronous operation that itself returns a future, and flatten the result.

<br>

## 11. Understanding `thenCombine`

Suppose you already have two independent futures:

```java
CompletableFuture<BookingStats> bookingFuture = ...;
CompletableFuture<AvailabilityStats> availabilityFuture = ...;
```

You want to combine their results.

```java
CompletableFuture<String> summaryFuture =
        bookingFuture.thenCombine(
                availabilityFuture,
                (bookings, availability) ->
                        bookings.totalBookings() +
                        " bookings, " +
                        availability.availableTurfs() +
                        " turfs available"
        );
```

The combining function receives both results. It runs after both futures complete successfully.

Remember:

- `thenCombine` combines two independent future results.
- `thenCompose` chains a future-producing operation after another result.

<br>

## 12. Handling Errors

Imagine the availability service throws an exception. Its future completes exceptionally.

When you call `allOf(...).join()`, the combined future also completes exceptionally if one of the component futures fails.

You can handle an error with `exceptionally`:

```java
CompletableFuture<AvailabilityStats> availabilityFuture =
        CompletableFuture.supplyAsync(
                () -> availabilityStatsService.getStats(),
                dashboardExecutor
        ).exceptionally(exception -> {
            System.out.println(
                    "Availability lookup failed: " +
                    exception.getMessage()
            );

            return new AvailabilityStats(0, 0);
        });
```

If the operation fails, `exceptionally` provides a fallback result.

Be careful: returning zero available turfs when the availability service is unavailable could mislead users. A real application should represent unavailable data clearly.

<br>

## 13. Handling Timeouts

Suppose one dashboard service becomes very slow. You do not want the dashboard request to wait forever.

You can set a timeout:

```java
CompletableFuture<BookingStats> bookingFuture =
        CompletableFuture.supplyAsync(
                () -> bookingStatsService.getStats(),
                dashboardExecutor
        ).orTimeout(
                3,
                java.util.concurrent.TimeUnit.SECONDS
        );
```

If the future does not complete within three seconds, it completes exceptionally with a timeout.

You can also provide a fallback:

```java
CompletableFuture<BookingStats> bookingFuture =
        CompletableFuture.supplyAsync(
                () -> bookingStatsService.getStats(),
                dashboardExecutor
        ).completeOnTimeout(
                new BookingStats(0, 0),
                3,
                java.util.concurrent.TimeUnit.SECONDS
        );
```

`completeOnTimeout` completes the future with the supplied fallback if it has not completed in time.

Important distinction:

**A future timing out does not necessarily mean the underlying operation has stopped.**

The task may still be running on its worker thread. Timeouts and cancellation need careful design, especially for blocking operations.

<br>

## 14. Does `join()` Block?

Yes.

In our controller example:

- The three service operations run concurrently on dashboard worker threads.
- The HTTP request thread waits at `allOf(...).join()`.
- The HTTP response is returned after the dashboard result is ready.

That is often reasonable for an endpoint that needs all results before responding.

The benefit is that independent operations overlap instead of running one after another.

This does not make the entire HTTP endpoint non-blocking. The request thread still waits for the final result.

<br>

## 15. Practical Exercises

### Exercise 1 — Compare Sequential and Concurrent Execution

Create a sequential dashboard method that calls all three services one after another. Measure its execution time.

Then use the `CompletableFuture` version and measure it again.

Questions:

- How long does the sequential version take?
- How long does the concurrent version take?
- Why are the times different?
- What happens if your executor only has one worker thread?

### Exercise 2 — Use `thenApply`

Create a future that returns a number representing total bookings. Use `thenApply` to transform it into:

```text
Turf has received 120 bookings
```

### Exercise 3 — Use `thenCompose`

Create two asynchronous methods:

1. One returns a turf ID.
2. Another accepts the ID and returns turf details.

Connect them using `thenCompose`.

### Exercise 4 — Use `thenCombine`

Start two independent futures: one returns booking statistics, the other returns availability statistics. Use `thenCombine` to create a summary string.

### Exercise 5 — Test a Failure

Make one simulated service throw an exception. Observe what happens to `allOf(...).join()`.

Then add `exceptionally` and provide a fallback result.

### Exercise 6 — Test a Timeout

Make one service sleep for five seconds. Set its future timeout to two seconds.

Observe the timeout or fallback behavior. Also notice whether the underlying task continues running after the future times out.

<br>

## 16. Mini-Project — Turf Dashboard Aggregation API

Build the dashboard API from this lesson.

### Required Operations

The dashboard must retrieve:

1. Booking statistics.
2. Turf availability statistics.
3. Notification statistics.

Each operation should simulate a two-second delay.

### Requirements

- Create separate service classes for each operation.
- Create a dedicated `dashboardExecutor`.
- Start the three operations using `CompletableFuture.supplyAsync`.
- Wait for all results using `CompletableFuture.allOf`.
- Build and return one `DashboardResponse`.
- Log the thread name used by each operation.
- Add error handling for at least one service.
- Add a timeout to at least one operation.

### Acceptance Criteria

You should be able to demonstrate:

- The three operations start without waiting for each other.
- They use the configured dashboard executor.
- The dashboard returns all three results.
- The concurrent version is faster than the sequential simulation.
- A failure is handled deliberately.
- A slow operation has a timeout or fallback strategy.

No database is required.

<br>

## 17. Common Mistakes

### Mistake 1 — Joining Immediately After Each Future Is Started

If you start one future and immediately join it before starting the next, you make the operations run sequentially.

Start all independent operations first, then wait for them.

### Mistake 2 — Forgetting to Pass an Executor

```java
CompletableFuture.supplyAsync(() -> doWork());
```

This uses the default asynchronous execution facility, commonly the common ForkJoinPool.

For Spring Boot application work, explicitly choosing an appropriate executor gives you better control over resource usage and isolation.

### Mistake 3 — Assuming `thenApply` Always Creates a New Thread

It does not. `thenApply` may run on the thread that completes the previous future. Use `thenApplyAsync` with an executor when you want the transformation scheduled asynchronously.

### Mistake 4 — Using `thenApply` When You Need `thenCompose`

If the next operation already returns a future, `thenCompose` is usually the right tool to avoid nested futures.

### Mistake 5 — Assuming a Timeout Stops the Work

A timeout completes the future exceptionally or with a fallback. It does not necessarily stop the underlying operation.

<br>

## 18. Interview Questions

**Q1. What is `CompletableFuture`?**

It represents a result of an asynchronous computation and provides methods to transform, combine, and handle that result.

**Q2. What is the difference between `supplyAsync` and `runAsync`?**

- `supplyAsync` runs a task that returns a value.
- `runAsync` runs a task that does not return a value.

**Q3. What is the difference between `thenApply` and `thenCompose`?**

`thenApply` transforms a result. `thenCompose` chains an operation that itself returns a future and flattens the result.

**Q4. What is `thenCombine` used for?**

It combines the results of two independent futures after both complete successfully.

**Q5. What does `CompletableFuture.allOf` do?**

It creates a future that completes when all supplied futures complete. It does not automatically collect their individual results.

**Q6. What does `join()` do?**

It waits for the future to complete and returns its result. It throws an unchecked `CompletionException` if the future completed exceptionally.

**Q7. Why pass a custom executor to `supplyAsync`?**

It gives the application control over which threads execute the task and helps isolate workloads.

**Q8. Does `orTimeout` necessarily stop the underlying task?**

No. It times out the future, but the underlying operation may continue running.

**Q9. Does using `CompletableFuture` make an HTTP endpoint fully non-blocking?**

No. If the request thread calls `join()` to wait for the result, that request thread is still blocked while it waits.

**Q10. When is concurrent aggregation useful?**

When an endpoint needs results from multiple independent operations and those operations can safely run at the same time.

<br>

## 19. How This Applies to Turf

A Turf dashboard may eventually need information from several parts of the application:

| Dashboard data | Possible source |
|---|---|
| Today's bookings | Booking service |
| Available turfs | Availability service |
| Pending notifications | Notification service |
| Revenue summary | Payment/reporting service |
| Recent activity | Activity service |

Some operations may be independent. Instead of waiting for each operation one by one, you can start independent work concurrently and combine the results.

However, concurrency is not always appropriate. If one operation depends on another, preserve that dependency. This is where `thenCompose` becomes useful.

<br>

## 20. Lesson Checklist

Before moving on, make sure you can:

- [ ] Explain why concurrent aggregation can be faster than sequential calls.
- [ ] Use `CompletableFuture.supplyAsync`.
- [ ] Pass a custom Spring executor to `supplyAsync`.
- [ ] Explain `thenApply`.
- [ ] Explain `thenCompose`.
- [ ] Explain `thenCombine`.
- [ ] Explain `CompletableFuture.allOf`.
- [ ] Retrieve results using `join()`.
- [ ] Handle failures using `exceptionally`.
- [ ] Configure a timeout or fallback.
- [ ] Explain why a timeout does not necessarily stop the underlying task.
- [ ] Explain why `join()` still blocks the calling thread.
- [ ] Build the Turf Dashboard Aggregation API.

<br>

## 21. Next Lesson

**Lesson 6 — Semaphore and Resource Limiting**

In the next lesson, you will learn how to limit the number of operations that can happen at the same time.

Imagine an external service allows your application to make only five concurrent requests. You will learn how a `Semaphore` can enforce that limit, and we will build an External API Concurrency Limiter.
