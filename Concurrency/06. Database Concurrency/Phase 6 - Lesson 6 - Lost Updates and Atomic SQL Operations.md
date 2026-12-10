# Phase 6 — Lesson 6: Lost Updates and Atomic SQL Operations

<br>

## 1. What are we learning?

So far, you've learned about transactions, Spring's `@Transactional`, propagation, isolation levels, and common read anomalies.

Now we're going to study one of the most important problems in a booking system:

**Lost updates.**

Imagine two customers are trying to book the same turf slot.

Both requests read the slot as `AVAILABLE`.

Both decide they can book it.

Both then update the row to `BOOKED`.

The final database value may look correct: `BOOKED`.

But both requests may have believed they successfully booked the same slot.

This is a concurrency bug even though the final status looks normal.

In this lesson, you'll learn:

- What a lost update is.
- How a read-modify-write race happens.
- Why Java `synchronized` is not enough for database correctness across multiple application instances.
- How atomic SQL updates work.
- How to use conditional updates to claim a slot safely.
- How to check the number of rows affected by an update.
- How to test concurrent database operations.

<br>

## 2. What is a lost update?

A lost update occurs when two transactions read the same old value, independently calculate a new value, and then overwrite each other's changes.

Let's use a simple counter.

Suppose the database contains:

| id | value |
|---|---:|
| 1 | 10 |

Two transactions want to increment it by one.

### Transaction A

1. Reads `10`.
2. Calculates `10 + 1 = 11`.
3. Plans to write `11`.

### Transaction B

1. Reads `10`.
2. Calculates `10 + 1 = 11`.
3. Plans to write `11`.

Now both write `11`.

The final value is `11`, but two increments were requested. The expected value was `12`.

One increment was lost.

<br>

## 3. How does this happen in application code?

Consider this Spring service:

```java
@Service
public class CounterService {

    private final CounterRepository repository;

    public CounterService(CounterRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void increment(Long id) {
        Counter counter = repository.findById(id)
                .orElseThrow();

        counter.setValue(counter.getValue() + 1);

        repository.save(counter);
    }
}
```

At first glance, this code looks reasonable. It reads the counter, adds one, and saves the updated counter.

But two requests can execute these steps concurrently.

| Time | Request A | Request B |
|---|---|---|
| 1 | Reads value `10` | |
| 2 | | Reads value `10` |
| 3 | Calculates `11` | |
| 4 | | Calculates `11` |
| 5 | Writes `11` | |
| 6 | | Writes `11` |

Final value: `11`.

The code has a read-modify-write race.

Adding `@Transactional` does not automatically prevent this lost update at PostgreSQL's default `READ COMMITTED` isolation level.

<br>

## 4. Why Java `synchronized` is not the full solution

You might think about writing:

```java
@Transactional
public synchronized void increment(Long id) {
    Counter counter = repository.findById(id)
            .orElseThrow();

    counter.setValue(counter.getValue() + 1);

    repository.save(counter);
}
```

This serializes calls to this method on the same Java object instance.

But consider your production environment:

```text
                Load Balancer
                /           \
               /             \
      Spring Boot A       Spring Boot B
               \             /
                \           /
                 PostgreSQL
```

Each Spring Boot application instance has its own Java heap and its own service object.

A `synchronized` method in Application A does not lock the service object in Application B.

Both applications can still access PostgreSQL concurrently.

**Java synchronization protects shared Java objects within one JVM. Database concurrency must be protected at the database level.**

For Turf, the database must remain the source of truth even when you eventually run multiple application instances.

<br>

## 5. The solution: atomic SQL operations

An atomic database operation is performed as one indivisible database statement from the perspective of concurrent transactions.

Instead of reading a value into Java, calculating a new value in Java, and writing it back, ask the database to perform the update directly.

For the counter example:

```sql
UPDATE counter
SET value = value + 1
WHERE id = 1;
```

This is much safer than reading the value into Java and later writing a calculated value.

The database performs the increment as part of the `UPDATE` statement. Concurrent updates to the same row are coordinated by PostgreSQL.

If two transactions execute this statement, both increments can be applied:

```text
10 -> 11 -> 12
```

Final value: `12`.

The important difference is that you are no longer sending a stale value from Java to overwrite the row.

<br>

## 6. Atomic updates with Spring Data JPA

You can write an update query in a Spring Data repository.

Example entity:

```java
@Entity
public class Counter {

    @Id
    private Long id;

    private int value;

    protected Counter() {
    }

    public Counter(Long id, int value) {
        this.id = id;
        this.value = value;
    }

    public int getValue() {
        return value;
    }
}
```

Repository:

```java
public interface CounterRepository
        extends JpaRepository<Counter, Long> {

    @Modifying
    @Query("""
        UPDATE Counter c
        SET c.value = c.value + 1
        WHERE c.id = :id
    """)
    int incrementValue(@Param("id") Long id);
}
```

Service:

```java
@Service
public class CounterService {

    private final CounterRepository repository;

    public CounterService(CounterRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void increment(Long id) {
        int updatedRows = repository.incrementValue(id);

        if (updatedRows == 0) {
            throw new IllegalArgumentException("Counter not found");
        }
    }
}
```

### Understand the repository method

- `@Modifying` tells Spring Data JPA that this query changes data.
- `@Query` defines the JPQL update.
- `c.value = c.value + 1` performs the increment in the database.
- The method returns the number of rows affected.

### Important JPA detail

Bulk JPQL updates operate directly against the database. They do not update already-loaded entity objects in the current persistence context automatically.

If the same `Counter` entity was loaded earlier in the transaction, it may still contain an old in-memory value.

For this reason, be careful when mixing bulk update queries and managed entities. You can use `clearAutomatically = true` on `@Modifying` or explicitly refresh/clear the persistence context when appropriate.

For example:

```java
@Modifying(clearAutomatically = true)
@Query("""
    UPDATE Counter c
    SET c.value = c.value + 1
    WHERE c.id = :id
""")
int incrementValue(@Param("id") Long id);
```

Use this deliberately: clearing the persistence context detaches managed entities.

<br>

## 7. The most important booking technique: conditional updates

Now let's apply atomic updates to Turf.

Suppose a slot table contains:

| id | status |
|---|---|
| 101 | AVAILABLE |

You want to book the slot only if it is still available.

A dangerous approach is:

```java
Slot slot = slotRepository.findById(slotId)
        .orElseThrow();

if (slot.getStatus() == SlotStatus.AVAILABLE) {
    slot.setStatus(SlotStatus.BOOKED);
    slotRepository.save(slot);
}
```

Two requests can both read `AVAILABLE`.

Instead, make the condition part of the update itself:

```sql
UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101
  AND status = 'AVAILABLE';
```

This is a conditional atomic update.

The database checks the condition and performs the update as one statement.

### What happens with two concurrent requests?

Both requests execute the conditional update.

PostgreSQL coordinates concurrent updates to the same row.

- One transaction updates the row.
- The other waits if necessary.
- After the first transaction commits, PostgreSQL rechecks the condition against the updated row.
- Since the status is now `BOOKED`, the second update affects zero rows.

The result:

| Request | Rows updated | Meaning |
|---|---:|---|
| Request A | 1 | Successfully claimed the slot |
| Request B | 0 | Slot was no longer available |

Only one request wins.

**The number of affected rows tells you whether the claim succeeded.**

<br>

## 8. Implement conditional booking in Spring Data JPA

Repository:

```java
public interface TurfSlotRepository
        extends JpaRepository<TurfSlot, Long> {

    @Modifying
    @Query("""
        UPDATE TurfSlot s
        SET s.status = :bookedStatus
        WHERE s.id = :slotId
          AND s.status = :availableStatus
    """)
    int bookIfAvailable(
            @Param("slotId") Long slotId,
            @Param("availableStatus") SlotStatus availableStatus,
            @Param("bookedStatus") SlotStatus bookedStatus
    );
}
```

Service:

```java
@Service
public class TurfBookingService {

    private final TurfSlotRepository slotRepository;

    public TurfBookingService(TurfSlotRepository slotRepository) {
        this.slotRepository = slotRepository;
    }

    @Transactional
    public void bookSlot(Long slotId) {

        int updatedRows = slotRepository.bookIfAvailable(
                slotId,
                SlotStatus.AVAILABLE,
                SlotStatus.BOOKED
        );

        if (updatedRows == 0) {
            throw new IllegalStateException(
                    "Slot is no longer available"
            );
        }
    }
}
```

### Why does this work?

The application does not first read the status and then decide whether to update.

Instead, the database checks the status as part of the update statement.

This removes the unsafe gap between checking and changing the row.

### What does `updatedRows` mean?

- `1`: one row was changed; this request claimed the slot.
- `0`: no row matched the condition; the slot may not exist or may no longer be available.

If you need to distinguish "slot does not exist" from "slot is already booked", you can perform an additional read for the error response. The critical part is that the claim itself is decided by the conditional update, not by that later read.

<br>

## 9. Why the conditional update belongs inside a transaction

A real booking operation usually does more than change a slot status.

For example:

1. Claim the slot.
2. Create the booking record.
3. Create a payment-attempt record.

These database operations should usually succeed or fail together.

```java
@Transactional
public void createBooking(Long slotId) {

    int updatedRows = slotRepository.bookIfAvailable(
            slotId,
            SlotStatus.AVAILABLE,
            SlotStatus.BOOKED
    );

    if (updatedRows == 0) {
        throw new IllegalStateException("Slot unavailable");
    }

    bookingRepository.save(new Booking(slotId));

    paymentAttemptRepository.save(
            new PaymentAttempt(slotId)
    );
}
```

If saving the booking or payment-attempt record fails with an exception that triggers rollback, the slot update is rolled back too.

This gives you an atomic database workflow.

Remember: an external payment provider call is not rolled back by the database transaction. We'll treat external payment reliability separately later.

<br>

## 10. Another example: inventory or booking capacity

Suppose a turf supports a maximum of 20 participants for an event, and the current count is 19.

You want to add one participant only if capacity remains.

Unsafe pattern:

```java
Event event = eventRepository.findById(eventId)
        .orElseThrow();

if (event.getParticipantCount() < event.getCapacity()) {
    event.setParticipantCount(
            event.getParticipantCount() + 1
    );

    eventRepository.save(event);
}
```

Two requests may both read 19 and both decide there is room.

Instead:

```sql
UPDATE event
SET participant_count = participant_count + 1
WHERE id = :eventId
  AND participant_count < capacity;
```

Then check the affected row count.

- `1`: participant successfully added.
- `0`: event does not exist or capacity has been reached.

This is the same principle as claiming an available slot.

<br>

## 11. What atomic updates do not solve

Atomic updates are powerful, but they are not a universal solution.

### Case A: You need to read several pieces of data and make a complex decision

A single conditional update may not express the whole business rule. You may need a transaction and row locks or another concurrency strategy.

### Case B: Multiple rows must be changed consistently

For example, transferring funds between two accounts requires careful transaction design. Updating one row atomically does not automatically make a multi-row operation safe.

### Case C: The database has no constraint for an important business rule

An application-level check can still be bypassed by another code path. Database constraints provide an additional layer of protection.

### Case D: A bulk update leaves JPA entities stale

Remember that JPQL bulk updates do not automatically synchronize already-managed entities in the persistence context.

We'll study constraints and locking in later lessons.

<br>

## 12. Practical project — build a concurrent counter

Let's prove the difference between read-modify-write and an atomic update.

Create a table:

```sql
CREATE TABLE counter (
    id BIGINT PRIMARY KEY,
    value BIGINT NOT NULL
);

INSERT INTO counter (id, value)
VALUES (1, 0);
```

Create a `Counter` entity and repository.

Implement two service methods.

### Method A — read, modify, save

```java
@Transactional
public void incrementUnsafe(Long id) {
    Counter counter = repository.findById(id)
            .orElseThrow();

    counter.setValue(counter.getValue() + 1);

    repository.save(counter);
}
```

### Method B — atomic update

Repository:

```java
@Modifying
@Query("""
    UPDATE Counter c
    SET c.value = c.value + 1
    WHERE c.id = :id
""")
int incrementAtomically(@Param("id") Long id);
```

Service:

```java
@Transactional
public void incrementSafely(Long id) {
    repository.incrementAtomically(id);
}
```

Create separate endpoints or test methods for each approach.

### Test with concurrent requests

Use a concurrency test similar to the one you built in Phase 5:

- Reset the counter to zero.
- Send 1,000 concurrent increment requests.
- Use a fixed thread pool.
- Release the tasks together using a `CountDownLatch`.
- Wait for all requests to finish.
- Read the final value from the database.

Expected result:

| Implementation | Expected result under a race-prone setup |
|---|---:|
| Read-modify-save | May be less than 1,000 |
| Atomic SQL increment | 1,000 |

The unsafe implementation may sometimes produce 1,000 by chance. A passing run does not prove it is safe. Repeat the test and inspect the implementation.

For the atomic version, make sure the final read happens after all requests have completed and their transactions have committed.

<br>

## 13. Practical project — prevent double booking

Now build the more important Turf experiment.

Create two concurrent requests for the same slot ID.

Both should call the conditional update:

```sql
UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = :slotId
  AND status = 'AVAILABLE';
```

Your service must interpret the affected row count:

```java
if (updatedRows == 1) {
    // This request claimed the slot.
} else {
    // This request did not claim the slot.
}
```

Test the following:

1. Reset one slot to `AVAILABLE`.
2. Start two requests at nearly the same time.
3. Send both requests for the same slot.
4. Wait for both responses.
5. Verify exactly one request reports success.
6. Verify the slot is `BOOKED`.

Then repeat with two different slot IDs. Both requests should be able to succeed independently.

This demonstrates why a database-level conditional update is better than synchronizing an entire Java service method.

<br>

## 14. Common mistakes

1. **Assuming `@Transactional` prevents lost updates automatically.** It does not, at PostgreSQL's default `READ COMMITTED` level.
2. **Using `synchronized` as the only booking protection.** It coordinates one JVM, not multiple application instances.
3. **Reading a value into Java, changing it, and saving it without concurrency control.** This creates a read-modify-write race.
4. **Checking availability in Java and updating later.** Another transaction can change the row between those operations.
5. **Ignoring the number of rows updated.** For conditional updates, the affected row count tells you whether the operation succeeded.
6. **Assuming a JPQL bulk update changes already-loaded JPA entities.** It does not automatically synchronize the persistence context.
7. **Forgetting the transaction around a multi-step booking operation.** The slot claim and booking record may otherwise become inconsistent.
8. **Assuming atomic updates replace every lock or constraint.** They solve particular update patterns; more complex workflows need additional protection.

<br>

## 15. Interview questions

**1. What is a lost update?**

It occurs when concurrent transactions read the same old value, calculate updates independently, and one write overwrites the other's change.

**2. Can lost updates happen when using `@Transactional`?**

Yes. `@Transactional` provides a transaction boundary, but it does not automatically prevent every concurrent read-modify-write race.

**3. Why is `synchronized` insufficient for a multi-instance Spring Boot application?**

Each application instance has its own JVM. A Java monitor in one instance does not coordinate with another instance.

**4. What is an atomic SQL update?**

It is a database statement that performs a change directly, such as `SET value = value + 1`, rather than relying on a value read earlier by the application.

**5. How can you claim a slot only if it is available?**

Use a conditional update with `WHERE id = :id AND status = 'AVAILABLE'`, then inspect the number of affected rows.

**6. What does an update count of zero mean?**

No row matched the update conditions. The slot may not exist or may no longer be available.

**7. Why should a booking operation use a transaction?**

To ensure related database changes, such as claiming a slot and creating a booking record, commit or roll back together.

**8. Do JPQL bulk updates synchronize managed entities?**

No. They update the database directly and can leave already-managed entities stale.

**9. Can atomic updates solve every concurrency problem?**

No. Complex multi-row or multi-step operations may require constraints, locks, or other concurrency-control techniques.

**10. Why is checking availability and then updating in separate steps dangerous?**

Another transaction can change the slot after the check but before the update.

<br>

## 16. How this applies to Turf

For Turf, a strong starting point for claiming a slot is:

```sql
UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = :slotId
  AND status = 'AVAILABLE';
```

Then:

- If one row was updated, this request claimed the slot.
- If zero rows were updated, this request did not claim it.
- Create the booking record in the same database transaction.
- Let a rollback undo the slot claim if a later database operation fails.

This pattern is useful because the database—not a Java object in one application instance—decides which request successfully changes the slot.

It is one important building block for preventing double booking. You'll combine it with constraints and locking in the following lessons.

<br>

**Lesson complete.**
