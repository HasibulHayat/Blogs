# Phase 5 — Lesson 2: CPU-Bound vs I/O-Bound Tasks

<br>

## 1. What You Will Learn

In the previous lesson, you learned that Spring Boot can handle many HTTP requests at the same time, and that shared mutable state can cause race conditions.

In this lesson, we will learn something different:

**Not every task benefits from running on another thread.**

Sometimes adding more threads makes an application faster. Sometimes it makes no difference. And sometimes it makes the application slower.

By the end of this lesson, you should understand:

- The difference between CPU-bound and I/O-bound work.
- Why waiting for a database or external API is different from performing calculations.
- Why doing independent I/O operations concurrently can reduce response time.
- Why creating too many threads can hurt performance.
- How to compare sequential and concurrent execution.
- How these ideas apply to a Turf dashboard API.

<br>

## 2. First, Understand What a Task Is Doing

Imagine a customer opens the Turf dashboard.

Your backend needs to:

1. Calculate some booking statistics.
2. Fetch the customer's upcoming bookings.
3. Fetch available turf information from another service.
4. Fetch notification information.

These tasks do not all use the computer in the same way.

Some tasks make the CPU work hard. Other tasks mostly spend time waiting for something else.

That difference is the foundation of this lesson.

<br>

## 3. CPU-Bound Tasks

A **CPU-bound task** is a task whose execution time is mainly limited by how quickly the CPU can perform calculations.

Examples:

- Calculating a large number of statistics.
- Processing a large collection of objects.
- Sorting millions of records in memory.
- Compressing or encrypting data.
- Performing image or video processing.

Consider this example:

```java
public long calculateSum() {
    long sum = 0;

    for (long i = 0; i < 1_000_000_000L; i++) {
        sum += i;
    }

    return sum;
}
```

The computer is not waiting for a database or another service here. The CPU is continuously executing instructions.

That makes this task CPU-bound.

### Does adding more threads help?

It depends.

If you have a CPU with 4 available processing cores, running 100 CPU-heavy tasks at the same time does not give you 100 times the processing power.

The operating system has to share the available CPU time between those tasks. Too many competing threads can create scheduling overhead and make the application slower.

For CPU-bound work, a sensible starting point is to use a limited number of worker threads, often related to the number of available CPU cores. The right number depends on the workload and environment.

<br>

## 4. I/O-Bound Tasks

**I/O** means Input/Output.

An **I/O-bound task** spends a significant part of its time waiting for data to arrive from somewhere outside the CPU.

Examples:

- Waiting for a database query to finish.
- Calling a payment provider's API.
- Fetching data from another microservice.
- Reading a file from disk.
- Sending an email through an external provider.

Consider this simplified example:

```java
public String fetchPaymentStatus() throws InterruptedException {
    Thread.sleep(2000); // Simulates waiting for an external service
    return "PAID";
}
```

`Thread.sleep()` is only being used to simulate waiting. In a real application, an HTTP client would wait for the external service's response.

While the task is waiting, the CPU is not doing much useful work for that task.

That makes this task I/O-bound.

### Why can concurrency help?

Imagine you need to call three independent external services.

Each call takes approximately 2 seconds.

If you make the calls one after another:

- Call A takes 2 seconds.
- Then call B takes 2 seconds.
- Then call C takes 2 seconds.

Total time: approximately 6 seconds.

If you run the three calls concurrently, they can wait for their responses at the same time.

Total time: approximately 2 seconds, plus a little overhead.

This is why concurrency is especially useful for independent I/O-bound operations.

<br>

## 5. Sequential vs Concurrent Execution

Let's make the difference concrete.

Suppose a dashboard needs three independent pieces of information:

- Booking summary.
- Turf availability.
- Notification count.

For this lesson, we will simulate each operation with `Thread.sleep(2000)`.

### 5.1 Sequential execution

```java
public void loadDashboardSequentially() throws InterruptedException {
    fetchBookingSummary();
    fetchTurfAvailability();
    fetchNotificationCount();
}

private void fetchBookingSummary() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Booking summary loaded");
}

private void fetchTurfAvailability() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Turf availability loaded");
}

private void fetchNotificationCount() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Notification count loaded");
}
```

Each method must finish before the next one starts.

Approximate total time: **6 seconds**.

### 5.2 Concurrent execution

We can use an `ExecutorService` to run the independent operations on separate worker threads.

```java
ExecutorService executor = Executors.newFixedThreadPool(3);

try {
    Future<?> bookingFuture =
            executor.submit(this::fetchBookingSummary);

    Future<?> availabilityFuture =
            executor.submit(this::fetchTurfAvailability);

    Future<?> notificationFuture =
            executor.submit(this::fetchNotificationCount);

    bookingFuture.get();
    availabilityFuture.get();
    notificationFuture.get();

} finally {
    executor.shutdown();
}
```

The three tasks can begin without waiting for one another.

The calls to `get()` make the current thread wait until each task has completed. They do not make the tasks run sequentially; the tasks have already been submitted to the executor.

Approximate total time: **2 seconds**, plus overhead.

### Important

Concurrency helps here because the operations are independent.

If the notification count depended on the booking summary result, we could not simply treat both operations as independent. We would need to respect that dependency.

<br>

## 6. A Simple Timeline

Sequential execution:

```text
Time 0s       2s       4s       6s
             |--------|--------|
Booking      [--------]
Availability          [--------]
Notifications                  [--------]
```

Concurrent execution:

```text
Time 0s       2s
             |--------|
Booking      [--------]
Availability [--------]
Notifications[--------]
```

The work itself did not become faster. We reduced the total waiting time by allowing independent operations to overlap.

<br>

## 7. When Concurrency Does Not Help

Concurrency is not automatically faster.

Consider three CPU-heavy calculations.

If your machine has limited CPU capacity, running all three at once may simply make them compete for the same CPU resources.

Concurrency can also add overhead:

- Creating and scheduling tasks.
- Switching between threads.
- Coordinating results.
- Managing shared state.
- Handling failures and cancellation.

Use concurrency when it solves a real problem, not merely because multiple threads are available.

<br>

## 8. Blocking Operations and Threads

A blocking operation is one where the current thread waits until the operation completes.

For example:

```java
String response = restClient.get()
        .uri("/payments/status")
        .retrieve()
        .body(String.class);
```

With a synchronous HTTP client, the thread executing this code waits for the response.

The same idea applies to a blocking database query.

This matters in Spring Boot because request handling commonly uses a pool of server threads. If many requests spend a long time blocked, those threads remain occupied while waiting.

A thread pool has a limited number of threads. If all of them are occupied, new requests may have to wait until a thread becomes available.

This is one reason slow external services can affect the responsiveness of your application.

We will study thread pools and timeouts in more detail in later lessons.

<br>

## 9. A Common Mistake: Starting a New Thread for Everything

Avoid writing code like this for every operation:

```java
new Thread(() -> doSomeWork()).start();
```

Creating a new thread for every task is usually not a good application design.

Why?

- Threads consume memory and other system resources.
- Creating threads has overhead.
- Too many threads can overwhelm the application.
- There is no central place to control task limits or queueing.
- Managing failures and application shutdown becomes harder.

Prefer a managed executor such as `ExecutorService` or Spring's configured task executors.

You studied `ExecutorService` earlier. This lesson explains *why* choosing the right execution strategy matters.

<br>

## 10. Practical Exercise 1 — Compare Sequential and Concurrent Waiting

Create a simple Java class with three methods:

```java
private void taskA() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Task A completed");
}

private void taskB() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Task B completed");
}

private void taskC() throws InterruptedException {
    Thread.sleep(2000);
    System.out.println("Task C completed");
}
```

Your tasks:

1. Run A, B, and C sequentially.
2. Measure the total time.
3. Run A, B, and C using an `ExecutorService` with three threads.
4. Wait for all tasks to finish.
5. Measure the total time again.
6. Compare the results.

Use `System.nanoTime()` to measure elapsed time:

```java
long start = System.nanoTime();

// Run your tasks here.

long end = System.nanoTime();

double seconds = (end - start) / 1_000_000_000.0;

System.out.println("Elapsed: " + seconds + " seconds");
```

Do not expect the concurrent result to be exactly 2.000 seconds. Thread scheduling and other overhead affect the measurement.

<br>

## 11. Practical Exercise 2 — CPU-Bound vs I/O-Bound

Create two different types of tasks.

**Task A — CPU-bound**

Perform a large calculation in a loop.

**Task B — I/O-bound simulation**

Use `Thread.sleep()` to simulate waiting for an external service.

Then:

1. Run multiple CPU-bound tasks using a small thread pool.
2. Run multiple I/O-bound tasks using a small thread pool.
3. Change the pool size and observe what happens.
4. Record the elapsed time.
5. Explain why changing the pool size affects the two workloads differently.

Do not worry about finding the perfect thread-pool size. The goal is to observe and understand the behavior.

<br>

## 12. Mini-Project — Turf Dashboard Aggregator API

Now apply the lesson to Turf.

### Goal

Build a Spring Boot endpoint:

```http
GET /api/dashboard
```

It should return a response containing:

```json
{
  "bookingSummary": "Booking summary data",
  "turfAvailability": "Turf availability data",
  "notificationCount": 5
}
```

For now, do not connect a database or real external services. Simulate the three independent operations using `Thread.sleep()`.

### Requirements

1. Create a service method for booking summary.
2. Create a service method for turf availability.
3. Create a service method for notification count.
4. Make each operation simulate approximately 2 seconds of I/O waiting.
5. First implement the dashboard sequentially.
6. Measure how long the endpoint takes.
7. Then implement the three independent operations concurrently using an executor.
8. Wait for all three results before returning the response.
9. Measure the endpoint again.
10. Keep the executor managed and configurable; do not create raw threads for each request.

### What you should observe

- Sequential implementation: approximately 6 seconds.
- Concurrent implementation: approximately 2 seconds, plus overhead.

The exact timings will vary.

### Important design rule

Only run operations concurrently when they are independent.

For example, if calculating turf availability requires the booking summary result, those operations have a dependency and must be coordinated accordingly.

<br>

## 13. Interview Questions

**Q1. What is a CPU-bound task?**

A task whose execution time is mainly limited by CPU processing capacity.

**Q2. What is an I/O-bound task?**

A task that spends a significant amount of time waiting for input or output, such as a database or HTTP response.

**Q3. Why can concurrency improve I/O-bound workloads?**

Because independent operations can wait at the same time instead of making the application wait for each operation one after another.

**Q4. Does concurrency always make an application faster?**

No. It introduces overhead and can make CPU-bound workloads compete for limited CPU resources.

**Q5. Why should we avoid creating a new thread for every task?**

Because excessive thread creation consumes resources and makes execution, failure handling, and shutdown harder to manage.

**Q6. What happens when all request threads are blocked waiting for slow operations?**

The server may have no free request threads to process additional requests, so incoming requests can be delayed.

<br>

## 14. Practice Questions

Try answering these without looking back.

1. A method sorts a very large list in memory. Is it CPU-bound or I/O-bound?
2. A method calls a payment provider and waits for its response. Is it CPU-bound or I/O-bound?
3. Three independent HTTP calls each take 3 seconds. Approximately how long could sequential execution take?
4. Approximately how long could concurrent execution take, ignoring overhead?
5. Why might running 100 CPU-heavy tasks on a 4-core machine not make them finish faster?
6. Why is `Thread.sleep()` useful in this lesson, and why is it not a real external API call?
7. Why should independent dashboard operations be run concurrently?
8. What could happen if every incoming request creates several new threads?

<br>

## 15. How This Applies to Turf

A real Turf dashboard may eventually need information from several sources:

- Booking information.
- Turf availability.
- Payment status.
- Notifications.
- Customer information.
- Reports or statistics.

Some of these operations may be independent and I/O-bound. Running independent calls concurrently can reduce the time a customer waits for the dashboard.

But concurrency must be controlled. We will later learn how to configure thread pools, limit simultaneous external calls, apply timeouts, and handle failures.

For now, remember:

**Use concurrency to overlap independent waiting work. Do not assume that more threads automatically mean more speed.**

<br>

## 16. Lesson Completion Checklist

Before moving to the next lesson, make sure you can:

- [ ] Explain CPU-bound work in your own words.
- [ ] Explain I/O-bound work in your own words.
- [ ] Identify whether a task is CPU-bound or I/O-bound.
- [ ] Explain why independent I/O operations can run concurrently.
- [ ] Compare sequential and concurrent execution.
- [ ] Explain why concurrency does not always improve performance.
- [ ] Build the Turf Dashboard Aggregator API.
- [ ] Measure and compare its execution time.

<br>

## 17. What Comes Next?

**Lesson 3 — Spring `@Async` and Its Limitations**

You will learn how Spring can execute methods asynchronously using `@Async`, how to configure it, and why it has important limitations that developers must understand before using it in a real application.
