# Phase 6 — Lesson 11: PostgreSQL MVCC

<br>

## 1. What are we learning?

So far, you have learned about transactions, isolation levels, row locks, optimistic locking, pessimistic locking, constraints, and deadlocks.

Now we are going to look inside PostgreSQL and understand one of the most important ideas behind its concurrency model: **MVCC**.

MVCC stands for **Multi-Version Concurrency Control**.

The basic idea is that PostgreSQL can keep multiple versions of a row so that transactions can read a version that is appropriate for their snapshot, while other transactions may be changing the row.

This helps PostgreSQL support many readers and writers at the same time without making every ordinary read wait for every write.

By the end of this lesson, you should understand:

1. What MVCC means.
2. Why PostgreSQL keeps row versions.
3. How snapshots affect what a transaction can see.
4. How MVCC relates to `READ COMMITTED` and `REPEATABLE READ`.
5. Why an `UPDATE` creates a new row version.
6. What dead tuples and vacuuming are.
7. How MVCC relates to locking and your Turf booking system.

<br>

## 2. The problem MVCC helps solve

Imagine two customers using your Turf application.

- Customer A opens the booking history page.
- Customer B changes a booking.
- At the same time, Customer A is reading the booking data.

How should the database handle this?

One possible design would make every reader wait until every writer finishes. That could make a busy application feel slow.

Another possible design would let readers see partially completed changes. That would be unsafe.

PostgreSQL uses MVCC to provide a different approach: readers generally work from a consistent view of the data, while writers can create new row versions.

This means a normal `SELECT` does not usually need to wait for another transaction's row update.

There are important exceptions and details, especially when a query explicitly requests locks, but this is the central idea.

<br>

## 3. What does Multi-Version Concurrency Control mean?

Let's break down the name.

- **Multi-Version:** A row can have more than one physical version over time.
- **Concurrency:** Multiple transactions can operate at the same time.
- **Control:** PostgreSQL determines which version is visible to each transaction.

Imagine a booking row:

| Version | Status |
|---|---|
| Version 1 | PENDING |
| Version 2 | CONFIRMED |
| Version 3 | CANCELLED |

These are conceptual versions of the same logical row.

If one transaction started reading before another transaction committed an update, the first transaction may continue to see the older version, depending on its isolation level and snapshot.

A transaction that starts later may see the newer committed version.

PostgreSQL uses internal transaction information to determine which row versions are visible.

You do not normally manage these versions yourself. PostgreSQL manages them.

<br>

## 4. A simple example: two transactions

Suppose a booking row has this value:

```text
booking_id = 50
status = PENDING
```

Transaction A reads the booking:

```sql
BEGIN;

SELECT status
FROM booking
WHERE id = 50;
```

It sees:

```text
PENDING
```

Now Transaction B updates the row:

```sql
BEGIN;

UPDATE booking
SET status = 'CONFIRMED'
WHERE id = 50;

COMMIT;
```

What does Transaction A see if it runs the query again?

The answer depends on its isolation level.

### Under READ COMMITTED

PostgreSQL takes a new snapshot for each statement.

So Transaction A's next query:

```sql
SELECT status
FROM booking
WHERE id = 50;
```

can see the newly committed value:

```text
CONFIRMED
```

### Under REPEATABLE READ

PostgreSQL uses a stable transaction snapshot.

Transaction A continues to see the version that was visible when its transaction snapshot was established:

```text
PENDING
```

This is a simplified demonstration of MVCC and snapshots.

If Transaction A tries to update a row that another transaction has changed since A's snapshot, PostgreSQL's behavior is more involved. Under `REPEATABLE READ`, the transaction may fail with a serialization error rather than silently overwrite the concurrent change.

<br>

## 5. PostgreSQL row versions: what happens during UPDATE?

Consider this statement:

```sql
UPDATE booking
SET status = 'CONFIRMED'
WHERE id = 50;
```

Conceptually, you might imagine PostgreSQL changing the existing row in place.

But MVCC works by creating a new row version and managing the visibility of the old and new versions.

A simplified picture:

<box>
  <box border radius="lg" padding={3} gap={1}>
    **Before UPDATE**

    <row align="center" justify="between">
      <text color="secondary" size="sm">Row version</text>
      <badge color="warning">PENDING</badge>
    </row>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" color="secondary" size="lg"/>
    <text color="secondary" size="xs">UPDATE status = 'CONFIRMED'</text>
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box border radius="lg" padding={3} gap={2}>
    **After UPDATE (conceptually)**

    <row align="center" justify="between">
      Old row version
      <badge color="secondary">PENDING</badge>
    </row>
    <text color="secondary" size="xs">No longer visible to new snapshots after commit, but may still be needed by older snapshots.</text>
    <divider color="subtle"/>
    <row align="center" justify="between">
      New row version
      <badge color="success">CONFIRMED</badge>
    </row>
    <text color="secondary" size="xs">Visible to snapshots that can see the updating transaction's commit.</text>
  </box>
</box>

This is a conceptual illustration, not a literal representation of every internal PostgreSQL storage detail.

The old version may still be needed by transactions that began earlier. PostgreSQL cannot remove it until it is safe to do so.

<br>

## 6. What does a snapshot mean?

A snapshot is PostgreSQL's view of which transactions and row versions are visible to a query or transaction.

You can think of it as a visibility boundary.

For example:

- Transaction A starts and obtains a snapshot.
- Transaction B updates a booking and commits.
- Transaction A runs another query.

Under `READ COMMITTED`, the second query gets a new snapshot and can see B's committed update.

Under `REPEATABLE READ`, A keeps its transaction snapshot and continues to see the earlier version.

This is why the same SQL query can return different results at different times under `READ COMMITTED`, but remain stable within a `REPEATABLE READ` transaction.

### Important PostgreSQL detail

For `READ COMMITTED`, the snapshot is generally taken at the beginning of each statement.

For `REPEATABLE READ`, the transaction uses a stable snapshot established by its first relevant statement.

The exact visibility rules involve transaction IDs and commit status internally. For this lesson, focus on the practical behavior.

<br>

## 7. MVCC does not mean there are no locks

This is a very important point.

You might hear that PostgreSQL uses MVCC and conclude:

"Then PostgreSQL does not need locks."

That is incorrect.

PostgreSQL still uses locks for operations such as:

- Updating rows.
- Deleting rows.
- Explicit `SELECT ... FOR UPDATE`.
- Coordinating schema changes.
- Protecting constraints and other database structures.

MVCC mainly helps ordinary readers avoid blocking on writers.

For example, a normal query:

```sql
SELECT *
FROM booking
WHERE id = 50;
```

usually does not wait just because another transaction is updating that row.

But this query:

```sql
SELECT *
FROM booking
WHERE id = 50
FOR UPDATE;
```

requests a row lock and may wait for a conflicting transaction.

MVCC and locking work together. They are not competing alternatives.

<br>

## 8. MVCC and the isolation levels you learned earlier

Let's connect this lesson to Lesson 4.

| Isolation level | PostgreSQL snapshot behavior | Practical effect |
|---|---|---|
| READ COMMITTED | New snapshot for each statement | A later query can see newly committed changes |
| REPEATABLE READ | Stable transaction snapshot | Repeated reads see a consistent snapshot |
| SERIALIZABLE | Stable snapshot plus serializability checks | PostgreSQL may abort a transaction that would create a serialization anomaly |

PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.

Remember:

- MVCC provides row-version visibility.
- Isolation levels determine how snapshots are used and what concurrent behavior is allowed.
- Locks coordinate conflicting writes and explicit locking operations.

These concepts work together to provide transaction correctness.

<br>

## 9. What are dead tuples?

If an update creates a new row version, what happens to the old version?

The old version cannot always be removed immediately because an older transaction may still need to see it.

Once no active transaction can possibly need that old version, PostgreSQL can mark it as reclaimable.

An obsolete row version is commonly called a **dead tuple**.

Dead tuples are a normal part of PostgreSQL's MVCC operation.

For example:

1. A booking row is inserted.
2. Its status is updated.
3. It is updated again.
4. Older row versions become obsolete.
5. PostgreSQL eventually reclaims space for reuse.

This is why MVCC databases need cleanup.

<br>

## 10. What is VACUUM?

PostgreSQL uses `VACUUM` to clean up dead tuples that are no longer needed by active transactions.

For example:

```sql
VACUUM booking;
```

`VACUUM` helps make space occupied by dead tuples reusable and maintains information PostgreSQL needs for efficient operation.

PostgreSQL normally runs autovacuum in the background. You generally should not need to manually vacuum tables as part of every application operation.

### VACUUM FULL

There is also:

```sql
VACUUM FULL booking;
```

This is different from ordinary `VACUUM`.

`VACUUM FULL` rewrites the table and can return unused space to the operating system, but it requires a strong table lock and can disrupt access.

Do not use it casually in production.

For now, remember:

- Updates and deletes can leave obsolete row versions.
- Those versions may remain while old transactions still need them.
- VACUUM cleans up versions that are no longer visible to any relevant transaction.
- Autovacuum normally performs routine cleanup.

<br>

## 11. Why long-running transactions are harmful

Now you can understand one important operational consequence of MVCC.

Suppose a transaction starts and remains open for a long time.

It may still need to see older row versions.

Even if other transactions update thousands of rows, PostgreSQL may not be able to remove versions that the long-running transaction could still need.

This can contribute to:

- Dead tuples accumulating.
- More disk space being used.
- More work for vacuum.
- Slower queries in some workloads.
- Transaction ID wraparound maintenance pressure if transactions remain open for extremely long periods.

This is another reason to keep transactions short.

Avoid patterns like:

```java
@Transactional
public void processBooking() {

    Booking booking = bookingRepository.findById(50L)
            .orElseThrow();

    // Bad idea: slow external work inside an open DB transaction.
    paymentClient.callExternalPaymentProvider();

    booking.confirm();
}
```

The external call may take a long time while the database transaction remains open.

A better design keeps database transactions focused and short. Payment workflows require additional coordination and recovery design, which we will study in the distributed reliability phase.

<br>

## 12. Practical PostgreSQL experiment: READ COMMITTED

Let's observe snapshot behavior.

Use a table with one row:

```sql
CREATE TABLE mvcc_demo (
    id BIGINT PRIMARY KEY,
    status VARCHAR(30) NOT NULL
);

INSERT INTO mvcc_demo (id, status)
VALUES (1, 'PENDING');
```

Open two SQL sessions.

### Session A

```sql
BEGIN ISOLATION LEVEL READ COMMITTED;

SELECT status
FROM mvcc_demo
WHERE id = 1;
```

You should see:

```text
PENDING
```

Keep Session A's transaction open.

### Session B

```sql
BEGIN;

UPDATE mvcc_demo
SET status = 'CONFIRMED'
WHERE id = 1;

COMMIT;
```

### Back to Session A

Run the same query again:

```sql
SELECT status
FROM mvcc_demo
WHERE id = 1;
```

You should now see:

```text
CONFIRMED
```

Why?

Because `READ COMMITTED` takes a new snapshot for each statement. Session A's second query can see Session B's committed update.

Finish Session A:

```sql
COMMIT;
```

<br>

## 13. Practical PostgreSQL experiment: REPEATABLE READ

Reset the row:

```sql
UPDATE mvcc_demo
SET status = 'PENDING'
WHERE id = 1;
```

Now repeat the experiment with a different isolation level.

### Session A

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;

SELECT status
FROM mvcc_demo
WHERE id = 1;
```

It sees:

```text
PENDING
```

### Session B

```sql
BEGIN;

UPDATE mvcc_demo
SET status = 'CONFIRMED'
WHERE id = 1;

COMMIT;
```

### Back to Session A

Run:

```sql
SELECT status
FROM mvcc_demo
WHERE id = 1;
```

Session A should still see:

```text
PENDING
```

Why?

Because Session A is using its stable transaction snapshot.

Finish Session A:

```sql
COMMIT;
```

Clean up:

```sql
DROP TABLE mvcc_demo;
```

If you accidentally leave a transaction open, commit or roll it back before continuing.

<br>

## 14. Practical project: MVCC Playground

Build a small experiment in your Spring Boot project.

### Part A — Create a simple entity

Create an entity with:

- An ID.
- A status field.
- A method to change the status.

### Part B — Create two transaction methods

Create one service method using `READ_COMMITTED` and another using `REPEATABLE_READ`.

For example:

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void readWithReadCommitted() {
    // Read the row.
    // Pause for the experiment.
    // Read the row again.
}
```

And:

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void readWithRepeatableRead() {
    // Read the row.
    // Pause for the experiment.
    // Read the row again.
}
```

Use a separate transaction or SQL session to update the row between the two reads.

For a controlled experiment, use latches in a test rather than relying on arbitrary sleeps.

### Part C — Observe the results

Compare the two methods:

- Does the second read see the new committed value?
- Does it continue seeing the earlier value?
- How does the result change when you change the isolation level?

### Part D — Explore transaction duration

Run a transaction and leave it open while updating the same test row from another session.

Observe that the old snapshot can remain relevant until the transaction finishes.

Do not run long-open transactions against production data for this experiment.

<br>

## 15. Common mistakes

### Mistake 1: Thinking MVCC means PostgreSQL never locks rows

PostgreSQL still uses locks for writes and explicit locking queries. MVCC mainly helps readers work from appropriate row versions.

### Mistake 2: Thinking UPDATE simply overwrites the old row

Conceptually, PostgreSQL creates a new row version. The old version may remain until it is no longer needed.

### Mistake 3: Thinking every transaction sees the latest committed value on every query

That is the general behavior of `READ COMMITTED`, not `REPEATABLE READ`.

### Mistake 4: Thinking VACUUM immediately removes every old version

A row version cannot be removed while an active transaction may still need it.

### Mistake 5: Keeping transactions open during external API calls

Long-running transactions can hold locks and keep old row versions relevant for longer. Keep database transactions short.

### Mistake 6: Confusing MVCC with optimistic locking

MVCC is PostgreSQL's row-versioning and visibility mechanism. JPA `@Version` is an application-level optimistic concurrency check. They are related to concurrency, but they solve different problems.

<br>

## 16. Interview questions

**Q1. What is MVCC?**

Multi-Version Concurrency Control. PostgreSQL maintains multiple row versions so transactions can read versions that are visible to their snapshots.

**Q2. Why does PostgreSQL use MVCC?**

It helps readers and writers operate concurrently without making ordinary reads wait for every row update.

**Q3. Does MVCC eliminate locks?**

No. PostgreSQL still uses locks for updates, deletes, explicit locking queries, and other coordination.

**Q4. What is a snapshot?**

A snapshot is the transaction's view of which database changes and row versions are visible.

**Q5. What is the snapshot behavior of READ COMMITTED in PostgreSQL?**

Each statement gets a new snapshot, so a later statement can see changes committed since the previous statement.

**Q6. What is the snapshot behavior of REPEATABLE READ in PostgreSQL?**

The transaction uses a stable snapshot, so repeated reads continue to see the same committed view.

**Q7. What is a dead tuple?**

An obsolete row version that is no longer visible to newer snapshots but may remain until PostgreSQL can safely reclaim it.

**Q8. What does VACUUM do?**

It reclaims space occupied by dead tuples that are no longer needed and performs related maintenance.

**Q9. Why are long-running transactions a problem?**

They can keep old row versions relevant for longer, delaying cleanup and contributing to storage and maintenance pressure.

**Q10. Is MVCC the same as JPA optimistic locking?**

No. MVCC is PostgreSQL's mechanism for row versions and visibility. JPA optimistic locking typically uses a version field to detect conflicting updates.

<br>

## 17. How this lesson applies to Turf

Your Turf application will have many users reading and updating data concurrently.

For example:

- Customers browse available slots.
- Customers create bookings.
- Admins update schedules.
- Background jobs update booking statuses.
- Support staff inspect booking history.

MVCC helps PostgreSQL serve ordinary reads while other transactions are changing data.

But MVCC alone does not guarantee that two customers cannot reserve the same slot. You still need the right database constraints, atomic updates, and/or explicit locking strategy.

For your project, remember these practical rules:

- Understand which isolation level your transaction uses.
- Keep transactions short.
- Do not make slow external calls inside database transactions.
- Use constraints and locking strategies for booking correctness.
- Remember that old row versions need cleanup.
- Avoid leaving transactions open unnecessarily.

The main takeaway is this:

**MVCC explains how PostgreSQL lets concurrent transactions see appropriate versions of data. It is a foundation of PostgreSQL concurrency, not a replacement for constraints, locks, or careful transaction design.**
