# Phase 6 — Lesson 5: Dirty Reads, Non-Repeatable Reads, and Phantom Reads

<br>

## 1. What are we learning?

In Lesson 4, you learned the four standard transaction isolation levels and how PostgreSQL implements them.

Now let's understand the problems those isolation levels are designed to prevent.

When multiple transactions run at the same time, one transaction may see data changing because of another transaction. Depending on the isolation level, this can lead to surprising results.

In this lesson, we'll study three important phenomena:

1. Dirty reads
2. Non-repeatable reads
3. Phantom reads

We'll use simple Turf booking examples and two PostgreSQL sessions so you can observe the behavior yourself.

By the end, you should be able to:

- Explain each phenomenon in plain language.
- Recognize the SQL pattern that causes it.
- Understand which isolation levels prevent it.
- Explain PostgreSQL's behavior.
- Reproduce non-repeatable reads and phantom reads with two database sessions.

<br>

## 2. A quick recap: why do these problems exist?

Imagine two customers are interacting with the same turf slot.

- Transaction A reads the slot.
- Transaction B changes the slot.
- Transaction A reads it again.

The two transactions overlap in time.

The database needs rules for what Transaction A can see while Transaction B is working.

Those rules come from the transaction isolation level.

The examples in this lesson use two sessions:

- **Session A** represents one database transaction.
- **Session B** represents another database transaction.

Keep both sessions connected to the same PostgreSQL database.

<br>

## 3. Dirty read

A dirty read happens when one transaction reads data written by another transaction that has not committed yet.

Let's imagine a slot initially has this status:

```text
AVAILABLE
```

### Step-by-step example

Session A:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

-- Do not commit or roll back yet.
```

The update has happened inside Transaction A, but it has not committed.

Now Session B tries to read the same row:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT status
FROM turf_slot
WHERE id = 101;
```

In a database that supports true `READ UNCOMMITTED`, Session B could see:

```text
BOOKED
```

But Session A might then decide the operation failed:

```sql
ROLLBACK;
```

The slot returns to:

```text
AVAILABLE
```

Session B read `BOOKED`, even though that value was never committed. That is a dirty read.

### Why is this dangerous?

Imagine your booking service reads an uncommitted status and tells a customer:

"Your booking is confirmed."

Then the transaction that changed the status rolls back.

The customer was told something based on data that never became permanent database state.

### Does PostgreSQL allow dirty reads?

No.

PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`. Session B will not see Session A's uncommitted update.

It will see the last committed version of the row instead.

### Remember

**Dirty read = reading another transaction's uncommitted change.**

<br>

## 4. Non-repeatable read

A non-repeatable read happens when a transaction reads the same row twice and gets different values because another transaction committed an update in between.

Let's use the same turf slot.

Initial state:

```text
slot 101 = AVAILABLE
```

### Step-by-step example

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT status
FROM turf_slot
WHERE id = 101;
```

Result:

```text
AVAILABLE
```

Keep Session A's transaction open.

Session B:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Now return to Session A:

```sql
SELECT status
FROM turf_slot
WHERE id = 101;
```

Result:

```text
BOOKED
```

Session A read the same row twice, but the value changed between the reads.

That is a non-repeatable read.

### Why does it happen?

Because PostgreSQL's `READ COMMITTED` isolation level takes a new snapshot for each statement.

The first query saw the last committed state at the time of the first query.

The second query saw the newer committed state because Session B had committed before the second query began.

### How can it be prevented?

In PostgreSQL, use `REPEATABLE READ` or `SERIALIZABLE` when the operation requires a stable transaction snapshot.

Repeat the same experiment, but change Session A's first command to:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

Session A should continue seeing the original value, `AVAILABLE`, on its second read.

### Remember

**Non-repeatable read = the same row gives different values when read twice in one transaction.**

<br>

## 5. Phantom read

A phantom read is different from a non-repeatable read.

It happens when a transaction runs the same query twice and gets a different set of rows because another transaction committed an insert or delete that changes which rows match the query.

Let's imagine a turf has several bookings.

Session A wants to count all confirmed bookings for a particular date.

### Step-by-step example

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT COUNT(*)
FROM booking
WHERE booking_date = DATE '2026-12-15'
  AND status = 'CONFIRMED';
```

Suppose the result is:

```text
3
```

Keep Session A open.

Session B creates another confirmed booking:

```sql
BEGIN;

INSERT INTO booking (booking_date, status)
VALUES (DATE '2026-12-15', 'CONFIRMED');

COMMIT;
```

Now Session A repeats its query:

```sql
SELECT COUNT(*)
FROM booking
WHERE booking_date = DATE '2026-12-15'
  AND status = 'CONFIRMED';
```

The result may now be:

```text
4
```

The second query returned an additional matching row that wasn't in the first result set.

That newly appearing row is called a phantom row. The phenomenon is a phantom read.

### Why is this different from a non-repeatable read?

A non-repeatable read focuses on the value of an existing row changing.

A phantom read focuses on the set of rows matching a query changing.

| Phenomenon | What changes? | Example |
|---|---|---|
| Non-repeatable read | Values in an existing row | Slot status changes from `AVAILABLE` to `BOOKED` |
| Phantom read | Which rows match a query | Confirmed booking count changes from 3 to 4 |

### How can it be prevented?

Under the SQL standard, `SERIALIZABLE` prevents phantom reads. The standard's `REPEATABLE READ` level may allow them.

PostgreSQL provides stronger behavior: its `REPEATABLE READ` implementation also prevents phantom reads by keeping a stable transaction snapshot.

Repeat the experiment with Session A using:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

Session A should continue seeing the original count, even after Session B commits its insert.

PostgreSQL's `SERIALIZABLE` also prevents phantom-read phenomena while providing additional serializability guarantees.

### Remember

**Phantom read = repeating a query returns a different set of matching rows.**

<br>

## 6. Compare all three phenomena

| Problem | What happened? | Simple example |
|---|---|---|
| Dirty read | Read uncommitted data | See `BOOKED` before the update commits |
| Non-repeatable read | Same row returns a different value | Read `AVAILABLE`, then later read `BOOKED` |
| Phantom read | Same query returns a different set of rows | Count 3 bookings, then count 4 |

A useful way to remember them:

- Dirty read: another transaction has not committed.
- Non-repeatable read: an existing row changed between reads.
- Phantom read: the rows matching a query changed between executions.

<br>

## 7. Which isolation levels prevent these problems?

First, remember the SQL standard model:

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented |

Now remember PostgreSQL's actual behavior:

| PostgreSQL isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| READ UNCOMMITTED | Prevented | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Prevented |
| SERIALIZABLE | Prevented | Prevented | Prevented |

PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.

PostgreSQL `REPEATABLE READ` uses a stable snapshot and prevents phantom reads. However, it does not prevent every possible concurrency anomaly. `SERIALIZABLE` provides the stronger guarantee that concurrent transactions behave as if they ran in some serial order.

<br>

## 8. Hands-on PostgreSQL lab

Now reproduce the behaviors yourself.

Use a test table so you don't modify real Turf data.

Create the table once:

```sql
CREATE TABLE isolation_lab_slot (
    id BIGINT PRIMARY KEY,
    status VARCHAR(30) NOT NULL
);

INSERT INTO isolation_lab_slot (id, status)
VALUES (101, 'AVAILABLE');
```

Open two query editor tabs or two separate PostgreSQL sessions connected to the same database.

### Lab A — Try a dirty read

Session A:

```sql
BEGIN;

UPDATE isolation_lab_slot
SET status = 'BOOKED'
WHERE id = 101;

-- Keep this transaction open.
```

Session B:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT status
FROM isolation_lab_slot
WHERE id = 101;
```

Expected PostgreSQL result:

```text
AVAILABLE
```

PostgreSQL does not expose Session A's uncommitted update.

Now roll back Session A:

```sql
ROLLBACK;
```

Finish Session B:

```sql
COMMIT;
```

### Lab B — Observe a non-repeatable read

Reset the row if necessary:

```sql
UPDATE isolation_lab_slot
SET status = 'AVAILABLE'
WHERE id = 101;
```

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT status
FROM isolation_lab_slot
WHERE id = 101;
```

Expected: `AVAILABLE`.

Session B:

```sql
BEGIN;

UPDATE isolation_lab_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Session A:

```sql
SELECT status
FROM isolation_lab_slot
WHERE id = 101;
```

Expected: `BOOKED`.

Session A has observed a non-repeatable read.

Finish Session A:

```sql
COMMIT;
```

### Lab C — Prevent the non-repeatable read

Reset the row:

```sql
UPDATE isolation_lab_slot
SET status = 'AVAILABLE'
WHERE id = 101;
```

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT status
FROM isolation_lab_slot
WHERE id = 101;
```

Expected: `AVAILABLE`.

Session B:

```sql
BEGIN;

UPDATE isolation_lab_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Session A:

```sql
SELECT status
FROM isolation_lab_slot
WHERE id = 101;
```

Expected in PostgreSQL: `AVAILABLE`.

Session A still sees its original snapshot.

Finish Session A:

```sql
COMMIT;
```

A new query after the transaction ends can see `BOOKED`.

### Lab D — Observe a phantom read

Create a separate test table:

```sql
CREATE TABLE isolation_lab_booking (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    booking_date DATE NOT NULL,
    status VARCHAR(30) NOT NULL
);

INSERT INTO isolation_lab_booking (booking_date, status)
VALUES
    (DATE '2026-12-15', 'CONFIRMED'),
    (DATE '2026-12-15', 'CONFIRMED'),
    (DATE '2026-12-15', 'CONFIRMED');
```

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT COUNT(*)
FROM isolation_lab_booking
WHERE booking_date = DATE '2026-12-15'
  AND status = 'CONFIRMED';
```

Expected: `3`.

Session B:

```sql
BEGIN;

INSERT INTO isolation_lab_booking (booking_date, status)
VALUES (DATE '2026-12-15', 'CONFIRMED');

COMMIT;
```

Session A repeats the query:

```sql
SELECT COUNT(*)
FROM isolation_lab_booking
WHERE booking_date = DATE '2026-12-15'
  AND status = 'CONFIRMED';
```

Expected: `4`.

That is a phantom read.

Finish Session A:

```sql
COMMIT;
```

### Lab E — Prevent the phantom read in PostgreSQL

Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT COUNT(*)
FROM isolation_lab_booking
WHERE booking_date = DATE '2026-12-15'
  AND status = 'CONFIRMED';
```

Note the count.

Session B inserts another matching row and commits:

```sql
BEGIN;

INSERT INTO isolation_lab_booking (booking_date, status)
VALUES (DATE '2026-12-15', 'CONFIRMED');

COMMIT;
```

Session A repeats the count query.

Expected: it still sees the original count because its transaction snapshot is stable.

Finish Session A:

```sql
COMMIT;
```

Clean up both test tables when you're finished:

```sql
DROP TABLE isolation_lab_slot;
DROP TABLE isolation_lab_booking;
```

<br>

## 9. Important testing details

These experiments are easiest to understand when you use two real database sessions.

Keep these rules in mind:

1. Both sessions must connect to the same PostgreSQL database.
2. Keep Session A's transaction open while you run the statements in Session B.
3. Commit Session B before running Session A's second query.
4. Do not accidentally commit Session A between its first and second reads.
5. Reset the test data between experiments when necessary.
6. Do not run these experiments against production tables.

If you use a GUI database client, make sure each query tab is actually using a separate connection. Some clients can reuse one connection unless configured otherwise.

<br>

## 10. How this relates to a Turf booking system

These phenomena matter because a booking system often makes decisions using data that can change concurrently.

### Dirty read

A booking request must not make a decision based on another transaction's uncommitted change.

PostgreSQL already prevents dirty reads.

### Non-repeatable read

A service may read a slot as available, then later read it as booked because another transaction committed an update.

This can matter when a workflow expects a stable view of a row.

### Phantom read

A report may count confirmed bookings for a date, then get a different count later in the same transaction because another transaction inserted a matching booking.

This matters for operations that depend on a stable set of rows, such as certain reports or capacity calculations.

But remember:

**Preventing these three phenomena does not automatically make your booking workflow safe.**

For example, even with `READ COMMITTED`, you can prevent two requests from successfully claiming the same slot by using a suitable database constraint, an atomic conditional update, or row locking.

We'll study those techniques in the upcoming lessons.

<br>

## 11. Common mistakes

1. **Confusing dirty reads with non-repeatable reads.** A dirty read involves uncommitted data. A non-repeatable read involves a committed change becoming visible between reads.
2. **Confusing non-repeatable reads with phantom reads.** One concerns an existing row's values; the other concerns the set of rows matching a query.
3. **Assuming PostgreSQL allows dirty reads.** It does not, even if you request `READ UNCOMMITTED`.
4. **Assuming PostgreSQL `REPEATABLE READ` allows phantom reads.** PostgreSQL prevents them using its stable transaction snapshot.
5. **Thinking `REPEATABLE READ` prevents every concurrency anomaly.** It does not provide all the guarantees of `SERIALIZABLE`.
6. **Testing with one session only.** You need overlapping transactions to observe these behaviors.
7. **Thinking isolation alone prevents double booking.** Constraints, atomic updates, and locks are also important.

<br>

## 12. Interview questions

**1. What is a dirty read?**

Reading data written by another transaction before that transaction commits.

**2. Does PostgreSQL support dirty reads?**

No. PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.

**3. What is a non-repeatable read?**

A transaction reads the same row twice and sees different values because another transaction committed an update between the reads.

**4. What is a phantom read?**

A transaction repeats a query and gets a different set of matching rows because another transaction committed an insert or delete that affects the result.

**5. What is the difference between a non-repeatable read and a phantom read?**

A non-repeatable read concerns changed values in an existing row. A phantom read concerns rows appearing or disappearing from a query's result set.

**6. Which standard isolation level prevents non-repeatable reads?**

`REPEATABLE READ` and `SERIALIZABLE`.

**7. Which standard isolation level prevents phantom reads?**

`SERIALIZABLE`.

**8. Does PostgreSQL `REPEATABLE READ` prevent phantom reads?**

Yes. PostgreSQL's implementation is stronger than the SQL standard minimum.

**9. Why might a booking report need a stable snapshot?**

So multiple queries in the report can observe a consistent view of the database rather than seeing different committed states.

**10. Do these isolation guarantees alone prevent double booking?**

No. A correct booking workflow also needs suitable database constraints, atomic operations, or locking.

<br>

**Lesson complete.**
