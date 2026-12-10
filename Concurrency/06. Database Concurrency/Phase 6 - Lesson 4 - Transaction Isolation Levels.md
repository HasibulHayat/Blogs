# Phase 6 — Lesson 4: Transaction Isolation Levels

<br>

## 1. What are we learning?

In the previous lessons, you learned what database transactions are, how Spring's `@Transactional` manages them, and how transaction propagation controls calls between transactional methods.

Now we'll study one of the most important ideas in database concurrency: **transaction isolation levels**.

Imagine two customers are trying to book the same turf around the same time. One request reads whether a slot is available. Another request changes that slot's status. The first request then reads the status again.

What should each transaction be allowed to see?

Isolation levels define the rules for what concurrent transactions can observe.

By the end of this lesson, you should understand:

- What transaction isolation means.
- Why databases offer different isolation levels.
- The four standard SQL isolation levels.
- How PostgreSQL behaves at each level.
- How to configure isolation in Spring.
- How to run experiments using two PostgreSQL sessions.

<br>

## 2. First, understand the problem

Imagine a turf slot has this database record:

| Slot ID | Status |
|---|---|
| 101 | AVAILABLE |

Transaction A:

```sql
BEGIN;

SELECT status
FROM turf_slot
WHERE id = 101;
```

It reads `AVAILABLE`.

Before Transaction A finishes, Transaction B runs:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Transaction B has committed the change.

What happens if Transaction A reads the slot again?

The answer depends on the database's isolation behavior.

<br>

## 3. What is transaction isolation?

Transaction isolation is an ACID property. It controls how concurrent transactions interact with each other's changes.

A database balances two goals:

1. **Correctness:** transactions should not observe data in unsafe or unexpected ways.
2. **Concurrency:** multiple transactions should be able to make progress without unnecessary blocking.

Stronger isolation generally provides stronger guarantees, but it can also increase waiting, retries, or transaction conflicts.

Isolation is not the same as Java `synchronized`.

| Java synchronization | Database isolation |
|---|---|
| Coordinates threads inside an application process | Coordinates concurrent database transactions |
| Protects access to shared Java objects | Controls visibility and conflicts between database transactions |
| A `synchronized` lock is local to its JVM | Database rules apply to clients connected to that database |
| Does not replace database constraints or transactions | Does not make in-memory Java objects thread-safe |

For Turf, database isolation matters because several Spring Boot requests—and even different application instances—may access the same PostgreSQL database.

<br>

## 4. The four standard isolation levels

The SQL standard defines four familiar isolation levels:

1. `READ UNCOMMITTED`
2. `READ COMMITTED`
3. `REPEATABLE READ`
4. `SERIALIZABLE`

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| READ UNCOMMITTED | Possible in the SQL standard model | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible in the SQL standard model |
| SERIALIZABLE | Prevented | Prevented | Prevented |

We'll explain these anomalies in detail in Lesson 5.

**Important PostgreSQL detail:** PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`. PostgreSQL's `REPEATABLE READ` implementation also prevents phantom reads, providing a stronger guarantee than the SQL standard minimum. `SERIALIZABLE` adds protection against serialization anomalies by detecting conflicts and aborting transactions when necessary.

<br>

## 5. `READ UNCOMMITTED`

This is the weakest standard isolation level.

In databases that implement it as specified, a transaction may read changes made by another transaction even before those changes are committed.

Transaction A:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

-- Do not commit yet.
```

Transaction B:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

SELECT status
FROM turf_slot
WHERE id = 101;
```

In a database that supports true `READ UNCOMMITTED`, Transaction B may see `BOOKED` even though Transaction A has not committed.

But Transaction A might then roll back:

```sql
ROLLBACK;
```

Transaction B may have read a value that never became committed database state. This is called a **dirty read**. We'll study it carefully in Lesson 5.

### What about PostgreSQL?

PostgreSQL does not allow dirty reads.

If you request:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
```

PostgreSQL behaves as though you requested `READ COMMITTED`.

You should still recognize `READ UNCOMMITTED` because it is part of the standard isolation-level model and appears in database documentation and interviews.

<br>

## 6. `READ COMMITTED`

`READ COMMITTED` is PostgreSQL's default isolation level.

Its central rule is:

**A query can see only data committed before that query's snapshot was taken.**

In PostgreSQL, each statement in a `READ COMMITTED` transaction gets a fresh snapshot.

Transaction A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT status
FROM turf_slot
WHERE id = 101;
```

Suppose it reads `AVAILABLE`.

Transaction B:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Transaction A runs the same query again:

```sql
SELECT status
FROM turf_slot
WHERE id = 101;
```

It can now see `BOOKED`.

Why? The second query gets a new snapshot, and Transaction B committed before that second query began.

### Important

`READ COMMITTED` does not mean the entire transaction sees one unchanging version of the database.

It means each statement sees a committed snapshot as of the start of that statement.

This is useful for many normal application operations, but it does not automatically make a multi-step booking workflow safe.

For example, this pattern is unsafe by itself:

```java
if (slot.getStatus() == SlotStatus.AVAILABLE) {
    slot.setStatus(SlotStatus.BOOKED);
    slotRepository.save(slot);
}
```

Two transactions may both read `AVAILABLE` before either one commits its update.

Isolation level alone is not a substitute for a correct concurrency-control strategy. Later lessons will cover atomic SQL updates, locking, and constraints.

<br>

## 7. `REPEATABLE READ`

`REPEATABLE READ` provides a more stable view of the database during a transaction.

In PostgreSQL, a transaction using `REPEATABLE READ` sees a snapshot established by its first non-transaction-control statement. Later queries in that transaction continue to use that same snapshot.

Transaction A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT status
FROM turf_slot
WHERE id = 101;
```

Suppose it reads `AVAILABLE`.

Transaction B:

```sql
BEGIN;

UPDATE turf_slot
SET status = 'BOOKED'
WHERE id = 101;

COMMIT;
```

Transaction A runs the query again:

```sql
SELECT status
FROM turf_slot
WHERE id = 101;
```

In PostgreSQL, Transaction A continues to see `AVAILABLE`. Its snapshot has not changed.

After Transaction A ends, a new transaction can see the committed `BOOKED` value.

### Why is this useful?

Imagine a report that runs several queries and needs a consistent view of the data.

With PostgreSQL `REPEATABLE READ`, those queries can use the same transaction snapshot, rather than seeing a different committed state with each statement.

### A PostgreSQL-specific warning

PostgreSQL `REPEATABLE READ` is implemented using snapshot isolation. It prevents dirty reads, non-repeatable reads, and phantom reads, but it does not prevent every possible concurrency anomaly.

Some complex combinations of transactions can still produce outcomes that are not equivalent to a serial execution.

That is one reason PostgreSQL also provides `SERIALIZABLE`.

<br>

## 8. `SERIALIZABLE`

`SERIALIZABLE` is the strongest of the four standard isolation levels.

Its goal is to make concurrent transactions behave as though they had run one after another in some serial order.

Imagine two customers trying to reserve the last available slot. Both transactions read the same availability information and make decisions based on it.

A serializable database must prevent the final committed result from representing an unsafe interleaving that could not have happened if the transactions had run one at a time.

### How PostgreSQL handles it

PostgreSQL uses Serializable Snapshot Isolation.

It monitors read/write dependencies between transactions. If it detects a dangerous conflict pattern that could lead to a non-serializable result, it aborts one transaction with a serialization failure.

Your application must be prepared to retry the entire transaction when that happens.

A failure may look similar to:

```text
ERROR: could not serialize access due to read/write dependencies among transactions
```

This is not necessarily a bug in PostgreSQL. It is how PostgreSQL preserves the serializable guarantee.

### Does `SERIALIZABLE` mean no concurrency?

No. PostgreSQL can still execute transactions concurrently. It detects certain conflict patterns and aborts transactions when needed to preserve correctness.

### Should every Turf transaction use `SERIALIZABLE`?

No. Stronger isolation is not automatically the best choice for every operation.

It can introduce more transaction failures and retries. Many booking operations can be made correct with carefully designed atomic updates, constraints, and appropriate row locking.

Learn what `SERIALIZABLE` guarantees, but don't use it everywhere without measuring and understanding the workload.

<br>

## 9. Isolation levels compared using a simple example

Imagine Transaction A is preparing a booking summary. It reads the slot status, does some other work, then reads the status again. Meanwhile, Transaction B changes the status and commits.

| Isolation level | What Transaction A may see on its second read in PostgreSQL |
|---|---|
| READ UNCOMMITTED | The committed change may be visible; PostgreSQL treats this as READ COMMITTED |
| READ COMMITTED | The newly committed change may be visible |
| REPEATABLE READ | It continues seeing the value from its original transaction snapshot |
| SERIALIZABLE | It uses a serializable execution model; a conflicting transaction may be aborted |

The key difference to remember:

- `READ COMMITTED`: new snapshot for each statement.
- PostgreSQL `REPEATABLE READ`: one stable snapshot for the transaction.
- `SERIALIZABLE`: transactions must have an outcome equivalent to some serial execution order; PostgreSQL may abort one to enforce it.

<br>

## 10. How to set an isolation level in PostgreSQL

You can set the isolation level for an individual transaction.

For example:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT *
FROM turf_slot
WHERE id = 101;

COMMIT;
```

For repeatable read:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT *
FROM turf_slot
WHERE id = 101;

COMMIT;
```

For serializable:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT *
FROM turf_slot
WHERE id = 101;

COMMIT;
```

You can inspect the current transaction isolation level:

```sql
SHOW transaction_isolation;
```

PostgreSQL's default is normally:

```text
read committed
```

You can set a session default for future transactions on that connection:

```sql
SET SESSION CHARACTERISTICS AS TRANSACTION
ISOLATION LEVEL REPEATABLE READ;
```

For learning experiments, prefer setting the level explicitly on each transaction so you know exactly what you're testing.

<br>

## 11. How to configure isolation in Spring Boot

Spring lets you select an isolation level using the `isolation` attribute of `@Transactional`.

Example:

```java
@Service
public class BookingService {

    @Transactional(
        isolation = Isolation.READ_COMMITTED
    )
    public void createBooking() {
        // Database operations
    }
}
```

For repeatable read:

```java
@Transactional(
    isolation = Isolation.REPEATABLE_READ
)
public void generateBookingReport() {
    // Multiple related reads
}
```

For serializable:

```java
@Transactional(
    isolation = Isolation.SERIALIZABLE
)
public void performCriticalOperation() {
    // Database operations
}
```

Spring provides these constants:

```java
Isolation.DEFAULT
Isolation.READ_UNCOMMITTED
Isolation.READ_COMMITTED
Isolation.REPEATABLE_READ
Isolation.SERIALIZABLE
```

### What does `Isolation.DEFAULT` mean?

It tells Spring to use the database or transaction manager's default isolation level. For PostgreSQL, that is normally `READ COMMITTED`.

### Important: isolation is set when a transaction begins

If a method joins an already-running transaction using `REQUIRED`, it normally participates in that existing transaction and uses its isolation level.

Do not assume that putting a different isolation level on an inner `REQUIRED` method will change the isolation of the already-running transaction.

For now, remember the practical rule: define the isolation level at the transaction boundary that starts the transaction.

<br>

## 12. Practical PostgreSQL experiment — two sessions

This experiment will help you see the difference between `READ COMMITTED` and `REPEATABLE READ`.

Open two query editor tabs or two separate PostgreSQL sessions connected to the same database.

Create a test table:

```sql
CREATE TABLE isolation_demo (
    id BIGINT PRIMARY KEY,
    status VARCHAR(30) NOT NULL
);

INSERT INTO isolation_demo (id, status)
VALUES (1, 'AVAILABLE');
```

### Experiment A — READ COMMITTED

In Session A, run:

```sql
BEGIN TRANSACTION ISOLATION LEVEL READ COMMITTED;

SELECT status
FROM isolation_demo
WHERE id = 1;
```

Expected result: `AVAILABLE`.

Keep Session A's transaction open.

In Session B, run:

```sql
BEGIN;

UPDATE isolation_demo
SET status = 'BOOKED'
WHERE id = 1;

COMMIT;
```

Return to Session A and run:

```sql
SELECT status
FROM isolation_demo
WHERE id = 1;
```

Expected result: `BOOKED`.

Session A sees the newly committed value because `READ COMMITTED` takes a new snapshot for each statement.

Finish Session A:

```sql
COMMIT;
```

### Experiment B — REPEATABLE READ

Reset the row:

```sql
UPDATE isolation_demo
SET status = 'AVAILABLE'
WHERE id = 1;
```

In Session A:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;

SELECT status
FROM isolation_demo
WHERE id = 1;
```

Expected result: `AVAILABLE`.

Keep Session A open.

In Session B:

```sql
BEGIN;

UPDATE isolation_demo
SET status = 'BOOKED'
WHERE id = 1;

COMMIT;
```

Return to Session A:

```sql
SELECT status
FROM isolation_demo
WHERE id = 1;
```

Expected result in PostgreSQL: `AVAILABLE`.

Session A continues using its original snapshot.

Finish Session A:

```sql
COMMIT;
```

Now run a new query outside that transaction:

```sql
SELECT status
FROM isolation_demo
WHERE id = 1;
```

Expected result: `BOOKED`.

Clean up:

```sql
DROP TABLE isolation_demo;
```

**Important:** Run each session's commands in the order shown. Do not commit Session A before its second read.

<br>

## 13. Practical Spring Boot exercise

Create a service method that reads a record twice inside one transaction.

For example:

```java
@Service
public class IsolationExperimentService {

    private final SlotRepository slotRepository;

    public IsolationExperimentService(SlotRepository slotRepository) {
        this.slotRepository = slotRepository;
    }

    @Transactional(
        isolation = Isolation.READ_COMMITTED
    )
    public void readSlotTwice(Long slotId) {
        Slot firstRead = slotRepository.findById(slotId)
                .orElseThrow();

        System.out.println("First status: " + firstRead.getStatus());

        // Pause here temporarily while you update the row
        // from a second database session.

        Slot secondRead = slotRepository.findById(slotId)
                .orElseThrow();

        System.out.println("Second status: " + secondRead.getStatus());
    }
}
```

Repeat the experiment with:

```java
Isolation.REPEATABLE_READ
```

A few important testing details:

- The method must run inside a real database transaction.
- The second update must come from a separate database transaction/session.
- A JPA persistence context can return an already-managed entity without issuing a new SQL query. For a reliable experiment, use separate entity managers/transactions or clear the persistence context between reads so you are actually testing database snapshot behavior.
- Do not run the second update inside the same transaction as the first read.

For your first experiment, the two-session SQL test is simpler and makes the database behavior easier to see.

<br>

## 14. Common mistakes

1. **Thinking `READ COMMITTED` means a transaction sees one fixed snapshot.** In PostgreSQL, each statement gets a new snapshot at this level.
2. **Thinking `REPEATABLE READ` prevents every possible concurrency anomaly.** PostgreSQL's implementation is stronger than the SQL standard minimum, but it is not equivalent to `SERIALIZABLE`.
3. **Thinking `SERIALIZABLE` means transactions cannot run concurrently.** They can. PostgreSQL detects conflicts and may abort a transaction.
4. **Assuming PostgreSQL supports dirty reads at `READ UNCOMMITTED`.** PostgreSQL treats that level as `READ COMMITTED`.
5. **Assuming an inner `REQUIRED` method can change the isolation of an existing transaction.** It normally joins the existing transaction.
6. **Thinking stronger isolation automatically fixes every booking design.** You still need correct SQL operations, constraints, and locking where appropriate.
7. **Forgetting to handle serialization failures.** If you use `SERIALIZABLE`, your application may need to retry the entire transaction.
8. **Testing with only one database session.** Isolation is about interactions between concurrent transactions. Use two sessions for the experiments.

<br>

## 15. Interview questions

**1. What is transaction isolation?**

It defines what concurrent transactions are allowed to see and how their operations interact.

**2. What are the four standard SQL isolation levels?**

`READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, and `SERIALIZABLE`.

**3. What is PostgreSQL's default isolation level?**

`READ COMMITTED`.

**4. Does PostgreSQL allow dirty reads?**

No. PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`.

**5. What is the main difference between `READ COMMITTED` and PostgreSQL `REPEATABLE READ`?**

`READ COMMITTED` gets a new snapshot for each statement. `REPEATABLE READ` uses a stable transaction snapshot.

**6. Does PostgreSQL `REPEATABLE READ` prevent phantom reads?**

Yes. PostgreSQL's implementation prevents phantom reads, although the SQL standard permits them at this level.

**7. What is the goal of `SERIALIZABLE`?**

To make the outcome of concurrent transactions equivalent to some serial execution order.

**8. Can a serializable transaction fail even if the SQL statement itself is valid?**

Yes. PostgreSQL may abort a transaction with a serialization failure to preserve serializability.

**9. How do you set an isolation level in Spring?**

Use the `isolation` attribute of `@Transactional`, such as `isolation = Isolation.REPEATABLE_READ`.

**10. Does `@Transactional(isolation = ...)` necessarily change an already-running transaction?**

No. A method joining an existing transaction with `REQUIRED` normally participates in that transaction's isolation level.

<br>

## 16. How this applies to Turf

For a Turf booking request, you need to think about what happens when multiple customers interact with the same slot at nearly the same time.

Isolation level is one part of the solution, but it is not the whole solution.

A practical approach will combine several database mechanisms:

- Transactions to group related database operations.
- Constraints to prevent invalid states.
- Atomic SQL updates to avoid unsafe read-then-write patterns.
- Row-level locks when an operation needs to coordinate around a specific row.
- Appropriate isolation levels for the consistency guarantees required.

We'll study the specific concurrency anomalies in the next lesson, then learn how to prevent lost updates and other problems with concrete SQL and Spring Boot examples.

For now, remember:

**`READ COMMITTED` gives each statement a fresh committed snapshot. PostgreSQL `REPEATABLE READ` gives a transaction a stable snapshot. `SERIALIZABLE` aims for the effect of transactions running one at a time and may abort conflicting transactions to guarantee it.**

<br>

**Lesson complete.**
