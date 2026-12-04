# Practical Concurrency for Spring Boot - Phase 4, Lesson 11 : Semaphore

<br>

<br>

## 1. What You Will Learn

In this lesson, you will learn:

- What a semaphore is.
- Why an application sometimes needs to limit how many threads can perform an operation at the same time.
- How `Semaphore` and permits work.
- How to use `acquire()`, `release()`, `tryAcquire()`, and timed acquisition.
- How to release permits safely with `try-finally`.
- The difference between a semaphore and a lock.
- How to use a semaphore to limit calls to an external service.
- Where semaphores can help in your Turf Spring Boot application.
- Why a local semaphore does not enforce a limit across multiple application instances.

<br>

## 2. The Problem: Too Many Operations at the Same Time

Imagine your Turf application calls an external SMS provider whenever it needs to send an OTP or booking notification.

Suppose the provider allows your application to make only a limited number of simultaneous requests.

If 100 request threads all call the provider at once, you may:

- Overload your own application.
- Exhaust available connections.
- Overload the external provider.
- Receive rate-limit or capacity errors.
- Make other requests wait longer.

Sometimes you do not want every thread to proceed immediately. You want to allow only a fixed number of threads to enter a particular section of code at the same time.

Java's `Semaphore` can help with this.

<br>

## 3. What Is a Semaphore?

A semaphore is a concurrency utility that controls access using a number of **permits**.

You create a semaphore with a permit count.

For example:

```java
Semaphore semaphore = new Semaphore(3);
```

This creates a semaphore with 3 permits.

The basic idea:

- A thread must acquire a permit before entering the protected operation.
- If a permit is available, the thread gets it and can continue.
- If no permit is available, `acquire()` waits until another thread releases a permit.
- When the operation is finished, the thread releases the permit.

With 3 permits, at most 3 threads can hold permits at the same time.

A semaphore does not necessarily identify or own a particular thread. Its purpose is to manage a number of permits.

<br>

## 4. Your First Semaphore Example

```java
import java.util.concurrent.Semaphore;

public class LimitedService {

    private final Semaphore semaphore = new Semaphore(3);

    public void performOperation() throws InterruptedException {

        semaphore.acquire();

        try {
            System.out.println("Operation is running");

            // Perform the operation here.

        } finally {
            semaphore.release();
        }
    }
}
```

Let's understand the important lines.

<br>

### `new Semaphore(3)`

```java
private final Semaphore semaphore = new Semaphore(3);
```

Creates a semaphore with 3 permits.

<br>

### `semaphore.acquire()`

```java
semaphore.acquire();
```

Requests one permit.

- If a permit is available, the current thread acquires it and continues.
- If no permit is available, the thread waits.
- If the thread is interrupted while waiting, `acquire()` throws `InterruptedException`.

<br>

### `semaphore.release()`

```java
semaphore.release();
```

Returns one permit to the semaphore.

A waiting thread may then be able to acquire it.

<br>

### Why use `finally`?

```java
try {
    // Work
} finally {
    semaphore.release();
}
```

The `finally` block runs whether the operation completes normally or throws an exception.

Without it, an exception could cause a permit never to be released. Over time, all permits could be consumed and other threads could wait indefinitely.

**Rule:** if your code successfully acquires a permit, make sure it releases that permit in a `finally` block.

<br>

## 5. Understanding a Semaphore With 3 Permits

Suppose the semaphore starts with 3 permits.

| Event | Available permits | What happens |
|---|---:|---|
| Initial state | 3 | Three permits are available |
| Thread A acquires | 2 | A can proceed |
| Thread B acquires | 1 | B can proceed |
| Thread C acquires | 0 | C can proceed |
| Thread D tries to acquire | 0 | D waits |
| Thread A releases | 1 | A returns a permit |
| Thread D acquires | 0 | D can now proceed |

At most 3 threads can hold permits simultaneously, assuming every successful acquisition is paired correctly with a release.

The semaphore controls how many operations may be in the protected section at the same time. It does not guarantee which waiting thread gets the next permit unless you choose the fair option.

<br>

## 6. Fair and Non-Fair Semaphores

You can create a semaphore in two ways.

<br>

### Non-fair semaphore

```java
Semaphore semaphore = new Semaphore(3);
```

This is the default.

A waiting thread is not guaranteed to acquire a permit before every other thread that arrives later. The implementation may allow barging.

<br>

### Fair semaphore

```java
Semaphore semaphore = new Semaphore(3, true);
```

The second argument enables fairness.

A fair semaphore generally grants permits to waiting threads in FIFO order at its acquisition points.

Fairness can reduce the chance that a waiting thread is repeatedly bypassed, but it may reduce throughput.

Use fairness only when the ordering behavior matters to your application. It is not automatically better.

<br>

## 7. `tryAcquire()`: Do Not Wait if No Permit Is Available

Sometimes you do not want a thread to wait.

You want to check whether a permit is available and continue only if it can be acquired immediately.

Use `tryAcquire()`.

```java
if (semaphore.tryAcquire()) {

    try {
        System.out.println("Permit acquired");

        // Perform the operation.

    } finally {
        semaphore.release();
    }

} else {
    System.out.println("Service is currently busy");
}
```

`tryAcquire()`:

- Returns `true` if it acquires a permit immediately.
- Returns `false` if no permit is available.
- Does not wait for a permit.

This is useful when you want to reject, defer, or use a fallback instead of making a request thread wait.

<br>

## 8. Timed `tryAcquire()`

You may be willing to wait for a short time, but not forever.

Use the timed version:

```java
boolean acquired = semaphore.tryAcquire(
        2,
        TimeUnit.SECONDS
);
```

This waits for up to 2 seconds for a permit.

- If a permit becomes available in time, it returns `true`.
- If no permit becomes available before the timeout, it returns `false`.
- If the waiting thread is interrupted, it throws `InterruptedException`.

Example:

```java
if (semaphore.tryAcquire(2, TimeUnit.SECONDS)) {

    try {
        callExternalService();

    } finally {
        semaphore.release();
    }

} else {
    throw new IllegalStateException(
            "Service capacity is currently full"
    );
}
```

You need this import:

```java
import java.util.concurrent.TimeUnit;
```

A timed acquisition helps prevent request threads from waiting indefinitely for a limited resource.

<br>

## 9. `release()` Adds a Permit

A semaphore's `release()` method increases the available permit count.

For example:

```java
Semaphore semaphore = new Semaphore(2);

semaphore.release();
```

The semaphore now has 3 available permits, assuming no other operation happened.

This is important: Java's `Semaphore` does not enforce ownership of permits.

A thread can call `release()` even if it did not previously acquire a permit. That increases the permit count.

If you accidentally release more permits than you acquired, your intended concurrency limit can be broken.

For example, if you intended to allow only 3 concurrent operations but accidentally release an extra permit, more than 3 threads may enter.

**Rule:** carefully pair every successful acquisition with exactly one release.

<br>

## 10. `acquire(int permits)` and `release(int permits)`

You can acquire or release more than one permit at a time.

```java
semaphore.acquire(2);

try {
    // Operation that needs two permits.
} finally {
    semaphore.release(2);
}
```

This is useful when an operation consumes multiple units of a limited resource.

For example, a task may need two units from a shared capacity budget.

Do not acquire more permits than your system can reasonably provide if the task can end up waiting forever. Also consider whether acquiring multiple permits could delay other work.

<br>

## 11. Semaphore vs ReentrantLock

Both are concurrency utilities, but their purpose is different.

<br>

### ReentrantLock

A lock generally allows one thread at a time to hold the lock.

```java
lock.lock();

try {
    // Critical section.
} finally {
    lock.unlock();
}
```

It protects a critical section so that only one thread at a time can hold that lock.

<br>

### Semaphore

A semaphore can allow multiple threads to hold permits at the same time.

```java
semaphore.acquire();

try {
    // Limited-concurrency section.
} finally {
    semaphore.release();
}
```

With 5 permits, up to 5 threads can hold permits simultaneously.

| Feature | ReentrantLock | Semaphore |
|---|---|---|
| Main purpose | Mutual exclusion / protecting shared state | Limiting concurrent access or resource usage |
| Simultaneous holders | One thread per lock | Up to the permit count |
| Ownership | Lock is owned by the locking thread | Permit is not tied to the acquiring thread |
| Release | Must be unlocked by the owning thread | A permit can be released by another thread |
| Typical use | Protect related state changes | Limit concurrent calls or resource usage |

Choose the tool based on the problem you are solving.

<br>

## 12. Turf Example: Limit Concurrent Calls to an SMS Provider

Suppose your application has a provider integration service.

You want no more than 5 SMS requests to be in progress at the same time in this application instance.

```java
import org.springframework.stereotype.Service;

import java.util.concurrent.Semaphore;
import java.util.concurrent.TimeUnit;

@Service
public class SmsService {

    private final Semaphore semaphore = new Semaphore(5);

    public void sendSms(String phoneNumber, String message)
            throws InterruptedException {

        boolean acquired = semaphore.tryAcquire(
                2,
                TimeUnit.SECONDS
        );

        if (!acquired) {
            throw new IllegalStateException(
                    "SMS provider capacity is currently full"
            );
        }

        try {
            // Call the SMS provider here.
            System.out.println("Sending SMS to " + phoneNumber);

        } finally {
            semaphore.release();
        }
    }
}
```

What does this code do?

1. The semaphore starts with 5 permits.
2. A request must acquire a permit before calling the provider.
3. At most 5 requests in this JVM can hold permits at the same time.
4. If no permit becomes available within 2 seconds, the method fails instead of waiting longer.
5. The permit is released when the provider call finishes or throws an exception.

This is a simple concurrency limit. A production integration should also have suitable connection timeouts, error handling, retries with limits, and provider rate-limit handling.

<br>

## 13. Very Important: Semaphore Is Local to One JVM

Suppose your Turf application runs on 3 Spring Boot instances.

Each instance creates:

```java
private final Semaphore semaphore = new Semaphore(5);
```

Each instance has its own semaphore.

That means:

| Instance | Maximum local concurrent operations |
|---|---:|
| Instance A | 5 |
| Instance B | 5 |
| Instance C | 5 |
| Total across all instances | Up to 15 |

If your SMS provider allows only 5 simultaneous requests from your entire application, a local semaphore with 5 permits on each instance is not enough.

You need a shared coordination or capacity-control strategy.

Depending on the requirement, that could involve:

- A centralized worker or queue with controlled concurrency.
- A distributed semaphore or shared coordination service.
- A provider-side rate limit that your application respects.
- A dedicated integration service that owns the provider connection and concurrency policy.

Do not assume a Java semaphore automatically coordinates multiple servers.

<br>

## 14. Semaphore Does Not Replace a Rate Limiter

A semaphore limits how many operations are active at the same time.

A rate limiter controls how many operations may happen during a period of time.

These are different rules.

For example:

- Semaphore: no more than 5 SMS requests in progress at once.
- Rate limiter: no more than 100 SMS requests per minute.

You may need both.

A provider may allow only a certain number of requests per second even if each request completes quickly. A semaphore alone does not enforce that time-based limit.

<br>

## 15. Semaphore Does Not Make the Operation Itself Thread-Safe

A semaphore controls how many threads may enter a section of code.

It does not automatically make the code inside that section correct.

For example, a semaphore with 5 permits allows 5 threads to execute the protected section simultaneously. If those threads modify an unsafe shared `HashMap`, the map can still have concurrency problems.

If you need exactly one thread at a time to modify shared state, use an appropriate lock or another atomic operation.

If you need to limit access to an external service, a semaphore may be appropriate.

<br>

## 16. Common Mistakes

<br>

### Mistake 1: Forgetting to release a permit

```java
semaphore.acquire();

callExternalService();

semaphore.release();
```

If `callExternalService()` throws an exception, `release()` is skipped.

Use `try-finally`.

<br>

### Mistake 2: Releasing without acquiring

Calling `release()` without a matching successful acquisition increases the permit count. Your concurrency limit may become incorrect.

<br>

### Mistake 3: Thinking a semaphore allows only one thread

A semaphore can allow multiple threads at once. The number is controlled by the permit count.

<br>

### Mistake 4: Assuming the semaphore is distributed

Each JVM has its own semaphore object. Multiple application instances do not share it.

<br>

### Mistake 5: Confusing concurrency limits with rate limits

A semaphore limits simultaneous operations. It does not directly limit operations per second or per minute.

<br>

### Mistake 6: Holding a permit for too long

Acquire the permit as close as practical to the limited operation and release it as soon as that operation finishes. Do not hold it while doing unrelated work.

<br>

### Mistake 7: Ignoring interruption

`acquire()` and timed `tryAcquire()` can throw `InterruptedException`. Handle interruption deliberately. Do not silently swallow it.

<br>

## 17. Handling InterruptedException

Semaphore acquisition methods that wait can be interrupted.

For example:

```java
try {
    semaphore.acquire();

} catch (InterruptedException exception) {
    Thread.currentThread().interrupt();
    return;
}
```

Restoring the interrupt flag with:

```java
Thread.currentThread().interrupt();
```

preserves the interruption signal for code higher in the call stack.

In a Spring service, you may instead propagate the checked exception or translate it according to your application's error-handling design. The important point is not to silently ignore interruption.

If acquisition succeeds, make sure the permit is released:

```java
boolean acquired = false;

try {
    semaphore.acquire();
    acquired = true;

    // Perform limited operation.

} catch (InterruptedException exception) {
    Thread.currentThread().interrupt();
    throw new IllegalStateException("Interrupted while waiting", exception);

} finally {
    if (acquired) {
        semaphore.release();
    }
}
```

This pattern makes it explicit that a permit is released only if acquisition succeeded.

<br>

## 18. Interview Questions and Answers

<br>

### Q1. What is a semaphore in Java?

A semaphore is a concurrency utility that controls access using a fixed or adjustable number of permits.

<br>

### Q2. What happens when a thread calls `acquire()` and no permits are available?

The thread waits until a permit becomes available or it is interrupted.

<br>

### Q3. What is the difference between `acquire()` and `tryAcquire()`?

`acquire()` waits for a permit. `tryAcquire()` returns immediately with `true` or `false`.

<br>

### Q4. What does timed `tryAcquire()` do?

It waits up to the specified duration for a permit and returns whether it acquired one.

<br>

### Q5. Why should `release()` be inside a `finally` block?

So the permit is returned even if the protected operation throws an exception.

<br>

### Q6. Does Semaphore enforce ownership of permits?

No. Unlike a lock, a semaphore does not require the releasing thread to be the thread that acquired the permit.

<br>

### Q7. What is the difference between a fair and non-fair semaphore?

A fair semaphore generally grants permits to waiting threads in FIFO order at its acquisition points. A non-fair semaphore does not promise that ordering.

<br>

### Q8. Can a semaphore limit concurrent requests across multiple Spring Boot instances?

Not by itself. Each JVM has its own semaphore. A shared coordination mechanism is needed for a global limit.

<br>

### Q9. Is a semaphore the same as a rate limiter?

No. A semaphore limits simultaneous operations. A rate limiter controls how many operations can occur over time.

<br>

### Q10. Does a semaphore make shared data thread-safe?

No. It controls access count. The code and shared data still need appropriate thread-safety protection.

<br>

## 19. Practice Questions

<br>

### Question 1

A semaphore is created with 4 permits. How many threads can hold permits at the same time?

**Answer:**

Up to 4 threads.

<br>

### Question 2

All 4 permits are currently acquired. What happens when another thread calls `acquire()`?

**Answer:**

It waits until a permit is released, unless it is interrupted.

<br>

### Question 3

What does `tryAcquire()` return when no permit is available?

**Answer:**

It returns `false` immediately.

<br>

### Question 4

Why is this code unsafe?

```java
semaphore.acquire();

sendNotification();

semaphore.release();
```

**Answer:**

If `sendNotification()` throws an exception, the permit is never released. Put the operation inside a `try` block and release in `finally`.

<br>

### Question 5

A service runs on 4 application instances. Each instance has a semaphore with 3 permits. What is the maximum total number of operations that can hold permits across all instances?

**Answer:**

Up to 12, assuming all four instances are running and each local semaphore is used correctly.

<br>

### Question 6

Your provider allows 50 requests per minute. Is a semaphore with 5 permits enough to enforce that rule?

**Answer:**

No. It limits simultaneous operations, not requests per minute. You need a rate limiter or another time-based control.

<br>

## 20. System Design Questions for Turf

<br>

### Question 1: Your SMS provider can handle only a small number of simultaneous requests from one application instance. What can you use?

A semaphore can limit the number of in-progress provider calls in that JVM. Pair it with connection timeouts and suitable failure handling.

<br>

### Question 2: Your application runs on multiple instances and the provider has one global concurrency limit. Is a local semaphore enough?

No. Each instance has its own permits. Use a shared queue, centralized worker, or distributed coordination mechanism to enforce the global limit.

<br>

### Question 3: You want to limit payment-provider calls to 5 at a time. Can a semaphore help?

It can limit simultaneous calls from one JVM. But payment processing also needs idempotency, durable state, clear timeout handling, and reconciliation. A semaphore does not provide payment correctness.

<br>

### Question 4: You want to limit the number of bookings that can be created at the same time for one slot. Should you use a semaphore?

No. A semaphore is not the right tool for enforcing a business uniqueness rule across application instances. Use database constraints and transaction design.

<br>

### Question 5: You want to limit requests per second to an external provider. Should you use only a semaphore?

No. Use a rate limiter for the time-based limit. A semaphore can be added separately if you also need to limit in-flight requests.

<br>

## 21. Lesson Summary

You learned:

- A semaphore controls access using permits.
- `new Semaphore(3)` creates a semaphore with 3 permits.
- `acquire()` waits until it can acquire a permit.
- `release()` returns a permit.
- `tryAcquire()` checks immediately without waiting.
- Timed `tryAcquire()` waits only for a specified duration.
- A permit should be released in `finally` after successful acquisition.
- Semaphores can be fair or non-fair.
- A semaphore can allow multiple threads into a section at once.
- A semaphore is different from a lock and a rate limiter.
- A local semaphore controls only one JVM.
- A semaphore does not replace database constraints or make the protected code automatically thread-safe.

**The key lesson for Turf:** use a semaphore when you need to limit how many operations run at the same time inside one application instance—for example, concurrent calls to an external provider. Use shared coordination when the limit must apply across all instances.

<br>

## 22. Completion Checklist

Before moving to Lesson 12, make sure you can:

- [ ] Explain what a semaphore and permit are.
- [ ] Create a semaphore with a chosen permit count.
- [ ] Explain what `acquire()` does.
- [ ] Explain the difference between `acquire()` and `tryAcquire()`.
- [ ] Use timed `tryAcquire()`.
- [ ] Release permits safely in `finally`.
- [ ] Explain fair and non-fair semaphores.
- [ ] Explain the difference between a semaphore, a lock, and a rate limiter.
- [ ] Explain why a local semaphore does not enforce a global limit across multiple Spring Boot instances.
- [ ] Identify where a semaphore could help in your Turf application.
