# Phase 6 — Lesson 14: Build a Concurrency-Safe Turf Booking System

<br>

## 1. Welcome to the final project

This is the final lesson of Phase 6.

Throughout this phase, you learned how PostgreSQL and Spring Boot handle concurrent database operations:

- Transactions and ACID properties.
- Spring `@Transactional`.
- Transaction propagation and rollback rules.
- Isolation levels and read phenomena.
- Lost updates and atomic SQL operations.
- Optimistic and pessimistic locking.
- Database constraints.
- Deadlocks.
- PostgreSQL MVCC.
- Advanced PostgreSQL locking.
- Transaction performance and concurrency testing.

Now you will bring those ideas together by building a small but realistic Turf booking backend.

The goal is not to build the entire Turf product. The goal is to build a booking workflow whose correctness is protected by the database, even when multiple customers attempt to book the same slot concurrently.

By the end, you should have a working project that can:

1. Create turfs and bookable slots.
2. Allow customers to request bookings.
3. Prevent two active bookings for the same slot.
4. Handle simultaneous booking requests safely.
5. Cancel bookings and make slots available again.
6. Demonstrate transaction rollback.
7. Use database constraints and locking correctly.
8. Test concurrency against PostgreSQL.
9. Inspect lock waits and investigate deadlocks.

<br>

## 2. Project scope

Build this project with:

- Java
- Spring Boot
- Spring Data JPA
- Spring Web
- Bean Validation
- PostgreSQL
- Flyway or your existing migration tool
- Gradle
- JUnit 5
- Testcontainers for PostgreSQL integration tests

You already know the basic Spring Boot and database foundations, so the focus here is on transaction correctness and concurrency.

### What is intentionally outside this project?

Do not add these Phase 7 topics yet:

- Redis distributed locks.
- Distributed coordination between services.
- Payment-provider retry and recovery workflows.
- Idempotency-key architecture.
- Message brokers.
- Distributed job processing.
- Sharding or advanced multi-region architecture.

You can simulate a payment result or use a simple local payment stub, but do not let external payment integration distract you from the database concurrency goal.

For this project, assume one PostgreSQL database is the authority for booking state.

<br>

## 3. Define the business rule first

Before writing code, define the most important rule:

**A specific bookable slot must never have more than one active booking.**

For this project, use fixed slots rather than arbitrary time ranges.

For example:

| Slot | Turf | Date | Time | Status |
|---|---|---|---|---|
| 101 | Turf A | 2026-12-20 | 18:00–19:00 | AVAILABLE |
| 102 | Turf A | 2026-12-20 | 19:00–20:00 | AVAILABLE |
| 103 | Turf B | 2026-12-20 | 18:00–19:00 | AVAILABLE |

A customer requests slot 101.

If two customers request slot 101 at the same time:

- One request may successfully reserve it.
- The other must be rejected.
- The database must never contain two active bookings for slot 101.

This invariant must remain true even if requests arrive at different Spring Boot application instances in the future. Java `synchronized` is not the protection for this project.

<br>

## 4. Design the data model

Start with three main tables:

1. `turf`
2. `turf_slot`
3. `booking`

You can add users or reference your existing user table.

### Turf

A turf is a physical sports facility.

Suggested fields:

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `name` | Turf name |
| `hourly_price` | Price for an hour |
| `active` | Whether the turf can receive bookings |
| `created_at` | Creation timestamp |

Important constraints:

- `id` is the primary key.
- `name` is required.
- `hourly_price` is required and cannot be negative.
- `active` is required.

### Turf slot

A slot represents one fixed bookable time interval for a turf.

Suggested fields:

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `turf_id` | Parent turf |
| `slot_date` | Date of the slot |
| `start_time` | Start time |
| `end_time` | End time |
| `status` | `AVAILABLE` or `BOOKED` |

Important constraints:

- `turf_id` references `turf(id)`.
- Required fields are `NOT NULL`.
- `end_time` must be later than `start_time`.
- `(turf_id, slot_date, start_time)` must be unique.

Example:

```sql
CREATE TABLE turf_slot (
    id BIGSERIAL PRIMARY KEY,
    turf_id BIGINT NOT NULL REFERENCES turf(id),
    slot_date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    status VARCHAR(20) NOT NULL,

    CONSTRAINT chk_turf_slot_time
        CHECK (end_time > start_time),

    CONSTRAINT uq_turf_slot_identity
        UNIQUE (turf_id, slot_date, start_time),

    CONSTRAINT chk_turf_slot_status
        CHECK (status IN ('AVAILABLE', 'BOOKED'))
);
```

This is a starting schema. Adapt names and types to your existing project conventions.

### Booking

A booking represents a customer's reservation of one slot.

Suggested fields:

| Column | Purpose |
|---|---|
| `id` | Primary key |
| `slot_id` | Reserved slot |
| `user_id` | Customer |
| `status` | `CONFIRMED` or `CANCELLED` |
| `created_at` | Creation timestamp |
| `cancelled_at` | Cancellation timestamp, nullable |

A useful constraint for this project's simple lifecycle is a partial unique index:

```sql
CREATE UNIQUE INDEX uq_active_booking_per_slot
ON booking (slot_id)
WHERE status = 'CONFIRMED';
```

This allows historical cancelled booking rows to remain while preventing more than one confirmed booking for the same slot.

You should also add:

- A foreign key from `booking.slot_id` to `turf_slot.id`.
- A foreign key from `booking.user_id` to your user table.
- `NOT NULL` for required fields.
- A check constraint for allowed booking statuses.

**Important design note:** The slot's `status` and the booking's `status` represent related information. Your service must update them together in one transaction. The database partial unique index protects the active-booking uniqueness rule, while the slot row is the resource customers see as available or booked. Avoid allowing unrelated code paths to change one without the other.

<br>

## 5. Define the booking lifecycle

Keep the lifecycle deliberately simple.

```text
AVAILABLE SLOT
      |
      | Customer books
      v
BOOKED SLOT + CONFIRMED BOOKING
      |
      | Customer cancels
      v
AVAILABLE SLOT + CANCELLED BOOKING
```

Rules:

1. A customer can book only an available slot.
2. A successful booking creates a confirmed booking.
3. The slot becomes booked in the same transaction.
4. A customer can cancel their own confirmed booking.
5. Cancellation changes the booking to cancelled.
6. Cancellation makes the slot available again.
7. A cancelled booking remains in the database as history.
8. A slot can have only one confirmed booking.

Do not add rescheduling, partial payments, refunds, or complicated expiration workflows yet.

<br>

## 6. Create the API

Build a small REST API.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/turfs` | Create a turf |
| `POST` | `/api/turfs/{turfId}/slots` | Create a slot |
| `GET` | `/api/turfs/{turfId}/slots?date=...` | List slots for a date |
| `POST` | `/api/bookings` | Create a booking |
| `GET` | `/api/bookings/{bookingId}` | Get booking details |
| `POST` | `/api/bookings/{bookingId}/cancel` | Cancel a booking |

Example booking request:

```json
{
  "slotId": 101
}
```

The authenticated user's ID should come from your security context, not from a user ID supplied by the client.

Example successful response:

```json
{
  "bookingId": 501,
  "slotId": 101,
  "status": "CONFIRMED"
}
```

Example conflict response:

```json
{
  "message": "This slot is no longer available."
}
```

Use HTTP `409 Conflict` when a slot has already been reserved.

Use appropriate validation responses for malformed requests and missing resources. Do not expose raw database exception messages to clients.

<br>

## 7. Implement the booking transaction

This is the most important service operation.

The transaction must:

1. Lock the requested slot.
2. Check whether the slot is available.
3. Create a confirmed booking.
4. Change the slot to booked.
5. Commit all database changes together.

A simplified example:

```java
@Service
public class BookingService {

    private final TurfSlotRepository slotRepository;
    private final BookingRepository bookingRepository;

    public BookingService(
            TurfSlotRepository slotRepository,
            BookingRepository bookingRepository) {
        this.slotRepository = slotRepository;
        this.bookingRepository = bookingRepository;
    }

    @Transactional
    public Booking bookSlot(Long slotId, Long userId) {

        TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
                .orElseThrow(() ->
                        new EntityNotFoundException("Slot not found"));

        if (slot.getStatus() != SlotStatus.AVAILABLE) {
            throw new SlotUnavailableException();
        }

        Booking booking = new Booking();
        booking.setSlot(slot);
        booking.setUserId(userId);
        booking.setStatus(BookingStatus.CONFIRMED);

        slot.setStatus(SlotStatus.BOOKED);

        return bookingRepository.save(booking);
    }
}
```

Repository lock method:

```java
public interface TurfSlotRepository
        extends JpaRepository<TurfSlot, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT s FROM TurfSlot s WHERE s.id = :id")
    Optional<TurfSlot> findByIdForUpdate(@Param("id") Long id);
}
```

### Understand the concurrent execution

Suppose Customer A and Customer B request the same slot.

1. A starts a transaction and locks the slot.
2. B starts a transaction and requests the same lock.
3. B waits.
4. A checks availability, creates the booking, changes the slot status, and commits.
5. B acquires the lock after A finishes.
6. B reads the current slot state and sees `BOOKED`.
7. B receives a conflict.

This is the primary locking strategy for this project.

### Why keep the unique index too?

The pessimistic lock coordinates requests that follow this service path.

The database unique index protects the active-booking invariant even if another code path accidentally attempts to create a duplicate confirmed booking.

Use both layers:

- Pessimistic locking for the booking workflow.
- Database uniqueness as the final integrity guarantee.

<br>

## 8. Implement cancellation transactionally

Cancellation must update both the booking and slot consistently.

A simplified service method:

```java
@Transactional
public void cancelBooking(Long bookingId, Long currentUserId) {

    Booking booking = bookingRepository.findById(bookingId)
            .orElseThrow(() ->
                    new EntityNotFoundException("Booking not found"));

    if (!booking.getUserId().equals(currentUserId)) {
        throw new AccessDeniedException("Not your booking");
    }

    if (booking.getStatus() != BookingStatus.CONFIRMED) {
        throw new IllegalStateException("Booking cannot be cancelled");
    }

    TurfSlot slot = slotRepository.findByIdForUpdate(
                    booking.getSlot().getId())
            .orElseThrow();

    booking.setStatus(BookingStatus.CANCELLED);
    booking.setCancelledAt(Instant.now());

    slot.setStatus(SlotStatus.AVAILABLE);
}
```

This is a teaching example. Consider locking order and authorization carefully in your actual implementation.

### A concurrency issue to think about

Booking and cancellation both touch the slot and booking records.

Define a consistent lock order for operations that need multiple rows. For example, decide whether the slot is always locked before the booking row, or vice versa, and follow that convention in every relevant operation.

If different workflows lock the same rows in opposite orders, you can create deadlocks.

For this project, keep the design simple and make the lock order explicit.

<br>

## 9. Add a rollback experiment

You need to prove that a failed transaction does not leave partial booking state.

Create a test-only service operation or test hook that:

1. Locks an available slot.
2. Creates a confirmed booking.
3. Changes the slot to booked.
4. Throws a runtime exception before the transaction commits.

For example:

```java
@Transactional
public void bookSlotAndForceFailure(Long slotId, Long userId) {

    TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
            .orElseThrow();

    Booking booking = new Booking();
    booking.setSlot(slot);
    booking.setUserId(userId);
    booking.setStatus(BookingStatus.CONFIRMED);

    bookingRepository.save(booking);
    slot.setStatus(SlotStatus.BOOKED);

    throw new IllegalStateException("Simulated failure");
}
```

After the request fails, verify from a separate transaction that:

- No confirmed booking was committed.
- The slot is still available.

Do not leave a production endpoint that deliberately throws exceptions. This is only a controlled test.

Remember that JPA may delay SQL until flush or commit. Use `flush()` in the experiment if you want to force SQL execution before the deliberate exception. The transaction must still roll back.

<br>

## 10. Build the most important test: simultaneous booking

This is the core acceptance test of the project.

Prepare:

- One available slot.
- Two different users.
- Two concurrent booking requests.

Use:

- `ExecutorService`
- `CountDownLatch`
- `Future`
- JUnit 5
- A real PostgreSQL database

Test procedure:

1. Create the turf and slot.
2. Create two users.
3. Prepare two requests for the same slot.
4. Make both workers ready.
5. Release both workers at the same time.
6. Wait for both results.
7. Count successful responses.
8. Count conflict responses.
9. Query PostgreSQL to inspect active bookings.

Expected result:

| Assertion | Expected |
|---|---:|
| Successful booking requests | 1 |
| Conflict responses | 1 |
| Confirmed bookings for the slot | 1 |
| Slot status | BOOKED |

Do not assert only the HTTP response codes. Verify the final database state.

### Test a second time

Repeat the test many times.

A race condition may not appear in every run. Repeated execution makes the test more useful.

### Test with more requests

Now send 20 or 50 simultaneous requests for the same slot.

Expected:

- Exactly one successful booking.
- All remaining requests receive conflicts.
- Exactly one confirmed booking exists.

<br>

## 11. Test cancellation and rebooking

A complete booking workflow must allow a cancelled slot to be booked again.

Test this sequence:

1. Customer A books a slot.
2. Verify the booking is confirmed.
3. Customer A cancels the booking.
4. Verify the booking is cancelled.
5. Verify the slot is available.
6. Customer B books the same slot.
7. Verify the new booking is confirmed.
8. Verify the old cancelled booking remains in history.
9. Verify only one confirmed booking exists.

This test validates your partial unique index and lifecycle design.

Also test two concurrent cancellation attempts for the same booking. Only one should perform the state transition successfully; the other should observe that the booking is no longer confirmed.

<br>

## 12. Test the database constraints directly

Your application service is not the only possible writer.

Write repository or SQL integration tests that deliberately try to violate your constraints.

Test at least:

- Duplicate slot identity for the same turf and start time.
- Invalid slot time where end is not after start.
- Negative turf price.
- Booking with a nonexistent user.
- Booking with a nonexistent slot.
- Two confirmed bookings for the same slot.

Expected: PostgreSQL rejects each invalid write.

For the active-booking rule, specifically verify that:

- Two confirmed bookings for one slot are rejected.
- A cancelled historical booking does not prevent a later confirmed booking.

Use PostgreSQL in these tests because the partial unique index and locking behavior are database-specific.

<br>

## 13. Test optimistic locking separately

The main booking workflow uses pessimistic locking, but you should also demonstrate optimistic locking.

Add a `@Version` field to an entity that admins may edit, such as `Turf`.

Example:

```java
@Entity
public class Turf {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private Long version;

    private String name;
}
```

Test scenario:

1. Two independent transactions load the same turf.
2. Transaction A changes the name and commits.
3. Transaction B changes the name using its stale entity.
4. Transaction B attempts to commit.
5. The optimistic-lock conflict is detected.

Verify that the stale update does not silently overwrite the newer change.

This demonstrates a useful distinction:

- Use pessimistic locking for the contested booking slot workflow in this project.
- Use optimistic locking for entities where conflicts are less frequent and stale edits should be detected.

<br>

## 14. Add a deadlock experiment

You learned how deadlocks happen in Lesson 10.

Reproduce one in a test-only table or controlled integration test.

Use two transactions:

- Transaction A locks row 1, then requests row 2.
- Transaction B locks row 2, then requests row 1.

Observe PostgreSQL abort one transaction.

Then change both transactions to acquire locks in the same order.

Run the test again.

Expected:

- The deliberately inconsistent ordering can produce a deadlock.
- The consistent ordering removes that specific deadlock cycle.

Do not make your actual booking service deliberately deadlock. Keep the reproduction isolated to a test.

<br>

## 15. Add a performance test

Once correctness tests pass, measure the booking endpoint.

Use k6, JMeter, or another load-testing tool.

Run two separate scenarios.

### Scenario A — Many customers, different slots

Prepare many available slots and have users request different slots.

This helps measure general application and database throughput without every request competing for one row.

### Scenario B — Many customers, the same slot

Have many users request one available slot.

This creates intentional contention.

Measure:

- Total requests.
- Successful bookings.
- Conflict responses.
- Throughput.
- p50 latency.
- p95 latency.
- p99 latency.
- Error rate.

Expected business result for the same-slot scenario:

- One booking succeeds.
- The rest are rejected as conflicts.
- The database invariant remains true.

Do not confuse expected conflicts with unexpected server errors.

<br>

## 16. Suggested package structure

One possible organization:

```text
src/main/java/com/example/turf/
    turf/
        Turf.java
        TurfRepository.java
        TurfService.java
        TurfController.java

    slot/
        TurfSlot.java
        TurfSlotRepository.java
        TurfSlotService.java
        TurfSlotController.java
        SlotStatus.java

    booking/
        Booking.java
        BookingRepository.java
        BookingService.java
        BookingController.java
        BookingStatus.java
        SlotUnavailableException.java

    common/
        ApiExceptionHandler.java
```

Your existing project may use a different package structure. Keep your conventions if they are already clear.

Suggested migration files:

```text
src/main/resources/db/migration/
    V1__create_turf_table.sql
    V2__create_turf_slot_table.sql
    V3__create_booking_table.sql
    V4__add_active_booking_unique_index.sql
```

Use your actual migration numbering and naming convention.

<br>

## 17. Acceptance criteria

Your project is complete when all of the following are true.

### Core functionality

- [ ] Create a turf.
- [ ] Create fixed bookable slots.
- [ ] List slots for a turf and date.
- [ ] Book an available slot.
- [ ] View a booking.
- [ ] Cancel a booking.
- [ ] Rebook a cancelled slot.

### Data integrity

- [ ] Foreign keys protect relationships.
- [ ] Required fields use `NOT NULL`.
- [ ] Prices cannot be negative.
- [ ] Slot end time must be after start time.
- [ ] Duplicate slot identities are rejected.
- [ ] Only one confirmed booking can exist per slot.
- [ ] Cancelled booking history is preserved.

### Transaction correctness

- [ ] Booking creation is transactional.
- [ ] Slot status and booking state change together.
- [ ] Failed booking operations roll back.
- [ ] Cancellation is transactional.
- [ ] Lock ordering is consistent.

### Concurrency tests

- [ ] Two simultaneous requests cannot book the same slot.
- [ ] Many simultaneous requests still produce only one active booking.
- [ ] Concurrent cancellation attempts are handled safely.
- [ ] Cancellation followed by rebooking works.
- [ ] Tests run against PostgreSQL.

### Database engineering

- [ ] Optimistic locking is demonstrated on an admin-editable entity.
- [ ] Pessimistic locking is used for the booking workflow.
- [ ] A deadlock is reproduced in an isolated experiment.
- [ ] The deadlock is avoided by consistent lock ordering.
- [ ] Lock waits can be inspected using PostgreSQL tools.

### Performance

- [ ] A baseline load test is recorded.
- [ ] Same-slot contention is measured.
- [ ] Different-slot throughput is measured.
- [ ] Latency percentiles are recorded.
- [ ] Connection-pool behavior is observed.

<br>

## 18. Common mistakes to avoid

### Mistake 1: Relying on a Java availability check alone

A check followed by an insert can race. Use database locking and a database constraint.

### Mistake 2: Using `synchronized` as the booking guarantee

Java synchronization only coordinates threads sharing the same lock in one JVM. It does not protect the database across multiple application instances.

### Mistake 3: Updating the booking but not the slot

Both state changes must happen in one transaction.

### Mistake 4: Forgetting cancelled booking history

A simple unique constraint on every booking row may prevent rebooking. Use a lifecycle-aware uniqueness strategy.

### Mistake 5: Calling external payment services while holding a row lock

Keep this project's database transaction short. External payment coordination is a separate reliability problem.

### Mistake 6: Testing only on H2

Use PostgreSQL for concurrency and PostgreSQL-specific constraint tests.

### Mistake 7: Checking only HTTP responses

Always inspect the final database state.

### Mistake 8: Treating every database error as a booking conflict

A unique violation, missing foreign key, deadlock, and connection timeout are different failures. Translate them deliberately.

<br>

## 19. What you should be able to explain after this project

When you finish, you should be able to explain:

1. Why `@Transactional` alone does not prevent every double booking.
2. Why a database constraint is necessary even when the service uses a lock.
3. How `SELECT ... FOR UPDATE` coordinates simultaneous booking requests.
4. Why the second customer waits and then sees the slot as booked.
5. Why booking creation and slot status changes belong in one transaction.
6. How a rollback prevents partial booking state.
7. Why cancelled booking history needs a lifecycle-aware uniqueness rule.
8. How PostgreSQL MVCC affects readers and writers.
9. How inconsistent lock order creates deadlocks.
10. How to test concurrency against a real PostgreSQL database.
11. How connection pools and transaction duration affect performance.
12. How to distinguish an expected booking conflict from an unexpected system failure.

<br>

## 20. Final perspective

You have now completed the core database-concurrency learning path.

The purpose of Phase 6 was not to memorize every PostgreSQL lock mode or every transaction annotation.

It was to learn how to protect important business rules when many requests are executing at the same time.

For Turf, the most important rule is simple:

**A bookable slot must never have two active bookings.**

But enforcing that rule requires several engineering ideas working together:

- A clear data model.
- Database constraints.
- Correct transaction boundaries.
- A suitable locking strategy.
- Consistent lock ordering.
- Rollback behavior.
- Concurrent integration tests.
- Performance measurement.

Once this project works reliably, you will have a strong foundation for the next phase: distributed concurrency and reliability.

That next phase will address problems that appear when your system has multiple application instances, background workers, external payment providers, retries, and operations that must remain safe across failures.
