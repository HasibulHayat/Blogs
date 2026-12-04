<br>

# Practical Concurrency for Spring Boot - Phase 5, Lesson 1 : How Spring Boot Handles Concurrent HTTP Requests

<br>
<br>

## 1. Why do we need to understand request concurrency?

Imagine Turf is running as a Spring Boot application.

Several users may use the application at the same time:

-   One user opens the turf availability page.
-   Another user requests their booking history.
-   Another user updates their profile.
-   Another user requests a dashboard.
-   Several users may send requests to the same API endpoint
    simultaneously.

A backend must be able to handle multiple requests without making users
wait for every other request to finish.

In a typical Spring MVC application, incoming HTTP requests are
processed by a pool of server threads. This means multiple requests can
execute application code at the same time.

That introduces an important question:

**What happens when multiple request threads access the same Java object
at the same time?**

If the object contains shared mutable state, the application may produce
incorrect results.

<br>

## 2. How Spring Boot handles concurrent HTTP requests

A typical Spring Boot application using Spring MVC runs with an embedded
servlet container, commonly Tomcat.

At a simplified level, request processing looks like this:

``` text
User A ---- HTTP request ----+
                             |
User B ---- HTTP request ----+----> Tomcat
                             |         |
User C ---- HTTP request ----+         |
                                       v
                                Request Thread Pool
                                  |      |      |
                                  v      v      v
                                Thread Thread Thread
                                  A      B      C
                                  |      |      |
                                  v      v      v
                               Controller / Service
```

Each request is generally handled by a server thread while that request
is being processed.

For example:

1.  User A sends a request.
2.  Tomcat assigns an available request-processing thread.
3.  That thread runs the controller and service code for the request.
4.  User B sends another request.
5.  Tomcat may assign a different thread to process User B's request.
6.  Both requests can execute at the same time.

The exact thread-pool configuration depends on the servlet container and
application configuration.

**Important:** This lesson focuses on the usual Spring MVC request
model. Spring WebFlux has a different execution model and should not be
assumed to use one dedicated thread per request in the same way.

<br>

## 3. What does concurrent execution mean?

Concurrent execution means multiple tasks make progress during
overlapping periods of time.

On a machine with multiple CPU cores, tasks may also execute in
parallel. On a single core, the operating system can switch between
runnable threads.

For our Spring Boot application, the practical point is that two request
threads may execute the same service method at overlapping times.

Consider:

``` java
@Service
public class BookingService {

    public void processBooking() {
        System.out.println(
                Thread.currentThread().getName()
        );
    }
}
```

If two requests call `processBooking()` at nearly the same time, the
method may execute on two different threads.

The service object is not duplicated just because two requests call it.

That leads to the next important concept.

<br>

## 4. Understanding Spring singleton beans

Spring beans are singleton-scoped by default.

This means Spring normally creates one instance of a bean per
application context and reuses that instance when it is injected into
other components.

Example:

``` java
@Service
public class BookingService {

    public void createBooking() {
        System.out.println("Creating booking");
    }
}
```

A controller may inject that service:

``` java
@RestController
@RequestMapping("/api/bookings")
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping
    public String createBooking() {
        bookingService.createBooking();
        return "Booking request received";
    }
}
```

If many requests call this controller, they normally use the same
`BookingService` instance.

``` text
                    Spring Application Context
                              |
                              v
                     BookingService instance
                              ^
                 _____________|_____________
                |             |             |
                |             |             |
             Request A     Request B     Request C
             Thread A      Thread B      Thread C
```

The important distinction:

-   One singleton service object can be accessed by many threads.
-   Each method invocation has its own local variables.
-   Instance fields belong to the shared service object.
-   Mutable instance fields can therefore be accessed by multiple
    request threads.

**Singleton does not mean thread-safe.** Spring manages the bean's
lifecycle and scope; it does not automatically make your fields safe for
concurrent access.

<br>

## 5. Local variables versus shared instance fields

This distinction is fundamental to writing thread-safe Spring services.

### A. Local variables

``` java
@Service
public class GreetingService {

    public String createGreeting(String name) {
        String message = "Hello, " + name;
        return message;
    }
}
```

Each method invocation gets its own local `message` variable.

If two threads call this method, they do not share that local variable.

Conceptually:

``` text
Thread A                         Thread B
   |                                |
   v                                v
createGreeting("A")              createGreeting("B")
   |                                |
message = "Hello, A"              message = "Hello, B"
```

This method does not have shared mutable instance state.

### B. Shared instance fields

``` java
@Service
public class GreetingService {

    private String message;

    public String createGreeting(String name) {
        message = "Hello, " + name;
        return message;
    }
}
```

Here, `message` is an instance field. All requests using this singleton
service access the same field.

One thread can overwrite the value while another thread is using it.

For example:

``` text
Thread A                         Thread B
   |                                |
   v                                v
message = "Hello, A"                |
   |                                |
   |                         message = "Hello, B"
   |                                |
   v                                v
return message                   return message
```

Thread A may unexpectedly return `"Hello, B"`.

The exact interleaving is not guaranteed. That is the problem: the
result depends on how the threads happen to execute.

**Rule of thumb:** Prefer stateless Spring services. Keep
request-specific data in method parameters and local variables rather
than mutable singleton instance fields.

<br>

## 6. What is a race condition?

A race condition occurs when the correctness of a program depends on the
timing or interleaving of concurrent operations.

Consider this counter:

``` java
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

At first glance, `count++` looks like one operation.

But it is effectively a read-modify-write sequence:

1.  Read the current value.
2.  Add one.
3.  Write the new value.

Suppose `count` is initially `10`.

Two request threads call `increment()` at the same time:

``` text
Thread A                         Thread B
   |                                |
   v                                v
Read count = 10                 Read count = 10
   |                                |
Add 1 -> 11                     Add 1 -> 11
   |                                |
Write count = 11                Write count = 11
```

The final value is `11`, even though two increments happened.

We expected `12`.

One increment was lost. This is called a **lost update**.

<br>

## 7. Why `count++` is not thread-safe

The `++` operator is not an atomic operation for a normal shared `int`
field.

Atomic means an operation behaves as one indivisible unit from the
perspective of other threads.

The read, addition, and write involved in `count++` can interleave with
another thread's operations.

This means:

``` java
count++;
```

is not a safe way to update a shared counter when multiple threads may
execute it concurrently.

Adding a small delay can make the race easier to observe in a
demonstration, but the delay is not the cause of the race. The
underlying problem is the unsynchronized read-modify-write operation.

<br>

## 8. Build a small Spring Boot application to reproduce the problem

Before fixing the problem, reproduce it.

Create a Spring Boot project with:

-   Spring Web
-   Java 17 or later
-   No database
-   No additional concurrency libraries

### A. Create the counter service

``` java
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

For now, this service intentionally contains a thread-safety bug.

### B. Create the controller

``` java
@RestController
@RequestMapping("/api/counter")
public class CounterController {

    private final CounterService counterService;

    public CounterController(CounterService counterService) {
        this.counterService = counterService;
    }

    @PostMapping("/increment")
    public String increment() {
        counterService.increment();
        return "Incremented";
    }

    @GetMapping
    public int getCount() {
        return counterService.getCount();
    }

    @PostMapping("/reset")
    public String reset() {
        counterService.reset();
        return "Counter reset";
    }
}
```

### C. Run the application

Start the Spring Boot application.

Send a request:

``` bash
curl -X POST http://localhost:8080/api/counter/increment
```

Read the counter:

``` bash
curl http://localhost:8080/api/counter
```

Send a few sequential increment requests. The counter should increase as
expected.

However, sequential requests do not reliably expose the race condition.
We need to send many requests concurrently.

<br>

## 9. Reproduce the race condition with concurrent requests

Use a load-testing tool or write a small Java test that sends many
requests at the same time.

For example, you can use a JUnit test with an `ExecutorService` and an
HTTP client.

The test should:

1.  Reset the counter to zero.
2.  Prepare a number of concurrent increment requests.
3.  Start those requests using multiple worker threads.
4.  Wait for every request to finish.
5.  Read the counter.
6.  Compare the actual result with the expected result.

Suppose you send 1,000 increment requests.

Expected result:

``` text
Expected count = 1000
```

With the unsafe implementation, the actual result may be lower than
1,000.

**Important:** A race condition is timing-dependent. One run may appear
correct. Run the test repeatedly and increase the number of concurrent
requests to improve the chance of observing the issue.

Do not run the reset endpoint while the concurrent test is still
running. That would introduce another source of incorrect results.

<br>

## 10. Fix the race condition using `synchronized`

One solution is to protect the critical section with `synchronized`.

``` java
@Service
public class CounterService {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }

    public synchronized void reset() {
        count = 0;
    }
}
```

### What does `synchronized` do?

For an instance synchronized method, Java uses the current object as the
lock.

In this example, the lock is the `CounterService` instance.

Only one thread at a time can execute a synchronized instance method
protected by that same object's monitor.

Imagine two request threads call `increment()`:

``` text
Thread A                         Thread B
   |                                |
   v                                v
Acquires service lock           Waits for lock
   |
   v
count++
   |
   v
Releases lock
                                    |
                                    v
                              Acquires lock
                                    |
                                    v
                                  count++
                                    |
                                    v
                              Releases lock
```

Now the two increments cannot interleave inside the synchronized method.

### Important details

-   `synchronized` provides mutual exclusion for code using the same
    monitor.
-   Other threads trying to enter a synchronized method using that
    monitor must wait.
-   A synchronized instance method locks the current object.
-   A synchronized static method locks the `Class` object.
-   Synchronization is local to the JVM. It does not coordinate separate
    Spring Boot instances.

In this example, synchronizing `increment()`, `getCount()`, and
`reset()` makes access to this counter consistent with the same lock.

<br>

## 11. Fix the counter using `AtomicInteger`

Java provides atomic classes for thread-safe operations on individual
values.

For an integer counter, use `AtomicInteger`.

``` java
@Service
public class CounterService {

    private final AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }

    public void reset() {
        count.set(0);
    }
}
```

### Understanding the important methods

``` java
count.incrementAndGet();
```

Atomically increments the value and returns the updated value.

``` java
count.get();
```

Returns the current value.

``` java
count.set(0);
```

Sets the value to zero.

### Why is `AtomicInteger` useful?

The increment operation is atomic. Multiple threads can call
`incrementAndGet()` without losing increments.

For a simple shared counter, this is often more direct than using
`synchronized`.

### `synchronized` versus `AtomicInteger`

      synchronized                       AtomicInteger
      ---------------------------------- ----------------------------------
      Uses an object's monitor lock.     Provides atomic operations for an
                                         integer value.

      Can protect a larger critical     Best suited to atomic operations on
      section involving multiple        an individual value.
      operations or fields.

      Threads may wait to acquire       Atomic operations are designed for
      the monitor.                      concurrent access without using an
                                         explicit synchronized block.

      Useful when several operations   Useful for counters and simple
      must be protected together.       atomic updates.

**Important:** `AtomicInteger` does not automatically make a group of
operations on several fields atomic. It protects operations on that
integer.

<br>

## 12. The most important Spring Boot rule: prefer stateless services

You should not solve every concurrency problem by adding `synchronized`
or `AtomicInteger`.

Often, the better solution is to avoid shared mutable state in the first
place.

Consider this service:

``` java
@Service
public class BookingMessageService {

    private String currentMessage;

    public String createMessage(String customerName) {
        currentMessage = "Booking created for " + customerName;
        return currentMessage;
    }
}
```

This service stores request-specific information in a shared instance
field.

That is dangerous because multiple requests can overwrite the field.

A better implementation is:

``` java
@Service
public class BookingMessageService {

    public String createMessage(String customerName) {
        String message = "Booking created for " + customerName;
        return message;
    }
}
```

Now the message is a local variable created separately for each method
invocation.

### What does stateless mean here?

A stateless service does not keep request-specific mutable data in its
instance fields between method calls.

It can still:

-   Inject repositories and other Spring beans.
-   Read configuration.
-   Call other services.
-   Use local variables.
-   Work with immutable objects.
-   Access properly synchronized shared components when necessary.

Stateless does not mean the entire application has no state. It means
the service does not store changing request-specific state in shared
instance fields.

<br>

## 13. How to inspect request threads in Spring Boot

Let's observe which threads handle incoming requests.

Add this to a controller:

``` java
@GetMapping("/thread")
public String getThreadName() {
    return Thread.currentThread().getName();
}
```

Call the endpoint several times:

``` bash
curl http://localhost:8080/api/counter/thread
```

You may see thread names similar to:

``` text
http-nio-8080-exec-1
http-nio-8080-exec-2
http-nio-8080-exec-3
```

The exact names depend on the server and configuration.

Now send multiple requests concurrently. You may observe different
request threads handling them.

This demonstrates why a singleton service must be designed with
concurrent access in mind.

<br>

## 14. Real-world considerations for Turf

### Scenario A: A shared request counter

Suppose you want to count how many times a particular endpoint has been
called.

An in-memory `int` field with `count++` is unsafe under concurrent
requests.

For a simple process-local demonstration, `AtomicInteger` can be
appropriate.

However, an in-memory counter:

-   Resets when the application restarts.
-   Is separate in each Spring Boot instance.
-   Is not a reliable source of business data.
-   Does not provide a durable application-wide count.

For real business metrics, use an appropriate metrics or persistence
solution.

### Scenario B: Shared mutable booking data

Imagine a singleton service stores the current user's booking request:

``` java
@Service
public class BookingService {

    private BookingRequest currentRequest;

    public void process(BookingRequest request) {
        currentRequest = request;
        // Process currentRequest
    }
}
```

Two users can call `process()` at the same time and overwrite
`currentRequest`.

Instead, use the method parameter directly:

``` java
@Service
public class BookingService {

    public void process(BookingRequest request) {
        // Process this request
    }
}
```

The request object belongs to that invocation. Do not copy it into a
shared mutable field.

### Scenario C: Multiple Spring Boot instances

Suppose Turf eventually runs three application instances:

``` text
                  Load Balancer
                  /     |     \
                 /      |      \
                v       v       v
             App 1    App 2    App 3
               |        |        |
               v        v        v
           Service 1 Service 2 Service 3
```

Each instance has its own Spring application context and its own
singleton service instances.

A `synchronized` method in App 1 does not lock the corresponding service
in App 2.

An `AtomicInteger` in App 1 is also independent of an `AtomicInteger` in
App 2.

Therefore:

-   Java synchronization protects shared objects within one JVM.
-   It does not coordinate separate application instances.
-   Shared business consistency across instances requires shared
    infrastructure.

We will study database concurrency and distributed coordination in later
phases.

<br>

## 15. Common mistakes and failure scenarios

      Mistake                              Why it is problematic
      -----------------------------------  -----------------------------------
      Assuming singleton means             A singleton bean can be accessed by
      thread-safe                           many request threads.

      Storing request data in mutable       Concurrent requests can overwrite
      service fields                        each other's data.

      Assuming count++ is atomic            It is a read-modify-write operation
                                            and can lose updates.

      Using AtomicInteger for every         It only provides atomic operations
      concurrency problem                   on an individual value.

      Assuming synchronized protects       It only coordinates threads using
      multiple application instances       the same monitor in the same JVM.

      Testing only sequential requests      Sequential requests may not expose
                                            a race condition.

      Assuming one successful test run     Race conditions depend on timing and
      proves thread safety                  may not appear in every run.

      Adding synchronization everywhere    It can create unnecessary waiting
                                            and reduce concurrency.

<br>

## 16. Interview questions and answers

<br>

**Q1. How does Spring Boot handle multiple HTTP requests?**

In a typical Spring MVC application, the embedded servlet container uses
a pool of request-processing threads. Multiple requests can be processed
concurrently by different threads.

<br>

**Q2. Are Spring beans singleton by default?**

Yes. Spring beans are singleton-scoped by default. Normally, one bean
instance is created per application context.

<br>

**Q3. Does singleton scope mean a bean is thread-safe?**

No. Multiple threads can access the same singleton instance. Thread
safety depends on how the bean is implemented.

<br>

**Q4. Are local variables shared between request threads?**

Local variables belong to individual method invocations. Two concurrent
invocations have separate local variables. However, an object referenced
by a local variable may still be shared elsewhere.

<br>

**Q5. Why is `count++` not thread-safe?**

Because it involves reading the current value, incrementing it, and
writing the result. Concurrent threads can interleave these steps and
lose updates.

<br>

**Q6. What is a race condition?**

A race condition occurs when a program's correctness depends on the
timing or interleaving of concurrent operations.

<br>

**Q7. What does `synchronized` do?**

It provides mutual exclusion using a monitor lock. Only one thread at a
time can execute code protected by the same monitor.

<br>

**Q8. What is the difference between `synchronized` and
`AtomicInteger`?**

`synchronized` protects a critical section using a monitor lock.
`AtomicInteger` provides atomic operations on one integer value.

<br>

**Q9. Does `synchronized` work across multiple Spring Boot instances?**

No. Java monitors are local to a JVM. Separate application instances do
not share the same monitor.

<br>

**Q10. What is a stateless Spring service?**

A service that does not keep request-specific mutable data in its
instance fields between method calls. It generally uses method
parameters and local variables for request-specific work.

<br>

**Q11. Can a service have instance fields and still be thread-safe?**

Yes. Immutable fields, thread-safe components, and correctly
synchronized shared state can be safe. The problem is unsafely shared
mutable state.

<br>

**Q12. Does `AtomicInteger` make an entire service thread-safe?**

No. It makes its own supported integer operations atomic. Other fields
and multi-step business operations need their own safety design.

<br>

## 17. Practice questions with answers

<br>

**1. A singleton Spring service has a field `private int count`. Ten
request threads call `count++`. Is this safe?**

No. The increment is not atomic, so updates can be lost.

<br>

**2. Two threads call the same service method, which declares
`String message` as a local variable. Do they share that variable?**

No. Each method invocation has its own local variable.

<br>

**3. Two threads call a service method that writes to `this.message`.
Can they interfere with each other?**

Yes. The field belongs to the shared service instance, so both threads
can access and overwrite it.

<br>

**4. What is the expected benefit of making `increment()`
synchronized?**

Only one thread at a time can execute that synchronized instance method
on the same service object, preventing concurrent increments from
interleaving.

<br>

**5. Which Java class is suitable for a simple thread-safe integer
counter?**

`AtomicInteger` is suitable for atomic operations on a shared integer.

<br>

**6. If three Spring Boot instances each have an `AtomicInteger`, do
they share one counter?**

No. Each JVM has its own application instance and its own counter.

<br>

**7. Does a successful sequential test prove that a shared counter is
thread-safe?**

No. The test must exercise concurrent access. Even a concurrent test may
need repeated runs to expose a timing-dependent bug.

<br>

**8. Why should request-specific data generally not be stored in
singleton service fields?**

Because concurrent requests share the same service instance and can
overwrite each other's data.

<br>

## 18. System design: A thread-safe request counter for Turf

<br>

### Question

Build a small API that counts how many times its increment endpoint is
called.

Requirements:

-   Multiple users can call the endpoint simultaneously.
-   Every successful increment should be counted.
-   The API should expose the current count.
-   The implementation should be safe for concurrent requests.
-   The first version should run in one Spring Boot instance.
-   Do not use a database in this exercise.

<br>

### Initial architecture

``` text
Client Requests
      |
      v
Spring Boot / Tomcat
      |
      v
CounterController
      |
      v
CounterService
      |
      v
Shared Counter
```

### First implementation: intentionally unsafe

``` java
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

Run concurrent requests and observe whether the final count is always
correct.

### Second implementation: use AtomicInteger

``` java
@Service
public class CounterService {

    private final AtomicInteger count = new AtomicInteger();

    public void increment() {
        count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

Run the same test again.

### Suggested API

      Method    Endpoint                  Purpose
      --------  ------------------------  -------------------------
      POST      /api/counter/increment    Increment the counter
      GET       /api/counter              Read the current count
      POST      /api/counter/reset        Reset the counter
      GET       /api/counter/thread       Inspect the request thread

### What should your test prove?

If you send 1,000 concurrent increment requests after resetting the
counter, the final count should be exactly 1,000.

Run the test repeatedly.

Also test the synchronized implementation and compare it with the
`AtomicInteger` implementation.

### Important limitations

This counter is only in memory and only local to one application
instance.

It will reset when the application restarts, and multiple instances will
maintain separate values.

The purpose of this project is to understand concurrent HTTP requests
and thread safety inside one Spring Boot application---not to build a
production analytics counter.

<br>

## 19. Key takeaways

1.  A typical Spring MVC application handles requests using a
    server-managed thread pool.
2.  Multiple HTTP requests can execute application code concurrently.
3.  Spring beans are singleton-scoped by default.
4.  Singleton scope does not automatically make a bean thread-safe.
5.  Local variables belong to individual method invocations.
6.  Mutable instance fields in singleton services can be shared by
    concurrent requests.
7.  `count++` is not an atomic operation.
8.  Race conditions can cause lost updates and incorrect results.
9.  `synchronized` protects critical sections using a monitor lock.
10. `AtomicInteger` provides atomic operations for a shared integer.
11. Stateless service design helps avoid many concurrency problems.
12. Java synchronization and atomic variables are local to one JVM.
13. Multi-instance coordination and database consistency require other
    mechanisms, which we will study in later phases.

<br>

## 20. Completion checklist

Before moving to the next lesson, make sure you can:

-   [ ] Explain how Tomcat processes concurrent HTTP requests.
-   [ ] Explain why multiple requests can access the same singleton
    service.
-   [ ] Distinguish local variables from instance fields.
-   [ ] Explain what a race condition is.
-   [ ] Reproduce a lost-update problem with `count++`.
-   [ ] Fix the counter using `synchronized`.
-   [ ] Fix the counter using `AtomicInteger`.
-   [ ] Explain why stateless services are easier to make thread-safe.
-   [ ] Explain why `synchronized` does not coordinate multiple Spring
    Boot instances.
-   [ ] Build and test the Concurrent Counter API.

<br>

## 21. What comes next?

In Lesson 2, we will study **CPU-bound versus I/O-bound tasks**.

You will learn:

-   What makes a task CPU-bound.
-   What makes a task I/O-bound.
-   Why waiting for external operations is different from doing CPU
    work.
-   Why adding more threads does not always make an application faster.
-   How to compare sequential and concurrent execution in a Spring Boot
    API.

We will build a small Parallel Data Aggregator API and measure how
concurrent execution changes response time.

<br>
