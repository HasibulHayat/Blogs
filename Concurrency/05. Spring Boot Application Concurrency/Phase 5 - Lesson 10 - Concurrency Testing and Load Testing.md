# Phase 5 — Lesson 10: Concurrency Testing and Load Testing

<br>

## 1. What You Will Learn

You have now learned how to write concurrent code in Spring Boot:

- Handle multiple HTTP requests.
- Use executors and thread pools.
- Run background tasks with `@Async`.
- Combine work with `CompletableFuture`.
- Limit access with `Semaphore`.
- Schedule background tasks.
- Protect shared state.
- Handle slow operations, timeouts, and cancellation.

But there is one important question:

**How do you know your application actually works correctly when many requests arrive at the same time?**

A feature may work perfectly when you test it manually with one request. It may fail when 100 requests arrive together.

In this lesson, you will learn how to test concurrency deliberately.

You will cover:

- Why normal unit tests are not enough for concurrency bugs.
- How to write concurrent tests with JUnit.
- How to reproduce race conditions.
- How to test an HTTP endpoint with many concurrent requests.
- The difference between correctness testing and load testing.
- Throughput, latency, and error rate.
- How to test thread-pool saturation.
- How to observe thread pools and application behavior.

By the end, you will build a small concurrency testing laboratory for your Spring Boot application.

<br>

## 2. Why Do We Need Concurrency Testing?

Imagine you write this service:

```java
@Service
public class CounterService {

    private int count = 0;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

You test it manually:

1. Call the increment endpoint.
2. Check the counter.
3. It increases by one.
4. Everything appears to work.

But what happens when 1,000 requests call `increment()` at nearly the same time?

Some increments may be lost because `count++` is not an atomic operation.

You already reproduced this problem in Lesson 1, when the expected count was 1,000 but the actual count was 955.

That is exactly why concurrency testing matters.

**A concurrency bug may only appear when multiple threads interact at the same time.**

<br>

## 3. Unit Tests vs Concurrency Tests vs Load Tests

These types of tests have different goals.

| Test type | Main question |
|---|---|
| Unit test | Does this method behave correctly in isolation? |
| Concurrency test | Does it remain correct when multiple threads use it at the same time? |
| Load test | How does the application behave under a specified amount of traffic? |

For example, a normal unit test might verify:

```java
@Test
void incrementShouldIncreaseCounter() {
    counterService.increment();

    assertEquals(1, counterService.getCount());
}
```

This test is useful, but it does not prove that the counter is thread-safe.

A concurrency test needs multiple threads to call the service at the same time.

A load test goes further: it sends traffic to the application and measures how it behaves.

<br>

## 4. Build a Concurrent Service Test with JUnit

Let's test a counter service directly, without HTTP.

First, use this service with an intentionally unsafe implementation:

```java
@Service
public class CounterService {

    private int count = 0;

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }

    public void reset() {
        count = 0;
    }
}
```

Now create a test:

```java
@SpringBootTest
class CounterConcurrencyTest {

    @Autowired
    private CounterService counterService;

    @Test
    void shouldHandleConcurrentIncrements() throws Exception {

        int numberOfTasks = 1000;

        ExecutorService executor =
                Executors.newFixedThreadPool(50);

        CountDownLatch startSignal =
                new CountDownLatch(1);

        counterService.reset();

        List<Future<?>> futures = new ArrayList<>();

        for (int i = 0; i < numberOfTasks; i++) {

            Future<?> future = executor.submit(() -> {

                try {
                    startSignal.await();
                    counterService.increment();

                } catch (InterruptedException exception) {
                    Thread.currentThread().interrupt();
                    throw new RuntimeException(exception);
                }
            });

            futures.add(future);
        }

        startSignal.countDown();

        for (Future<?> future : futures) {
            future.get();
        }

        executor.shutdown();

        assertEquals(
                numberOfTasks,
                counterService.getCount()
        );
    }
}
```

Let's understand the important pieces.

### 4.1 ExecutorService

```java
ExecutorService executor =
        Executors.newFixedThreadPool(50);
```

This creates a pool with 50 worker threads.

We submit 1,000 tasks, but only up to 50 tasks can execute at once. The remaining submitted tasks wait in the executor's work queue.

### 4.2 CountDownLatch

```java
CountDownLatch startSignal =
        new CountDownLatch(1);
```

Each task waits here:

```java
startSignal.await();
```

The main test thread eventually calls:

```java
startSignal.countDown();
```

That releases the waiting tasks.

This helps many tasks begin competing for the shared counter at nearly the same time.

It does not guarantee that all 1,000 tasks execute at the exact same instant. There are only 50 worker threads in this example.

### 4.3 Future.get()

```java
for (Future<?> future : futures) {
    future.get();
}
```

This waits for each submitted task to finish.

Without waiting for the tasks to finish, the test might read the counter too early.

### 4.4 Assertion

```java
assertEquals(
        numberOfTasks,
        counterService.getCount()
);
```

We expect 1,000 increments.

With the unsafe `count++` implementation, this test may expose lost updates. The exact incorrect result can vary from run to run. A test that passes once does not prove the implementation is safe.

Now change the service to use:

```java
public synchronized void increment() {
    count++;
}
```

Run the test again.

The synchronized method protects the increment operation on that service instance.

You can also use an `AtomicInteger` for a simple counter.

**Important test hygiene:** in production-quality tests, make sure executors are shut down even if an assertion or task fails. A `try/finally` block or a managed executor lifecycle helps prevent test threads from leaking.

<br>

## 5. Test the Real HTTP Endpoint

Testing a service directly is useful, but your application is an HTTP application.

You should also test the full path:

```text
HTTP request
    |
    v
Controller
    |
    v
Service
    |
    v
Shared state
```

In an earlier lesson, you used a test with:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
```

This starts the application on a random local port for the test.

You then used Java's `HttpClient` to send many concurrent POST requests.

The important parts of that approach are:

1. Start the Spring Boot application.
2. Reset the counter before the test.
3. Submit many HTTP requests using an executor.
4. Release the requests using a `CountDownLatch`.
5. Wait for all requests to finish.
6. Call the GET endpoint.
7. Assert that the final count matches the number of successful increments.

For example, if you send 1,000 successful increment requests, the final count should be 1,000.

Make sure your test checks HTTP response status codes. A request that returned an error should not be counted as a successful increment.

### Why test through HTTP?

It tests more than the service method. It exercises request handling, controller mappings, dependency injection, and the service used by the endpoint.

<br>

## 6. Concurrency Tests Can Be Nondeterministic

A concurrency bug does not necessarily appear every time.

For example, the unsafe counter may sometimes produce:

```text
Expected: 1000
Actual:   997
```

Another run might produce:

```text
Expected: 1000
Actual:   1000
```

Does that mean the code is safe because one run passed?

No.

Thread scheduling changes between runs. The timing that exposes a race condition may not happen every time.

To improve your tests:

- Run enough concurrent operations to make the race easier to expose.
- Repeat the test when investigating an intermittent issue.
- Use synchronization tools such as `CountDownLatch` to coordinate test starts.
- Keep the test focused on one behavior.
- Do not treat a passing stress test as a mathematical proof of correctness.

For critical correctness, use an implementation whose synchronization guarantees you understand, then test it.

<br>

## 7. What Is Load Testing?

Concurrency testing asks:

**Does the application remain correct when operations happen concurrently?**

Load testing asks:

**How does the application perform when it receives a certain amount of traffic?**

For example, you might want to know:

- Can the API handle 100 requests per second?
- What is the average response time?
- How many requests fail?
- What happens when 500 users send requests together?
- Does latency increase when the thread pool becomes busy?

Load testing helps you understand the capacity and performance characteristics of your application.

A tool such as Apache JMeter, Gatling, or k6 can generate HTTP traffic and collect measurements.

For this lesson, you can begin with a small command-line test or use a load-testing tool you are comfortable with.

<br>

## 8. Three Important Load-Test Measurements

### 8.1 Throughput

Throughput measures how much work the application completes over a period of time.

For HTTP APIs, it is commonly expressed as requests per second.

Example:

```text
Application completes 500 requests in 10 seconds.

Throughput = 500 / 10
            = 50 requests per second
```

Higher throughput can be useful, but it does not automatically mean the application is healthy. The application might be completing requests slowly or returning errors.

### 8.2 Latency

Latency is the time taken to complete a request.

For example:

```text
Request A -> 100 ms
Request B -> 150 ms
Request C -> 900 ms
```

Averages are useful, but they can hide slow requests.

You should also look at percentiles:

- **p50:** 50% of requests completed at or below this time.
- **p95:** 95% of requests completed at or below this time.
- **p99:** 99% of requests completed at or below this time.

Imagine:

```text
p50 = 100 ms
p95 = 400 ms
p99 = 1500 ms
```

Most requests are relatively quick, but a small portion take much longer.

For user-facing booking operations, tail latency matters because some customers may experience those slow requests.

### 8.3 Error Rate

Error rate measures the proportion of requests that fail.

For example:

```text
Total requests: 1000
Failed requests: 20

Error rate = 20 / 1000 * 100
            = 2%
```

A system that handles 100 requests per second but fails 20% of them is not performing well.

Always consider throughput, latency, and error rate together.

<br>

## 9. Understand Thread-Pool Saturation

In Lesson 4, you learned that a thread pool has:

- Core threads.
- Maximum threads.
- A task queue.
- A rejection policy.

Now let's see why this matters during load.

Imagine an executor configured like this:

```java
executor.setCorePoolSize(2);
executor.setMaxPoolSize(4);
executor.setQueueCapacity(5);
```

A simplified execution flow is:

1. The executor starts up to two core threads.
2. When both are busy, new tasks are placed in the queue while it has room.
3. Once the queue is full, the executor can create additional threads up to four.
4. If all four threads are busy and the queue is full, the rejection policy applies.

This is called **thread-pool saturation**.

It means the executor has no immediately available capacity for additional tasks under its configured limits.

Depending on the rejection policy, new work may be rejected or handled differently.

### Why does this matter for Turf?

Imagine many customers request booking confirmations at once.

If your notification executor is saturated, new notification tasks may be rejected or delayed.

You need to decide what the application should do:

- Return a clear response?
- Store the notification request for later processing?
- Retry safely?
- Alert the operations team?

The correct choice depends on the business requirement.

Do not blindly increase the maximum thread count. More threads can increase memory use and contention, and may overload the external service you are calling.

<br>

## 10. Observe Your Application

Testing is more useful when you can see what the application is doing.

For this lesson, start by logging:

- Thread names.
- Task start and finish times.
- Task duration.
- Success and failure counts.
- Executor queue size.
- Active thread count.

For example:

```java
System.out.println(
        "Running on: " + Thread.currentThread().getName()
);
```

For a `ThreadPoolTaskExecutor`, you can inspect its underlying pool:

```java
ThreadPoolTaskExecutor executor = ...;

ThreadPoolExecutor pool = executor.getThreadPoolExecutor();

int activeThreads = pool.getActiveCount();
int poolSize = pool.getPoolSize();
int queueSize = pool.getQueue().size();
```

These values can help you understand whether tasks are waiting or worker threads are busy.

They are snapshots, not perfectly stable measurements. The values can change immediately after you read them.

In a production system, use metrics and monitoring rather than relying only on console output. Spring Boot Actuator and Micrometer can help expose application and executor metrics when configured.

<br>

## 11. Practical Exercises

Complete these exercises before moving to the mini-project.

### Exercise 1 — Reproduce a race condition

Use the unsafe counter from Lesson 1.

Write a concurrency test that performs 1,000 increments using 50 worker threads.

Run the test several times and observe the results.

### Exercise 2 — Fix the race condition

Change the counter to use `synchronized`.

Run the same test again.

Then try an `AtomicInteger` implementation.

Explain why both approaches protect this simple counter.

### Exercise 3 — Test an HTTP endpoint

Create an increment endpoint and send 1,000 concurrent HTTP POST requests.

Verify the final count.

Check that every request returned a successful status before comparing the final value.

### Exercise 4 — Measure response time

Send a series of requests to one of your endpoints.

Measure how long each request takes.

Calculate the average response time and identify the slowest requests.

### Exercise 5 — Saturate an executor

Create a small executor with:

- Core pool size: 2
- Maximum pool size: 4
- Queue capacity: 5

Submit more slow tasks than it can handle.

Observe:

- Active thread count.
- Queue size.
- Pool size.
- What happens when capacity is exhausted.

### Exercise 6 — Compare before and after

Run the same workload before and after fixing a concurrency bug.

Compare correctness, throughput, latency, and error rate.

A faster implementation is not better if it produces incorrect results.

<br>

## 12. Mini-Project — Spring Boot Concurrency Testing Laboratory

Build a small project that lets you test the concurrency behavior of your application.

You can reuse your previous counter, notification, and executor examples.

### Part 1 — Concurrent Counter API

Create endpoints:

```text
POST /api/counter/increment
GET  /api/counter
POST /api/counter/reset
```

Write a concurrent HTTP test that sends 1,000 increment requests.

The final counter must match the number of successful increment requests.

### Part 2 — Background Task API

Create an endpoint that submits background work to a configured executor.

Log:

- Task ID.
- Start time.
- Finish time.
- Thread name.
- Success or failure.

Verify that the HTTP request does not wait for the entire background task to finish.

### Part 3 — Executor Saturation

Configure a small executor with a limited queue.

Submit enough slow tasks to reach its capacity.

Observe and record what happens when the executor is saturated.

Test the rejection behavior you configured.

### Part 4 — Semaphore Limiting

Use a semaphore to limit concurrent calls to a simulated external provider.

Send many tasks and verify that no more than the configured number of provider operations are active simultaneously within that application instance.

### Part 5 — Load Test

Use a load-testing tool or a small HTTP client program to send repeated requests.

Record:

- Total requests.
- Successful requests.
- Failed requests.
- Throughput.
- Average latency.
- p95 latency, if your tool provides it.

### Acceptance Criteria

Your project is complete when:

- You can reproduce the unsafe counter problem.
- You can fix it and verify the expected result.
- You can test the application through HTTP.
- You can distinguish concurrency correctness tests from load tests.
- You can measure throughput and latency.
- You can observe executor saturation.
- You can verify semaphore concurrency limits.
- You can explain what happens when an executor rejects work.

<br>

## 13. Common Mistakes to Avoid

1. **Testing only with one request:** this will not reveal many concurrency bugs.
2. **Assuming one passing concurrency test proves safety:** race conditions may be intermittent.
3. **Ignoring failed HTTP responses:** count successful operations, not merely submitted requests.
4. **Measuring only average latency:** p95 and p99 can reveal slow experiences hidden by the average.
5. **Looking only at throughput:** high throughput with a high error rate is not success.
6. **Increasing thread counts without understanding the bottleneck:** this can make resource contention or downstream overload worse.
7. **Ignoring executor queue size and rejection:** background tasks can be delayed or rejected under load.
8. **Confusing a load test with a correctness test:** performance does not prove data correctness.
9. **Testing only on a quiet development machine:** results depend on hardware, configuration, and workload.

<br>

## 14. Interview Questions

**Q1. What is the difference between a concurrency test and a load test?**

A concurrency test checks correctness when multiple threads operate at the same time. A load test measures application behavior under a specified amount of traffic.

**Q2. Why might a race condition not appear every time?**

Because thread scheduling and timing vary. The particular interleaving that exposes the bug may not happen on every run.

**Q3. What is CountDownLatch useful for in a concurrency test?**

It can coordinate multiple tasks so they wait until the test releases them, helping the tasks begin competing at nearly the same time.

**Q4. What is throughput?**

The amount of work completed per unit of time, often measured as requests per second.

**Q5. What is latency?**

The time taken to complete an operation or request.

**Q6. What is p95 latency?**

The latency value at or below which 95% of measured requests completed.

**Q7. What is thread-pool saturation?**

A condition where the executor has reached its configured capacity, with its worker threads busy and its queue full.

**Q8. What happens when an executor is saturated?**

Its rejection policy determines what happens to newly submitted tasks. Tasks may be rejected or handled according to the configured policy.

**Q9. Why is increasing the thread-pool size not always the solution?**

More threads consume resources and may increase contention or overwhelm downstream services. You should identify the actual bottleneck first.

**Q10. What should you measure during a load test?**

At minimum, throughput, latency, and error rate. Thread-pool and resource metrics provide additional context.

<br>

## 15. What You Should Understand Before Moving On

- [ ] I understand why concurrency bugs can escape normal unit tests.
- [ ] I can write a concurrent JUnit test using an executor.
- [ ] I understand how CountDownLatch coordinates task starts.
- [ ] I know why I must wait for submitted tasks to finish before asserting results.
- [ ] I can test a Spring Boot endpoint with concurrent HTTP requests.
- [ ] I understand why concurrency tests can be nondeterministic.
- [ ] I can explain the difference between concurrency testing and load testing.
- [ ] I understand throughput, latency, p95, and error rate.
- [ ] I understand thread-pool saturation and rejection.
- [ ] I can inspect basic executor metrics.
- [ ] I know why performance and correctness must both be tested.

<br>

## 16. What Comes Next?

In Lesson 11, you will build the **Final Phase 5 Project: Turf Background Processing System**.

You will bring together the skills from this phase:

- Background notification processing.
- Parallel dashboard aggregation.
- External API concurrency limits.
- Scheduled reminders.
- Thread-safe in-memory caching.
- Background report generation.
- Timeouts and cancellation.
- Task monitoring.
- Concurrent API testing.

The final project will use in-memory data and simulated external services. We will deliberately keep database concurrency out of this phase so you can focus on Spring Boot application-level concurrency first.
