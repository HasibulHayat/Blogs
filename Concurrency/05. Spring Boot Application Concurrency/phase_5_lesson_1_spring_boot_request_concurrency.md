# Phase 5 --- Lesson 1: How Spring Boot Handles Concurrent HTTP Requests

**Track:** Java Concurrency for the Turf Project\
**Phase:** 5 --- Spring Boot Application Concurrency\
**Lesson:** 1\
**Database:** Not used in this lesson\
**Primary goal:** Understand what happens when multiple HTTP requests
reach a Spring Boot application, and learn how shared mutable state
inside Spring beans can create race conditions.

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this lesson, you should be able to:

-   Explain how an HTTP request reaches a Spring Boot application.
-   Describe the role of the embedded servlet container (Tomcat in a
    typical Spring MVC application).
-   Explain how request-processing threads allow multiple requests to be
    handled concurrently.
-   Understand why Spring singleton beans can be accessed by multiple
    request threads at the same time.
-   Reproduce a race condition in a Spring service.
-   Fix a simple shared-counter race condition using `synchronized` and
    `AtomicInteger`.
-   Inspect the names of the threads handling requests.
-   Explain why thread safety matters even when you do not create
    threads yourself.

## 2. The big idea

In a typical Spring Boot application using Spring MVC and embedded
Tomcat, you do not normally create one Java thread manually for every
HTTP request.

Instead, the servlet container manages a pool of request-processing
threads. When requests arrive, available threads are used to process
them. Multiple requests can therefore execute at the same time.

For example:

1.  User A sends `GET /counter`.
2.  User B sends `GET /counter` almost simultaneously.
3.  Tomcat assigns the requests to available request threads.
4.  Both requests enter your Spring controller and service code.
5.  If both requests access the same mutable object, they may interfere
    with each other unless that shared state is protected.

**Important:** You can encounter concurrency problems in an ordinary
controller or service even if you never write `new Thread(...)`.

## 3. Request flow: from HTTP to your controller

A simplified Spring MVC request flow looks like this:

``` text
HTTP client
    |
    v
Embedded Tomcat
    |
    v
Available request-processing thread
    |
    v
Servlet filters
    |
    v
Spring DispatcherServlet
    |
    v
Controller
    |
    v
Service
    |
    v
HTTP response
```

The diagram is simplified. Real applications may include additional
filters, interceptors, argument resolvers, exception handlers, and other
components.

### What is Tomcat doing?

Tomcat is the embedded servlet container commonly used by Spring Boot
applications. It accepts incoming HTTP connections and uses its
configured resources, including request-processing threads, to process
requests.

A thread pool allows Tomcat to reuse threads rather than creating a
brand-new thread for every request.

### Does every request get its own thread?

In the usual blocking Spring MVC request-processing model, a request is
handled by a servlet container thread while its synchronous processing
runs.

Do not interpret this as a universal rule for every Spring application.
Spring WebFlux and other asynchronous/non-blocking approaches have a
different execution model. We will focus on the usual Spring MVC model
in this lesson.

## 4. Why Spring singleton beans can have race conditions

By default, Spring beans are singleton-scoped. This means Spring
normally creates one shared bean instance per application context.

Suppose a controller uses a singleton service:

``` java
@Service
public class CounterService {

    private int count = 0;

    public int increment() {
        count++;
        return count;
    }
}
```

If two request threads call `increment()` at the same time, they can
both access the same `count` field.

The operation:

``` java
count++;
```

is not one indivisible operation. Conceptually, it involves:

1.  Reading the current value.
2.  Adding one.
3.  Writing the new value.

A possible interleaving is:

``` text
Initial count = 10

Thread A reads 10
Thread B reads 10
Thread A calculates 11
Thread B calculates 11
Thread A writes 11
Thread B writes 11

Final count = 11
Expected count = 12
```

One increment has been lost. This is a **race condition**.

The problem is not that Spring singleton beans are inherently unsafe.
The problem is mutable shared state that is accessed concurrently
without suitable coordination.

### A useful design principle

Prefer stateless controllers and services where practical. Keep
request-specific values in method-local variables rather than mutable
instance fields.

Method-local variables are ordinarily stored in each thread's own stack
frame, so one request's local variable is not directly shared with
another request. Objects referenced by those variables can still be
shared, however.

## 5. Build the first application

Create a Spring Boot project with:

-   Spring Web
-   Java 17 or later
-   Maven or Gradle

No database, JPA, Redis, or external service is required.

Suggested package structure:

``` text
src/main/java/com/example/concurrency/
    ConcurrencyApplication.java
    controller/
        CounterController.java
    service/
        CounterService.java
```

### Step 1 --- Create the service with an unsafe counter

``` java
package com.example.concurrency.service;

import org.springframework.stereotype.Service;

@Service
public class CounterService {

    private int count = 0;

    public int increment() {
        count++;
        return count;
    }

    public int getCount() {
        return count;
    }
}
```

This implementation is intentionally unsafe. Do not treat it as
production-ready code.

### Step 2 --- Create the controller

``` java
package com.example.concurrency.controller;

import com.example.concurrency.service.CounterService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CounterController {

    private final CounterService counterService;

    public CounterController(CounterService counterService) {
        this.counterService = counterService;
    }

    @GetMapping("/counter/increment")
    public String increment() {
        return "Count: " + counterService.increment()
                + " | Thread: " + Thread.currentThread().getName();
    }

    @GetMapping("/counter")
    public String getCount() {
        return "Count: " + counterService.getCount()
                + " | Thread: " + Thread.currentThread().getName();
    }
}
```

### Step 3 --- Run the application

Start the application and call:

``` text
GET http://localhost:8080/counter/increment
GET http://localhost:8080/counter
```

Call the increment endpoint several times. Notice the thread name in the
response.

You will commonly see names associated with Tomcat request-processing
threads, such as `http-nio-8080-exec-1`. The exact name and numbering
can vary by configuration and Spring Boot/Tomcat version.

## 6. Coding task 1 --- Observe concurrent HTTP requests

Before fixing anything, observe how requests are handled.

### Your task

1.  Start the Spring Boot application.
2.  Send several requests to `/counter/increment`.
3.  Send requests close together, rather than waiting for each response
    manually.
4.  Record the thread names returned by the endpoint.
5.  Observe whether different requests are handled by different request
    threads.

You can use Postman, a REST client, or a command-line tool.

**What you should understand:** The servlet container is managing
request threads for you. You did not need to create those threads
yourself.

## 7. Coding task 2 --- Reproduce the race condition

A race condition may not appear every time you test the unsafe counter.
A fast operation can make the bug difficult to observe.

For this exercise, make the unsafe operation easier to interleave by
temporarily adding a small delay between reading and writing.

Replace `increment()` temporarily with:

``` java
public int increment() {
    int current = count;

    try {
        Thread.sleep(1);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new IllegalStateException("Counter operation interrupted", e);
    }

    count = current + 1;
    return count;
}
```

This code is intentionally unsafe and is only for demonstrating the
race.

### Your task

1.  Reset the application so the counter starts at zero.
2.  Send a large number of concurrent requests to `/counter/increment`.
3.  Read the final value from `/counter`.
4.  Compare the final value with the number of successful increment
    requests.
5.  Repeat the experiment several times.

You should be able to observe that the final count can be lower than the
number of successful requests.

### Why did we add `Thread.sleep(1)`?

It makes it more likely that another request thread runs between the
read and write steps. It does **not** create the race condition; the
unsynchronized shared read-modify-write operation is already unsafe. The
delay only makes the problem easier to reproduce.

## 8. Coding task 3 --- Fix the race condition with `synchronized`

Update the service:

``` java
@Service
public class CounterService {

    private int count = 0;

    public synchronized int increment() {
        count++;
        return count;
    }

    public synchronized int getCount() {
        return count;
    }
}
```

For this simple example, synchronization ensures that only one thread at
a time can execute either synchronized instance method on this service
object.

### Your task

1.  Run the same concurrent test again.
2.  Compare the final count with the number of successful requests.
3.  Explain why the race condition no longer occurs in this example.
4.  Consider what happens if the application has multiple instances.

**Important limitation:** `synchronized` protects access to this object
inside this JVM. It does not coordinate separate Spring Boot application
instances running in different JVMs.

## 9. Coding task 4 --- Fix the counter with `AtomicInteger`

Now replace the integer with an atomic variable:

``` java
package com.example.concurrency.service;

import java.util.concurrent.atomic.AtomicInteger;

import org.springframework.stereotype.Service;

@Service
public class CounterService {

    private final AtomicInteger count = new AtomicInteger(0);

    public int increment() {
        return count.incrementAndGet();
    }

    public int getCount() {
        return count.get();
    }
}
```

### Your task

1.  Run the concurrent test again.
2.  Verify the final count.
3.  Compare the `synchronized` and `AtomicInteger` versions.
4.  Explain why `incrementAndGet()` is safe for this counter operation.
5.  Explain why an atomic counter does not automatically make a service
    containing many mutable fields thread-safe.

Do not assume `AtomicInteger` is always better than `synchronized`.
Choose a mechanism based on the operation and the state that must remain
consistent.

## 10. Coding task 5 --- Find a dangerous singleton service

Consider this example:

``` java
@Service
public class GreetingService {

    private String lastUserName;

    public String greet(String userName) {
        lastUserName = userName;
        return "Hello, " + lastUserName;
    }
}
```

Two requests may call this method at the same time. One request can
overwrite `lastUserName` before the other request reads it.

### Your task

Refactor the service so it does not store request-specific data in a
shared instance field.

A safer implementation is:

``` java
@Service
public class GreetingService {

    public String greet(String userName) {
        return "Hello, " + userName;
    }
}
```

**Lesson:** A stateless service is often simpler and safer than a
stateful singleton service.

## 11. Mini project --- Concurrent Counter API

Build a small API that demonstrates the difference between unsafe and
thread-safe shared state.

### Requirements

Create these endpoints:

  Method   Endpoint                   Purpose
  -------- -------------------------- ------------------------------------------
  POST     `/api/counter/increment`   Increment the counter
  GET      `/api/counter`             Return the current counter value
  POST     `/api/counter/reset`       Reset the counter for testing
  GET      `/api/counter/info`        Return the count and current thread name

### Rules

-   Keep the counter in memory.
-   Do not use a database.
-   Do not use `@Async` yet.
-   Do not manually create threads inside the controller.
-   Use constructor injection.
-   Keep controller methods small.
-   First implement the unsafe version, then the synchronized version,
    then the `AtomicInteger` version.

### Example response

``` json
{
  "count": 150,
  "thread": "http-nio-8080-exec-4"
}
```

You may choose your own response DTO instead of returning a raw string.

### Acceptance criteria

-   The API works with ordinary sequential requests.
-   Concurrent requests can expose the unsafe implementation's race
    condition.
-   The synchronized implementation produces the expected count in the
    test.
-   The AtomicInteger implementation produces the expected count in the
    test.
-   The response shows which thread handled the request.
-   Request-specific data is not stored in mutable singleton fields.

### Suggested automated test

Write a test that:

1.  Resets the counter.
2.  Starts a group of concurrent HTTP requests.
3.  Waits for all requests to complete.
4.  Reads the final counter value.
5.  Compares it with the number of successful increments.

Use a concurrency utility such as `ExecutorService` in the test code to
coordinate requests. The application itself should still rely on the
servlet container to process HTTP requests.

## 12. Interview questions

Try answering these without looking at the answers first.

### Beginner

**1. How does Spring Boot handle multiple HTTP requests at the same
time?**

**2. What is the role of embedded Tomcat in a Spring Boot application?**

**3. Does Spring Boot create a new thread manually for every controller
method?**

**4. What is the default scope of a Spring bean?**

**5. Why can a singleton Spring service cause a race condition?**

### Intermediate

**6. If two HTTP requests call the same singleton service method
simultaneously, can they execute at the same time? Explain.**

**7. Are local variables inside a controller method thread-safe? Are
objects referenced by those variables always thread-safe?**

**8. Why is `count++` not an atomic operation?**

**9. How would you make a shared counter thread-safe? Compare
`synchronized` and `AtomicInteger`.**

**10. Does using `synchronized` in a Spring service block every request
in the application? Explain exactly what gets blocked.**

**11. Why is keeping a service stateless generally a good design?**

### Advanced / Real-world

**12. If a Spring Boot application has 200 simultaneous incoming
requests, does that mean it creates 200 new threads?**

**13. What happens when all request-processing threads are busy?**

**14. Why is `synchronized` insufficient when an application runs on
multiple server instances?**

**15. Can a Spring singleton bean be thread-safe without using
`synchronized`? Give examples.**

**16. Is `AtomicInteger` enough to make a service thread-safe if the
service contains several related mutable fields? Why or why not?**

**17. What is the difference between thread safety and scalability?**

**18. Why might a stateless service still call a thread-unsafe
third-party library?**

### Interview answer checkpoints

Use these points to evaluate your answers:

  -----------------------------------------------------------------------
  Question area                       A good answer should mention
  ----------------------------------- -----------------------------------
  Request handling                    Servlet container, request threads,
                                      concurrent execution

  Tomcat                              Embedded servlet container and
                                      managed request-processing
                                      resources

  Singleton scope                     One shared bean instance per
                                      application context

  Race conditions                     Concurrent access to shared mutable
                                      state

  `count++`                           Read-modify-write operation

  `synchronized`                      Mutual exclusion using an object's
                                      monitor

  `AtomicInteger`                     Atomic operations for a single
                                      integer value

  Stateless services                  Avoid unnecessary shared mutable
                                      instance state

  Thread pool saturation              Limited processing capacity and
                                      request queuing/rejection behavior

  Multiple instances                  Each JVM has its own memory and
                                      intrinsic locks

  Thread safety vs scalability        Correctness under concurrency vs
                                      ability to handle increased load
  -----------------------------------------------------------------------

## 13. Common mistakes to avoid

1.  **Assuming singleton means one request at a time.** Singleton
    describes bean scope, not synchronization.
2.  **Putting request-specific values in service fields.** Multiple
    requests may overwrite those fields.
3.  **Assuming `count++` is atomic.** It is not.
4.  **Thinking `synchronized` protects all application instances.** It
    only coordinates threads using the same monitor in the same JVM.
5.  **Using `AtomicInteger` for complex multi-field invariants.**
    Atomicity of one variable does not make a larger operation atomic.
6.  **Assuming a race condition will reproduce every time.** Concurrency
    bugs can be timing-dependent.
7.  **Adding `Thread.sleep()` as a fix.** A delay is not synchronization
    and does not make shared state safe.

## 14. What you should be able to explain before moving on

Do not move to Lesson 2 until you can explain these in your own words:

-   How an HTTP request reaches a Spring MVC controller.
-   What Tomcat's request-processing threads do.
-   Why multiple requests can execute the same service concurrently.
-   Why singleton beans with mutable instance fields can be dangerous.
-   How to reproduce a race condition with a shared counter.
-   How `synchronized` and `AtomicInteger` solve the counter problem.
-   Why stateless service design is useful.
-   Why JVM-level synchronization does not coordinate multiple
    application instances.

## 15. Lesson completion checklist

-   [ ] Created a Spring Boot REST application.
-   [ ] Observed request-processing thread names.
-   [ ] Built an intentionally unsafe shared counter.
-   [ ] Reproduced a race condition using concurrent requests.
-   [ ] Fixed the counter using `synchronized`.
-   [ ] Fixed the counter using `AtomicInteger`.
-   [ ] Refactored a stateful singleton service into a stateless
    service.
-   [ ] Built the Concurrent Counter API mini project.
-   [ ] Wrote an automated concurrent test.
-   [ ] Practiced the interview questions.

------------------------------------------------------------------------

## Next lesson

**Lesson 2 --- CPU-bound vs I/O-bound Tasks**

You will learn why some operations consume CPU while others spend most
of their time waiting, why that distinction matters in Spring Boot, and
how to compare sequential and concurrent execution with a practical
Parallel Data Aggregator API.

**Remember:** The goal of this lesson is not merely to make a counter
work. It is to understand that Spring Boot applications are concurrent
by default in the usual Spring MVC setup, and that your service code
must be designed with that reality in mind.
