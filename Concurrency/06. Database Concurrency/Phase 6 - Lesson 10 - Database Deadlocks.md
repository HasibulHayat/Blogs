# Phase 6 — Lesson 10: Database Deadlocks

<br>

## 1. What are we learning?

In the previous lessons, you learned how database transactions work, how concurrent transactions can interfere with each other, and how PostgreSQL uses locks to protect data.

Now we will study a problem that can happen when transactions wait for one another: a **deadlock**.

Imagine:

- Transaction A locks booking row 1.
- Transaction B locks booking row 2.
- Transaction A then tries to lock row 2.
- Transaction B then tries to lock row 1.

A is waiting for B to release row 2. B is waiting for A to release row 1.

Neither transaction can continue.

This is a deadlock.

By the end of this lesson, you should understand:

1. What a database deadlock is.
2. How deadlocks happen with row locks.
3. How PostgreSQL detects and resolves deadlocks.
4. How to reproduce a deadlock using two SQL sessions.
5. How deadlocks can occur in Spring Boot applications.
6. Practical ways to reduce deadlocks in your Turf project.
7. How to handle deadlock failures safely.

<br>

## 2. What is a database lock?

Before understanding deadlocks, let's quickly recap locks.

A database lock controls access to a database resource while a transaction is working with it.

For example, PostgreSQL can acquire a row-level lock when you run:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id = 10
FOR UPDATE;
```

The `FOR UPDATE` clause requests a row lock. Another transaction that needs a conflicting lock on that row may have to wait until the first transaction finishes.

The lock is normally held until the transaction commits or rolls back.

Locks are useful because they help transactions coordinate changes to shared data.

But when transactions acquire multiple locks in different orders, they can end up waiting on each other.

<br>

## 3. What exactly is a deadlock?

A deadlock occurs when two or more transactions are waiting for one another in a cycle, so none of them can make progress without another transaction releasing a resource.

Let's use two rows:

- Booking 101
- Booking 202

Transaction A:

1. Locks booking 101.
2. Tries to lock booking 202.
3. Must wait because Transaction B owns the conflicting lock.

Transaction B:

1. Locks booking 202.
2. Tries to lock booking 101.
3. Must wait because Transaction A owns the conflicting lock.

The situation looks like this:

```text
Transaction A                    Transaction B
-------------                    -------------
Locks booking 101                Locks booking 202
Requests booking 202              Requests booking 101
Waits for B                       Waits for A
```

Neither can proceed.

This is different from ordinary lock waiting.

**Ordinary lock wait:** Transaction A waits for Transaction B, but B is able to finish.

**Deadlock:** A waits for B, and B waits for A, forming a cycle.

<br>

## 4. Reproduce a deadlock in PostgreSQL

Let's create a small table and reproduce the problem.

Run this setup once:

```sql
CREATE TABLE deadlock_demo (
    id BIGINT PRIMARY KEY,
    value INTEGER NOT NULL
);

INSERT INTO deadlock_demo (id, value)
VALUES
    (1, 100),
    (2, 200);
```

Open two database sessions: Session A and Session B.

### Step 1 — Session A locks the first row

In Session A:

```sql
BEGIN;

UPDATE deadlock_demo
SET value = value + 10
WHERE id = 1;
```

Do not commit yet.

Session A now holds a lock associated with its update to row 1.

### Step 2 — Session B locks the second row

In Session B:

```sql
BEGIN;

UPDATE deadlock_demo
SET value = value + 20
WHERE id = 2;
```

Do not commit yet.

Session B now holds a lock associated with its update to row 2.

### Step 3 — Session A requests Session B's row

In Session A:

```sql
UPDATE deadlock_demo
SET value = value + 10
WHERE id = 2;
```

This statement waits because Session B has an uncommitted update to row 2.

Leave it waiting.

### Step 4 — Session B requests Session A's row

In Session B:

```sql
UPDATE deadlock_demo
SET value = value + 20
WHERE id = 1;
```

Now the transactions are waiting for one another.

PostgreSQL detects the deadlock and aborts one of the transactions. The exact transaction chosen as the victim is not something your application should depend on.

The aborted session will receive an error similar to:

```text
ERROR: deadlock detected
```

The other transaction can usually continue after the victim has been rolled back. Commit or roll back the surviving transaction as appropriate.

### Step 5 — Clean up

After both sessions have finished their transactions:

```sql
DROP TABLE deadlock_demo;
```

If you want to repeat the experiment, recreate the table and its rows first.

**Important:** Once PostgreSQL aborts a transaction because of a deadlock, that transaction is in a failed state. You must roll it back before using that session for another transaction.

<br>

## 5. How does PostgreSQL handle deadlocks?

PostgreSQL does not allow a deadlocked group of transactions to wait forever.

It has a deadlock detector. When a process has waited long enough for a lock, PostgreSQL checks whether the wait relationships form a cycle.

If it detects a deadlock:

1. PostgreSQL identifies the deadlock.
2. It aborts one transaction to break the cycle.
3. The other transaction can continue if its remaining operations succeed.
4. The application receives an error for the transaction that was aborted.

The transaction selected for cancellation is often called the **deadlock victim**.

Do not build application logic around assumptions about which transaction PostgreSQL will choose.

### What happens to the victim transaction?

The statement fails, and the transaction is aborted. Changes made by that transaction are rolled back when the transaction is rolled back.

In a Spring-managed transaction, the exception normally causes the transaction to roll back when it crosses the transactional boundary.

Your application should treat the operation as failed and decide whether it is safe to retry.

<br>

## 6. Why do deadlocks happen?

The most common pattern we will focus on is acquiring the same locks in different orders.

### Example: inconsistent lock order

Transaction A:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id = 101
FOR UPDATE;

SELECT *
FROM booking
WHERE id = 202
FOR UPDATE;
```

Transaction B:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id = 202
FOR UPDATE;

SELECT *
FROM booking
WHERE id = 101
FOR UPDATE;
```

If both transactions acquire their first lock before requesting the second, they can deadlock.

### A safer approach: consistent lock order

Make both transactions lock booking rows in the same order:

```sql
BEGIN;

SELECT *
FROM booking
WHERE id IN (101, 202)
ORDER BY id
FOR UPDATE;
```

The important idea is that every code path that needs both rows should acquire them in the same agreed order.

For example, always lock the lower ID first and then the higher ID.

This does not eliminate every possible deadlock, but it removes this common source of cycles.

<br>

## 7. Other causes of deadlocks

Inconsistent row-lock order is an important cause, but not the only one.

Deadlocks can also involve:

- Multiple tables being updated in different orders.
- Foreign-key checks and concurrent changes to related rows.
- Unique-index conflicts and other database resources.
- Triggers that update additional rows or tables.
- Transactions that lock many rows while other transactions lock overlapping rows in a different order.

The practical lesson is to examine the complete transaction, including database triggers and relationships—not only the SQL statement where the error appeared.

<br>

## 8. Deadlocks in a Spring Boot application

Imagine your Turf application has a service that transfers a credit balance between two users.

For example:

- User A has a balance row with ID 10.
- User B has a balance row with ID 20.

A transfer from A to B might do this:

1. Lock A's balance.
2. Lock B's balance.
3. Subtract from A.
4. Add to B.

A simultaneous transfer from B to A might do this:

1. Lock B's balance.
2. Lock A's balance.
3. Subtract from B.
4. Add to A.

If both transactions lock their first row before trying to lock the second, they can deadlock.

A simplified repository method could look like this:

```java
public interface BalanceRepository
        extends JpaRepository<Balance, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT b FROM Balance b WHERE b.id = :id")
    Optional<Balance> findByIdForUpdate(@Param("id") Long id);
}
```

A problematic service could lock in caller-supplied order:

```java
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {

    Balance from = balanceRepository.findByIdForUpdate(fromId)
            .orElseThrow();

    Balance to = balanceRepository.findByIdForUpdate(toId)
            .orElseThrow();

    from.debit(amount);
    to.credit(amount);
}
```

A transfer from 10 to 20 locks 10 first. A transfer from 20 to 10 locks 20 first.

That difference can create a deadlock.

### Improve it by using a consistent order

One approach is to lock both rows in a consistent order, independent of the transfer direction.

For example:

```java
@Transactional
public void transfer(Long fromId, Long toId, BigDecimal amount) {

    Long firstId = Math.min(fromId, toId);
    Long secondId = Math.max(fromId, toId);

    Balance first = balanceRepository.findByIdForUpdate(firstId)
            .orElseThrow();

    Balance second = balanceRepository.findByIdForUpdate(secondId)
            .orElseThrow();

    Balance from = fromId.equals(firstId) ? first : second;
    Balance to = toId.equals(firstId) ? first : second;

    from.debit(amount);
    to.credit(amount);
}
```

Both directions now acquire the two locks in the same order.

This is a teaching example. A real money-transfer service also needs careful validation, appropriate numeric precision, transaction boundaries, audit records, and protection against duplicate requests.

<br>

## 9. How to reduce deadlocks

You cannot guarantee that a complex database application will never encounter a deadlock. But you can make deadlocks less likely.

### 1. Acquire locks in a consistent order

If a transaction needs multiple rows, define a consistent ordering rule and follow it everywhere.

For example:

- Lock users by ascending user ID.
- Lock slots by ascending slot ID.
- Update tables in a consistent order.

### 2. Keep transactions short

Do not keep locks while doing slow work.

Avoid this pattern:

```java
@Transactional
public void bookSlot(Long slotId) {

    Slot slot = slotRepository.findByIdForUpdate(slotId)
            .orElseThrow();

    // Do not call a slow external payment API while holding this lock.
    paymentClient.chargeCustomer();

    slot.markBooked();
}
```

The external call may take seconds or time out. During that time, the transaction can keep database locks open.

A better design keeps the database transaction focused on database work. Payment workflows need additional design, which belongs in the later distributed-reliability phase.

### 3. Lock only what you need

Avoid unnecessarily locking large sets of rows.

Use appropriate queries and indexes so the database can find the intended rows efficiently. Remember that the exact locks acquired depend on the SQL operation and database behavior.

### 4. Avoid unnecessary database work inside transactions

Do not perform unrelated calculations, remote calls, or long-running operations while holding locks.

### 5. Make transaction boundaries deliberate

Do not put a large business workflow into one transaction if it can be safely divided into smaller database operations.

However, do not split a transaction if doing so would break an important atomic business rule. Correctness comes before reducing lock duration.

<br>

## 10. What is the difference between a deadlock and a lock timeout?

These two problems are related, but they are not the same.

| Deadlock | Lock timeout |
|---|---|
| Transactions are waiting in a cycle | A transaction waits longer than the configured limit |
| The database detects the cycle | The wait exceeds a timeout |
| PostgreSQL aborts a transaction to break the cycle | The waiting statement fails because it waited too long |
| Caused by circular waiting | Can happen even when the blocker is able to finish eventually |

For example, Transaction A may hold a row lock for a long time. Transaction B waits for it. If B's lock timeout expires, B can fail even though there is no deadlock.

PostgreSQL has settings such as:

```sql
SHOW deadlock_timeout;
SHOW lock_timeout;
```

`deadlock_timeout` controls how long PostgreSQL waits before running a deadlock check for a lock wait. It is not the maximum duration a transaction is allowed to wait.

`lock_timeout` limits how long a statement may wait to acquire a lock before failing.

You should not change these settings casually. First understand your workload and the behavior you want.

<br>

## 11. Handling deadlock failures in Spring Boot

A deadlock is a database transaction failure. Your application may receive a translated Spring exception such as `DeadlockLoserDataAccessException`, or another data-access exception depending on the database driver and Spring translation path.

The key principles are:

1. Do not continue using the failed transaction.
2. Let the transaction roll back.
3. Retry only if the operation is safe to retry.
4. Retry the complete transaction, not just the final failed SQL statement.
5. Use a small, bounded retry policy with a delay between attempts.
6. Do not retry every database exception indiscriminately.

### Why retry the complete transaction?

Imagine a transaction performs these steps:

1. Reads a balance.
2. Locks a row.
3. Updates a balance.
4. Updates an audit record.

If the database aborts the transaction, the whole transaction must be attempted again from a clean transaction boundary.

Retrying only step 4 would not repeat the complete business operation correctly.

### A simple conceptual retry example

A retry should call a separate Spring bean whose method starts a new transaction for each attempt.

For example, the structure could be:

```java
@Service
public class TransferRetryService {

    private final TransferTransactionService transactionService;

    public TransferRetryService(
            TransferTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void transferWithRetry(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        int maxAttempts = 3;

        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                transactionService.transfer(fromId, toId, amount);
                return;
            } catch (DataAccessException exception) {
                if (attempt == maxAttempts) {
                    throw exception;
                }

                // A real implementation should retry only
                // recognized transient/deadlock failures
                // and should use a bounded backoff delay.
            }
        }
    }
}
```

The transaction method lives in a separate bean:

```java
@Service
public class TransferTransactionService {

    @Transactional
    public void transfer(
            Long fromId,
            Long toId,
            BigDecimal amount) {

        // Perform the complete database transaction here.
    }
}
```

This is a structural example, not a complete production retry implementation. In production, inspect the underlying database error and retry only recognized deadlock/serialization failures. Add a short bounded backoff, logging, and tests.

Why separate beans? Spring's usual proxy-based transaction management applies transaction advice when a call enters through the Spring proxy. A method calling another method on the same object can bypass that proxy. Also, each retry must begin after the previous transaction has fully failed and rolled back.

**Important:** A retry policy does not replace good lock ordering. Prevent avoidable deadlocks first; use retries as a resilience measure for occasional transient failures.

<br>

## 12. Practical project: Deadlock Laboratory

Build a small experiment in your Spring Boot project.

### Part A — Create two records

Create a simple entity or table with two rows that can be updated independently.

For example:

- Record 1
- Record 2

### Part B — Create two transactional methods

Method A:

1. Update or lock record 1.
2. Pause briefly for the experiment.
3. Update or lock record 2.

Method B:

1. Update or lock record 2.
2. Pause briefly for the experiment.
3. Update or lock record 1.

Use a test-only delay between operations to make the timing easier to reproduce. Do not keep such artificial delays in production code.

### Part C — Run both methods concurrently

Use a JUnit test with two worker threads and a start latch so both transactions begin close together.

Observe:

- One transaction may be aborted.
- The exception should be visible in the test output.
- The database should not contain a partially committed transaction.

### Part D — Fix the lock order

Change both methods so they acquire the records in the same order.

Run the concurrent test again.

The deadlock you deliberately created should no longer occur under that test scenario.

Do not conclude that the entire application is deadlock-proof from one passing test. The goal is to understand and remove this particular cycle.

### Part E — Inspect PostgreSQL lock activity

While a transaction is waiting, you can inspect PostgreSQL activity with:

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

This helps you identify sessions that are waiting and the query they are running.

For deeper investigation, PostgreSQL also provides lock information through `pg_locks`. Interpreting lock relationships takes practice, but `pg_stat_activity` is a useful starting point.

<br>

## 13. Common mistakes

### Mistake 1: Assuming every lock wait is a deadlock

A transaction waiting for another transaction is not automatically a deadlock. A deadlock requires a cycle of waiting.

### Mistake 2: Assuming PostgreSQL will wait forever

PostgreSQL detects deadlocks and aborts one transaction to break the cycle.

### Mistake 3: Retrying inside the failed transaction

After a deadlock, the transaction has failed. Roll it back and start a new transaction for a retry.

### Mistake 4: Retrying every database exception

Not every database failure is temporary. A foreign-key violation or invalid value will not be fixed by retrying.

### Mistake 5: Calling external services while holding locks

Slow external calls can make transactions and lock waits much longer. Keep database transactions focused and short.

### Mistake 6: Fixing only one code path's lock order

If one service locks A then B, but another locks B then A, the deadlock risk remains. Every relevant code path must follow the same ordering convention.

<br>

## 14. Interview questions

**Q1. What is a database deadlock?**

A deadlock occurs when two or more transactions wait for one another in a cycle, preventing them from making progress.

**Q2. How can two transactions deadlock?**

One transaction locks row A and requests row B, while another locks row B and requests row A.

**Q3. Does PostgreSQL detect deadlocks?**

Yes. PostgreSQL detects deadlock cycles and aborts one transaction to break the cycle.

**Q4. What is a deadlock victim?**

It is the transaction PostgreSQL aborts to resolve the deadlock.

**Q5. How can you reduce deadlocks?**

Use a consistent lock-acquisition order, keep transactions short, lock only what is necessary, and avoid slow external work inside transactions.

**Q6. What is the difference between a deadlock and a lock timeout?**

A deadlock is circular waiting. A lock timeout occurs when a statement waits longer than its configured limit, even if there is no cycle.

**Q7. Should an application retry after a deadlock?**

It can retry when the operation is safe to repeat. The retry should start a new transaction and repeat the complete operation, with a bounded retry policy.

**Q8. Why should a retry happen outside the failed transaction?**

The database has aborted the failed transaction. A fresh transaction is required to execute the operation again.

**Q9. Does consistent lock ordering guarantee that deadlocks can never happen?**

No. It prevents a common class of deadlocks, but other locks, constraints, triggers, and transaction interactions can still create deadlocks.

<br>

## 15. How this lesson applies to Turf

Your Turf application may have many concurrent operations:

- Customers booking slots.
- Customers cancelling bookings.
- Admins changing schedules.
- Background jobs processing reservations.
- Multiple requests updating related records.

Some operations may need to lock more than one row or update multiple related tables.

For example, a booking workflow might update a slot, create a booking, and update another related record. Another workflow might touch those records in a different order.

As the system grows, inconsistent lock ordering can create deadlocks.

For Turf, adopt these habits:

- Keep transactions short.
- Define a consistent order for locking multiple rows.
- Avoid calling payment providers or notification services while holding database locks.
- Treat deadlock failures as transaction failures.
- Retry only safe, recognized transient failures, using a fresh transaction.
- Monitor database errors and lock waits.

A deadlock does not mean PostgreSQL is broken. It means concurrent transactions requested resources in a way that formed a cycle. Your job as an engineer is to design transactions that minimize those cycles and recover safely when one occurs.
