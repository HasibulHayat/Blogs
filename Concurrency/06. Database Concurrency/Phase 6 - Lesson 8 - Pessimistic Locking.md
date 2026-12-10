# Phase 6 — Lesson 8: Pessimistic Locking

<br>

## 1. What are we learning?

In Lesson 7, you learned optimistic locking. It allows transactions to read the same record and checks for conflicts when they try to update it.

Now let's study another important database technique:

**Pessimistic locking.**

Imagine two customers try to book the same turf slot at almost exactly the same time.

You want one transaction to take control of the slot while it checks availability and creates the booking. Another transaction that needs to modify that same row should wait until the first transaction finishes.

Pessimistic locking lets the database coordinate this using row-level locks.

By the end of this lesson, you'll understand:

- What pessimistic locking is.
- How database row locks work.
- What `SELECT ... FOR UPDATE` does.
- How to use `@Lock` in Spring Data JPA.
- Why the transaction must stay open while you use the lock.
- What happens when another transaction tries to lock the same row.
- When pessimistic locking is useful in Turf.
- How to test it with two database sessions.

<br>

## 2. What is pessimistic locking?

Pessimistic locking assumes that conflicts are likely enough that it is useful to coordinate access before making a change.

A transaction acquires a lock on a database row. Other transactions that request a conflicting lock or try to update that row may have to wait until the first transaction ends.

The basic flow is:

1. Start a database transaction.
2. Read the row using a locking query.
3. The database locks the selected row.
4. Check the current state and perform the required database work.
5. Commit or roll back.
6. The database releases the lock.

Unlike optimistic locking, pessimistic locking does not wait until an update to discover that another transaction changed the record. It coordinates access earlier.

<br>

## 3. What is `SELECT ... FOR UPDATE`?

PostgreSQL supports row-level locking with:

```sql
SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE;
```

This query reads the row and acquires a row-level lock that conflicts with other transactions trying to update or lock the same row in incompatible ways.

The lock is held until the transaction ends.

For example:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE;

-- Check availability and perform related database work.

COMMIT;
```

When the transaction commits, PostgreSQL releases the row lock.

If the transaction rolls back, PostgreSQL also releases the lock.

### Important

The `SELECT ... FOR UPDATE` must run inside a transaction if you want the lock to protect the work that follows it.

If the transaction ends immediately after the query, the lock is released. It cannot protect later application code that runs outside that transaction.

<br>

## 4. What happens when two transactions lock the same row?

Let's use two PostgreSQL sessions connected to the same database.

Assume slot `101` is currently `AVAILABLE`.

### Session A

Run:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE;
```

Session A now holds a row lock.

Keep this transaction open.

### Session B

Now run:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE;
```

Session B will wait because Session A holds a conflicting row lock.

Now return to Session A:

```sql
UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

After Session A commits, Session B can continue.

At PostgreSQL's `READ COMMITTED` isolation level, Session B's locking query will lock and return the updated row version after waiting, assuming the row still exists and matches the query condition.

Session B should now see:

```text
BOOKED
```

Session B can then decide that the slot is no longer available and finish:

```sql
COMMIT;
```

### What did we achieve?

Session A and Session B did not both proceed as if they exclusively controlled the same row.

Session B waited for Session A to finish, then observed the committed state.

<br>

## 5. Pessimistic locking with Spring Data JPA

Spring Data JPA allows you to request a lock using the `@Lock` annotation.

Example repository:

```java
public interface TurfSlotRepository
        extends JpaRepository<TurfSlot, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT s
        FROM TurfSlot s
        WHERE s.id = :slotId
    """)
    Optional<TurfSlot> findByIdForUpdate(
            @Param("slotId") Long slotId
    );
}
```

The important annotation is:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
```

It asks JPA to acquire a pessimistic write lock when loading the entity.

With PostgreSQL and Hibernate, this commonly results in SQL using `FOR UPDATE`.

The exact SQL can vary by database and provider.

<br>

## 6. Use the locked repository method inside a transaction

Now create a service:

```java
@Service
public class TurfBookingService {

    private final TurfSlotRepository slotRepository;
    private final BookingRepository bookingRepository;

    public TurfBookingService(
            TurfSlotRepository slotRepository,
            BookingRepository bookingRepository
    ) {
        this.slotRepository = slotRepository;
        this.bookingRepository = bookingRepository;
    }

    @Transactional
    public void bookSlot(Long slotId) {

        TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
                .orElseThrow(() ->
                        new IllegalArgumentException("Slot not found")
                );

        if (slot.getStatus() != SlotStatus.AVAILABLE) {
            throw new IllegalStateException("Slot is unavailable");
        }

        slot.setStatus(SlotStatus.BOOKED);

        bookingRepository.save(new Booking(slotId));
    }
}
```

Let's understand the sequence:

1. Spring starts a transaction.
2. The repository loads the slot with a pessimistic write lock.
3. The database holds the row lock.
4. The service checks whether the slot is available.
5. The service changes the slot status.
6. The booking is saved.
7. The transaction commits.
8. The database releases the lock.

If another transaction tries to lock the same slot, it waits until the first transaction ends.

If the booking insert fails and the transaction rolls back, the slot status change is rolled back too.

**The transaction boundary is essential.** Do not move the locked read into a short transaction that finishes before the availability check and update.

<br>

## 7. Why use `PESSIMISTIC_WRITE`?

JPA defines several pessimistic lock modes. The most useful one to start with is:

```java
LockModeType.PESSIMISTIC_WRITE
```

It requests a lock suitable for protecting a row that the transaction intends to modify.

You may also encounter:

- `PESSIMISTIC_READ`
- `PESSIMISTIC_FORCE_INCREMENT`

For now, focus on `PESSIMISTIC_WRITE`.

The exact database lock behavior depends on the database and the SQL generated by the JPA provider. PostgreSQL's row-lock modes are not a one-to-one naming match for every JPA lock mode.

<br>

## 8. What if the row is already locked?

By default, a transaction may wait for a conflicting row lock to be released.

Sometimes waiting indefinitely is not desirable.

You can use a lock timeout so the operation fails if it cannot acquire the lock within the configured period.

With Spring Data JPA, you can set a query hint:

```java
public interface TurfSlotRepository
        extends JpaRepository<TurfSlot, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(
        @QueryHint(
            name = "jakarta.persistence.lock.timeout",
            value = "3000"
        )
    )
    @Query("""
        SELECT s
        FROM TurfSlot s
        WHERE s.id = :slotId
    """)
    Optional<TurfSlot> findByIdForUpdate(
            @Param("slotId") Long slotId
    );
}
```

The timeout value is expressed in milliseconds by the JPA hint convention.

**Important:** The JPA lock timeout hint is provider- and database-dependent. Do not assume every database interprets or enforces it identically. Verify the generated SQL and behavior with your PostgreSQL and Hibernate versions.

PostgreSQL also has SQL-level options such as:

```sql
SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE NOWAIT;
```

`NOWAIT` tells PostgreSQL to fail immediately if it cannot acquire the required lock, instead of waiting.

You can also use:

```sql
SELECT *
FROM turf_slot
WHERE id = 101
FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` skips rows that cannot be locked immediately. This is particularly useful for database-backed job queues, which we'll discuss in a later lesson.

<br>

## 9. Optimistic vs pessimistic locking

Let's compare the two techniques.

| Feature | Optimistic locking | Pessimistic locking |
|---|---|---|
| Main idea | Detect conflicts when updating | Coordinate access using database locks |
| Typical JPA mechanism | `@Version` | `@Lock(PESSIMISTIC_WRITE)` |
| What happens to a conflicting transaction? | Update fails with a conflict | It may wait, time out, or fail |
| Lock held while reading? | No row lock from version checking alone | Yes, a database lock is acquired |
| Good fit | Conflicts are relatively uncommon | Contention is expected or early coordination is useful |

Neither technique is always better.

Use optimistic locking when it is reasonable to let multiple users work independently and reject a stale update if a conflict occurs.

Use pessimistic locking when the operation needs to coordinate access to a particular row before making its decision.

<br>

## 10. When should Turf use pessimistic locking?

Imagine two customers are trying to reserve the same slot.

A pessimistic locking workflow can be:

1. Lock the slot row.
2. Check whether it is available.
3. Change its status.
4. Create the booking.
5. Commit.

The second request waits for the first transaction to finish. It then checks the current status and rejects the booking if the slot is no longer available.

This can be a useful design when a workflow must inspect a row and then make several related database changes based on its current state.

But remember:

- Keep the transaction short.
- Do not make slow external HTTP calls while holding a row lock.
- Make sure the transaction always commits or rolls back promptly.
- Use database constraints as a final protection for important business rules.

<br>

## 11. Why long transactions are dangerous with pessimistic locks

Suppose your service does this:

```java
@Transactional
public void bookSlot(Long slotId) {

    TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
            .orElseThrow();

    // Call an external payment provider here.
    paymentProvider.chargeCustomer();

    slot.setStatus(SlotStatus.BOOKED);

    bookingRepository.save(new Booking(slotId));
}
```

This is a poor design.

Why?

The database row remains locked while the application waits for the external payment provider.

That call could take several seconds—or much longer if the provider is slow.

During that time, other transactions trying to access the same slot may wait.

This can lead to:

- Increased request latency.
- More blocked database transactions.
- Connection-pool pressure.
- Lock timeouts.
- Deadlocks in more complex workflows.

A better design keeps the database transaction short and handles external payment coordination separately.

We will study payment reliability and distributed workflows in a later phase.

<br>

## 12. Practical PostgreSQL experiment — observe a row lock

Create a test table:

```sql
CREATE TABLE lock_demo (
    id BIGINT PRIMARY KEY,
    status VARCHAR(30) NOT NULL
);

INSERT INTO lock_demo (id, status)
VALUES (1, 'AVAILABLE');
```

Open two separate PostgreSQL sessions.

### Experiment A — Session A acquires the lock

In Session A:

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE;
```

Keep the transaction open.

### Experiment B — Session B tries to acquire the same lock

In Session B:

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE;
```

Session B should wait.

### Experiment C — Release the lock

In Session A:

```sql
UPDATE lock_demo
SET status = 'BOOKED'
WHERE id = 1;

COMMIT;
```

Session B should now continue.

At `READ COMMITTED`, it should see the latest committed row version.

Finish Session B:

```sql
COMMIT;
```

Verify the final value:

```sql
SELECT *
FROM lock_demo
WHERE id = 1;
```

Expected status:

```text
BOOKED
```

Clean up:

```sql
DROP TABLE lock_demo;
```

<br>

## 13. Practical experiment — try `NOWAIT`

Reset the test row if necessary:

```sql
UPDATE lock_demo
SET status = 'AVAILABLE'
WHERE id = 1;
```

In Session A:

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE;
```

Keep Session A open.

In Session B:

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE NOWAIT;
```

Instead of waiting, Session B should immediately receive a lock-not-available error.

After an SQL error, PostgreSQL marks the transaction as aborted. Finish the failed transaction with:

```sql
ROLLBACK;
```

Then release Session A:

```sql
COMMIT;
```

This experiment shows the difference between waiting for a lock and failing immediately when it is unavailable.

<br>

## 14. Practical Spring Boot exercise

Implement a `findByIdForUpdate` repository method using `@Lock(PESSIMISTIC_WRITE)`.

Then implement a transactional service method that:

1. Loads the slot with the lock.
2. Checks whether the slot is available.
3. Marks it as booked.
4. Creates a booking record.
5. Commits the transaction.

Test it with two concurrent requests for the same slot.

Expected behavior:

- One request acquires the lock first.
- The other request waits.
- The first request books the slot and commits.
- The second request continues and sees that the slot is already booked.
- The second request is rejected.

Then test two requests for different slot IDs. They should not need to block each other just because they are booking different rows.

For a reliable integration test, use separate transactions and ensure the test waits for both requests to finish before checking the database.

<br>

## 15. Common mistakes

1. **Using `@Lock` without a transaction.** The lock may be released before the business operation is complete.
2. **Holding locks while calling external services.** This can keep rows locked for too long.
3. **Assuming every query automatically locks rows.** A normal `SELECT` does not acquire the same row lock as `SELECT ... FOR UPDATE`.
4. **Assuming pessimistic locking prevents every possible conflict.** It protects the rows and lock modes involved, not every business rule in the database.
5. **Ignoring lock timeouts.** A request can wait longer than your application can tolerate.
6. **Locking many rows in inconsistent orders.** This can increase the risk of deadlocks.
7. **Using pessimistic locking everywhere.** Excessive locking reduces concurrency and can hurt throughput.
8. **Forgetting database constraints.** Constraints remain important even when application code uses locks.

<br>

## 16. Interview questions

**1. What is pessimistic locking?**

A concurrency-control technique that acquires database locks so conflicting transactions must wait or fail while the lock is held.

**2. What does `SELECT ... FOR UPDATE` do?**

It selects rows and acquires row-level locks that prevent conflicting updates or locking operations until the transaction ends.

**3. How do you use pessimistic locking with Spring Data JPA?**

Use `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a repository query and call it inside a transaction.

**4. When is the lock released?**

Normally when the transaction commits or rolls back.

**5. What happens when another transaction tries to lock the same row?**

It normally waits until the conflicting lock is released, unless a timeout or option such as `NOWAIT` changes that behavior.

**6. What does PostgreSQL `NOWAIT` do?**

It fails immediately if the requested lock cannot be acquired.

**7. What does PostgreSQL `SKIP LOCKED` do?**

It skips rows that are currently locked instead of waiting for them.

**8. Why should a transaction holding a row lock be short?**

Long-held locks block other transactions and can increase latency, connection usage, and deadlock risk.

**9. What is the difference between optimistic and pessimistic locking?**

Optimistic locking detects a conflict at update time using a version check. Pessimistic locking acquires a database lock to coordinate access before the update.

**10. Does pessimistic locking replace database constraints?**

No. Constraints still protect database invariants and guard against invalid data from other code paths.

<br>

## 17. How this applies to Turf

For a Turf booking operation that needs to inspect a slot and then perform several related database changes, pessimistic locking can provide a clear workflow:

```text
Begin transaction
       |
       v
Lock the selected slot row
       |
       v
Check whether it is available
       |
       v
Create booking and update slot
       |
       v
Commit transaction
       |
       v
Release row lock
```

The important engineering decisions are:

- Lock only the rows you need.
- Keep the transaction short.
- Avoid external network calls while holding locks.
- Handle lock timeouts and failures.
- Keep database constraints as a final safety layer.

You now know the two major JPA locking approaches:

- Optimistic locking with `@Version`.
- Pessimistic locking with `@Lock(PESSIMISTIC_WRITE)`.

<br>

**Lesson complete.**
