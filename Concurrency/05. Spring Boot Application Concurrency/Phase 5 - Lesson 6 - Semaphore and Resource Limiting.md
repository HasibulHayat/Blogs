# Phase 5 — Lesson 6: Semaphore and Resource Limiting

<br>

## 1. What You Will Learn

In previous lessons, you learned how to run work asynchronously and manage thread pools. But even if your application has many worker threads, you may not want all of them accessing the same external resource at once.

Imagine Turf integrates with an external provider that allows only five concurrent requests. Your application might have twenty worker threads, but the provider permits only five simultaneous calls.

In this lesson, you will learn how to control that.

By the end, you should understand:

- What a `Semaphore` is and what a permit represents.
- How `acquire()` and `release()` work.
- How to limit concurrent calls to an external service.
- The difference between limiting threads and limiting access to a resource.
- How to avoid common semaphore mistakes.
- How to build an External API Concurrency Limiter.

<br>

## 2. The Problem: Too Many Concurrent External Calls

Imagine Turf calls an external payment or notification provider. Many requests arrive and start external calls concurrently.

What if the provider only allows five concurrent requests? Sending more than five at once may cause capacity errors, rejected requests, or unnecessary pressure on the provider.

You need a way to say:

**At most five operations may access this resource at the same time.**

A Java `Semaphore` can help enforce that limit inside your application.

<br>

## 3. What Is a Semaphore?

A `Semaphore` is a concurrency utility that controls access to a resource using permits.

Think of a parking lot with five spaces:

- There are five permits.
- A car must take one permit before entering.
- If all five permits are taken, another car waits.
- When a car leaves, it returns its permit.
- A waiting car can then enter.

In Java:

```java
Semaphore semaphore = new Semaphore(5);
```

This creates a semaphore with five permits. Each permit represents permission for one operation to enter the protected section.

If five operations have acquired permits, a sixth operation cannot acquire one until a permit is released.

<br>

## 4. The Two Most Important Methods

### 4.1 `acquire()`

```java
semaphore.acquire();
```

This tries to take one permit.

If a permit is available, the calling thread gets it and continues. If no permit is available, the calling thread waits.

Because `acquire()` can be interrupted, Java requires you to handle `InterruptedException`.

### 4.2 `release()`

```java
semaphore.release();
```

This returns a permit. A waiting thread may then acquire the newly available permit.

**Important:** Put `release()` in a `finally` block so the permit is returned even if the protected operation throws an exception.

<br>

## 5. A Simple Java Example

```java
import java.util.concurrent.Semaphore;

public class Example {

    private static final Semaphore semaphore = new Semaphore(2);

    public static void doWork() {

        boolean acquired = false;

        try {
            semaphore.acquire();
            acquired = true;

            System.out.println(
                    "Working on " + Thread.currentThread().getName()
            );

            Thread.sleep(3000);

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();

        } finally {
            if (acquired) {
                semaphore.release();
            }
        }
    }
}
```

This semaphore has two permits. At most two threads can hold permits at the same time. If ten threads call `doWork()`, the other threads wait.

Notice the `acquired` variable. If `acquire()` is interrupted before it succeeds, the `finally` block still runs. We must not release a permit that this thread never acquired.

Remember this safe pattern:

1. Start with `acquired = false`.
2. Acquire the permit.
3. Set `acquired = true`.
4. Do the work.
5. Release only if the permit was acquired.

<br>

## 6. A Semaphore Does Not Create Threads

A semaphore does not create worker threads. It does not execute tasks asynchronously. It only controls how many threads can enter a protected section at once.

If twenty threads call a method protected by a semaphore with three permits:

- Up to three threads enter the protected section.
- The remaining threads wait.
- When one thread releases its permit, another can enter.

The threads may come from a Spring executor, a web server request pool, or another source.

**Thread pool:** controls how many worker threads are available to execute tasks.

**Semaphore:** controls how many of those threads may access a particular resource at the same time.

These solve different problems.

<br>

## 7. Build an External API Limiter in Spring Boot

Let's create a service that simulates calling an external provider. For this exercise, the provider allows at most three concurrent calls.

Create `ExternalApiService.java`:

```java
package com.example.springbootconcurrency.service;

import org.springframework.stereotype.Service;
import java.util.concurrent.Semaphore;

@Service
public class ExternalApiService {

    private final Semaphore semaphore = new Semaphore(3);

    public String callExternalApi() {

        boolean acquired = false;

        try {
            semaphore.acquire();
            acquired = true;

            System.out.println(
                    "External API call started on " +
                    Thread.currentThread().getName()
            );

            Thread.sleep(5000);

            System.out.println("External API call completed");

            return "External API response received";

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(
                    "External API call was interrupted", e
            );

        } finally {
            if (acquired) {
                semaphore.release();
            }
        }
    }
}
```

Let's understand the important parts.

```java
private final Semaphore semaphore = new Semaphore(3);
```

The service has three permits. Because this is a Spring `@Service` bean, it is normally a singleton. Requests handled by this same service instance share the semaphore.

```java
semaphore.acquire();
```

A request must acquire a permit before making the simulated external call.

```java
Thread.sleep(5000);
```

This simulates a slow external operation.

The `finally` block returns the permit if it was acquired, including when the operation fails.

<br>

## 8. Create the Controller

Create `ExternalApiController.java`:

```java
package com.example.springbootconcurrency.controller;

import com.example.springbootconcurrency.service.ExternalApiService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/external")
public class ExternalApiController {

    private final ExternalApiService externalApiService;

    public ExternalApiController(ExternalApiService externalApiService) {
        this.externalApiService = externalApiService;
    }

    @GetMapping("/call")
    public String callExternalApi() {
        return externalApiService.callExternalApi();
    }
}
```

Start your application and call:

```bash
curl http://localhost:8080/api/external/call
```

Each request takes approximately five seconds because the service simulates a five-second external call.

<br>

## 9. Test the Concurrency Limit

Send many requests at the same time. For example, from a terminal with `xargs`:

```bash
seq 1 10 | xargs -n 1 -P 10 -I {} curl -s http://localhost:8080/api/external/call
```

This starts up to ten `curl` processes concurrently.

You can also use a load-testing tool or a small Java test to send concurrent requests.

Watch your Spring Boot console. You should observe:

- No more than three calls inside the protected section at once.
- Other request threads waiting to acquire a permit.
- A waiting request proceeding after another call releases its permit.

The exact order of requests is not guaranteed.

**Important:** The semaphore limits concurrent calls, not the total number of calls. Ten requests can all complete; the semaphore ensures no more than three are inside the protected section at once.

<br>

## 10. `tryAcquire()` — Do Not Wait Forever

Sometimes you do not want a request thread to wait indefinitely.

Use `tryAcquire()`:

```java
if (semaphore.tryAcquire()) {
    try {
        // Perform protected work
    } finally {
        semaphore.release();
    }
} else {
    // No permit is currently available
}
```

It returns immediately:

- `true` if it acquired a permit.
- `false` if no permit was available.

You can also wait for a limited time:

```java
boolean acquired = semaphore.tryAcquire(
        2,
        java.util.concurrent.TimeUnit.SECONDS
);
```

This waits up to two seconds for a permit. If it cannot acquire one within that time, it returns `false`.

A controller could return a busy response instead of making the user wait indefinitely:

```java
if (!acquired) {
    throw new ResponseStatusException(
            HttpStatus.SERVICE_UNAVAILABLE,
            "External service is busy. Try again later."
    );
}
```

Required imports:

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.server.ResponseStatusException;
```

Remember to release the permit in a `finally` block if acquisition succeeded.

<br>

## 11. Fair and Non-Fair Semaphores

A semaphore can be created with a fairness setting:

```java
Semaphore fairSemaphore = new Semaphore(3, true);
```

The `true` requests fair ordering: waiting threads are generally granted permits in the order they have been waiting.

Without the fairness setting:

```java
Semaphore semaphore = new Semaphore(3);
```

The semaphore is non-fair by default. A newly arriving thread may acquire a permit ahead of a thread that has waited longer.

Fairness can help avoid indefinite postponement, but it may reduce throughput. Use it when ordering fairness matters, not automatically.

<br>

## 12. Semaphore and Thread Pool: How They Work Together

Imagine you have:

```text
ThreadPoolTaskExecutor:
    corePoolSize = 10
    maxPoolSize = 10

Semaphore:
    permits = 3
```

The executor can run up to ten tasks at once. But if all ten tasks need the protected external service, only three can hold semaphore permits and make that call at the same time.

```text
10 worker threads
       |
       v
   Semaphore
   3 permits
       |
       +--> 3 tasks enter external API section
       |
       +--> 7 tasks wait
```

This works, but waiting threads still consume worker threads. If many tasks wait for a long time, they can occupy the entire executor.

In some designs, it is better to use `tryAcquire()` and reject or defer work rather than tying up many threads waiting.

<br>

## 13. Important Limitation: A Semaphore Is Local to One Application Instance

This is especially important for your future Turf system.

Imagine your application runs on two servers:

```text
Server A:
    Semaphore with 3 permits

Server B:
    Semaphore with 3 permits
```

Each server has its own semaphore. Together, they could allow up to six concurrent calls.

A Java `Semaphore` limits access only within the application process where it exists. It does not coordinate across multiple Spring Boot instances.

For a provider-wide limit across multiple servers, you need a shared coordination mechanism or a central rate-limiting layer. We will study distributed coordination in a later phase.

<br>

## 14. Your Practical Exercises

### Exercise 1 — Change the Permit Count

Change:

```java
new Semaphore(3);
```

to:

```java
new Semaphore(1);
```

Send five concurrent requests. Observe that only one request at a time enters the simulated external call.

Then change it to five permits and compare.

### Exercise 2 — Add Active Call Logging

Add an `AtomicInteger` to count how many calls are currently inside the protected section.

Increment it after acquiring a permit and decrement it before releasing the permit. Log the current value.

For example:

```text
Active external calls: 1
Active external calls: 2
Active external calls: 3
```

You should never observe a value greater than the semaphore's permit count.

Remember to decrement in a `finally` block if the counter was incremented.

### Exercise 3 — Use `tryAcquire`

Change the service so it waits at most one second for a permit.

If no permit is available, return or throw a clear busy response.

Send many requests concurrently and observe that some requests may be rejected instead of waiting for a long time.

### Exercise 4 — Combine Semaphore with an Executor

Create a background service that submits external API tasks to a dedicated executor.

Use a semaphore to limit how many of those tasks can enter the simulated external API section.

Observe the difference between the executor's worker-thread limit and the semaphore's resource-access limit.

<br>

## 15. Mini-Project — External API Concurrency Limiter

Build a small Spring Boot API that simulates an external provider with a maximum of three concurrent operations.

### Requirements

- Create a singleton service containing a `Semaphore` with three permits.
- Create an endpoint that triggers the simulated external operation.
- Simulate a slow provider response.
- Log the thread name when a call starts and finishes.
- Log the number of active calls.
- Verify that active calls never exceed three.
- Add a timed `tryAcquire` option.
- Return a clear busy response when no permit is available within the allowed wait.
- Ensure permits are always released after successful acquisition.

### Acceptance Criteria

You should be able to demonstrate:

- Ten concurrent requests can all complete when waiting is allowed.
- No more than three operations run inside the protected section at once.
- With timed acquisition, some requests can receive a busy response.
- An exception during the protected operation does not leak a permit.
- You can explain why the semaphore limit applies to one application instance only.

No database is required.

<br>

## 16. Common Mistakes

### Mistake 1 — Forgetting to Release a Permit

If a permit is acquired but never released, available permits gradually disappear. Eventually, other threads may wait forever.

Use `finally`.

### Mistake 2 — Releasing Without Acquiring

If `acquire()` is interrupted before it succeeds, do not release a permit in `finally. Track whether acquisition succeeded.

### Mistake 3 — Thinking a Semaphore Creates Threads

It does not. It only controls access by threads that already exist.

### Mistake 4 — Confusing Total Requests with Concurrent Requests

A semaphore with three permits does not limit the application to three requests in total. It limits simultaneous operations in the protected section.

### Mistake 5 — Assuming a Semaphore Works Across Servers

A normal Java semaphore is local to one process. Multiple application instances have independent semaphores.

### Mistake 6 — Holding a Permit Longer Than Necessary

Acquire the permit immediately before the resource operation and release it as soon as that operation finishes. Do not include unrelated work inside the protected section.

<br>

## 17. Interview Questions

**Q1. What is a Semaphore?**

A concurrency utility that controls access to a resource using permits.

**Q2. What does a permit represent?**

Permission for one thread to enter a protected section or use a limited resource.

**Q3. What does `acquire()` do?**

It obtains a permit, waiting if none is available.

**Q4. What does `release()` do?**

It returns a permit so another thread can acquire it.

**Q5. Why should `release()` usually be in a `finally` block?**

To ensure the permit is returned even if the protected operation throws an exception.

**Q6. What is the difference between `acquire()` and `tryAcquire()`?**

`acquire()` waits until a permit is available. `tryAcquire()` can return immediately, or wait for a specified timeout if one is supplied.

**Q7. Does a semaphore create threads?**

No. It limits how many existing threads can enter a protected section.

**Q8. What is the difference between a thread pool and a semaphore?**

A thread pool manages worker threads. A semaphore limits concurrent access to a resource or section of code.

**Q9. Does a Java semaphore coordinate multiple Spring Boot instances?**

No. Each process has its own semaphore.

**Q10. When might Turf use a semaphore?**

To limit simultaneous calls to an external provider or another resource with a concurrency limit.

<br>

## 18. How This Applies to Turf

As Turf integrates with external services, you may need to protect those services from too many simultaneous operations.

| Resource | Possible reason to limit concurrency |
|---|---|
| Payment provider | Respect provider concurrency limits |
| SMS provider | Avoid overwhelming the provider |
| Email provider | Control simultaneous sends |
| Maps or geocoding API | Limit concurrent outbound calls |
| Image processing service | Protect a resource-intensive service |

A semaphore can enforce a per-instance concurrency limit. It is not a replacement for rate limiting.

**Concurrency limit:** How many operations can be in progress at the same time?

**Rate limit:** How many operations can happen during a period, such as 100 requests per minute?

These are different limits. A semaphore handles concurrent access, not a requests-per-minute quota.

<br>

## 19. Lesson Checklist

Before moving on, make sure you can:

- [ ] Explain what a semaphore is.
- [ ] Explain what permits represent.
- [ ] Use `acquire()` and `release()`.
- [ ] Release permits safely using `finally`.
- [ ] Explain why you must track successful acquisition.
- [ ] Use `tryAcquire()` with and without a timeout.
- [ ] Explain the difference between a thread pool and a semaphore.
- [ ] Combine a semaphore with a Spring service.
- [ ] Test a concurrency limit with simultaneous HTTP requests.
- [ ] Explain why a normal semaphore is local to one application instance.
- [ ] Explain the difference between concurrency limits and rate limits.

<br>

## 20. Next Lesson

**Lesson 7 — Scheduled Background Tasks**

In the next lesson, you will learn how to run work automatically at scheduled times using Spring's `@Scheduled`.

We will build a Turf Maintenance and Notification Scheduler and explore fixed-rate scheduling, fixed-delay scheduling, scheduler thread pools, task failures, and preventing overlapping executions within one application instance.
