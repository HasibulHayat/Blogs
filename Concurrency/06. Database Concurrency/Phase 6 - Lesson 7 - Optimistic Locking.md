# Phase 6 — Lesson 7: Optimistic Locking

<br>

## 1. What are we learning?

In the previous lesson, you learned how lost updates happen and how atomic SQL updates can prevent certain read-modify-write races.

Now let's learn another important database concurrency technique:

**Optimistic locking.**

Imagine two administrators are editing the same turf's details.

- Admin A opens the turf record.
- Admin B opens the same record.
- Admin A changes the turf name and saves.
- Admin B changes the price and saves using the old version of the record.

Without protection, Admin B's update might overwrite Admin A's change.

Optimistic locking helps detect that the record changed after someone read it.

By the end of this lesson, you'll understand:

- What optimistic locking is.
- Why it uses a version number.
- How JPA's `@Version` works.
- What happens when two transactions update the same entity.
- How to handle optimistic locking failures.
- When optimistic locking is useful in Turf.
- How to test it with concurrent requests.

<br>

## 2. First, understand the problem

Suppose your database contains this turf record:

| id | name | price | version |
|---|---|---:|---:|
| 10 | Green Arena | 1500 | 0 |

Two administrators load this record.

Admin A sees:

```text
Name: Green Arena
Price: 1500
Version: 0
```

Admin B sees the same data:

```text
Name: Green Arena
Price: 1500
Version: 0
```

Now they make different changes.

- Admin A changes the name to `Green Arena Plus`.
- Admin B changes the price to `1800`.

Admin A saves first.

The database now contains:

| id | name | price | version |
|---|---|---:|---:|
| 10 | Green Arena Plus | 1500 | 1 |

But Admin B still has the old entity in memory, with version `0`.

If Admin B saves without concurrency protection, the update could overwrite data based on stale information.

This is the kind of situation optimistic locking is designed to detect.

<br>

## 3. What is optimistic locking?

Optimistic locking assumes that conflicts are relatively uncommon.

Instead of locking a database row every time someone reads it, the application allows multiple transactions to read the same record.

When a transaction tries to update the record, the database checks whether the record has changed since it was read.

If it has not changed, the update succeeds.

If it has changed, the update fails instead of silently overwriting the newer data.

The basic idea:

1. Read the row and its version.
2. Make changes in memory.
3. Update the row only if its version is still the version you originally read.
4. Increase the version after a successful update.

A version number acts like a small change counter.

<br>

## 4. How does the version number work?

Let's use the same record:

| id | name | price | version |
|---|---|---:|---:|
| 10 | Green Arena | 1500 | 0 |

Both administrators read version `0`.

Admin A changes the name and saves.

Conceptually, the database update looks like:

```sql
UPDATE turf
SET name = 'Green Arena Plus',
    version = 1
WHERE id = 10
  AND version = 0;
```

One row is updated, so Admin A succeeds.

Now the database version is `1`.

Admin B tries to save using the version it originally read: `0`.

Conceptually, the update is:

```sql
UPDATE turf
SET price = 1800,
    version = 1
WHERE id = 10
  AND version = 0;
```

But the row's current version is `1`, not `0`.

The `WHERE` condition matches no row.

The update affects zero rows, which tells JPA that the entity was changed by someone else.

JPA reports an optimistic locking failure rather than silently overwriting the newer record.

**The version check is what detects the conflict.**

<br>

## 5. Implement optimistic locking with JPA `@Version`

JPA makes optimistic locking straightforward.

Add a field annotated with `@Version` to your entity.

```java
@Entity
public class Turf {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private BigDecimal price;

    @Version
    private Long version;

    protected Turf() {
    }

    public Turf(String name, BigDecimal price) {
        this.name = name;
        this.price = price;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public void updateName(String name) {
        this.name = name;
    }

    public void updatePrice(BigDecimal price) {
        this.price = price;
    }
}
```

The important line is:

```java
@Version
private Long version;
```

JPA uses this field to detect conflicting updates.

You should not manually increment or change this field. The persistence provider manages it.

### What types can be used?

Common version field types include:

- `int`
- `Integer`
- `long`
- `Long`
- `short`
- `Short`
- `java.sql.Timestamp`

A numeric version is a simple and common choice.

<br>

## 6. What happens when an entity is updated?

Suppose your service looks like this:

```java
@Service
public class TurfService {

    private final TurfRepository turfRepository;

    public TurfService(TurfRepository turfRepository) {
        this.turfRepository = turfRepository;
    }

    @Transactional
    public void updatePrice(Long turfId, BigDecimal newPrice) {

        Turf turf = turfRepository.findById(turfId)
                .orElseThrow();

        turf.updatePrice(newPrice);
    }
}
```

Notice that we did not call `save()`.

Why?

Because the entity is managed by the JPA persistence context.

When the transaction commits, Hibernate detects that the entity changed and generates an update.

Conceptually, the SQL resembles:

```sql
UPDATE turf
SET price = ?,
    version = version + 1
WHERE id = ?
  AND version = ?;
```

If the expected version matches, the update succeeds and the version increases.

If it does not match, the update affects no row and Hibernate reports an optimistic locking conflict.

The exact SQL can vary depending on the database, identifier strategy, and Hibernate version, but the version check is the important behavior.

<br>

## 7. What exception do you get?

When an optimistic locking conflict occurs, JPA or Spring may expose an exception such as:

```text
jakarta.persistence.OptimisticLockException
```

or:

```text
org.springframework.orm.ObjectOptimisticLockingFailureException
```

The exact exception visible to your application depends on where the failure occurs and how Spring translates persistence exceptions.

You should normally handle this as a conflict, not as an unexpected server crash.

For example, a REST API might return:

```http
HTTP/1.1 409 Conflict
```

With a response such as:

```json
{
  "message": "This turf was modified by another user. Please refresh and try again."
}
```

A `409 Conflict` is often appropriate because the requested update conflicts with the current resource state.

### Important

The optimistic locking failure may occur during a flush or transaction commit, not necessarily on the line where you changed the entity.

Hibernate often delays SQL execution until flush time.

That means a `try/catch` around only the setter call may not catch the failure.

<br>

## 8. Handling optimistic locking failures in Spring Boot

A simple approach is to handle the exception in a global exception handler.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ObjectOptimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handleOptimisticLocking(
            ObjectOptimisticLockingFailureException exception
    ) {
        Map<String, String> body = Map.of(
                "message",
                "This record was modified by another request. Please refresh and try again."
        );

        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(body);
    }
}
```

Depending on your application and persistence setup, you may also need to handle JPA's `OptimisticLockException`.

Keep the API response understandable. The client can refresh the record and let the user review the latest data before trying again.

<br>

## 9. Optimistic locking vs pessimistic locking

You will study pessimistic locking in the next lesson. For now, understand the high-level difference.

### Optimistic locking

- Allows multiple transactions to read the same row.
- Does not hold a row lock just because a record was read.
- Checks the version when updating.
- Rejects a conflicting update.

### Pessimistic locking

- Acquires a database lock when the transaction reads the row using a locking query.
- Other transactions that need conflicting access may have to wait.
- Coordinates access before the update happens.

| Feature | Optimistic locking | Pessimistic locking |
|---|---|---|
| Main idea | Detect conflict at update time | Lock row while working |
| Typical mechanism | `@Version` | `SELECT ... FOR UPDATE` |
| Readers | Usually do not block one another | Depends on lock mode and query |
| Conflict result | Update fails | Other transactions may wait |
| Good fit | Conflicts are relatively uncommon | Contention is expected or coordination is required |

Neither technique is always better. Choose based on the operation and contention pattern.

<br>

## 10. When should Turf use optimistic locking?

Optimistic locking is useful when users may edit the same record, but simultaneous edits are relatively uncommon.

Examples:

### Turf profile editing

Two administrators might edit:

- Turf name.
- Description.
- Facilities.
- Base price.
- Operating hours.

You may want to detect when one administrator is editing an outdated version.

### Booking administration

An administrator may change a booking's status while another administrator is editing the same booking.

A version field can help prevent stale updates from silently overwriting newer changes.

### Inventory or configuration

If multiple staff members edit a limited resource's configuration, version checking can detect conflicting updates.

### Is optimistic locking enough to prevent double booking?

Not by itself in every booking design.

For example, if the booking operation is based on a shared slot row, a conditional update or a suitable locking strategy may be more direct.

Also, if your schema represents bookings as separate rows, a database uniqueness constraint may be essential to prevent two bookings for the same turf and time interval.

Optimistic locking is a tool, not a replacement for all database constraints.

<br>

## 11. Practical project — reproduce an optimistic locking conflict

Let's build a small experiment in your Spring Boot project.

Use your existing `Turf` entity or create a simple test entity.

### Step A — Add `@Version`

```java
@Version
private Long version;
```

Let Hibernate create or update the database schema through your normal migration process. In a real project, use a database migration to add the version column.

For example, a PostgreSQL migration might contain:

```sql
ALTER TABLE turf
ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

Adjust the table name and migration style to match your project.

### Step B — Create an update service

```java
@Service
public class TurfAdminService {

    private final TurfRepository repository;

    public TurfAdminService(TurfRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public void changePrice(Long turfId, BigDecimal newPrice) {
        Turf turf = repository.findById(turfId)
                .orElseThrow();

        turf.updatePrice(newPrice);
    }
}
```

### Step C — Simulate two administrators

The important part is that both transactions must load the same version before either one commits.

Conceptually:

1. Transaction A loads turf version `0`.
2. Transaction B loads turf version `0`.
3. Transaction A changes the price and commits. The version becomes `1`.
4. Transaction B tries to update using version `0`.
5. Transaction B fails with an optimistic locking exception.

You can reproduce this with two separate requests, two threads, or a carefully coordinated integration test.

<br>

## 12. Practical integration test idea

A useful test should coordinate two transactions so both read the same version before either updates.

The following is a conceptual outline, not a complete drop-in test:

```java
// Transaction A:
// 1. Load Turf.
// 2. Signal that it has loaded the entity.
// 3. Wait for Transaction B to load.
// 4. Update and commit.

// Transaction B:
// 1. Load the same Turf before A commits.
// 2. Signal that it has loaded the entity.
// 3. Wait for Transaction A to commit.
// 4. Update and attempt to commit.
// 5. Assert an optimistic locking failure.
```

Use separate transactions and separate persistence contexts. Do not load the entity twice inside one persistence context and assume you have simulated two independent users.

A robust test can use `CountDownLatch` to coordinate the two worker threads.

Also remember:

- Do not wrap the entire test in one test-managed transaction if the worker transactions need to commit independently.
- Ensure each worker uses its own transaction.
- Wait for both workers to finish before asserting the result.
- Verify that the first update remains in the database.
- Verify that the second update was rejected.

<br>

## 13. Important pitfalls

1. **Forgetting `@Version`.** Without a version field, JPA cannot perform this version-based conflict check.
2. **Manually changing the version field.** Let Hibernate manage it.
3. **Assuming the conflict occurs at the setter.** It often appears during flush or commit.
4. **Catching only around the entity modification.** The exception may be raised later at transaction completion.
5. **Retrying blindly.** A retry may overwrite a user's intended changes. Often the correct response is to ask the user to refresh and review.
6. **Using optimistic locking as a replacement for unique constraints.** It protects updates to a versioned entity; it does not enforce every business rule across separate rows.
7. **Testing inside one persistence context.** Use separate transactions and persistence contexts to simulate independent users.
8. **Assuming optimistic locking prevents all double bookings.** Choose a database strategy that matches the actual slot and booking schema.

<br>

## 14. Interview questions

**1. What is optimistic locking?**

A concurrency-control technique that allows transactions to work without holding a lock for the entire read period, then checks whether the data changed before accepting an update.

**2. How does JPA implement optimistic locking?**

Usually through a field annotated with `@Version`.

**3. What happens when two transactions update the same versioned entity?**

The first successful update increments the version. The other transaction's update uses the old version and fails.

**4. Does optimistic locking lock a row when it is read?**

Not in the same way as pessimistic locking. The version is checked when an update occurs.

**5. What is `ObjectOptimisticLockingFailureException`?**

A Spring exception that can indicate an optimistic locking conflict.

**6. Why might the exception occur during commit?**

Hibernate may delay SQL execution until flush or transaction completion, when it performs the version check.

**7. What HTTP status might an API return for an optimistic locking conflict?**

Often `409 Conflict`.

**8. When is optimistic locking useful?**

When concurrent updates are possible but conflicts are relatively uncommon, such as editing turf details.

**9. Does optimistic locking replace database constraints?**

No. Constraints still enforce database-level rules such as uniqueness and valid relationships.

**10. What is the difference between optimistic and pessimistic locking?**

Optimistic locking detects conflicts when updating. Pessimistic locking acquires database locks to coordinate access before conflicting updates happen.

<br>

## 15. How this applies to Turf

Consider an administrator editing a turf's profile.

Two administrators may open the same record at the same time. You don't necessarily want to block one administrator just because the other is viewing the page.

With `@Version`:

- Both can read the record.
- The first administrator can save successfully.
- The version increases.
- The second administrator's stale update is rejected.
- The second administrator can refresh and review the latest data.

This is a good example of optimistic locking: allow normal work to proceed, but detect a conflict when it actually happens.

For high-contention booking operations, you may choose conditional updates, pessimistic locks, or database constraints depending on the exact business rule.

<br>

**Lesson complete.**
