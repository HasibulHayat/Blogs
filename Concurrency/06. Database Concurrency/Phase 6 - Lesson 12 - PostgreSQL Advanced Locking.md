# Phase 6 — Lesson 12: PostgreSQL Advanced Locking

<br>

## 1. What are we learning?

In the previous lessons, you learned about transactions, isolation levels, optimistic locking, pessimistic locking, constraints, deadlocks, and PostgreSQL MVCC.

Now we will go deeper into PostgreSQL locking.

You have already seen:

```sql
SELECT *
FROM booking
WHERE id = 10
FOR UPDATE;
```

But PostgreSQL provides several useful locking options that help you control what happens when another transaction is already working with a row.

In this lesson, we will focus on:

1. `SELECT ... FOR UPDATE`
2. `FOR NO KEY UPDATE`
3. `FOR SHARE`
4. `FOR KEY SHARE`
5. `NOWAIT`
6. `SKIP LOCKED`
7. Lock waits and lock timeouts
8. Inspecting locks in PostgreSQL
9. Applying these ideas to Turf booking and background processing

The goal is not to memorize every lock mode. The goal is to understand which tool fits which situation.

<br>

## 2. Quick recap: why do we need row locks?

Imagine two customers try to modify the same booking.

Transaction A:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id = 10
FOR UPDATE;
```

Transaction A locks the selected row.

Transaction B:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id = 10
FOR UPDATE;
```

Transaction B normally waits until Transaction A commits or rolls back.

Why?

Because both transactions requested a conflicting row lock.

A row lock helps coordinate operations that need to modify the same row. PostgreSQL uses different row-lock modes for different kinds of operations.

<br>

## 3. `SELECT ... FOR UPDATE`

`FOR UPDATE` is the strongest of the commonly used row-level lock modes.

It is appropriate when a transaction intends to modify the selected rows and wants to prevent other transactions from acquiring conflicting row locks or changing those rows before it finishes.

Example:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 25
FOR UPDATE;

-- Check availability and make the booking changes.

COMMIT;
```

The lock remains until the transaction ends.

### What happens when another transaction requests the same row?

If another transaction tries to acquire a conflicting lock, it waits.

This is useful when a business operation needs to:

1. Read a row.
2. Check its current state.
3. Make a decision based on that state.
4. Update the row safely.

For example, a booking service might lock a slot, check that it is available, and then mark it as booked within one transaction.

**Important:** A row lock protects the selected row. It does not automatically lock every related row or prevent every possible business-rule violation. You still need appropriate constraints and transaction design.

<br>

## 4. `FOR NO KEY UPDATE`

PostgreSQL also supports:

```sql
SELECT *
FROM booking
WHERE id = 10
FOR NO KEY UPDATE;
```

This lock is weaker than `FOR UPDATE`.

It is commonly associated with updates that do not change key values that could affect foreign-key relationships.

For example, changing a booking's description or status may not require the strongest row lock mode.

Why should you know this?

Because PostgreSQL uses different row-lock strengths to allow more concurrency when operations do not conflict in the same way.

You will not usually need to choose this mode manually in everyday Spring Boot code. PostgreSQL may acquire it automatically for certain updates.

For now, remember:

- `FOR UPDATE` is stronger.
- `FOR NO KEY UPDATE` is weaker.
- Both can conflict with other lock requests.
- PostgreSQL uses the lock mode that matches the operation's requirements.

<br>

## 5. `FOR SHARE`

`FOR SHARE` acquires a shared row-level lock.

Example:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 25
FOR SHARE;
```

Multiple transactions can hold compatible share locks on the same row.

However, a transaction that wants to update or delete the row generally needs a conflicting lock and may have to wait.

This can be useful when a transaction needs to protect selected rows from concurrent modification while it performs related work.

Do not confuse this with an ordinary `SELECT`.

An ordinary `SELECT` under MVCC generally does not acquire a row-level lock. `FOR SHARE` explicitly requests one.

<br>

## 6. `FOR KEY SHARE`

PostgreSQL also supports:

```sql
SELECT *
FROM app_user
WHERE id = 10
FOR KEY SHARE;
```

This is a weaker row-level lock than `FOR SHARE`.

It primarily protects a row against deletion or changes to key values that would affect references to that row.

This is relevant to foreign-key relationships.

For example, when a booking references a user, PostgreSQL may need to ensure that the referenced key does not disappear or change in a conflicting way while the foreign-key check is being performed.

Again, you generally do not need to manually use `FOR KEY SHARE` in ordinary application code. It is useful to know that PostgreSQL has different row-lock modes for different kinds of conflicts.

<br>

## 7. Compare the four row-lock modes

Here is a conceptual comparison:

| Lock mode | General purpose |
|---|---|
| `FOR UPDATE` | Strong row lock for operations that may change key values or need the strongest common row lock |
| `FOR NO KEY UPDATE` | Row lock for updates that do not change key values |
| `FOR SHARE` | Shared lock that protects rows from conflicting updates and deletes |
| `FOR KEY SHARE` | Protects key values against changes or deletion that could affect references |

The exact compatibility rules are more detailed than this summary. You do not need to memorize the full compatibility matrix for this lesson.

The practical takeaway is that PostgreSQL has several row-lock modes so it can coordinate transactions without unnecessarily blocking compatible operations.

<br>

## 8. `NOWAIT`: fail instead of waiting

Normally, when a transaction requests a conflicting row lock, it waits.

But sometimes you do not want to wait.

You want the operation to fail immediately if the row is already locked.

PostgreSQL provides `NOWAIT` for this:

```sql
BEGIN;

SELECT *
FROM turf_slot
WHERE id = 25
FOR UPDATE NOWAIT;
```

If another transaction already holds a conflicting lock on the selected row, PostgreSQL immediately returns an error instead of waiting.

### When might this be useful?

Imagine an admin is trying to update a slot.

If another operation is already modifying that slot, you may prefer to return a conflict response rather than keep the request waiting.

`NOWAIT` gives you that behavior at the database level.

### Important transaction behavior

If `NOWAIT` fails with a lock error, PostgreSQL marks the transaction as failed.

You must roll back the transaction before continuing to use that session.

In Spring, allow the failed transactional operation to roll back and translate the failure into an appropriate application response.

<br>

## 9. `SKIP LOCKED`: skip rows that are already locked

`SKIP LOCKED` behaves differently from `NOWAIT`.

- `NOWAIT` fails if a selected row is locked.
- `SKIP LOCKED` skips rows that cannot be locked immediately and continues with other available rows.

Example:

```sql
BEGIN;

SELECT *
FROM background_job
WHERE status = 'PENDING'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 5;

COMMIT;
```

Imagine there are 10 pending jobs.

Worker A locks the first 5 jobs.

Worker B runs the same query with `SKIP LOCKED`.

Instead of waiting for Worker A, Worker B skips those locked rows and can select other unlocked pending jobs.

This makes `SKIP LOCKED` particularly useful for database-backed work queues.

### Why is this useful?

Imagine your Turf application has background jobs:

- Send booking confirmation notifications.
- Generate daily reports.
- Process scheduled reminders.
- Clean up expired reservations.

You may run multiple worker instances.

Each worker can claim a batch of available jobs using a transaction and `FOR UPDATE SKIP LOCKED`.

The workers avoid selecting the same currently locked rows.

### Important warning

`SKIP LOCKED` gives an inconsistent view of the table: locked rows are intentionally omitted.

That is exactly what makes it useful for queue-like workloads.

It is not appropriate for ordinary user-facing queries where you need a complete and accurate view of all matching rows.

Also, `SKIP LOCKED` alone does not implement a complete reliable job queue. You still need a transaction that claims the jobs, changes their state, and commits. You also need failure handling for jobs that are claimed but never completed.

<br>

## 10. Build a simple PostgreSQL worker claim query

Let's imagine a table:

```sql
CREATE TABLE background_job (
    id BIGSERIAL PRIMARY KEY,
    job_type VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert some jobs:

```sql
INSERT INTO background_job (job_type, status)
VALUES
    ('BOOKING_CONFIRMATION', 'PENDING'),
    ('BOOKING_REMINDER', 'PENDING'),
    ('DAILY_REPORT', 'PENDING'),
    ('BOOKING_CONFIRMATION', 'PENDING'),
    ('EXPIRED_BOOKING_CLEANUP', 'PENDING');
```

A worker can claim jobs like this:

```sql
BEGIN;

WITH selected_jobs AS (
    SELECT id
    FROM background_job
    WHERE status = 'PENDING'
    ORDER BY created_at, id
    FOR UPDATE SKIP LOCKED
    LIMIT 2
)
UPDATE background_job
SET status = 'PROCESSING'
WHERE id IN (SELECT id FROM selected_jobs)
RETURNING *;

COMMIT;
```

Let's understand what happens:

1. The CTE selects pending jobs.
2. `FOR UPDATE` locks the selected rows.
3. `SKIP LOCKED` skips rows another worker has already locked.
4. `LIMIT 2` selects at most two jobs.
5. The `UPDATE` changes the selected jobs to `PROCESSING`.
6. `RETURNING *` gives the worker the claimed jobs.
7. The transaction commits, making the claim visible.

This is a useful claim pattern.

The state transition to `PROCESSING` is important. Once the transaction commits, another worker's query filtering for `PENDING` will not select those jobs.

This example is a starting point, not a complete production queue. A production design also needs to recover jobs stuck in `PROCESSING`, record attempt counts, and handle worker crashes.

<br>

## 11. Lock waits and lock timeouts

Sometimes a transaction waits longer than you want.

PostgreSQL provides `lock_timeout` to limit how long a statement waits to acquire a lock.

You can inspect the current value:

```sql
SHOW lock_timeout;
```

You can set it for the current session:

```sql
SET lock_timeout = '2s';
```

Or for a transaction:

```sql
BEGIN;

SET LOCAL lock_timeout = '2s';

SELECT *
FROM turf_slot
WHERE id = 25
FOR UPDATE;

COMMIT;
```

If the statement waits longer than the configured limit, PostgreSQL cancels it with a lock-timeout error.

Remember the distinction:

- A lock wait is not necessarily a deadlock.
- A deadlock is circular waiting.
- A lock timeout is a configured limit on waiting.

A lock timeout can help prevent requests from waiting indefinitely from the application's point of view, but setting it too low can cause unnecessary failures under normal load.

<br>

## 12. Inspect active sessions and lock waits

When debugging a slow or blocked database operation, you need to know which sessions are active and whether they are waiting.

Start with:

```sql
SELECT
    pid,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE datname = current_database();
```

Useful fields:

- `pid`: PostgreSQL process ID for the session.
- `state`: whether the session is active, idle, or in another state.
- `wait_event_type`: broad category of what the session is waiting for.
- `wait_event`: the specific wait event.
- `query`: the query associated with the session.

To inspect lock records:

```sql
SELECT
    pid,
    locktype,
    mode,
    granted,
    relation::regclass AS relation
FROM pg_locks
WHERE pid IS NOT NULL
ORDER BY pid;
```

The `granted` column is especially useful:

- `true`: the lock has been granted.
- `false`: the session is waiting for the lock.

These views are powerful, but interpreting all lock relationships can be complicated. Start by identifying waiting sessions and their queries.

<br>

## 13. Spring Data JPA: requesting a pessimistic lock

You have already seen this pattern in Lesson 8.

A repository method can request a pessimistic write lock:

```java
public interface TurfSlotRepository
        extends JpaRepository<TurfSlot, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT s FROM TurfSlot s WHERE s.id = :id")
    Optional<TurfSlot> findByIdForUpdate(@Param("id") Long id);
}
```

Then use it inside a transaction:

```java
@Service
public class BookingService {

    private final TurfSlotRepository slotRepository;

    public BookingService(TurfSlotRepository slotRepository) {
        this.slotRepository = slotRepository;
    }

    @Transactional
    public void bookSlot(Long slotId) {

        TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
                .orElseThrow();

        if (slot.getStatus() != SlotStatus.AVAILABLE) {
            throw new IllegalStateException("Slot is not available");
        }

        slot.setStatus(SlotStatus.BOOKED);
    }
}
```

The lock is held until the transaction commits or rolls back.

### What about NOWAIT and SKIP LOCKED with JPA?

JPA defines lock modes and lock timeout hints, but provider and database support can vary.

For PostgreSQL-specific options such as `NOWAIT` and `SKIP LOCKED`, native SQL is often the clearest approach when you need exact PostgreSQL behavior.

For example, a native repository query can use:

```sql
SELECT *
FROM turf_slot
WHERE id = :id
FOR UPDATE NOWAIT;
```

For queue claiming, use the `FOR UPDATE SKIP LOCKED` query pattern from earlier in this lesson.

Do not assume that every JPA lock timeout hint maps exactly to PostgreSQL's `NOWAIT` or `lock_timeout`. Verify the SQL and behavior produced by your provider.

<br>

## 14. Practical experiment: NOWAIT

Create a test table:

```sql
CREATE TABLE lock_demo (
    id BIGINT PRIMARY KEY,
    value INTEGER NOT NULL
);

INSERT INTO lock_demo (id, value)
VALUES (1, 100);
```

Open two sessions.

### Session A

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE;
```

Keep the transaction open.

### Session B

```sql
BEGIN;

SELECT *
FROM lock_demo
WHERE id = 1
FOR UPDATE NOWAIT;
```

Session B should fail immediately instead of waiting.

Because the statement failed, roll back Session B:

```sql
ROLLBACK;
```

Now finish Session A:

```sql
COMMIT;
```

Clean up:

```sql
DROP TABLE lock_demo;
```

<br>

## 15. Practical experiment: SKIP LOCKED

Create a queue table:

```sql
CREATE TABLE queue_demo (
    id BIGSERIAL PRIMARY KEY,
    status VARCHAR(30) NOT NULL
);

INSERT INTO queue_demo (status)
VALUES ('PENDING'), ('PENDING'), ('PENDING'), ('PENDING');
```

Open two sessions.

### Session A

```sql
BEGIN;

SELECT *
FROM queue_demo
WHERE status = 'PENDING'
ORDER BY id
FOR UPDATE
LIMIT 2;
```

Keep Session A open. It has locked the first two matching rows.

### Session B

```sql
BEGIN;

SELECT *
FROM queue_demo
WHERE status = 'PENDING'
ORDER BY id
FOR UPDATE SKIP LOCKED
LIMIT 2;
```

Session B should skip the rows locked by Session A and return other available rows.

Finish both transactions:

```sql
COMMIT;
```

Run the commit in each session.

Clean up:

```sql
DROP TABLE queue_demo;
```

<br>

## 16. Practical project: Turf Locking Laboratory

Build a small project to compare the locking options.

### Part A — Basic row locking

Create an endpoint that locks a slot using `PESSIMISTIC_WRITE`.

Run two concurrent requests for the same slot.

Observe that one transaction may wait for the other.

### Part B — NOWAIT behavior

Create a test or native query that requests the same row with `NOWAIT`.

Observe that the second operation fails immediately when the first transaction holds a conflicting lock.

Translate the failure into a suitable application response, such as HTTP `409 Conflict`, if that matches your API contract.

### Part C — SKIP LOCKED worker

Create a simple database-backed job table.

Write a claim query that:

- Selects pending jobs.
- Uses `FOR UPDATE SKIP LOCKED`.
- Changes selected jobs to `PROCESSING`.
- Returns the claimed rows.

Run two worker transactions concurrently and confirm that they claim different rows.

### Part D — Inspect locks

While one transaction is waiting, query `pg_stat_activity` and `pg_locks`.

Identify:

- The waiting session.
- The session holding the lock.
- The query associated with each session.

Use a test database, not production data.

<br>

## 17. Common mistakes

### Mistake 1: Using `FOR UPDATE` for every query

Locks can reduce concurrency. Use them when the business operation actually needs them.

### Mistake 2: Thinking NOWAIT and SKIP LOCKED do the same thing

`NOWAIT` fails when it cannot acquire a conflicting lock immediately. `SKIP LOCKED` skips locked rows and continues.

### Mistake 3: Using SKIP LOCKED for normal customer-facing reads

It intentionally hides locked rows from the result. That is useful for workers, but usually wrong when customers need a complete availability view.

### Mistake 4: Forgetting to commit or roll back

Locks are generally held until the transaction ends. A forgotten open transaction can block other operations.

### Mistake 5: Holding locks while calling external services

A slow payment or notification request can keep locks open much longer than necessary.

### Mistake 6: Assuming JPA lock hints always behave exactly like PostgreSQL SQL

Provider behavior and database support can differ. Verify the generated SQL and test the behavior you rely on.

<br>

## 18. Interview questions

**Q1. What does `SELECT ... FOR UPDATE` do?**

It selects rows and acquires row-level locks that conflict with other operations trying to acquire incompatible locks or modify those rows.

**Q2. What is the difference between an ordinary SELECT and SELECT FOR UPDATE?**

An ordinary MVCC read generally does not acquire a row-level lock. `FOR UPDATE` explicitly requests one.

**Q3. What does NOWAIT do?**

It makes a lock request fail immediately if a conflicting lock prevents it from proceeding.

**Q4. What does SKIP LOCKED do?**

It skips rows that cannot be locked immediately and returns other eligible rows. It is useful for concurrent queue workers.

**Q5. Why is SKIP LOCKED useful for job queues?**

Multiple workers can claim different unlocked jobs without waiting for one another on already-claimed rows.

**Q6. Why is SKIP LOCKED not suitable for every SELECT query?**

Because it intentionally omits locked rows, so the result is not a complete view of matching data.

**Q7. What is lock_timeout?**

A PostgreSQL setting that limits how long a statement waits to acquire a lock.

**Q8. Does a row lock remain after COMMIT?**

No. Transaction-level row locks are released when the transaction ends by commit or rollback.

**Q9. Can Spring Data JPA request pessimistic locks?**

Yes. It supports lock metadata such as `@Lock(LockModeType.PESSIMISTIC_WRITE)`. Exact database behavior should be verified.

<br>

## 19. How this lesson applies to Turf

These PostgreSQL locking features are useful in different parts of your application.

| Turf use case | Possible technique |
|---|---|
| Safely inspect and reserve one slot | `FOR UPDATE` |
| Fail quickly if an admin operation is already holding a lock | `NOWAIT` |
| Multiple workers claiming background jobs | `SKIP LOCKED` |
| Diagnose a request waiting on a row | `pg_stat_activity` and `pg_locks` |
| Avoid excessive waiting | Carefully configured `lock_timeout` |

A few important design rules:

- Keep transactions short.
- Use row locks only when necessary.
- Do not hold database locks during payment-provider calls.
- Use `SKIP LOCKED` for queue-like worker claiming, not ordinary availability queries.
- Combine locking with database constraints so the business rule remains protected.
- Test concurrent behavior against PostgreSQL itself.

The central idea is that PostgreSQL gives you different locking tools for different coordination problems. Good engineering means choosing the narrowest tool that correctly protects the business operation.
