# Phase 6 — Lesson 9: Database Constraints and Concurrency

<br>

## 1. What are we learning?

In this lesson, we will learn why database constraints are essential for protecting your data when multiple requests arrive at the same time.

You already know how to check conditions in Java:

- Check whether a booking slot is available.
- Check whether a user already has a booking.
- Check whether a turf exists.
- Check whether a price is valid.

But there is a problem: **an application-level check does not automatically protect you from concurrent requests.**

Imagine two customers trying to book the same turf slot at almost exactly the same time. Both requests might check the database, both might see that the slot is available, and both might attempt to create a booking.

Today, we will learn how database constraints provide a final line of defense.

By the end, you should understand:

1. What database constraints are and why they matter.
2. Why checking something in Java is not enough.
3. How `UNIQUE`, composite `UNIQUE`, `NOT NULL`, `CHECK`, and foreign-key constraints work.
4. How PostgreSQL handles two concurrent inserts that conflict with a unique constraint.
5. How to handle constraint violations in Spring Boot.
6. How to design constraints for Turf bookings.

<br>

## 2. The problem with checking only in Java

Suppose your application has this service method:

```java
@Transactional
public void bookSlot(Long slotId, Long userId) {

    boolean alreadyBooked = bookingRepository
            .existsBySlotId(slotId);

    if (alreadyBooked) {
        throw new IllegalStateException("Slot is already booked");
    }

    Booking booking = new Booking();
    booking.setSlotId(slotId);
    booking.setUserId(userId);

    bookingRepository.save(booking);
}
```

At first glance, this looks reasonable.

The application checks whether a booking already exists. If one exists, it rejects the request. Otherwise, it creates the booking.

But consider two requests:

- Customer A requests slot 25.
- Customer B requests slot 25.
- Both requests run at nearly the same time.

A possible execution is:

| Time | Request A | Request B |
|---|---|---|
| 1 | Checks slot 25 | |
| 2 | Sees no booking | |
| 3 | | Checks slot 25 |
| 4 | | Sees no booking |
| 5 | Inserts booking | |
| 6 | | Inserts booking |

Both requests passed the Java check.

This is a race condition. The check and the insert are separate database operations. A transaction by itself does not necessarily make that check-and-insert sequence safe at PostgreSQL's default `READ COMMITTED` isolation level.

**Important:** Application checks are still useful. They provide clear validation messages and avoid unnecessary database work. But they should not be the only protection for an important business rule.

<br>

## 3. What is a database constraint?

A database constraint is a rule enforced by the database itself.

For example:

- A user's email address must be unique.
- A booking must reference an existing user.
- A price cannot be negative.
- A required column cannot be null.
- A particular slot cannot have two active bookings, depending on the data model.

The important difference is that the database checks the rule when data is written.

It does not matter whether the write came from:

- Your Spring Boot application.
- Another application instance.
- A scheduled job.
- A database client.
- A background worker.

If the constraint is violated, PostgreSQL rejects the write.

This makes constraints an important part of data integrity.

<br>

## 4. UNIQUE constraint

A `UNIQUE` constraint prevents duplicate values in a column or combination of columns.

For example, a user should not be able to register two accounts with the same email address.

```sql
CREATE TABLE app_user (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

The first insert succeeds:

```sql
INSERT INTO app_user (email)
VALUES ('alex@example.com');
```

A second insert with the same email fails:

```sql
INSERT INTO app_user (email)
VALUES ('alex@example.com');
```

PostgreSQL rejects the second insert because it would violate the unique constraint.

### Why is this concurrency-safe?

Suppose two transactions try to insert the same email at the same time.

PostgreSQL's unique-index and constraint machinery coordinates the conflicting writes. One transaction can succeed; the other cannot also commit a duplicate value. Depending on timing, the second operation may wait for the first transaction to finish before PostgreSQL determines whether the conflicting row is committed.

You do not need to implement this coordination with Java `synchronized`.

The database enforces the rule across concurrent transactions and across multiple application instances.

<br>

## 5. Composite UNIQUE constraints

Sometimes a value is allowed to repeat on its own, but a combination of values must be unique.

Imagine your Turf application has a table of bookings.

A user can book many slots. A slot can be booked by only one customer.

The rule is not:

- `user_id` must be unique.
- `slot_id` must be unique across every possible historical record, regardless of booking status.

The correct constraint depends on how your schema represents availability and booking history.

### Example A: One row represents a bookable slot

Suppose each row in `turf_slot` represents one specific bookable slot. You could store the booking's slot reference and enforce that only one booking row can refer to that slot:

```sql
CREATE TABLE booking (
    id BIGSERIAL PRIMARY KEY,
    slot_id BIGINT NOT NULL UNIQUE,
    user_id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `UNIQUE` constraint on `slot_id` prevents two booking rows from referencing the same slot.

### Example B: One combination identifies a schedule slot

Suppose you store schedule entries using `turf_id`, `slot_date`, and `start_time`.

You can make that combination unique:

```sql
CREATE TABLE turf_schedule_slot (
    id BIGSERIAL PRIMARY KEY,
    turf_id BIGINT NOT NULL,
    slot_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,

    CONSTRAINT uq_turf_schedule_time
        UNIQUE (turf_id, slot_date, start_time)
);
```

This prevents two rows from representing the same turf, date, and start time.

A composite unique constraint is written as:

```sql
UNIQUE (column_a, column_b)
```

The combination must be unique. The individual columns do not have to be unique by themselves.

### A design detail to think about

If your system keeps cancelled bookings as history, a simple `UNIQUE(slot_id)` on the booking-history table would prevent that slot from ever being booked again—even after cancellation.

That may not be what you want.

A common design is to keep the current reservation state on a slot/reservation record, or use a partial unique index for only the rows that represent active reservations. The right solution depends on your schema and booking lifecycle.

For example, if your booking table has a `status` column and only `PENDING` and `CONFIRMED` rows should reserve a slot, PostgreSQL can enforce uniqueness for those rows:

```sql
CREATE UNIQUE INDEX uq_active_booking_slot
ON booking (slot_id)
WHERE status IN ('PENDING', 'CONFIRMED');
```

This is a **partial unique index**. It applies the uniqueness rule only to rows matching the `WHERE` condition.

Do not copy this exact design blindly. Make sure the statuses and lifecycle match your actual business rules.

<br>

## 6. NOT NULL constraint

`NOT NULL` prevents a column from containing SQL `NULL`.

For example:

```sql
CREATE TABLE booking (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    slot_id BIGINT NOT NULL
);
```

A booking without a user or slot is not valid, so the database should reject it.

Why not rely only on Java validation?

Because data can be written through more than one path. A database constraint protects the stored data regardless of which application path attempted the write.

Use application validation too, so the user receives a helpful error. The database constraint is the final guarantee.

<br>

## 7. CHECK constraint

A `CHECK` constraint enforces a condition on values in a row.

For example, a turf's hourly price must not be negative:

```sql
CREATE TABLE turf (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    hourly_price NUMERIC(10, 2) NOT NULL,

    CONSTRAINT chk_turf_hourly_price
        CHECK (hourly_price >= 0)
);
```

Another example: an end time must be later than a start time.

```sql
CREATE TABLE turf_schedule_slot (
    id BIGSERIAL PRIMARY KEY,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,

    CONSTRAINT chk_slot_time_order
        CHECK (end_time > start_time)
);
```

A `CHECK` constraint is useful for rules that can be evaluated using values in the same row.

It is not a general solution for rules that require checking other rows. For those rules, consider unique constraints, foreign keys, exclusion constraints, or a carefully designed transactional operation.

<br>

## 8. FOREIGN KEY constraint

A foreign key ensures that a referenced row exists.

For example, a booking must reference an existing user and an existing slot:

```sql
CREATE TABLE booking (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    slot_id BIGINT NOT NULL,

    CONSTRAINT fk_booking_user
        FOREIGN KEY (user_id)
        REFERENCES app_user(id),

    CONSTRAINT fk_booking_slot
        FOREIGN KEY (slot_id)
        REFERENCES turf_schedule_slot(id)
);
```

If someone tries to insert a booking with a `user_id` that does not exist, PostgreSQL rejects it.

A foreign key also protects referenced data from being deleted or changed in ways that would leave invalid references, according to the configured referential action.

For example, the default behavior generally prevents deleting a referenced parent row while dependent rows still exist. You can choose actions such as `ON DELETE CASCADE` or `ON DELETE SET NULL`, but choose them carefully because they change what happens to related records.

<br>

## 9. Constraints and concurrent requests: a PostgreSQL experiment

Let's reproduce the important case: two transactions attempt to create the same unique value.

First, create a small experiment table:

```sql
CREATE TABLE unique_demo (
    id BIGSERIAL PRIMARY KEY,
    slot_id BIGINT NOT NULL UNIQUE
);
```

Open two SQL sessions: Session A and Session B.

### Session A

```sql
BEGIN;

INSERT INTO unique_demo (slot_id)
VALUES (100);
```

Do not commit yet.

### Session B

While Session A is still open, run:

```sql
BEGIN;

INSERT INTO unique_demo (slot_id)
VALUES (100);
```

Session B may wait. PostgreSQL needs to determine the outcome of the conflicting uncommitted write.

Now return to Session A:

```sql
COMMIT;
```

Session B will then receive a unique-constraint violation because the row with `slot_id = 100` has committed.

If Session A had rolled back instead, Session B could proceed with its insert.

This experiment demonstrates an important point:

**The database constraint protects the rule even when two transactions try to violate it concurrently.**

Clean up after the experiment:

```sql
ROLLBACK;
DROP TABLE unique_demo;
```

If Session B received an error, its transaction is in an aborted state. Run `ROLLBACK` in Session B before issuing further commands in that transaction.

<br>

## 10. Handling constraint violations in Spring Boot

A database constraint violation is not an ordinary validation result. It is an integrity failure reported by the persistence/database layer.

With Spring Data JPA, a constraint violation may surface as a Spring `DataIntegrityViolationException` or a more specific translated exception. The exact exception can depend on where the failure occurs and the persistence provider.

For example:

```java
@Service
public class BookingService {

    private final BookingRepository bookingRepository;

    public BookingService(BookingRepository bookingRepository) {
        this.bookingRepository = bookingRepository;
    }

    @Transactional
    public void createBooking(Long slotId, Long userId) {
        Booking booking = new Booking();
        booking.setSlotId(slotId);
        booking.setUserId(userId);

        bookingRepository.saveAndFlush(booking);
    }
}
```

Why use `saveAndFlush()` in this demonstration?

`save()` does not necessarily send the SQL insert to PostgreSQL immediately. The insert may happen later, during flush or transaction commit.

`saveAndFlush()` asks JPA to flush pending changes so the database constraint is checked at that point. The transaction can still fail later for other reasons.

In a real application, you can catch the translated integrity exception at an appropriate boundary and return a useful response.

For example, a global exception handler might map a known booking conflict to HTTP `409 Conflict`.

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<String> handleIntegrityViolation(
            DataIntegrityViolationException exception) {

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body("The requested operation conflicts with existing data.");
    }
}
```

This is a simplified example. In a production application, do not assume every integrity violation means “slot already booked.” A violation could come from a different unique constraint, a foreign key, or a check constraint.

A more precise handler should identify the known constraint or translate the specific database failure into a domain-level exception. Do not expose raw SQL messages or database internals to the client.

Also remember: after a database statement fails inside a transaction, PostgreSQL marks that transaction as aborted. You cannot simply catch the exception and continue issuing SQL in the same transaction as if nothing happened. Let the transaction roll back, or use a deliberately designed transaction boundary.

<br>

## 11. Application validation and database constraints work together

You should not remove Java validation just because you have database constraints.

They serve different purposes.

| Application validation | Database constraint |
|---|---|
| Gives helpful feedback | Protects stored data |
| Can reject a request before writing | Checks the actual database write |
| Can express complex business rules | Enforces supported data-integrity rules |
| Can be bypassed by another write path | Applies to writes that reach the database |
| A pre-check can race with another request | Coordinates conflicting writes |

For example, your application can check whether a slot appears available and return a friendly message.

But the database must still enforce the rule that prevents two active reservations for that slot.

The safe approach is to use both.

<br>

## 12. What about arbitrary booking time ranges?

So far, we have mostly discussed fixed slots.

But imagine customers can book arbitrary intervals:

- Customer A: 6:00 PM–7:30 PM
- Customer B: 7:00 PM–8:00 PM

These bookings overlap even though their start times are different.

A simple unique constraint on `(turf_id, booking_date, start_time)` cannot prevent every overlap.

PostgreSQL has an advanced feature called an **exclusion constraint**, which can enforce rules such as “time ranges for the same turf must not overlap.”

This often uses range types and GiST indexes. It is a useful option when your booking model stores arbitrary time intervals rather than predefined slots.

We will not implement it in this lesson. The important lesson is to choose a database rule that actually matches the business rule. A constraint that checks only equal start times does not protect against overlapping intervals.

<br>

## 13. Practical project: protect Turf data with constraints

Create a small schema or adapt an existing one in your Turf project.

Your goal is to make invalid data impossible to store.

### Part A — User constraints

Create a user table with:

- A primary key.
- A required email.
- A unique email.

Try inserting the same email twice.

### Part B — Turf constraints

Create a turf table with:

- A required name.
- A required hourly price.
- A check that the hourly price is not negative.

Try inserting a negative price.

### Part C — Slot constraints

Create a schedule-slot table with:

- A foreign key to a turf.
- A required date.
- A required start time and end time.
- A check that the end time is later than the start time.
- A unique constraint matching your chosen slot identity.

Try inserting a duplicate slot for the same turf and time.

### Part D — Booking constraints

Create a booking table with:

- A foreign key to the user.
- A foreign key to the schedule slot.
- Required values for both references.
- A uniqueness strategy that prevents two active bookings for the same slot.

If you preserve cancelled bookings, think carefully about whether a simple unique constraint is sufficient or whether a partial unique index better represents your rule.

### Part E — Concurrent test

Write a Spring Boot integration test that sends two concurrent booking requests for the same slot.

Your expected outcome:

- One request successfully creates the booking.
- The other request receives a conflict response.
- The database contains no duplicate active booking for that slot.

Do not make the test pass by adding `synchronized` to the service. The database constraint should protect the data even if requests reach different application instances.

<br>

## 14. Common mistakes

### Mistake 1: Only checking with `existsBy...()`

A check followed by an insert can race with another transaction.

Use a database constraint or an atomic database operation to enforce the rule.

### Mistake 2: Assuming `@Transactional` prevents every duplicate

A transaction groups database operations. It does not automatically make every read-then-write business rule safe.

### Mistake 3: Assuming `save()` immediately checks constraints

JPA may delay SQL until flush or commit. Use `flush()` in tests when you need to observe a constraint failure at a particular point.

### Mistake 4: Treating every integrity violation as the same error

A duplicate slot, missing foreign key, and negative price are different problems. Translate them into appropriate application errors.

### Mistake 5: Forgetting cancelled bookings

A unique constraint on all booking-history rows may prevent a slot from being booked again after cancellation. Design the constraint around the actual lifecycle.

### Mistake 6: Using a unique start time to prevent all overlaps

Equal start times are not the same as overlapping time ranges. Use a model and constraint that represent the real scheduling rule.

<br>

## 15. Interview questions

**Q1. Why are application-level checks not enough to prevent duplicate bookings?**

Because two concurrent transactions can both pass the check before either inserts. The database needs to enforce the invariant with a constraint or another atomic database operation.

**Q2. What does a UNIQUE constraint do?**

It prevents duplicate values in a column or combination of columns.

**Q3. What is a composite unique constraint?**

It enforces uniqueness across multiple columns as a group. For example, `(turf_id, slot_date, start_time)`.

**Q4. Are database constraints useful when using Spring Boot and JPA?**

Yes. JPA does not replace database integrity rules. Constraints protect data regardless of which application path performs the write.

**Q5. Does `@Transactional` guarantee that two requests cannot book the same slot?**

No. A transaction alone does not guarantee that a read-then-insert sequence is safe under the default isolation level. Use a suitable constraint or atomic locking/update strategy.

**Q6. When does JPA send SQL to the database?**

It may send SQL during a flush or at transaction commit. Calling `save()` does not guarantee that the insert has already executed.

**Q7. What is a partial unique index?**

It is a unique index that applies only to rows matching a condition. It can be useful when uniqueness should apply only to active bookings.

**Q8. What is the difference between a UNIQUE constraint and a CHECK constraint?**

A unique constraint prevents duplicate key values. A check constraint validates a condition on row values.

**Q9. Can a unique constraint prevent overlapping time ranges when start times differ?**

No. A simple unique constraint on start time cannot detect every interval overlap. PostgreSQL exclusion constraints can enforce range-overlap rules.

<br>

## 16. How this lesson applies to Turf

Database constraints are not optional decoration. They are part of the booking system's correctness.

For Turf, think of the database as the final authority for rules such as:

- A booking must belong to an existing user.
- A booking must reference a real slot.
- A slot must have valid start and end times.
- Prices must not be negative.
- A slot must not have more than one active reservation.
- A turf schedule must not contain duplicate slot identities.

Your Java code should validate requests and provide good messages. Your database should enforce the invariants that must never be broken—even when requests arrive concurrently.

The next lessons will build on this foundation by examining deadlocks and how PostgreSQL locks interact with concurrent transactions.
