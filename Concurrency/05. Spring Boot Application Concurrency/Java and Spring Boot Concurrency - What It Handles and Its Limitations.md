# Java and Spring Boot Concurrency: What It Handles, What It Cannot Handle, and Why the Database Matters

<br>

## 1. Why Are We Studying This?

Before moving into database concurrency, we need to understand an important boundary:

**Java and Spring Boot can coordinate work happening inside one running application process. They cannot, by themselves, guarantee that shared business data stays correct across every application instance and every system.**

This distinction matters enormously for Turf.

Imagine two customers trying to book the same football turf at the same time. Your Spring Boot application receives two HTTP requests. Java concurrency tools help your application handle those requests safely. But if both requests try to reserve the same database slot, the database must also help protect the data.

This lesson connects what you learned in Phase 5 to what you will learn in Phase 6.

<br>

## 2. First, Understand the Different Layers

A real Spring Boot application has several layers involved in handling a request:

1. **HTTP / web server layer** — receives incoming requests.
2. **Java application layer** — runs your controller and service code on threads.
3. **Database layer** — stores persistent business data.
4. **External systems** — payment providers, SMS providers, email services, and other APIs.

Each layer has different responsibilities.

For example, when a customer books a turf:

- Tomcat accepts the HTTP request and assigns it to a request-processing thread.
- Your controller calls a Spring service.
- Your service checks the requested slot and performs booking logic.
- Your repository sends SQL to the database.
- The database decides whether the data change can be committed.
- Your application may then request a payment or send a notification.

Concurrency problems can happen at more than one of these layers. Fixing a problem at one layer does not automatically fix problems at the others.

<br>

## 3. What Java and Spring Boot Concurrency Can Handle

Java concurrency tools are useful for coordinating threads and tasks inside a running Java process.

### 3.1 Handling Many HTTP Requests at the Same Time

Spring MVC applications commonly run requests on servlet-container threads, such as Tomcat request threads.

For example, imagine 100 customers open Turf at the same time.

The application can process multiple requests concurrently rather than forcing every customer to wait for the previous customer to finish.

You learned how this works in Phase 5, Lesson 1.

### 3.2 Protecting Shared In-Memory State

Suppose a Spring singleton service contains a shared counter:

```java
@Service
public class CounterService {

    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }
}
```

Because Spring services are commonly singleton-scoped, many request threads can call methods on the same service object.

The `synchronized` keyword makes threads acquire the same object's monitor before entering that synchronized method. This protects this in-memory increment from simultaneous execution through that method.

Other tools include:

- `AtomicInteger` for atomic operations on supported primitive values.
- `ConcurrentHashMap` for concurrent map operations.
- Locks for more controlled critical sections.
- Immutable objects to avoid shared mutation.

These tools protect data that lives in the memory of the current Java process, when used correctly.

### 3.3 Running Background Work

You can move work away from the HTTP request thread using tools such as:

- `@Async`
- `ExecutorService`
- Spring-managed task executors
- `CompletableFuture`

For example, after a booking is accepted, your application may schedule an email or SMS notification in the background.

This can help the HTTP request return without waiting for the notification provider to finish.

It does not automatically make the notification reliable or guarantee that it will survive an application restart. Those are separate problems.

### 3.4 Limiting Concurrent Access to a Resource

A `Semaphore` can limit how many tasks in one JVM access a resource simultaneously.

For example, a semaphore with three permits can allow at most three threads in that application process to enter a protected external-call section at once.

This is useful when protecting a provider or a resource with limited capacity.

### 3.5 Scheduling and Coordinating Local Tasks

Spring scheduling and Java executors can run periodic or background tasks.

For example:

- Check for reminders every minute.
- Generate reports in a background executor.
- Process a queue of in-memory tasks.

These mechanisms coordinate work inside the running application instance. They do not automatically coordinate the same scheduled task across multiple application instances.

<br>

## 4. What Java and Spring Boot Concurrency Cannot Guarantee by Themselves

This is the most important section of the lesson.

Java concurrency tools are not useless outside memory. They are essential application tools. But their guarantees have a boundary: a Java lock, monitor, semaphore, or in-memory collection belongs to a particular running process.

### 4.1 They Cannot Protect Shared State Across Multiple Application Instances

Imagine Turf becomes popular. You deploy two copies of your Spring Boot application:

```text
                 Customers
                     |
              Load Balancer
                 /       \
                /         \
       Spring Boot A   Spring Boot B
          JVM A           JVM B
             \             /
              \           /
                Database
```

Each application instance has its own memory.

If you use:

```java
private final Semaphore semaphore = new Semaphore(3);
```

then Application A has its own three permits, and Application B has its own three permits.

Together, the two instances could allow up to six concurrent operations.

Likewise, a `synchronized` method in Application A does not lock the corresponding object in Application B. They are different objects in different JVM processes.

**A local Java lock is not a distributed lock.**

### 4.2 They Cannot Make an In-Memory Booking Survive a Restart

Suppose you store bookings in a `ConcurrentHashMap`.

Your application stops or crashes.

When it starts again, that in-memory map is empty unless you separately restore its contents.

Thread safety does not provide persistence.

For important business records such as bookings, customers, payments, and refunds, you need durable storage.

### 4.3 They Cannot Guarantee Database Consistency Just by Protecting Java Code

Consider this simplified booking code:

```java
public void bookSlot(String slotId) {
    if (!bookingRepository.existsBySlotId(slotId)) {
        bookingRepository.save(new Booking(slotId));
    }
}
```

It looks reasonable, but consider two requests:

```text
Request A                         Request B
---------                         ---------
Checks slot
Slot appears available

                                  Checks slot
                                  Slot appears available

Saves booking

                                  Saves booking
```

Both requests may pass the availability check before either one saves.

The result could be two bookings for the same slot if the database schema and transaction design do not prevent it.

Making the Java method `synchronized` can serialize calls through that one service object in one JVM. But it does not protect against another application instance, another service, or a different process writing to the same database.

The database needs its own protection, such as an appropriate unique constraint, transaction design, and locking strategy.

### 4.4 They Cannot Make Multiple Database Operations Automatically Atomic

Suppose booking a slot requires:

1. Creating a booking.
2. Reserving a resource.
3. Recording a payment attempt.

If one operation succeeds and a later operation fails, you may need a defined recovery strategy.

Java's `synchronized` keyword does not turn multiple SQL statements into one atomic database transaction.

Database transactions provide commit and rollback behavior for the database work covered by that transaction.

External payment-provider operations are not automatically rolled back by a database transaction. That requires additional reliability patterns, which we will study later.

### 4.5 They Cannot Guarantee That a Background Task Will Finish

Suppose you submit a report-generation task to an executor.

The application process crashes before the task runs.

A normal in-memory executor queue is also lost when the process disappears.

Thread pools manage execution; they are not automatically durable job queues.

If a task must survive restarts and be retried reliably, you need a durable job-processing design, such as a database-backed job table or a message broker, depending on the requirements.

<br>

## 5. Why the Database Is Necessary for Real Turf Concurrency

A database is not just a place to store information. It also provides mechanisms for protecting shared persistent data when multiple transactions operate at the same time.

For Turf, the database is shared by all application instances.

```text
 Customer A                 Customer B
     |                          |
     v                          v
 Spring Boot A              Spring Boot B
     |                          |
     +------------+-------------+
                  |
                  v
             PostgreSQL
        Shared persistent data
```

The database can coordinate competing transactions even when they come from different application instances.

Important database mechanisms include:

- **Transactions** — group database operations into a unit that can commit or roll back.
- **Isolation levels** — define how concurrent transactions can observe each other's changes.
- **Constraints** — enforce rules such as uniqueness, even if application code has a bug.
- **Row-level locks** — coordinate transactions that need to modify the same rows.
- **Optimistic locking** — detect conflicting updates, commonly using a version column.
- **Pessimistic locking** — lock selected records while a transaction works with them.
- **MVCC** — PostgreSQL's multi-version concurrency control, which helps transactions work with consistent snapshots while coordinating writes.

We will study these in Phase 6.

### Important example: preventing duplicate slot bookings

A robust design should not rely only on this application-level check:

```java
if (!bookingRepository.existsBySlotId(slotId)) {
    // save booking
}
```

Instead, the database should enforce the actual business invariant.

For example, if a particular slot can have only one active reservation, the schema can enforce an appropriate uniqueness rule for the slot and its active booking state. The exact schema depends on how Turf models slots, cancellations, and booking history.

The application should still check availability to give users a useful response. But the database constraint is the final protection against conflicting writes.

**Application checks improve the user experience. Database constraints protect the data.**

<br>

## 6. Does This Mean Java Concurrency Is Not Important?

Absolutely not.

You need both application-level and database-level concurrency control.

They solve different problems.

| Problem | Appropriate mechanism |
|---|---|
| Protect a shared in-memory counter | `synchronized` or `AtomicInteger` |
| Safely update an in-memory map | `ConcurrentHashMap` and safe value handling |
| Run notifications in the background | Spring task executor / `@Async` |
| Limit concurrent calls in one JVM | `Semaphore` |
| Prevent duplicate persistent slot bookings | Database constraints and transaction design |
| Coordinate concurrent updates to a database row | Optimistic or pessimistic locking |
| Keep multiple database changes atomic | Database transaction |
| Coordinate work across multiple application instances | Shared database coordination, distributed coordination, or messaging patterns as appropriate |
| Retry work reliably after a process crash | Durable job or messaging design |

Removing Java concurrency tools would not solve database concurrency. And using Java concurrency tools does not remove the need for database concurrency control.

A real application uses the right mechanism at each layer.

<br>

## 7. A Realistic Turf Booking Scenario

Let's put everything together.

Two customers try to book the same turf slot at nearly the same time.

### What the application layer does

1. Tomcat accepts both HTTP requests.
2. Two request threads execute the booking flow.
3. Spring services validate the request and perform application logic.
4. The application sends database operations.

Java and Spring Boot make it possible to handle both requests safely at the application level. They can also protect any shared in-memory state that genuinely needs protection.

### What the database layer does

1. Both requests attempt to reserve the same slot.
2. PostgreSQL coordinates the concurrent transactions.
3. The database's constraints and transaction/locking design ensure that the business rule is not violated.
4. One request succeeds; the conflicting request receives a controlled failure, which the application can translate into a suitable response such as `409 Conflict`.

The exact implementation will depend on the database schema and booking workflow. We will build and test it in Phase 6.

### What changes when Turf runs on multiple servers?

The same database can be accessed by both Spring Boot instances.

A local `synchronized` method on one server cannot protect the other server. But a database constraint and suitable transaction design apply to writes from both servers.

That is one major reason the database must enforce important data invariants.

<br>

## 8. What About Distributed Locks?

You may hear about Redis locks or other distributed locking systems.

A distributed lock can coordinate work across multiple application instances. It can be useful for certain workflows, such as ensuring that only one instance performs a particular scheduled operation at a time.

But a distributed lock is not a replacement for database constraints and transactions.

For critical data rules, the database should still protect its own integrity. Distributed locks add coordination for workflows that need it; they do not eliminate the need for correct database design.

We will study distributed concurrency in Phase 7.

<br>

## 9. The Three Layers of Concurrency You Are Learning

Your learning roadmap now has a clear structure:

### Phase 5 — Application Concurrency

**Question:** How do threads and tasks behave inside one Spring Boot application?

You learned:

- HTTP request threads.
- Shared mutable state and thread safety.
- Executors and thread pools.
- `@Async` and `CompletableFuture`.
- Semaphores and scheduling.
- Timeouts, cancellation, and concurrency testing.

### Phase 6 — Database Concurrency

**Question:** How do we keep shared persistent data correct when multiple requests and transactions access it simultaneously?

You will learn:

- ACID and transactions.
- Spring `@Transactional`.
- Isolation levels.
- Lost updates and other concurrency anomalies.
- Optimistic and pessimistic locking.
- Deadlocks.
- PostgreSQL MVCC, locks, and constraints.

### Phase 7 — Distributed Concurrency and Reliability

**Question:** How do we coordinate work and recover safely when the system has multiple application instances and external dependencies?

You will learn:

- Multiple application instances.
- Distributed locks and coordination.
- Idempotency.
- Retries and timeouts.
- Payment and notification reliability.
- Duplicate processing and failure recovery.

<br>

## 10. Final Takeaways

Remember these points:

1. Java concurrency controls how threads and tasks execute inside a Java process.
2. Spring Boot provides application-level tools and abstractions for managing concurrent work.
3. `synchronized`, locks, and semaphores are generally local to one JVM; they do not coordinate separate application instances.
4. Thread-safe in-memory data is not automatically persistent.
5. Java synchronization does not replace database transactions, constraints, or database locks.
6. The database is the shared authority for protecting important persistent business rules across application instances.
7. Distributed coordination may be needed for some cross-instance workflows, but it does not replace database integrity.

**The key principle: use Java concurrency to coordinate application work, and use database concurrency mechanisms to protect shared persistent data. Real systems often need both.**

<br>

## 11. Check Your Understanding

Try answering these without looking back.

1. If a Spring service uses `synchronized`, does that protect the same data from another Spring Boot instance running in a different JVM?
2. If a `ConcurrentHashMap` stores bookings, will those bookings survive an application restart?
3. If two requests both check that a slot is available before either saves a booking, can both checks succeed?
4. What should enforce a critical rule such as “only one active booking may reserve this slot”?
5. Does a database transaction automatically roll back a payment made by an external payment provider?

### Suggested answers

1. No. The synchronized lock belongs to an object in one JVM.
2. No. The map is in memory and is lost when the process stops.
3. Yes. Both can observe availability before either writes.
4. An appropriate database constraint, supported by correct transaction and locking design.
5. No. An external provider operation is outside the database transaction and needs its own reliability and recovery design.

<br>

## 12. Next Lesson

**Phase 6 — Lesson 1: Database Transactions and ACID Properties**

We'll start with the foundation: what a transaction is, why databases need transactions, and how Atomicity, Consistency, Isolation, and Durability protect business data.
