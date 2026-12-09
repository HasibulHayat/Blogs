# Phase 6 — Lesson 3: Transaction Propagation and Rollback Rules

<br>

## 1. What are we learning?

In Lesson 1, you learned what a database transaction is and why ACID properties matter.

In Lesson 2, you learned how Spring's `@Transactional` annotation starts, commits, and rolls back transactions around service methods.

Now we'll answer a question that appears in real Spring Boot applications:

**What happens when one transactional service method calls another transactional service method?**

For example, imagine Turf has a booking workflow:

1. Create a booking.
2. Reserve the selected time slot.
3. Record a payment attempt.
4. Write an audit record.

These operations may be implemented in different service methods. Should they all use one transaction? Should one operation get its own transaction? What happens if a nested operation fails?

That's what transaction propagation helps us control.

By the end of this lesson, you should understand:

- What transaction propagation means.
- The difference between `REQUIRED` and `REQUIRES_NEW`.
- What happens when transactional methods call each other.
- How rollback-only works.
- Why `UnexpectedRollbackException` can happen.
- How to test transaction behavior in a Spring Boot application.

<br>

## 2. First, understand the problem

Suppose we have two services:

```java
@Service
public class BookingService {

    private final SlotService slotService;

    public BookingService(SlotService slotService) {
        this.slotService = slotService;
    }

    @Transactional
    public void createBooking() {
        // Save booking

        slotService.reserveSlot();

        // Continue booking workflow
    }
}
```

And:

```java
@Service
public class SlotService {

    @Transactional
    public void reserveSlot() {
        // Reserve slot
    }
}
```

Both methods have `@Transactional`.

A natural question is:

**Does Spring create two separate transactions?**

Not necessarily.

By default, `@Transactional` uses propagation `REQUIRED`.

`REQUIRED` means:

- If a transaction already exists, join it.
- If no transaction exists, create a new one.

So when `BookingService.createBooking()` starts a transaction and calls `SlotService.reserveSlot()`, the slot operation normally joins the existing booking transaction.

There is one transaction, not two independent transactions.

<br>

## 3. What is transaction propagation?

Transaction propagation describes how Spring should behave when a transactional method is called while another transaction may already be active.

Think of propagation as an instruction that answers:

**Should this method join the current transaction, or should it use a different transaction?**

Spring provides several propagation options. In this lesson, focus on the two you'll encounter most often:

- `Propagation.REQUIRED`
- `Propagation.REQUIRES_NEW`

There are other options, but you don't need to learn all of them at once.

<br>

## 4. `REQUIRED` — join the existing transaction

`REQUIRED` is the default propagation behavior.

You can write it explicitly:

```java
@Transactional(propagation = Propagation.REQUIRED)
public void reserveSlot() {
    // Database work
}
```

Or simply:

```java
@Transactional
public void reserveSlot() {
    // Database work
}
```

Both have the same propagation behavior.

### Scenario A: The caller already has a transaction

Imagine:

```java
@Service
public class BookingService {

    private final SlotService slotService;

    public BookingService(SlotService slotService) {
        this.slotService = slotService;
    }

    @Transactional
    public void createBooking() {
        bookingRepository.save(new Booking());

        slotService.reserveSlot();

        // More database work
    }
}
```

```java
@Service
public class SlotService {

    @Transactional(propagation = Propagation.REQUIRED)
    public void reserveSlot() {
        slotRepository.save(new SlotReservation());
    }
}
```

The flow is:

1. `createBooking()` starts transaction T1.
2. The booking is saved inside T1.
3. `reserveSlot()` is called through the Spring-managed `SlotService` bean.
4. `reserveSlot()` sees that T1 already exists.
5. It joins T1.
6. The slot reservation is saved inside T1.
7. `createBooking()` finishes.
8. Spring commits T1.

Both database operations belong to the same transaction.

If an unchecked exception escapes the transactional boundary and causes rollback, both operations are rolled back.

### Scenario B: There is no existing transaction

Now imagine another service calls `reserveSlot()` directly, without an active transaction.

Spring starts a new transaction for `reserveSlot()`. When the method finishes successfully, Spring commits it.

So `REQUIRED` works in both situations:

| Situation | Behavior |
|---|---|
| A transaction already exists | Join it |
| No transaction exists | Start one |

<br>

## 5. `REQUIRES_NEW` — always use a separate transaction

Now let's look at a different requirement.

Suppose a customer tries to book a turf. You want to:

1. Create the booking.
2. Record an audit event saying that a booking attempt occurred.

Imagine the booking later fails. You may still want the audit event to remain saved.

If the audit record joins the booking transaction, it will be rolled back along with the booking.

You can use `REQUIRES_NEW` when the inner operation genuinely needs an independent transaction.

```java
@Service
public class AuditService {

    private final AuditRepository auditRepository;

    public AuditService(AuditRepository auditRepository) {
        this.auditRepository = auditRepository;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordBookingAttempt() {
        auditRepository.save(new AuditEvent("BOOKING_ATTEMPT"));
    }
}
```

When `recordBookingAttempt()` is called while another transaction is active:

1. Spring suspends the caller's transaction temporarily.
2. Spring starts a separate transaction for the audit method.
3. The audit method performs its database work.
4. Spring commits or rolls back the audit transaction.
5. Spring resumes the caller's original transaction.

The important idea:

**The inner transaction can commit independently of the outer transaction.**

### Example: Outer transaction fails

```java
@Service
public class BookingService {

    private final BookingRepository bookingRepository;
    private final AuditService auditService;

    public BookingService(
            BookingRepository bookingRepository,
            AuditService auditService
    ) {
        this.bookingRepository = bookingRepository;
        this.auditService = auditService;
    }

    @Transactional
    public void createBooking() {
        bookingRepository.save(new Booking());

        auditService.recordBookingAttempt();

        throw new RuntimeException("Booking failed");
    }
}
```

Assuming the audit method is invoked through the separate Spring bean:

- The booking is saved in the outer transaction.
- The audit method starts its own transaction.
- The audit transaction commits.
- The outer method throws an exception.
- The outer transaction rolls back.

Expected database result:

| Record | Result |
|---|---|
| Booking | Rolled back |
| Audit event | Committed |

This is a powerful behavior, but use it deliberately. An audit event that says "booking attempt" may be accurate even if booking fails. An audit event that says "booking confirmed" should not be committed before the booking is actually confirmed.

<br>

## 6. Comparing `REQUIRED` and `REQUIRES_NEW`

| Behavior | `REQUIRED` | `REQUIRES_NEW` |
|---|---|---|
| Existing transaction? | Joins it | Suspends it and starts another |
| No existing transaction? | Starts one | Starts one |
| Independent commit? | No, normally shares caller's transaction | Yes |
| Outer transaction rolls back | Joined work rolls back too | Inner committed work remains committed |
| Typical use | One business operation that must succeed or fail together | Independent work that must commit separately |

For a normal Turf booking workflow, booking creation and slot reservation will usually belong to the same transaction. You don't want a slot reservation to commit if the booking itself fails.

`REQUIRES_NEW` is not a general performance improvement. It changes correctness semantics.

<br>

## 7. Rollback rules when methods share a transaction

Let's look at a subtle but important situation.

`REQUIRED` methods share the same transaction. What happens if an inner method fails?

```java
@Service
public class SlotService {

    @Transactional
    public void reserveSlot() {
        throw new RuntimeException("Slot is unavailable");
    }
}
```

```java
@Service
public class BookingService {

    private final SlotService slotService;

    public BookingService(SlotService slotService) {
        this.slotService = slotService;
    }

    @Transactional
    public void createBooking() {
        slotService.reserveSlot();
    }
}
```

The runtime exception escapes the inner method. Spring's transaction interceptor marks the shared transaction for rollback. The exception then reaches the outer method and the outer transaction rolls back.

That is straightforward.

But what if the outer method catches the exception?

```java
@Transactional
public void createBooking() {
    try {
        slotService.reserveSlot();
    } catch (RuntimeException exception) {
        System.out.println("Could not reserve slot");
    }

    // Method returns normally
}
```

You might expect Spring to commit because the outer method returned normally.

But the inner `REQUIRED` method may already have marked the shared transaction as rollback-only when its runtime exception crossed its transactional boundary.

Catching the Java exception does not automatically clear that rollback-only marker.

When the outer method completes, Spring cannot commit the transaction. It rolls back instead.

Depending on the transaction path, the caller may receive an `UnexpectedRollbackException`.

<br>

## 8. What does rollback-only mean?

Rollback-only is a state indicating:

**This transaction must not be committed. It must be rolled back.**

A transaction can become rollback-only even if the Java method that originally encountered the problem catches the exception later.

For example:

1. Outer method starts transaction T1.
2. Inner `REQUIRED` method joins T1.
3. Inner method throws a runtime exception.
4. The exception crosses the inner transactional proxy.
5. Spring marks T1 rollback-only.
6. Outer method catches the exception.
7. Outer method returns normally.
8. Spring tries to complete T1.
9. T1 cannot commit because it is rollback-only.
10. Spring rolls it back; the caller may receive `UnexpectedRollbackException`.

This behavior prevents an application from mistakenly reporting success when the transaction has already been marked for rollback.

### Important distinction

Catching an exception and handling it in Java is not the same thing as making a database transaction safe to commit.

If a database operation fails, the transaction manager may have already decided that the transaction cannot commit.

<br>

## 9. What is `UnexpectedRollbackException`?

It is a Spring exception that can occur when the outer transactional method appears to finish successfully, but the shared transaction was marked rollback-only by an inner operation.

Example:

```java
@Transactional
public void createBooking() {
    try {
        slotService.reserveSlot();
    } catch (RuntimeException exception) {
        // We caught the exception.
    }
}
```

The method returns normally, but the transaction cannot commit.

Spring rolls it back and may throw:

```text
UnexpectedRollbackException
```

The name makes sense: from the outer method's perspective, it looked as if the operation completed normally, but the transaction was unexpectedly rolled back.

**Do not catch an exception and assume the transaction will now commit.**

If the failure means the whole business operation must fail, let the exception propagate.

If the failure is genuinely optional and should not undo the main operation, consider whether that work belongs in a separate transaction or should be handled outside the transaction.

<br>

## 10. Why `REQUIRES_NEW` needs care

`REQUIRES_NEW` is useful, but it has trade-offs.

### It uses another database transaction

The outer transaction is suspended while the inner transaction runs. The inner transaction needs its own database connection while the outer transaction may still be holding one.

With a small connection pool and many concurrent requests, this can contribute to connection-pool exhaustion or threads waiting for connections.

### It can create misleading business data

Imagine:

- Audit transaction commits "BOOKING_CONFIRMED".
- Outer booking transaction later rolls back.

Your database now says a booking was confirmed even though no booking exists.

Choose audit event meanings carefully. Record "attempted" or "requested" if that is what actually happened.

### It does not make external effects transactional

Sending an email, SMS, or calling a payment provider is not rolled back by a database rollback. `REQUIRES_NEW` does not change that.

<br>

## 11. Important: transactional calls must pass through Spring

Remember the proxy behavior from Lesson 2.

Spring's usual proxy-based transaction management applies transaction behavior when a call enters a Spring-managed bean through its proxy.

This is why the examples use two separate beans:

- `BookingService`
- `SlotService` or `AuditService`

Avoid relying on a method calling another `@Transactional` method on the same object:

```java
@Service
public class BookingService {

    @Transactional
    public void createBooking() {
        saveAudit();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAudit() {
        // This annotation may not be applied for this self-invocation.
    }
}
```

The call to `saveAudit()` is an ordinary call on the same object. It does not pass through the Spring proxy, so the `REQUIRES_NEW` behavior is not activated by that call.

A separate Spring bean is the clearer approach.

<br>

## 12. Practical project — experiment with propagation

Let's build a small experiment in your Spring Boot project.

Use your existing Spring Boot, Spring Data JPA, PostgreSQL, and Gradle setup.

Create two simple entities:

```java
@Entity
public class BookingRecord {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String description;

    protected BookingRecord() {
    }

    public BookingRecord(String description) {
        this.description = description;
    }
}
```

```java
@Entity
public class AuditRecord {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String event;

    protected AuditRecord() {
    }

    public AuditRecord(String event) {
        this.event = event;
    }
}
```

Create repositories:

```java
public interface BookingRecordRepository
        extends JpaRepository<BookingRecord, Long> {
}
```

```java
public interface AuditRecordRepository
        extends JpaRepository<AuditRecord, Long> {
}
```

### Step A — Create the audit service

```java
@Service
public class AuditRecordService {

    private final AuditRecordRepository repository;

    public AuditRecordService(AuditRecordRepository repository) {
        this.repository = repository;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(String event) {
        repository.save(new AuditRecord(event));
    }
}
```

### Step B — Create the booking service

```java
@Service
public class TransactionExperimentService {

    private final BookingRecordRepository bookingRepository;
    private final AuditRecordService auditService;

    public TransactionExperimentService(
            BookingRecordRepository bookingRepository,
            AuditRecordService auditService
    ) {
        this.bookingRepository = bookingRepository;
        this.auditService = auditService;
    }

    @Transactional
    public void createBookingAndFail() {
        bookingRepository.save(
                new BookingRecord("Test booking")
        );

        auditService.record("Booking attempt");

        throw new RuntimeException("Simulated booking failure");
    }
}
```

### Step C — Trigger the experiment

You can expose a temporary endpoint:

```java
@RestController
@RequestMapping("/api/transaction-experiments")
public class TransactionExperimentController {

    private final TransactionExperimentService service;

    public TransactionExperimentController(
            TransactionExperimentService service
    ) {
        this.service = service;
    }

    @PostMapping("/requires-new")
    public String requiresNew() {
        service.createBookingAndFail();
        return "Completed";
    }
}
```

Call:

```http
POST /api/transaction-experiments/requires-new
```

The request should fail because the service throws an exception.

Then inspect both tables in PostgreSQL.

Expected result:

- `booking_record`: no row from this failed operation.
- `audit_record`: one row with `Booking attempt`.

The audit transaction committed independently; the booking transaction rolled back.

Clean up the temporary endpoint after the experiment.

<br>

## 13. Practical exercises

Do these experiments one at a time. Predict the result before running each one.

### Exercise 1 — Default `REQUIRED`

1. Change the audit method's propagation from `REQUIRES_NEW` to `REQUIRED`.
2. Run the same experiment.
3. Inspect both tables.

Expected result: both the booking record and audit record roll back because they share the outer transaction.

### Exercise 2 — Catch the inner exception

1. Keep both methods using `REQUIRED`.
2. Make the inner service throw a `RuntimeException`.
3. Catch that exception in the outer service.
4. Let the outer method return normally.
5. Observe whether the transaction commits or rolls back.

Look for `UnexpectedRollbackException` where applicable.

### Exercise 3 — Remove the outer transaction

1. Remove `@Transactional` from the outer method.
2. Keep `REQUIRES_NEW` on the audit method.
3. Run the experiment again.

Observe which method owns a transaction and what remains in the database.

### Exercise 4 — Compare the business meaning

Write down which of these should normally share one transaction:

- Create booking.
- Reserve the selected slot.
- Save a payment-attempt database record.
- Save an independent audit event.

Explain your choices. There is no universal answer for every audit design; the important thing is to make the intended commit and rollback behavior explicit.

<br>

## 14. Common mistakes

1. **Assuming every `@Transactional` method creates a new transaction.**  
   With `REQUIRED`, an inner method normally joins the active transaction.

2. **Using `REQUIRES_NEW` everywhere.**  
   It creates independent commit behavior and consumes additional transactional resources.

3. **Thinking that catching an exception guarantees a commit.**  
   The shared transaction may already be marked rollback-only.

4. **Ignoring `UnexpectedRollbackException`.**  
   It often indicates that an inner operation marked the shared transaction for rollback.

5. **Calling a transactional method through `this`.**  
   Self-invocation normally bypasses Spring's proxy behavior.

6. **Using a separate transaction for work that must succeed or fail with the booking.**  
   Booking creation and slot reservation usually need one atomic transaction.

7. **Assuming a database rollback undoes an email, SMS, or payment-provider call.**  
   A database transaction controls database work, not external systems.

<br>

## 15. Interview questions

**1. What is transaction propagation?**

It defines how a transactional method behaves when another transaction may already be active.

**2. What is the default propagation in Spring?**

`Propagation.REQUIRED`.

**3. What does `REQUIRED` do?**

It joins an existing transaction or starts a new one if none exists.

**4. What does `REQUIRES_NEW` do?**

It suspends an existing transaction and starts an independent transaction for the method.

**5. What happens to a `REQUIRES_NEW` transaction if the outer transaction rolls back?**

If the inner transaction already committed, its changes remain committed.

**6. What does rollback-only mean?**

It means the transaction must roll back instead of committing.

**7. Why can `UnexpectedRollbackException` happen?**

An inner participating transaction marks the shared transaction rollback-only, but the outer method returns normally and Spring discovers it cannot commit.

**8. Does catching a runtime exception always allow a transaction to commit?**

No. The transaction may already have been marked rollback-only.

**9. Why might `REQUIRES_NEW` be risky with a small connection pool?**

The suspended outer transaction may still hold a connection while the inner transaction needs another one.

**10. Why should booking creation and slot reservation usually use `REQUIRED`?**

They are parts of one business operation and should normally commit or roll back together.

<br>

## 16. How this applies to Turf

Consider a customer booking a turf slot.

A reasonable starting point is:

```text
BookingService.createBooking()
    |
    |-- create booking record
    |
    |-- reserve selected slot
    |
    |-- save payment attempt record
    |
    |-- commit transaction
```

These database operations will often share one transaction using the default `REQUIRED` behavior.

If slot reservation fails, the booking should not remain partially created.

An independent audit record may have a different transaction requirement, depending on what the event means and whether it must survive a failed booking.

Keep this distinction clear:

- `REQUIRED`: work belongs to the same business transaction.
- `REQUIRES_NEW`: work must commit or roll back independently.

For payment-provider communication, emails, and SMS, database propagation alone is not enough. Those external workflows need separate reliability design, which we'll study later in the distributed reliability phase.

<br>

**Lesson complete.**
