# Phase 5 — Lesson 8: Thread Safety in Spring Services

<br>

## 1. What You Will Learn

In earlier lessons, you discovered that a Spring Boot application can handle many HTTP requests at the same time. You also saw what can happen when multiple threads update the same variable: some updates can be lost.

Now we will look at a very important question:

**How do we write Spring services that behave correctly when many threads use them at the same time?**

You will learn:

- Why Spring singleton beans can be accessed by many threads.
- What shared mutable state means.
- Why stateless services are usually easier to make thread-safe.
- How immutable objects help.
- When to use `synchronized` and atomic variables.
- How `ConcurrentHashMap` differs from `HashMap`.
- What `ThreadLocal` does and why it needs care.

By the end, you will build a small thread-safe in-memory Turf cache.

<br>

## 2. Why Should We Care About Thread Safety?

Imagine your Turf application receives these requests at almost the same time:

```text
Request A -> BookingService
Request B -> BookingService
Request C -> BookingService
Request D -> BookingService
```

In a typical Spring Boot application, a service annotated with `@Service` is a singleton by default. Spring normally creates one instance of that service bean in the application context and shares it with callers.

So the requests may all use the same object:

```text
             BookingService
             (one object)
             /    |    \
            /     |     \
       Thread A Thread B Thread C
```

This is not automatically a problem. The problem appears when those threads access and modify shared data without appropriate protection.

<br>

## 3. What Is Shared Mutable State?

Let's break the phrase into three parts.

- **State:** data stored by an object.
- **Mutable:** data that can change.
- **Shared:** multiple threads can access the same data.

For example:

```java
@Service
public class BookingCounterService {

    private int totalBookings = 0;

    public void increment() {
        totalBookings++;
    }

    public int getTotalBookings() {
        return totalBookings;
    }
}
```

The variable `totalBookings` is state, mutable, and shared because multiple request threads can access this singleton service.

The operation `totalBookings++` is not one indivisible operation. It involves reading the current value, calculating a new value, and writing it back. Two threads can interfere with one another and cause lost updates.

You reproduced this kind of bug in Lesson 1.

<br>

## 4. The Easiest Strategy: Keep Services Stateless

A stateless service does not keep request-specific, changing data in its own instance fields.

Consider this service:

```java
@Service
public class PriceCalculatorService {

    public int calculatePrice(int hours, int pricePerHour) {
        return hours * pricePerHour;
    }
}
```

The inputs are local to the method call.

```text
Thread A:
hours = 2
pricePerHour = 1000
result = 2000

Thread B:
hours = 3
pricePerHour = 1000
result = 3000
```

Each thread has its own method execution and its own local variables. The service does not store those values in shared instance fields.

This is generally much easier to use safely from multiple threads.

**A useful Spring service design rule:**

- Keep service fields for dependencies and stable configuration.
- Keep request-specific values in method parameters and local variables.
- Avoid storing the current user's or current booking's data in mutable singleton fields.

Dangerous example:

```java
@Service
public class BookingService {

    private Long currentUserId;

    public void book(Long userId) {
        currentUserId = userId;

        // Perform booking work
    }
}
```

Imagine Thread A sets `currentUserId = 101`, then Thread B sets it to `202`. When Thread A continues and reads the field, it may now see `202`.

Instead, use the method parameter:

```java
@Service
public class BookingService {

    public void book(Long userId) {
        // Use this method's userId parameter
    }
}
```

<br>

## 5. Immutable Objects

An immutable object is an object whose state cannot be changed after it is created.

For example:

```java
public record BookingSummary(
        Long bookingId,
        Long turfId,
        String status
) {
}
```

A Java record is a convenient way to create a data carrier with final component fields.

```java
BookingSummary summary =
        new BookingSummary(10L, 5L, "CONFIRMED");
```

You cannot later assign a new value to `summary.status`; record components cannot be reassigned.

Why is immutability helpful? If multiple threads read the same immutable object, they cannot interfere by changing its fields.

However, an immutable reference does not automatically make every object it points to immutable.

For example:

```java
public record BookingData(List<String> services) {
}
```

The record's `services` reference cannot be reassigned, but the list itself may still be mutable.

Use a defensive immutable copy when appropriate:

```java
public record BookingData(List<String> services) {

    public BookingData {
        services = List.copyOf(services);
    }
}
```

Now the record stores an unmodifiable copy of the supplied list.

<br>

## 6. Protecting Shared State with synchronized

Sometimes shared mutable state is necessary.

For a simple counter, you can protect the update with `synchronized`:

```java
@Service
public class BookingCounterService {

    private int totalBookings = 0;

    public synchronized void increment() {
        totalBookings++;
    }

    public synchronized int getTotalBookings() {
        return totalBookings;
    }
}
```

Because these are synchronized instance methods on the same service object, they use the same object monitor. Only one thread at a time can execute one of these synchronized methods on that object.

You already learned an important limitation in Lesson 1:

- `synchronized` protects access within the same JVM and the same lock.
- It does not coordinate different application instances.
- Synchronizing methods on one singleton can make unrelated operations wait for one another.

So do not automatically make every service method synchronized.

For real booking consistency, database constraints and transaction/locking strategies will be important in the database-concurrency phase.

<br>

## 7. AtomicInteger: A Thread-Safe Counter

For a simple numeric counter, Java provides atomic classes.

```java
import java.util.concurrent.atomic.AtomicInteger;

@Service
public class BookingCounterService {

    private final AtomicInteger totalBookings =
            new AtomicInteger(0);

    public void increment() {
        totalBookings.incrementAndGet();
    }

    public int getTotalBookings() {
        return totalBookings.get();
    }
}
```

Important operations:

```java
totalBookings.incrementAndGet();
```

Atomically increments the value and returns the updated value.

```java
totalBookings.get();
```

Reads the current value.

You do not need to put `synchronized` around these simple operations.

But remember:

**AtomicInteger makes individual atomic operations thread-safe. It does not automatically make a sequence of several operations atomic.**

For example:

```java
if (totalBookings.get() < 100) {
    totalBookings.incrementAndGet();
}
```

Two threads could both read a value below 100 before either increments it. Both could then increment, exceeding the limit.

The check and increment are a combined operation. `AtomicInteger` does not automatically make that whole sequence indivisible.

For more complex conditional updates, use an appropriate atomic operation such as `compareAndSet`, or another synchronization strategy.

<br>

## 8. HashMap vs ConcurrentHashMap

Suppose you want to keep a small in-memory cache of turf information.

You might start with:

```java
private final Map<Long, String> turfNames =
        new HashMap<>();
```

A normal `HashMap` is not designed for concurrent modification by multiple threads without external coordination.

Java provides `ConcurrentHashMap`:

```java
private final Map<Long, String> turfNames =
        new ConcurrentHashMap<>();
```

Example service:

```java
package com.example.springbootconcurrency.service;

import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class TurfCacheService {

    private final Map<Long, String> turfNames =
            new ConcurrentHashMap<>();

    public void saveTurfName(Long turfId, String name) {
        turfNames.put(turfId, name);
    }

    public String getTurfName(Long turfId) {
        return turfNames.get(turfId);
    }

    public void removeTurf(Long turfId) {
        turfNames.remove(turfId);
    }
}
```

`ConcurrentHashMap` supports concurrent access and individual operations such as `put`, `get`, and `remove` safely.

### A subtle but important point

This is not automatically atomic as one combined operation:

```java
if (!turfNames.containsKey(turfId)) {
    turfNames.put(turfId, name);
}
```

Another thread can change the map between the check and the insert.

Use an atomic map operation instead:

```java
turfNames.putIfAbsent(turfId, name);
```

This performs the check-and-insert behavior as one map operation.

Other useful methods include:

```java
turfNames.computeIfAbsent(turfId, id -> loadTurfName(id));

turfNames.replace(turfId, "Old Name", "New Name");
```

Choose the operation that matches the behavior you need.

Also, `ConcurrentHashMap` does not make the objects stored inside it thread-safe. If a map value is a mutable object, that object's state still needs its own thread-safety strategy.

<br>

## 9. ThreadLocal: Data Belonging to One Thread

`ThreadLocal` lets each thread have its own separate value.

Imagine two request threads:

```text
Thread A -> userId 101
Thread B -> userId 202
```

With a `ThreadLocal`, each thread can store its own value without overwriting the other thread's value.

Example:

```java
public class UserContext {

    private static final ThreadLocal<Long> CURRENT_USER =
            new ThreadLocal<>();

    public static void setUserId(Long userId) {
        CURRENT_USER.set(userId);
    }

    public static Long getUserId() {
        return CURRENT_USER.get();
    }

    public static void clear() {
        CURRENT_USER.remove();
    }
}
```

Thread A can set `101`, while Thread B sets `202`. Each thread sees its own value.

### Very Important: Always Clean Up

Spring web servers reuse request threads. A thread that handled one request may later handle a different request.

If you store request-specific information in a `ThreadLocal` and forget to remove it, a later request using that same thread might see stale data.

Use cleanup in a `finally` block:

```java
try {
    UserContext.setUserId(userId);

    // Perform request-related work

} finally {
    UserContext.clear();
}
```

### ThreadLocal and asynchronous work

A `ThreadLocal` value belongs to a particular thread.

If your code moves work to another thread using `@Async` or an executor, the new thread does not automatically receive the original thread's `ThreadLocal` value.

This is one reason not to treat `ThreadLocal` as a general way to pass data between asynchronous tasks.

Pass required information explicitly as method parameters, or use a deliberate context-propagation mechanism when appropriate.

<br>

## 10. How to Choose the Right Tool

| Situation | A useful starting point |
|---|---|
| Service only calculates from method parameters | Stateless service |
| Data object should not change after creation | Immutable object |
| Simple shared counter | `AtomicInteger` |
| Complex shared operation that must be exclusive | `synchronized` or another lock |
| Shared in-memory key-value cache | `ConcurrentHashMap` |
| Per-thread temporary context | `ThreadLocal`, with cleanup |

These tools solve different problems. They are not interchangeable.

Before choosing one, ask:

1. Is the data shared between threads?
2. Can the data change?
3. Do multiple operations need to happen as one indivisible operation?
4. Is this state only in one application instance, or must it be consistent across servers?

<br>

## 11. Mini-Project — Thread-Safe In-Memory Turf Cache

Build a small in-memory cache for Turf information. Do not use a database yet.

### Requirements

Create a `TurfCacheService` with these operations:

1. Save a turf name using a turf ID.
2. Get a turf name by ID.
3. Remove a turf by ID.
4. Add a turf name only if that ID does not already exist.
5. Return the number of cached turfs.

Use:

```java
ConcurrentHashMap<Long, String>
```

For the count, you can use the map's `size()` method.

### Suggested service

```java
@Service
public class TurfCacheService {

    private final Map<Long, String> turfNames =
            new ConcurrentHashMap<>();

    public void save(Long turfId, String name) {
        turfNames.put(turfId, name);
    }

    public String get(Long turfId) {
        return turfNames.get(turfId);
    }

    public void remove(Long turfId) {
        turfNames.remove(turfId);
    }

    public boolean saveIfAbsent(Long turfId, String name) {
        return turfNames.putIfAbsent(turfId, name) == null;
    }

    public int size() {
        return turfNames.size();
    }
}
```

### Add a controller

Create endpoints so you can test the cache:

```text
PUT    /api/turf-cache/{turfId}
GET    /api/turf-cache/{turfId}
DELETE /api/turf-cache/{turfId}
GET    /api/turf-cache
```

You can choose the request format for saving a name.

### Concurrency test

Write a test that sends many concurrent requests to save different turf IDs.

Then verify that all expected entries exist.

Also test multiple concurrent attempts to save the same ID using `putIfAbsent`. Verify that only one value is accepted as the initial value.

### Acceptance Criteria

Your project is complete when:

- Multiple threads can read and write the cache.
- You use `ConcurrentHashMap`, not a shared `HashMap`.
- You use `putIfAbsent` for the check-and-insert operation.
- You understand that thread-safe map operations do not make mutable map values thread-safe.
- You can explain why this in-memory cache is local to one application instance.

<br>

## 12. Common Mistakes to Avoid

1. **Putting request-specific data in singleton fields:** one request can overwrite another request's data.
2. **Assuming local variables are shared:** local variables belong to each method execution, although referenced objects may still be shared.
3. **Assuming `final` means immutable:** `final` prevents reassignment of a reference; it does not necessarily prevent mutation of the referenced object.
4. **Assuming AtomicInteger makes a whole workflow atomic:** it protects its atomic operations, not arbitrary sequences around them.
5. **Using HashMap concurrently without protection:** use a suitable concurrent structure or explicit coordination.
6. **Assuming ConcurrentHashMap makes stored objects thread-safe:** it protects map operations, not arbitrary mutable objects stored as values.
7. **Forgetting ThreadLocal cleanup:** application server threads are reused.
8. **Assuming synchronized works across servers:** it only coordinates threads that use the same lock in the same JVM.

<br>

## 13. Interview Questions

**Q1. Why can a Spring singleton service have concurrency problems?**

Because many request threads can access the same service instance. If they access shared mutable state without coordination, they can interfere with one another.

**Q2. What is shared mutable state?**

Data that can change and can be accessed by multiple threads.

**Q3. Why are stateless services easier to make thread-safe?**

They avoid storing request-specific changing data in shared instance fields. Each method invocation works with its own inputs and local variables.

**Q4. What is an immutable object?**

An object whose state cannot be changed after construction.

**Q5. What is the difference between AtomicInteger and synchronized?**

`AtomicInteger` provides atomic operations for a numeric value. `synchronized` provides mutual exclusion around a block or method protected by the same monitor.

**Q6. Why use ConcurrentHashMap?**

It supports concurrent access to a map without requiring you to synchronize every individual map operation yourself.

**Q7. Does ConcurrentHashMap make stored objects thread-safe?**

No. It protects the map's operations. Mutable objects stored as values may need their own protection.

**Q8. What is ThreadLocal?**

A mechanism that gives each thread its own separate value for a variable.

**Q9. Why must ThreadLocal values be removed in web applications?**

Because server threads are reused for different requests. A value left behind can leak into later work on the same thread.

**Q10. Does synchronized protect a singleton service across multiple servers?**

No. It only coordinates threads using the same lock in the same JVM.

<br>

## 14. What You Should Understand Before Moving On

- [ ] I understand why Spring singleton beans are shared by request threads.
- [ ] I can explain shared mutable state.
- [ ] I understand why stateless services are a good default.
- [ ] I understand how immutable objects help.
- [ ] I know when `synchronized` can protect shared state.
- [ ] I understand what AtomicInteger does and what it does not do.
- [ ] I understand why ConcurrentHashMap is useful.
- [ ] I know why ConcurrentHashMap does not make mutable values thread-safe.
- [ ] I understand ThreadLocal and why cleanup is important.
- [ ] I know that JVM-local tools do not coordinate multiple application instances.

<br>

## 15. What Comes Next?

In Lesson 9, we will study **Handling Slow and Unresponsive Operations**.

We will learn about timeouts, cancellation, interruption, cancellation propagation, and graceful degradation.

These concepts matter when Turf depends on external services such as payment providers, SMS providers, or other APIs that may respond slowly or stop responding.
