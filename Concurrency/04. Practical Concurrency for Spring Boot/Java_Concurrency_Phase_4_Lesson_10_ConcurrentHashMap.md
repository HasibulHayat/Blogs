# Practical Concurrency for Spring Boot - Phase 4, Lesson 10 : ConcurrentHashMap

<br>

<br>

## 1. What You Will Learn

In this lesson, you will learn:

- Why a normal `HashMap` is unsafe when multiple threads access and modify it.
- What `ConcurrentHashMap` is and when to use it.
- How to safely add, read, update, and remove entries.
- How to use `putIfAbsent()`, `computeIfAbsent()`, `compute()`, `merge()`, and `replace()`.
- What atomic map operations guarantee—and what they do not guarantee.
- How iteration works while other threads modify the map.
- Where a concurrent map may be useful in your Turf Spring Boot application.
- Why `ConcurrentHashMap` is not a replacement for your database.

<br>

## 2. First, Understand HashMap

A `Map` stores data as key-value pairs.

```java
Map<Long, String> bookingStatuses = new HashMap<>();

bookingStatuses.put(101L, "PENDING");
bookingStatuses.put(102L, "CONFIRMED");

String status = bookingStatuses.get(101L);

System.out.println(status); // PENDING
```

Here:

- `101L` is a key.
- `"PENDING"` is the value associated with that key.
- `put()` adds or updates an entry.
- `get()` reads the value for a key.

A normal `HashMap` is suitable when the map is not being accessed and modified concurrently without external synchronization.

The problem starts when multiple threads share the same `HashMap` and access or modify it at the same time.

<br>

## 3. Why HashMap Can Be Unsafe With Multiple Threads

Consider this shared map:

```java
public class BookingCache {

    private final Map<Long, String> statuses = new HashMap<>();

    public void updateStatus(Long bookingId, String status) {
        statuses.put(bookingId, status);
    }

    public String getStatus(Long bookingId) {
        return statuses.get(bookingId);
    }
}
```

Imagine multiple request threads call these methods at the same time.

One thread may add an entry while another thread is updating or reading the map. `HashMap` does not provide the thread-safety guarantees required for concurrent modification.

The exact failure is not guaranteed to appear every time. That makes this kind of bug difficult to reproduce.

The important rule is: do not share a mutable `HashMap` between request threads unless you provide appropriate synchronization.

<br>

## 4. What Is ConcurrentHashMap?

`ConcurrentHashMap` is a thread-safe implementation of the `Map` interface.

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class BookingCache {

    private final Map<Long, String> statuses =
            new ConcurrentHashMap<>();

    public void updateStatus(Long bookingId, String status) {
        statuses.put(bookingId, status);
    }

    public String getStatus(Long bookingId) {
        return statuses.get(bookingId);
    }
}
```

Multiple threads can safely call supported map operations on the same `ConcurrentHashMap`.

For example:

- Thread A can add an entry.
- Thread B can read an entry.
- Thread C can update another entry.

The map is designed for concurrent access without requiring you to synchronize every individual operation yourself.

**Important:** thread-safe individual map operations do not automatically make a sequence of multiple operations atomic.

<br>

## 5. Basic ConcurrentHashMap Operations

The basic methods look familiar because `ConcurrentHashMap` implements `Map`.

<br>

### 5.1 Create a ConcurrentHashMap

```java
ConcurrentHashMap<Long, String> statuses =
        new ConcurrentHashMap<>();
```

This creates an empty concurrent map.

<br>

### 5.2 Add or update with `put()`

```java
statuses.put(101L, "PENDING");
statuses.put(102L, "CONFIRMED");
```

If the key does not exist, `put()` adds it. If it already exists, `put()` replaces its value.

<br>

### 5.3 Read with `get()`

```java
String status = statuses.get(101L);
```

Returns the current value for the key, or `null` if the key is absent.

<br>

### 5.4 Remove with `remove()`

```java
statuses.remove(101L);
```

Removes the entry for key `101L`, if present.

<br>

### 5.5 Check with `containsKey()`

```java
boolean exists = statuses.containsKey(101L);
```

Checks whether the key is present at the time of the call.

<br>

### 5.6 Get the current size

```java
int size = statuses.size();
```

This returns the map's current size. During concurrent updates, treat it as a current observation, not as a lock or a guarantee that the size will remain unchanged.

<br>

## 6. ConcurrentHashMap Does Not Allow Null

Unlike `HashMap`, `ConcurrentHashMap` does not allow `null` keys or `null` values.

These operations throw `NullPointerException`:

```java
statuses.put(null, "PENDING");
statuses.put(101L, null);
```

When you call:

```java
String status = statuses.get(101L);
```

a `null` result means there is no mapping for that key. A mapping with a null value cannot exist.

<br>

## 7. The Check-Then-Act Problem

Look at this code:

```java
if (!statuses.containsKey(101L)) {
    statuses.put(101L, "PENDING");
}
```

It looks reasonable, but it is not one atomic operation.

Two threads can execute it at the same time:

1. Thread A checks whether key `101L` exists. It does not.
2. Thread B checks whether key `101L` exists. It does not.
3. Thread A inserts `"PENDING"`.
4. Thread B inserts `"PENDING"` too.

Both threads passed the check.

If your intention is to insert a value only when the key is absent, use `putIfAbsent()`.

<br>

## 8. `putIfAbsent()`

```java
String existing = statuses.putIfAbsent(101L, "PENDING");
```

This operation checks and inserts atomically:

- If the key is absent, it inserts `"PENDING"` and returns `null`.
- If the key already has a value, it leaves that value unchanged and returns the existing value.

Example:

```java
ConcurrentHashMap<Long, String> statuses =
        new ConcurrentHashMap<>();

String first = statuses.putIfAbsent(101L, "PENDING");
String second = statuses.putIfAbsent(101L, "CONFIRMED");

System.out.println(first);  // null
System.out.println(second); // PENDING
System.out.println(statuses.get(101L)); // PENDING
```

The second call does not overwrite the existing `"PENDING"` value.

Use `putIfAbsent()` when you need to initialize a mapping only if another thread has not already initialized it.

<br>

## 9. `computeIfAbsent()`

Sometimes you do not have the value ready. You need to create it only when the key is missing.

```java
ConcurrentHashMap<Long, String> statuses =
        new ConcurrentHashMap<>();

String status = statuses.computeIfAbsent(
        101L,
        bookingId -> "PENDING"
);
```

Read this as:

"Look for key `101L`. If it has no value, calculate a value and insert it. Return the value associated with the key."

The lambda:

```java
bookingId -> "PENDING"
```

is the function used to create the value when needed.

A more practical example is storing a list for each user:

```java
ConcurrentHashMap<Long, List<String>> userNotifications =
        new ConcurrentHashMap<>();

List<String> notifications = userNotifications.computeIfAbsent(
        50L,
        userId -> new ArrayList<>()
);
```

This coordinates creation of the list mapping for a given key.

**Important:** the `ArrayList` returned here is not thread-safe. `ConcurrentHashMap` protects its own mapping operations; it does not automatically make a mutable object stored as a value thread-safe.

If multiple threads modify the same list, use a thread-safe value type or additional synchronization.

<br>

## 10. `compute()`

Use `compute()` when you want to calculate a new value using the key and current value.

```java
statuses.compute(101L, (bookingId, currentStatus) -> {
    if (currentStatus == null) {
        return "PENDING";
    }

    return "UPDATED";
});
```

The function receives:

- The key.
- The current value, or `null` if there is no mapping.

It returns the new value to store.

If the function returns `null`, the mapping is removed (or remains absent if it did not exist).

For a given key, the computation is performed atomically with respect to that key's mapping.

Keep the computation short. Do not perform slow network calls, payment requests, or database operations inside a `compute()` function.

<br>

## 11. `merge()`

`merge()` is useful when you want to insert an initial value or combine a new value with an existing value.

Suppose you want to count events by category:

```java
ConcurrentHashMap<String, Integer> eventCounts =
        new ConcurrentHashMap<>();

eventCounts.merge("BOOKING_CREATED", 1, Integer::sum);
eventCounts.merge("BOOKING_CREATED", 1, Integer::sum);
eventCounts.merge("PAYMENT_SUCCEEDED", 1, Integer::sum);

System.out.println(eventCounts.get("BOOKING_CREATED")); // 2
System.out.println(eventCounts.get("PAYMENT_SUCCEEDED")); // 1
```

Understand this call:

```java
eventCounts.merge("BOOKING_CREATED", 1, Integer::sum);
```

- If the key does not exist, the value `1` is inserted.
- If the key exists, `Integer::sum` combines the old value and `1`.
- The mapping is updated atomically for that key.

`Integer::sum` is a method reference. It performs the same calculation as:

```java
(oldValue, newValue) -> oldValue + newValue
```

This is useful for simple in-memory counters grouped by key.

<br>

## 12. `replace()`

`replace()` updates a value only when a mapping already exists.

```java
statuses.replace(101L, "CONFIRMED");
```

If key `101L` exists, its value is replaced. If it does not exist, nothing is inserted.

There is also a conditional form:

```java
boolean changed = statuses.replace(
        101L,
        "PENDING",
        "CONFIRMED"
);
```

This changes the value only if the current value is `"PENDING"`.

It returns `true` if the replacement happened and `false` otherwise.

This is useful when you want to update a mapping only if it still has the value you expected.

<br>

## 13. Atomic Map Operations vs Multiple Operations

This is one of the most important parts of the lesson.

`ConcurrentHashMap` makes individual operations such as `putIfAbsent()`, `compute()`, and conditional `replace()` atomic according to their documented behavior.

But consider:

```java
if (statuses.get(101L).equals("PENDING")) {
    statuses.put(101L, "CONFIRMED");
}
```

This is still a check followed by a separate update.

Another thread can change the value after the check and before the `put()`.

If you want to replace `"PENDING"` only when it is still `"PENDING"`, use:

```java
boolean changed = statuses.replace(
        101L,
        "PENDING",
        "CONFIRMED"
);
```

The comparison and replacement happen as one atomic map operation.

**Rule:** when the map provides a single method for the operation you need, prefer that method over manually combining `get()`, `containsKey()`, and `put()`.

<br>

## 14. Iterating Over ConcurrentHashMap

You can iterate over a `ConcurrentHashMap` while other threads are updating it.

```java
for (Map.Entry<Long, String> entry : statuses.entrySet()) {
    System.out.println(
            entry.getKey() + " -> " + entry.getValue()
    );
}
```

Its iterators are **weakly consistent**.

This means:

- Iteration does not throw `ConcurrentModificationException` just because another thread modifies the map.
- The iterator may reflect some updates that happen during iteration.
- It is not guaranteed to represent one exact snapshot of the map at a single moment.

This is usually suitable for monitoring or processing a live collection where a perfectly consistent snapshot is not required.

If your logic requires a consistent snapshot across many entries, you need a different coordination strategy.

<br>

## 15. ConcurrentHashMap vs HashMap vs Collections.synchronizedMap()

| Feature | `HashMap` | `ConcurrentHashMap` | `Collections.synchronizedMap()` |
|---|---|---|---|
| Thread-safe map operations | No | Yes | Yes, through synchronized access |
| Concurrent reads and updates | Not safe without coordination | Designed for this | Access is synchronized on the wrapper |
| Allows null key/value | Yes | No | Depends on wrapped map; a HashMap wrapper allows null |
| Iteration during updates | Not designed for it | Weakly consistent | Must manually synchronize during iteration |
| Useful for | Non-concurrent use | Shared map with concurrent access | Simple synchronized access to a map |

Example of a synchronized wrapper:

```java
Map<Long, String> statuses =
        Collections.synchronizedMap(new HashMap<>());
```

When iterating over a synchronized wrapper, synchronize on the map:

```java
synchronized (statuses) {
    for (Map.Entry<Long, String> entry : statuses.entrySet()) {
        System.out.println(entry.getKey() + " -> " + entry.getValue());
    }
}
```

For many concurrent access patterns, `ConcurrentHashMap` is a better fit because it is specifically designed for concurrent map operations.

<br>

## 16. Where ConcurrentHashMap Fits in Your Turf Project

A concurrent map can be useful for temporary, process-local data shared by request threads.

<br>

### Example 1: Local in-memory cache

```java
@Component
public class LocalConfigCache {

    private final ConcurrentHashMap<String, String> values =
            new ConcurrentHashMap<>();

    public void put(String key, String value) {
        values.put(key, value);
    }

    public String get(String key) {
        return values.get(key);
    }
}
```

This can hold temporary values inside one application instance.

For production configuration, use an appropriate configuration system rather than treating this map as the source of truth.

<br>

### Example 2: Per-instance event counters

```java
@Component
public class LocalEventCounters {

    private final ConcurrentHashMap<String, Long> counters =
            new ConcurrentHashMap<>();

    public void record(String eventName) {
        counters.merge(eventName, 1L, Long::sum);
    }

    public long getCount(String eventName) {
        return counters.getOrDefault(eventName, 0L);
    }
}
```

Multiple request threads can update event counts by name.

For production monitoring, an established metrics library is generally preferable because it provides aggregation, export, and monitoring integration.

<br>

### Example 3: Tracking local in-flight work

You might keep a map of tasks currently being processed by this application instance. The key could be a task ID and the value could be a local status.

This can help with local coordination or diagnostics, but it is not durable. If the process restarts, the map is lost.

<br>

## 17. Very Important: ConcurrentHashMap Is Not Your Database

Suppose your Turf system runs on three Spring Boot instances.

Each instance has its own memory:

- Instance A has its own `ConcurrentHashMap`.
- Instance B has its own `ConcurrentHashMap`.
- Instance C has its own `ConcurrentHashMap`.

They do not automatically share entries.

For example, if Instance A stores:

```java
cache.put("slot-10", "BOOKED");
```

Instance B does not automatically see that entry in its own map.

Do not use `ConcurrentHashMap` as the source of truth for:

- Turf slot availability.
- Booking status.
- Payment status.
- User account balances.
- Inventory or capacity that must be consistent across instances.

Use the shared database and appropriate transaction, constraint, and locking strategies for those business rules.

A local concurrent cache may improve performance, but it introduces cache consistency questions. You need a clear invalidation or refresh strategy when database data changes.

**Remember:** `ConcurrentHashMap` makes concurrent access to one in-memory map safer. It does not make your application data distributed or durable.

<br>

## 18. Common Mistakes

<br>

### Mistake 1: Sharing a normal HashMap between request threads

```java
private final Map<Long, String> values = new HashMap<>();
```

If multiple threads access and modify it concurrently, the code is not safe.

<br>

### Mistake 2: Thinking every sequence of map operations is atomic

```java
if (!values.containsKey(key)) {
    values.put(key, value);
}
```

Use `putIfAbsent()` when that is the intended operation.

<br>

### Mistake 3: Thinking values stored in the map become thread-safe

```java
ConcurrentHashMap<Long, List<String>> values =
        new ConcurrentHashMap<>();
```

The map is concurrent, but a normal `ArrayList` stored inside it is not automatically safe for concurrent modifications.

<br>

### Mistake 4: Putting slow work inside `compute()`

Do not perform network calls, payment processing, or long-running database operations inside a map computation function.

<br>

### Mistake 5: Expecting iteration to be a snapshot

A weakly consistent iterator may observe concurrent changes. Do not use it when you require a consistent point-in-time view.

<br>

### Mistake 6: Using a local map to enforce a global business rule

Each application instance has its own map. Use a shared system for cross-instance correctness.

<br>

### Mistake 7: Letting an in-memory cache grow without limits

If you continually add keys and never remove them, the map can consume more and more memory. Define an eviction or cleanup strategy when entries are temporary.

<br>

## 19. Interview Questions and Answers

<br>

### Q1. What is ConcurrentHashMap?

It is a thread-safe implementation of the `Map` interface designed to support concurrent access and updates.

<br>

### Q2. Why is HashMap not suitable for concurrent modification?

`HashMap` does not provide thread-safety guarantees for concurrent access and modification. Multiple threads can interfere with one another.

<br>

### Q3. Does ConcurrentHashMap allow null keys or values?

No. It rejects null keys and null values.

<br>

### Q4. What is the difference between `put()` and `putIfAbsent()`?

`put()` inserts or replaces a value. `putIfAbsent()` inserts only when the key is not already mapped.

<br>

### Q5. What does `computeIfAbsent()` do?

It computes and inserts a value only when the key does not already have a value, then returns the associated value.

<br>

### Q6. Is a ConcurrentHashMap iterator fail-fast?

No. Its iterators are weakly consistent. They can proceed while the map is being modified and may reflect some concurrent changes.

<br>

### Q7. Does ConcurrentHashMap make its values thread-safe?

No. It protects map operations, not arbitrary mutable objects stored as values.

<br>

### Q8. Are multiple calls to ConcurrentHashMap methods automatically one atomic operation?

No. Individual methods have their documented atomic guarantees, but a sequence of separate calls is not automatically atomic.

<br>

### Q9. Can ConcurrentHashMap share data between multiple Spring Boot instances?

No. Each JVM has its own map. Use a shared database or distributed cache when multiple instances need shared data.

<br>

### Q10. What is the difference between ConcurrentHashMap and Collections.synchronizedMap()?

Both can provide thread-safe map access. `ConcurrentHashMap` is designed for concurrent access patterns. A synchronized wrapper synchronizes map access through a common monitor, and iteration requires manually synchronizing on the wrapper.

<br>

## 20. Practice Questions

<br>

### Question 1

What happens when two threads call `putIfAbsent(1, "A")` and `putIfAbsent(1, "B")` at nearly the same time on the same empty `ConcurrentHashMap`?

**Answer:**

Only one value is inserted for key `1`. The other call finds that the key is already present and does not replace it. Which value wins depends on which operation succeeds first.

<br>

### Question 2

Does this code make the list thread-safe?

```java
ConcurrentHashMap<Long, List<String>> map =
        new ConcurrentHashMap<>();

map.computeIfAbsent(1L, key -> new ArrayList<>()).add("Hello");
```

**Answer:**

No. The map safely coordinates creation of the mapping, but `ArrayList` is not thread-safe. Concurrent calls that modify the same list need additional protection or a concurrent collection.

<br>

### Question 3

What does this return if key `10` is absent?

```java
String value = map.putIfAbsent(10, "PENDING");
```

**Answer:**

It returns `null` and inserts `"PENDING"`.

<br>

### Question 4

Does a weakly consistent iterator guarantee that it sees every update made while it is iterating?

**Answer:**

No. It may reflect some concurrent changes, but it does not promise a complete snapshot of all updates made during iteration.

<br>

### Question 5

Your application has four Spring Boot instances. If each instance stores a booking status in its own `ConcurrentHashMap`, will all instances see the same value?

**Answer:**

No. Each instance has a separate map in its own JVM.

<br>

### Question 6

Which method is appropriate when you want to add a counter value for a key, starting at `1` if the key is absent?

**Answer:**

`merge()` is a good fit:

```java
counts.merge("BOOKING_CREATED", 1L, Long::sum);
```

<br>

## 21. System Design Questions for Turf

<br>

### Question 1: You want to cache temporary data shared by request threads inside one Spring Boot instance. What could you use?

A `ConcurrentHashMap` can be suitable, provided you define the cache's lifecycle, size, and invalidation strategy.

<br>

### Question 2: You want to store the current availability of every turf slot in a ConcurrentHashMap. Is that enough to prevent double booking?

No. It is local to one JVM, is lost on restart, and cannot enforce a booking rule across all application instances. The database must protect the booking operation.

<br>

### Question 3: You want to count events by event name from many request threads. What could you use?

A `ConcurrentHashMap<String, Long>` with `merge()` can implement a simple local counter. For production monitoring, use a metrics library and monitoring system.

<br>

### Question 4: A map stores a list of notifications for each user. Is ConcurrentHashMap enough?

No. It protects the mapping from user ID to list, but it does not automatically protect concurrent changes to each list. Choose a thread-safe list or coordinate modifications separately.

<br>

### Question 5: You need a consistent report of all entries while updates are happening. Is a normal ConcurrentHashMap iteration enough?

No. Its iterator is weakly consistent, not a point-in-time snapshot. You need an explicit snapshot or coordination strategy appropriate to the reporting requirement.

<br>

## 22. Lesson Summary

You learned:

- `HashMap` is not safe for concurrent modification without external coordination.
- `ConcurrentHashMap` supports thread-safe concurrent map operations.
- It does not allow null keys or null values.
- `putIfAbsent()` inserts only when a key is absent.
- `computeIfAbsent()` creates a value only when needed.
- `compute()` calculates a replacement value.
- `merge()` inserts or combines values.
- Conditional `replace()` can safely update a value only when it matches an expected value.
- Iterators are weakly consistent, not snapshots.
- A concurrent map does not make mutable values stored inside it thread-safe.
- Each Spring Boot instance has its own in-memory map.
- A concurrent map does not replace the database for booking or payment correctness.

**The key lesson for Turf:** use `ConcurrentHashMap` for temporary, shared in-memory data inside one application instance. Keep important business data and cross-instance consistency in the database or another appropriate shared system.

<br>

## 23. Completion Checklist

Before moving to Lesson 11, make sure you can:

- [ ] Explain why sharing a normal `HashMap` across request threads is unsafe.
- [ ] Create and use a `ConcurrentHashMap`.
- [ ] Explain why null keys and values are not allowed.
- [ ] Use `putIfAbsent()` instead of check-then-act code.
- [ ] Explain and use `computeIfAbsent()`.
- [ ] Explain and use `compute()` and `merge()`.
- [ ] Use conditional `replace()`.
- [ ] Explain weakly consistent iteration.
- [ ] Explain why a mutable value inside a concurrent map may still need its own thread-safety protection.
- [ ] Explain why `ConcurrentHashMap` cannot enforce booking correctness across multiple application instances.
