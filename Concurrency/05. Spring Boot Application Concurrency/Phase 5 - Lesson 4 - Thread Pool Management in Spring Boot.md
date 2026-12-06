# Phase 5 — Lesson 4: Thread Pool Management in Spring Boot

<br>

## 1. What You Will Learn

In Lesson 3, you learned how Spring's `@Async` annotation runs a method on another thread. You also learned that asynchronous work needs an executor to manage those threads.

In this lesson, you will learn how to configure and manage thread pools in your Spring Boot application.

By the end, you should understand:

- What a thread pool is and why we use one.
- What `corePoolSize`, `maxPoolSize`, and `queueCapacity` mean.
- What happens when all threads are busy.
- Why different types of background work may need separate pools.
- How to configure `ThreadPoolTaskExecutor`.
- What rejection policies do.
- How to name worker threads and shut down an executor gracefully.

We will continue using the notification example from Lesson 3.

<br>

## 2. Why Do We Need a Thread Pool?

Imagine your Turf application completes a booking. Afterward, it needs to:

1. Send a confirmation notification.
2. Send an email receipt.
3. Generate a booking report.

These tasks can often run in the background.

You could create a new thread for every task:

```java
new Thread(() -> {
    // Do background work
}).start();
```

But imagine 10,000 booking requests arrive. If every request creates several new threads, your application could create tens of thousands of threads.

Threads consume memory and require CPU time to manage. Creating too many can overwhelm your application.

Instead, we use a **thread pool**.

A thread pool is a group of reusable worker threads. Your application submits tasks to the pool, and the pool decides when a worker thread can execute each task.

Think of a restaurant:

- Tasks are customer orders.
- Worker threads are chefs.
- The queue is the list of orders waiting.
- The pool controls how many chefs can work at once.

When a chef finishes an order, that chef can take the next order. We do not need to hire a new chef for every order.

<br>

## 3. How a Thread Pool Processes Tasks

Suppose your pool has two worker threads and you submit five tasks.

```text
Worker 1 -> Task 1
Worker 2 -> Task 2

Waiting queue:
Task 3
Task 4
Task 5
```

The first two tasks can execute at the same time. The remaining tasks wait in the queue.

When Worker 1 finishes Task 1, it can take Task 3.

The important idea is:

**The number of submitted tasks can be greater than the number of worker threads.**

Some tasks execute while others wait.

<br>

## 4. The Three Important Thread Pool Settings

Three settings are especially important when configuring a `ThreadPoolTaskExecutor`:

- `corePoolSize`
- `maxPoolSize`
- `queueCapacity`

### 4.1 `corePoolSize`

This is the number of core worker threads the executor aims to maintain.

```java
executor.setCorePoolSize(2);
```

The executor can maintain two core worker threads. This does not mean both threads are always doing work.

### 4.2 `maxPoolSize`

This is the maximum number of worker threads the executor can create.

```java
executor.setMaxPoolSize(4);
```

The pool can grow beyond its core size, up to four threads, when needed.

### 4.3 `queueCapacity`

This controls how many tasks can wait in the queue.

```java
executor.setQueueCapacity(3);
```

The queue can hold up to three waiting tasks. Tasks in the queue are not running yet.

<br>

## 5. How These Settings Work Together

This is one of the most important parts of the lesson.

Suppose you configure:

```java
executor.setCorePoolSize(2);
executor.setMaxPoolSize(4);
executor.setQueueCapacity(3);
```

What happens as tasks arrive?

**First two tasks:**

```text
Worker 1 -> Task 1
Worker 2 -> Task 2
```

Both core threads are busy.

**Next three tasks:**

```text
Worker 1 -> Task 1
Worker 2 -> Task 2

Queue:
Task 3
Task 4
Task 5
```

The queue has room, so the new tasks wait there.

**Next two tasks:**

The queue is full. The executor can now create additional threads, up to `maxPoolSize`.

```text
Worker 1 -> Task 1
Worker 2 -> Task 2
Worker 3 -> Task 6
Worker 4 -> Task 7

Queue:
Task 3
Task 4
Task 5
```

**Another task arrives:**

- All four worker threads are busy.
- The queue is full.
- The executor cannot create another thread.

The executor must reject the new task according to its rejection policy.

The simplified submission order is:

1. Create worker threads until the core size is reached.
2. Put additional tasks in the queue.
3. When the queue is full, create more threads up to the maximum size.
4. When both the queue and maximum number of threads are exhausted, reject new tasks.

A larger `maxPoolSize` does not necessarily cause the pool to grow immediately. The queue is generally filled before the executor grows beyond its core size.

<br>

## 6. Configure a Thread Pool in Spring Boot

Let's create a dedicated executor for notification tasks.

Create `AsyncConfig.java`:

```java
package com.example.springbootconcurrency.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

@Configuration
public class AsyncConfig {

    @Bean(name = "notificationExecutor")
    public Executor notificationExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(4);
        executor.setQueueCapacity(3);

        executor.setThreadNamePrefix("notification-");

        executor.initialize();

        return executor;
    }
}
```

Let's understand the important parts.

```java
@Configuration
```

This tells Spring that the class contains configuration.

```java
@Bean(name = "notificationExecutor")
```

This registers the executor as a Spring bean named `notificationExecutor`.

```java
ThreadPoolTaskExecutor executor =
        new ThreadPoolTaskExecutor();
```

We create Spring's thread pool executor.

```java
executor.setCorePoolSize(2);
executor.setMaxPoolSize(4);
executor.setQueueCapacity(3);
```

We configure the worker and queue limits.

```java
executor.setThreadNamePrefix("notification-");
```

This gives worker threads recognizable names, such as `notification-1` and `notification-2`.

Thread names are useful when reading logs and debugging concurrency problems.

```java
executor.initialize();
```

This initializes the executor.

<br>

## 7. Tell `@Async` Which Executor to Use

In Lesson 3, you wrote:

```java
@Async
public void sendNotification() {
    // ...
}
```

When you have a specifically named executor, select it using `@Async`:

```java
@Async("notificationExecutor")
public void sendNotification() {
    // ...
}
```

Your service can look like this:

```java
package com.example.springbootconcurrency.service;

import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class NotificationService {

    @Async("notificationExecutor")
    public void sendNotification() {

        System.out.println(
                "Sending notification... " +
                Thread.currentThread().getName()
        );

        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }

        System.out.println("Notification sent");
    }
}
```

Now this method uses the `notificationExecutor` pool.

The five-second sleep only simulates a slow task for this lesson. It is not how you would normally send a real notification.

Notice the interruption handling. If the task is interrupted, we restore the thread's interrupted status and stop the task.

<br>

## 8. Why Separate Thread Pools Matter

Imagine your Turf application uses one pool for all background work:

- Sending notifications.
- Generating reports.
- Processing uploaded images.
- Calling external services.

Now imagine report generation becomes very slow. All worker threads become busy generating reports. Notification tasks start waiting in the queue.

A user completes a booking, but the confirmation notification cannot start because unrelated report tasks have occupied the pool.

This is one form of **thread pool starvation**: tasks cannot get a worker because available workers are occupied by other work.

One way to reduce this problem is to use separate pools for different types of work.

```text
notificationExecutor
    -> Booking confirmation notifications
    -> Email notifications

reportExecutor
    -> Generate booking reports
    -> Export data

externalApiExecutor
    -> Call external services
    -> Fetch third-party data
```

You can create another bean:

```java
@Bean(name = "reportExecutor")
public Executor reportExecutor() {

    ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

    executor.setCorePoolSize(1);
    executor.setMaxPoolSize(2);
    executor.setQueueCapacity(10);
    executor.setThreadNamePrefix("report-");

    executor.initialize();

    return executor;
}
```

Then select it:

```java
@Async("reportExecutor")
public void generateReport() {
    // Generate report
}
```

Now report generation and notification sending use different pools.

This does not mean every method needs its own pool. Too many pools can waste resources and make the application harder to manage. Create separate pools when workloads have meaningfully different resource needs or priorities.

<br>

## 9. What Is a Rejection Policy?

What happens when all worker threads are busy and the queue is full?

The executor cannot accept more tasks. It needs a rule for handling that situation.

That rule is called a **rejection policy**.

Import the Java class:

```java
import java.util.concurrent.ThreadPoolExecutor;
```

### 9.1 Abort Policy

```java
executor.setRejectedExecutionHandler(
        new ThreadPoolExecutor.AbortPolicy()
);
```

The task is rejected, and a `RejectedExecutionException` is thrown.

This makes overload visible to the caller.

### 9.2 Caller Runs Policy

```java
executor.setRejectedExecutionHandler(
        new ThreadPoolExecutor.CallerRunsPolicy()
);
```

The thread that submitted the task runs it itself.

For example, if an HTTP request thread submits a background task and the pool is full, that HTTP request thread may end up performing the task.

This can slow down the HTTP request. It also creates a form of backpressure because the submitter cannot keep submitting work at the same speed.

### 9.3 Discard Policy

```java
executor.setRejectedExecutionHandler(
        new ThreadPoolExecutor.DiscardPolicy()
);
```

The new task is silently discarded.

This can be dangerous for important work. If you discard a booking confirmation or payment-related task without another reliable mechanism, the work may never happen.

### 9.4 Discard Oldest Policy

```java
executor.setRejectedExecutionHandler(
        new ThreadPoolExecutor.DiscardOldestPolicy()
);
```

The task at the head of the queue is discarded, and the executor attempts to submit the new task again.

This can also lose work.

**Important:** Rejection policies are not interchangeable. Silently losing important tasks is usually unacceptable. A production system may need durable job storage, retries, monitoring, and a clear overload response. An in-memory thread pool alone does not guarantee that a task survives an application crash.

<br>

## 10. Graceful Shutdown

Suppose your application is shutting down while background tasks are running.

You generally want the executor to stop accepting new tasks and give existing tasks an opportunity to finish.

Spring's `ThreadPoolTaskExecutor` has shutdown-related settings:

```java
executor.setWaitForTasksToCompleteOnShutdown(true);
executor.setAwaitTerminationSeconds(30);
```

These settings ask the executor to wait for submitted tasks to complete during shutdown, for up to the configured waiting period.

This is called **graceful shutdown**.

It is useful, but it is not a guarantee that every task will finish. The application can still be stopped forcibly, the process can crash, or a task can exceed the waiting period.

For important work such as payment processing, do not rely only on an in-memory executor. We will study more reliable processing patterns in later phases.

<br>

## 11. Your Practical Exercises

Do these exercises in your existing Spring Boot concurrency project.

### Exercise 1 — Create a Custom Executor

1. Create `AsyncConfig`.
2. Configure `notificationExecutor`.
3. Set core size to 2.
4. Set maximum size to 4.
5. Set queue capacity to 3.
6. Set the thread name prefix to `notification-`.
7. Update `NotificationService` to use `@Async("notificationExecutor")`.

Call your endpoint and verify that the thread name begins with `notification-`.

### Exercise 2 — Submit Many Tasks

Create a method that submits several notification tasks.

For this exercise, make each task sleep for five seconds.

Update the service method:

```java
@Async("notificationExecutor")
public void sendNotification(int taskNumber) {

    System.out.println(
            "Task " + taskNumber +
            " started on " +
            Thread.currentThread().getName()
    );

    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return;
    }

    System.out.println("Task " + taskNumber + " completed");
}
```

Then submit tasks:

```java
for (int i = 1; i <= 10; i++) {
    notificationService.sendNotification(i);
}
```

Observe:

- How many tasks start at approximately the same time?
- How many tasks wait?
- Which thread picks up a task after it finishes?
- Do you see more than two worker threads?

Remember: with a queue capacity of three, the executor may create additional threads after the queue fills.

### Exercise 3 — Observe Rejection

Temporarily use a small pool:

```java
executor.setCorePoolSize(1);
executor.setMaxPoolSize(1);
executor.setQueueCapacity(1);
```

Use `AbortPolicy` and submit many long-running tasks quickly.

Observe what happens when the single worker is busy and the one queue slot is occupied.

Do not treat a rejected task as successfully processed.

### Exercise 4 — Compare Caller Runs

Change the rejection policy to `CallerRunsPolicy`.

Submit the same workload.

Observe which thread runs a task when the pool is full.

If you submit tasks from a controller request, check whether the request takes longer to complete.

<br>

## 12. Mini-Project — Turf Background Job Processing API

Build a small API that demonstrates controlled background processing.

### Requirements

Create three types of background work:

1. Notification sending.
2. Report generation.
3. External service simulation.

Create separate executors:

```text
notificationExecutor
reportExecutor
externalApiExecutor
```

Use different thread-name prefixes so you can identify each pool in the logs.

### Suggested Configuration

| Executor | Core | Max | Queue |
|---|---:|---:|---:|
| notificationExecutor | 2 | 4 | 10 |
| reportExecutor | 1 | 2 | 5 |
| externalApiExecutor | 2 | 3 | 5 |

These are learning values, not production recommendations.

### Suggested Endpoints

```text
POST /api/jobs/notifications
POST /api/jobs/reports
POST /api/jobs/external-calls
```

Each endpoint should submit several tasks to its corresponding service.

### What You Must Demonstrate

- Notification tasks run on notification threads.
- Report tasks run on report threads.
- External API tasks run on external API threads.
- Each pool has its own concurrency limits.
- A slow report task does not occupy a notification worker.
- You can observe what happens when a pool becomes full.
- You can explain what your rejection policy does.

You do not need a database for this project.

<br>

## 13. Common Mistakes

### Mistake 1 — Using an Unlimited Queue Without Thinking About It

A very large or unbounded queue can allow tasks to accumulate faster than they can be processed.

The application may appear healthy at first, but waiting tasks can consume more memory and become increasingly delayed.

### Mistake 2 — Setting a Huge Maximum Pool Size

More threads do not automatically mean more performance.

Too many threads can increase context switching and memory usage. For CPU-bound tasks, excessive threads can make performance worse.

### Mistake 3 — Using One Pool for Every Workload

A slow workload can occupy all workers and delay unrelated work.

Consider separate pools when workloads have different characteristics.

### Mistake 4 — Silently Discarding Important Tasks

A notification or report may be lost if the rejection policy discards it.

For important business work, you need a deliberate failure and recovery strategy.

### Mistake 5 — Thinking `@Async` Makes Work Reliable

`@Async` moves work to another thread. It does not automatically provide:

- Persistent job storage.
- Guaranteed execution after a crash.
- Automatic retries.
- Exactly-once processing.
- Cross-server coordination.

Those concerns require additional design.

<br>

## 14. Interview Questions

**Q1. What is a thread pool?**

A thread pool is a group of reusable worker threads that execute submitted tasks.

**Q2. Why use a thread pool instead of creating a new thread for every task?**

A thread pool controls thread creation and reuse, helping prevent uncontrolled thread growth and resource exhaustion.

**Q3. What is `corePoolSize`?**

The number of core worker threads the executor aims to maintain.

**Q4. What is `maxPoolSize`?**

The maximum number of worker threads the executor can create.

**Q5. What is `queueCapacity`?**

The maximum number of tasks that can wait in the executor's queue.

**Q6. When does the executor create threads beyond the core size?**

Typically, after the core threads are busy and the task queue becomes full, the executor can create additional threads up to the maximum size.

**Q7. What happens when the queue is full and the maximum number of threads is already running?**

The executor applies its rejection policy.

**Q8. What is thread pool starvation?**

It occurs when tasks cannot get a worker because available threads are occupied, often by other slow or blocking tasks.

**Q9. Why might we use separate thread pools?**

To isolate workloads so that one type of slow task does not consume all workers needed by another type of task.

**Q10. Does `@Async` guarantee that a task will finish?**

No. It runs the task asynchronously, but does not guarantee persistence, retries, or completion after a process crash.

<br>

## 15. How This Applies to Turf

As Turf grows, different background tasks will compete for resources.

| Background task | Why it may need a pool |
|---|---|
| Booking notifications | Keep notification work from being blocked by reports |
| Email delivery | Control concurrent email operations |
| Report generation | Limit resource-heavy report tasks |
| External API calls | Control how many calls run concurrently |
| Image processing | Isolate CPU-heavy processing from other work |

You should not choose pool sizes randomly in a real system. The right configuration depends on the workload, available CPU and memory, downstream service limits, task duration, and measured traffic.

You will learn more about limiting external operations in the next lesson.

<br>

## 16. Lesson Checklist

Before moving on, make sure you can:

- [ ] Explain what a thread pool is.
- [ ] Explain why thread pools are better than creating unlimited threads.
- [ ] Explain `corePoolSize`.
- [ ] Explain `maxPoolSize`.
- [ ] Explain `queueCapacity`.
- [ ] Describe the order in which threads and queued tasks are used.
- [ ] Configure a `ThreadPoolTaskExecutor` in Spring Boot.
- [ ] Select an executor using `@Async("executorName")`.
- [ ] Explain why separate pools can be useful.
- [ ] Explain what a rejection policy does.
- [ ] Explain graceful shutdown at a basic level.
- [ ] Demonstrate pool saturation with your own code.

<br>

## 17. Next Lesson

**Lesson 5 — `CompletableFuture` in Spring Boot**

You already studied `CompletableFuture` in the earlier concurrency phase. Now we will apply it inside Spring Boot services.

You will learn how to:

- Run multiple independent operations concurrently.
- Combine results from multiple services.
- Use `thenApply`, `thenCompose`, and `thenCombine`.
- Wait for multiple operations with `allOf`.
- Handle failures and timeouts.
- Use a dedicated executor with `CompletableFuture`.

We will build a Turf Dashboard Aggregation API that fetches several pieces of information concurrently.
