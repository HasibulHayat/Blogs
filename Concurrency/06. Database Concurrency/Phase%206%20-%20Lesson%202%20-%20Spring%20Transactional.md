# Phase 6 — Lesson 2: Spring `@Transactional`

<br>

## 1. What Are We Learning?

In Lesson 1, you learned what a database transaction is.

You used PostgreSQL commands:

```sql
BEGIN;

-- Database operations

COMMIT;
```

You also learned how `ROLLBACK` cancels uncommitted database changes.

But in a real Spring Boot application, you usually don't want to manually write `BEGIN`, `COMMIT`, and `ROLLBACK` around every service operation.

Spring provides transaction management through the `@Transactional` annotation.

In this lesson, you will learn:

1. What `@Transactional` does.
2. Where to put `@Transactional`.
3. How Spring starts, commits, and rolls back transactions.
4. What happens when a method succeeds or throws an exception.
5. Which exceptions trigger rollback by default.
6. Why Spring's proxy mechanism matters.
7. How to test commits and rollbacks in your Spring Boot application.

We will use Spring Boot, Spring Data JPA, PostgreSQL, Gradle, and JUnit.

<br>

## 2. Remember the Transaction from Lesson 1

A database transaction groups database operations into one unit of work.

For example, a Turf booking might require:

1. Save a booking.
2. Reserve a slot.
3. Save a payment-attempt record.

If all required database operations succeed, we want to commit them together.

If something goes wrong, we may want to roll them back together.

In raw SQL, you can control this manually:

```sql
BEGIN;

INSERT INTO bookings (...);

UPDATE turf_slots
SET status = 'RESERVED'
WHERE id = 5001;

COMMIT;
```

In Spring Boot, we can ask Spring to manage the transaction around a service method.

<br>

## 3. What Is `@Transactional`?

`@Transactional` is a Spring annotation that tells Spring's transaction infrastructure to run a method within a transaction.

For example:

```java
@Service
public class BookingService {

    @Transactional
    public void createBooking() {

        // Save booking
        // Reserve slot
        // Save payment attempt
    }
}
```

Conceptually, Spring manages a flow similar to this:

```text
A caller invokes the Spring-managed service
                  |
                  v
        Spring transaction begins
                  |
                  v
        Execute createBooking()
                  |
          +-------+-------+
          |               |
       Succeeds         Fails
          |               |
          v               v
       COMMIT           ROLLBACK
```

You do not normally write `BEGIN`, `COMMIT`, or `ROLLBACK` yourself inside this method.

Spring coordinates the transaction with the transaction manager, and the transaction manager works with the database connection and persistence infrastructure.

**Important:** `@Transactional` does not magically make every Java operation transactional. It manages the database transaction for the work that participates in that transaction.

<br>

## 4. Where Should We Put `@Transactional`?

For typical Spring Boot applications, put transaction boundaries around service-layer business operations.

Example:

```java
@Service
public class BookingService {

    private final BookingRepository bookingRepository;
    private final TurfSlotRepository turfSlotRepository;

    public BookingService(
            BookingRepository bookingRepository,
            TurfSlotRepository turfSlotRepository
    ) {
        this.bookingRepository = bookingRepository;
        this.turfSlotRepository = turfSlotRepository;
    }

    @Transactional
    public void createBooking() {

        // Business operation
        // Save booking
        // Update slot
    }
}
```

Why the service layer?

Because a service method often represents one business operation.

For example, `createBooking()` may need several repository calls. We want those related database operations to participate in one transaction.

A repository method may have its own transaction configuration, but the service-level transaction can define the larger business boundary across multiple repository calls.

A useful design guideline:

**Put the transaction boundary around the business operation that needs to succeed or fail as a unit.**

Do not automatically put `@Transactional` on every controller method or every class without understanding the boundary.

<br>

## 5. What Happens When the Method Succeeds?

Consider this service:

```java
@Service
public class TransactionDemoService {

    private final DemoRepository repository;

    public TransactionDemoService(DemoRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void saveTwoRecords() {

        repository.save(new DemoEntity("First record"));

        repository.save(new DemoEntity("Second record"));
    }
}
```

When the method is called through Spring's transaction-managed proxy:

1. Spring starts a transaction.
2. The first entity is saved.
3. The second entity is saved.
4. The method finishes normally.
5. Spring commits the transaction.

Both records should be committed together.

The actual SQL may be sent to PostgreSQL before the method finishes. That does not necessarily mean it has been committed. SQL execution and transaction commit are different events.

<br>

## 6. What Happens When an Exception Occurs?

Now let's deliberately cause a failure.

```java
@Transactional
public void saveThenFail() {

    repository.save(new DemoEntity("This should roll back"));

    throw new RuntimeException("Something went wrong");
}
```

What happens?

1. Spring starts the transaction.
2. The repository saves the entity within that transaction.
3. The method throws a `RuntimeException`.
4. Spring marks the transaction for rollback.
5. The transaction is rolled back.
6. The inserted record should not remain committed.

This is one of the most useful features of declarative transaction management.

You can group multiple database operations and let Spring coordinate commit or rollback based on how the method completes.

<br>

## 7. Which Exceptions Cause Rollback by Default?

This is very important.

By default, Spring's traditional `@Transactional` rollback rules are:

| Exception type | Rollback by default? |
|---|---|
| `RuntimeException` | Yes |
| Subclass of `RuntimeException` | Yes |
| `Error` | Yes |
| Checked exception, such as `IOException` | No, by default |

### Example A — Runtime exception

```java
@Transactional
public void createBooking() {

    repository.save(new DemoEntity("Booking"));

    throw new IllegalStateException("Booking failed");
}
```

`IllegalStateException` is a `RuntimeException`.

Spring rolls back by default.

### Example B — Checked exception

```java
@Transactional
public void createBooking() throws IOException {

    repository.save(new DemoEntity("Booking"));

    throw new IOException("File operation failed");
}
```

`IOException` is a checked exception.

By default, Spring does **not** roll back solely because this checked exception was thrown. If it propagates out of the transactional method, the transaction may commit.

That surprises many developers.

### How can we request rollback for a checked exception?

Use `rollbackFor`:

```java
@Transactional(rollbackFor = IOException.class)
public void createBooking() throws IOException {

    repository.save(new DemoEntity("Booking"));

    throw new IOException("File operation failed");
}
```

Now Spring is configured to roll back when this `IOException` is thrown out of the method.

You can also use broader rules when appropriate:

```java
@Transactional(rollbackFor = Exception.class)
public void performOperation() throws Exception {
    // Database work
}
```

Do not add broad rollback rules mechanically. Choose rollback behavior based on the business operation and the exceptions it can throw.

<br>

## 8. A Critical Detail — The Exception Must Reach the Transaction Manager

Consider this method:

```java
@Transactional
public void saveAndCatchError() {

    repository.save(new DemoEntity("Record"));

    try {
        throw new RuntimeException("Something went wrong");
    } catch (RuntimeException exception) {
        System.out.println("Error handled");
    }
}
```

Does Spring see the method fail?

No. The exception is caught inside the method and does not escape. The method completes normally.

Therefore, the default rollback rule is not triggered merely because an exception happened and was caught.

If you catch an exception, you must deliberately decide what should happen.

For example, if the operation must be rolled back, you could rethrow the exception:

```java
@Transactional
public void saveAndRethrow() {

    repository.save(new DemoEntity("Record"));

    try {
        // Some operation
        throw new RuntimeException("Something went wrong");
    } catch (RuntimeException exception) {
        System.out.println("Error handled");

        throw exception;
    }
}
```

Now the runtime exception escapes the method, so Spring can apply its rollback rule.

There are more advanced ways to mark a transaction rollback-only, but rethrowing is easier to understand at this stage.

<br>

## 9. How Does `@Transactional` Actually Work? — Spring Proxies

This is one of the most important Spring concepts to understand.

Spring commonly applies `@Transactional` using a proxy.

A proxy is an object that sits between the caller and the actual Spring bean.

Conceptually:

```text
Controller
    |
    v
Spring Transaction Proxy
    |
    +--> Begin transaction
    |
    v
Actual BookingService method
    |
    +--> Execute database operations
    |
    v
Proxy receives method result
    |
    +--> Commit or rollback
```

The proxy intercepts the method call and applies transaction behavior around it.

This explains an important limitation.

### Self-invocation problem

Imagine this service:

```java
@Service
public class BookingService {

    public void createBooking() {
        saveBooking();
    }

    @Transactional
    public void saveBooking() {
        // Save booking
    }
}
```

You might expect `saveBooking()` to start a transaction because it has `@Transactional`.

But `createBooking()` calls `saveBooking()` directly on the same object using `this` implicitly.

That internal call does not pass through the Spring proxy.

Therefore, the `@Transactional` annotation on `saveBooking()` is not applied by proxy-based transaction management for this self-invocation.

### A better design

Put the transactional operation in a separate Spring bean:

```java
@Service
public class BookingWriter {

    @Transactional
    public void saveBooking() {
        // Save booking
    }
}
```

Then call it from another bean:

```java
@Service
public class BookingService {

    private final BookingWriter bookingWriter;

    public BookingService(BookingWriter bookingWriter) {
        this.bookingWriter = bookingWriter;
    }

    public void createBooking() {
        bookingWriter.saveBooking();
    }
}
```

The call from `BookingService` to `BookingWriter` passes through the Spring-managed proxy.

For now, remember:

**In the usual proxy-based Spring setup, a call must pass through the Spring proxy for `@Transactional` interception to happen.**

There are other transaction-management approaches, but proxy-based behavior is what you will commonly encounter in Spring Boot applications.

<br>

## 10. Does `@Transactional` Work on Controllers?

It is technically possible to put `@Transactional` on a controller method, but we generally prefer service-layer transaction boundaries.

For example:

```java
@RestController
@RequestMapping("/api/bookings")
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping
    public ResponseEntity<String> createBooking() {

        bookingService.createBooking();

        return ResponseEntity.ok("Booking created");
    }
}
```

The service method owns the transaction:

```java
@Service
public class BookingService {

    @Transactional
    public void createBooking() {
        // Related database operations
    }
}
```

This keeps HTTP handling separate from business and transaction logic.

<br>

## 11. Important: `@Transactional` Does Not Make External Calls Reversible

Imagine:

```java
@Transactional
public void createBooking() {

    bookingRepository.save(new Booking());

    paymentProvider.chargeCustomer();

    throw new RuntimeException("Database operation failed");
}
```

The database transaction may roll back.

But what about `paymentProvider.chargeCustomer()`?

The payment provider is an external system. PostgreSQL cannot roll back a charge performed by that provider.

You could end up with:
- No committed booking in your database.
- A successful charge at the payment provider.

This is why real payment workflows need careful design, such as payment states, idempotency, reconciliation, and compensation.

For now, avoid putting real external payment operations inside a database transaction and assuming they will be undone if the transaction rolls back.

We will study reliable payment workflows in Phase 7.

<br>

## 12. Practical Project — Transaction Playground

Now let's implement a small Spring Boot feature.

You will need:
- Spring Web
- Spring Data JPA
- PostgreSQL Driver
- Spring Boot Test

Use your existing Gradle project or create a separate practice project.

### Step 1 — Create the entity

```java
import jakarta.persistence.*;

@Entity
@Table(name = "transaction_demo")
public class DemoEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    protected DemoEntity() {
    }

    public DemoEntity(String name) {
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

This represents a row in the `transaction_demo` table.

### Step 2 — Create the repository

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface DemoRepository
        extends JpaRepository<DemoEntity, Long> {
}
```

Spring Data JPA provides common database operations through this repository.

### Step 3 — Create the service

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class TransactionDemoService {

    private final DemoRepository repository;

    public TransactionDemoService(DemoRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void saveSuccessfully() {

        repository.save(new DemoEntity("First record"));
        repository.save(new DemoEntity("Second record"));
    }

    @Transactional
    public void saveAndFail() {

        repository.save(new DemoEntity("This record should roll back"));

        throw new RuntimeException("Deliberate failure");
    }
}
```

### Step 4 — Create a controller

```java
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/transactions")
public class TransactionDemoController {

    private final TransactionDemoService service;

    public TransactionDemoController(TransactionDemoService service) {
        this.service = service;
    }

    @PostMapping("/success")
    public ResponseEntity<String> success() {

        service.saveSuccessfully();

        return ResponseEntity.ok("Records saved");
    }

    @PostMapping("/fail")
    public ResponseEntity<String> fail() {

        service.saveAndFail();

        return ResponseEntity.ok("This response should not be reached");
    }
}
```

The failure endpoint deliberately lets the exception escape. For this first experiment, expect an HTTP 500 response. We are testing rollback, not designing the final error response.

### Step 5 — Run the application

Call the success endpoint:

```bash
curl -X POST http://localhost:8080/api/transactions/success
```

Expected response:

```text
Records saved
```

Check the database:

```sql
SELECT *
FROM transaction_demo;
```

You should see two records.

Now call the failure endpoint:

```bash
curl -X POST http://localhost:8080/api/transactions/fail
```

The request should fail with an HTTP 500 response because the exception is not handled.

Check the database again:

```sql
SELECT *
FROM transaction_demo;
```

You should still see only the two records from the successful operation.

The record inserted by `saveAndFail()` should have been rolled back.

<br>

## 13. Practical Exercises

### Exercise 1 — Successful commit

Call `/success` multiple times.

Verify that each successful call inserts two records.

### Exercise 2 — Runtime exception rollback

Call `/fail`.

Verify that the inserted record does not remain in the database.

### Exercise 3 — Checked exception experiment

Create a transactional method that saves an entity and then throws `IOException`.

First, test it without `rollbackFor`.

Then add:

```java
@Transactional(rollbackFor = IOException.class)
```

Compare the results.

Make sure the checked exception is allowed to escape the method in both experiments. Also make sure your test observes the committed database state after the method completes or fails.

### Exercise 4 — Caught exception

Create a method that saves an entity, throws a runtime exception, catches it, and returns normally.

Observe that the default rollback rule is not triggered simply because the exception was caught.

Then rethrow the exception and compare the result.

### Exercise 5 — Self-invocation

Create the self-invocation example from Section 9.

Observe why the internal call does not pass through the transaction proxy.

Then move the transactional method into a separate Spring bean and test again.

<br>

## 14. Common Mistakes

### Mistake 1 — Thinking `@Transactional` works on every method call

It generally needs a call through the Spring proxy in the common proxy-based configuration.

### Mistake 2 — Catching exceptions and expecting automatic rollback

If an exception is caught and the method returns normally, the default rollback rule is not triggered merely because the exception occurred.

### Mistake 3 — Assuming checked exceptions always cause rollback

By default, checked exceptions do not trigger rollback. Use explicit rollback rules when needed.

### Mistake 4 — Putting all transaction logic in controllers

Prefer service-layer transaction boundaries that represent business operations.

### Mistake 5 — Assuming external API calls roll back

A database transaction cannot undo an external provider's completed operation.

### Mistake 6 — Assuming `save()` means the transaction has committed

A repository save operation can participate in an active transaction. The transaction may not commit until the transactional method completes.

<br>

## 15. Interview Questions

**Q1. What does `@Transactional` do?**

It tells Spring to apply transaction management around a method or class, so participating database operations can commit or roll back together.

**Q2. Where should `@Transactional` usually be placed?**

Usually on service-layer methods that represent a business operation involving related database changes.

**Q3. Does Spring roll back for every exception by default?**

No. By default, it rolls back for `RuntimeException` and `Error`, but not checked exceptions.

**Q4. How do you request rollback for a checked exception?**

Use a rule such as `@Transactional(rollbackFor = IOException.class)`.

**Q5. What is self-invocation?**

It is when a method in a Spring bean calls another method on the same object. In proxy-based transaction management, that internal call bypasses the proxy, so the called method's transaction annotation is not intercepted.

**Q6. Does `@Transactional` roll back an external payment?**

No. It controls the database transaction, not the external payment provider.

**Q7. Does `@Transactional` make shared Java fields thread-safe?**

No. Database transaction management and Java thread safety solve different problems.

<br>

## 16. Lesson Checklist

Before moving to Lesson 3, make sure you can:

- [ ] Explain what `@Transactional` does.
- [ ] Explain why transaction boundaries usually belong in service methods.
- [ ] Demonstrate a successful transaction commit.
- [ ] Demonstrate rollback after a runtime exception.
- [ ] Explain the default rollback behavior for checked and unchecked exceptions.
- [ ] Use `rollbackFor` for a checked exception.
- [ ] Explain why catching an exception can prevent the default rollback behavior.
- [ ] Explain Spring's proxy-based transaction behavior.
- [ ] Explain the self-invocation limitation.
- [ ] Explain why an external payment cannot be rolled back by PostgreSQL.

<br>

## 17. What's Next?

**Phase 6 — Lesson 3: Transaction Propagation and Rollback Rules**

Next, we will study what happens when one transactional service calls another transactional service.

You will learn:
- What transaction propagation means.
- `REQUIRED`.
- `REQUIRES_NEW`.
- How transactions are shared or separated.
- What happens when an inner operation fails.
- How rollback-only behavior can lead to `UnexpectedRollbackException`.

These concepts will help you design larger Turf business operations without accidentally creating confusing transaction boundaries.
