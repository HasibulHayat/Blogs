# Phase 6 — Lesson 13: Transaction Performance and Concurrency Testing

<br>

## 1. What are we learning?

You now understand many of the tools PostgreSQL and Spring Boot provide for safe concurrent database operations:

- Transactions and isolation levels.
- Atomic SQL updates.
- Optimistic and pessimistic locking.
- Database constraints.
- Deadlocks.
- PostgreSQL MVCC.
- Advanced locking options such as `NOWAIT` and `SKIP LOCKED`.

But knowing how to make a transaction correct is only part of the job.

You also need to know whether it performs well when many requests arrive together.

A transaction can be correct but still be slow. For example:

- It may hold locks for too long.
- It may wait for another transaction.
- It may use a database connection for a long time.
- Too many requests may compete for a small connection pool.
- A query may scan far more rows than necessary.
- A concurrency test may pass once but fail under heavier load.

In this lesson, we will learn how to measure and investigate these problems.

By the end, you should understand:

1. Why transaction duration matters.
2. How connection pools affect database concurrency.
3. How to recognize lock waits and slow transactions.
4. How to inspect PostgreSQL activity.
5. How to write meaningful concurrent integration tests.
6. How to measure throughput and latency.
7. How to run a basic load test and interpret the results.
8. How to think about database performance in the Turf project.

<br>

## 2. Correctness and performance are different

Imagine your booking endpoint receives 100 concurrent requests.

Your implementation uses a database constraint to guarantee that only one active booking can exist for a particular slot.

That is good: the database protects the business rule.

But suppose each request takes 8 seconds to finish.

The system may be correct, but it is not performing well.

Think about two separate questions:

**Correctness:**

- Can two customers book the same slot?
- Can a failed transaction leave partial data?
- Are constraints and locking rules respected?

**Performance:**

- How long does a booking request take?
- How many requests can the system process per second?
- How many requests are waiting for a connection?
- How long are transactions holding locks?
- Does latency increase sharply under load?

You need to measure both. A fast system that creates duplicate bookings is broken. A correct system that becomes unusably slow under ordinary traffic also needs work.

<br>

## 3. Why transaction duration matters

A transaction may hold database locks and a connection while it is running.

Consider this example:

```java
@Transactional
public void createBooking(Long slotId) {

    TurfSlot slot = slotRepository.findByIdForUpdate(slotId)
            .orElseThrow();

    if (slot.getStatus() != SlotStatus.AVAILABLE) {
        throw new IllegalStateException("Slot unavailable");
    }

    // Imagine this takes 5 seconds.
    paymentClient.chargeCustomer();

    slot.setStatus(SlotStatus.BOOKED);
}
```

This is a poor transaction design for several reasons:

1. The database transaction remains open while the remote call runs.
2. The database connection remains occupied.
3. The row lock can remain held during the remote call.
4. Other requests that need the same row may wait.
5. If the external service is slow, database resources remain occupied longer.

A better principle is:

**Keep database transactions short and focused on database work.**

For example, do not put a slow external API call inside a transaction just because it is part of the same business workflow.

Payment coordination, retries, and recovery across external systems are larger topics that belong to Phase 7. For this lesson, focus on reducing unnecessary time spent inside database transactions.

<br>

## 4. What is a database connection pool?

Your Spring Boot application does not normally open a brand-new database connection for every SQL statement.

Instead, it uses a connection pool.

A connection pool maintains a collection of reusable database connections.

When a request needs the database:

1. The application asks the pool for a connection.
2. The pool provides an available connection.
3. The application performs database work.
4. The connection is returned to the pool when it is no longer needed.

Spring Boot applications commonly use HikariCP as the JDBC connection pool.

### Why do we need a pool?

Opening a new database connection has overhead.

Reusing connections is generally more efficient.

A pool also limits how many database connections one application instance can use simultaneously.

### A simple example

Suppose your pool allows 10 connections.

- Request A gets connection 1.
- Request B gets connection 2.
- Other requests continue acquiring available connections.
- Once all 10 are occupied, another request must wait until a connection becomes available.

That waiting time can contribute to request latency.

<br>

## 5. Connection pool size: bigger is not always better

Imagine you increase your pool from 10 connections to 100 connections.

Does that automatically make your application faster?

No.

The database has limited CPU, memory, disk throughput, and capacity to execute work concurrently.

Too many active connections can increase:

- Context switching.
- Memory usage.
- Database contention.
- Lock competition.
- Query scheduling overhead.

A larger pool can sometimes make performance worse.

The right pool size depends on:

- Database capacity.
- Application instance count.
- Query duration.
- Number of concurrent requests.
- Other applications sharing the database.
- The amount of work each request performs.

### Multiple application instances

Remember that the connection pool is normally local to each application instance.

Suppose you run three Spring Boot instances, each configured with a maximum pool size of 20.

Your application fleet may be able to open up to 60 connections to the database.

You must consider the total across all instances, not just the setting on one instance.

<br>

## 6. Configure and inspect HikariCP

Spring Boot commonly uses HikariCP automatically when the relevant JDBC/JPA dependencies are present.

You can configure its pool in `application.yml`:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
```

Let's understand the settings:

| Setting | Meaning |
|---|---|
| `maximum-pool-size` | Maximum number of connections in the pool |
| `minimum-idle` | Target minimum number of idle connections |
| `connection-timeout` | How long a caller waits to borrow a connection before failing |
| `idle-timeout` | How long an idle connection may remain before being eligible for removal |
| `max-lifetime` | Maximum lifetime of a pooled connection before it is replaced |

These are example values for learning, not recommended production values for every application.

Do not tune a pool by guessing. Measure the workload and monitor both the application and database.

<br>

## 7. Understand the different kinds of waiting

A slow request might be waiting for several different reasons.

It is important to identify which resource is causing the wait.

### A. Waiting for a connection

The application wants a JDBC connection, but the pool has no available connection.

This is an application-side connection-pool wait.

### B. Waiting for a database lock

The request has a connection and has sent SQL, but PostgreSQL cannot proceed because another transaction holds a conflicting lock.

This is a database lock wait.

### C. Waiting for query execution

The query is running but takes a long time because it scans many rows, performs expensive joins, sorts large results, or waits on storage.

### D. Waiting for an external service

The request is waiting for a payment provider, notification service, or another remote dependency.

This is not a database lock wait, even if it happens while a database transaction is open.

The solution depends on the type of wait. Increasing the connection pool will not fix a poorly indexed query or a slow payment provider.

<br>

## 8. Inspect PostgreSQL activity

PostgreSQL provides the `pg_stat_activity` view to inspect database sessions.

Run:

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    wait_event_type,
    wait_event,
    xact_start,
    query_start,
    query
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY query_start;
```

Useful columns:

- `pid`: PostgreSQL process ID.
- `usename`: database user.
- `application_name`: application name, if configured by the client.
- `state`: session state.
- `wait_event_type`: broad category of a wait.
- `wait_event`: specific wait event.
- `xact_start`: time the current transaction began.
- `query_start`: time the current query began.
- `query`: current or most recent query, depending on session state.

### Find long-running active queries

```sql
SELECT
    pid,
    now() - query_start AS query_duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE datname = current_database()
  AND state = 'active'
ORDER BY query_start;
```

This is a useful starting point when investigating a slow endpoint.

### Find sessions with long-running transactions

```sql
SELECT
    pid,
    now() - xact_start AS transaction_duration,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE datname = current_database()
  AND xact_start IS NOT NULL
ORDER BY xact_start;
```

Long-running transactions deserve attention because they can hold locks and keep old MVCC row versions relevant.

Be careful when sharing diagnostic output: query text and connection metadata can contain sensitive information.

<br>

## 9. Inspect blocked sessions and blockers

PostgreSQL provides `pg_blocking_pids()` to identify sessions blocking another session.

For example:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocker.pid AS blocker_pid,
    blocker.query AS blocker_query
FROM pg_stat_activity AS blocked
JOIN LATERAL unnest(pg_blocking_pids(blocked.pid))
    AS blocking_pid(pid) ON TRUE
JOIN pg_stat_activity AS blocker
    ON blocker.pid = blocking_pid.pid;
```

This query helps answer:

- Which session is waiting?
- Which session is blocking it?
- What queries are involved?

This is especially useful when a booking endpoint is slow because another transaction is holding a slot lock.

<br>

## 10. Query performance: use EXPLAIN

Sometimes a request is slow because the query itself is inefficient.

PostgreSQL provides `EXPLAIN` to show the query plan.

For example:

```sql
EXPLAIN
SELECT *
FROM booking
WHERE user_id = 100;
```

This shows the plan PostgreSQL expects to use.

To execute the query and include actual timing and row counts:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM booking
WHERE user_id = 100;
```

Important:

`EXPLAIN ANALYZE` actually executes the query.

Be cautious with statements that modify data. Do not casually run `EXPLAIN ANALYZE` on production `UPDATE` or `DELETE` statements.

Look at:

- Whether PostgreSQL uses an index scan or sequential scan.
- Estimated rows compared with actual rows.
- Actual execution time.
- Buffer hits and reads.
- Expensive sorts, joins, or repeated scans.

An index is not automatically beneficial for every query. It should support real query patterns and be evaluated with measurements.

<br>

## 11. Write meaningful concurrent integration tests

A normal unit test often calls a service method once.

That does not prove your application is safe when multiple transactions run at the same time.

For database concurrency, you need tests that use a real PostgreSQL database and execute competing operations concurrently.

A useful test should:

1. Prepare a known database state.
2. Start multiple workers.
3. Coordinate their start so they compete at nearly the same time.
4. Call the actual application operation.
5. Wait for every worker to finish.
6. Verify the final database state.
7. Clean up the test data.

### Example: concurrent booking test

Suppose only one active booking is allowed for a slot.

Your test should send two concurrent booking attempts for the same slot.

Expected outcome:

- Exactly one attempt succeeds.
- The other attempt is rejected as a conflict.
- The database contains exactly one active booking for that slot.

The most important assertion is not merely that one HTTP request failed.

You must inspect the final database state and verify the business invariant.

<br>

## 12. Example JUnit concurrency test structure

Here is a simplified example using `ExecutorService` and `CountDownLatch`.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class BookingConcurrencyTest {

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void onlyOneRequestCanBookTheSameSlot() throws Exception {

        Long slotId = 25L;

        int numberOfRequests = 2;

        ExecutorService executor =
                Executors.newFixedThreadPool(numberOfRequests);

        CountDownLatch ready =
                new CountDownLatch(numberOfRequests);

        CountDownLatch start =
                new CountDownLatch(1);

        List<Future<ResponseEntity<String>>> futures =
                new ArrayList<>();

        try {
            for (int i = 0; i < numberOfRequests; i++) {

                futures.add(executor.submit(() -> {

                    ready.countDown();
                    start.await();

                    return restTemplate.postForEntity(
                            "/api/bookings/" + slotId,
                            null,
                            String.class
                    );
                }));
            }

            ready.await();
            start.countDown();

            for (Future<ResponseEntity<String>> future : futures) {
                ResponseEntity<String> response =
                        future.get(10, TimeUnit.SECONDS);

                System.out.println(response.getStatusCode());
            }

            // Add assertions for:
            // 1. Exactly one successful response.
            // 2. One conflict response.
            // 3. Exactly one active booking in PostgreSQL.

        } finally {
            executor.shutdownNow();
        }
    }
}
```

This is a test structure, not a complete copy-and-run test for every project.

You must adapt:

- Endpoint path.
- Authentication requirements.
- Request body.
- Test data setup.
- Expected success and conflict status codes.
- Database verification query.

For stronger tests, use a real PostgreSQL instance, for example through Testcontainers, rather than relying on an in-memory database with different locking behavior.

Also ensure each worker uses its own request and transaction. Do not share a JPA `EntityManager` or persistence context across worker threads.

<br>

## 13. Why H2 is not enough for PostgreSQL concurrency testing

H2 is useful for many fast tests.

But your production database is PostgreSQL.

Different databases can have different behavior for:

- Isolation levels.
- Row locks.
- Lock timeouts.
- `NOWAIT`.
- `SKIP LOCKED`.
- MVCC implementation.
- Constraint handling.
- Deadlock detection.

A concurrency test passing on H2 does not prove the same behavior will work on PostgreSQL.

For database-specific concurrency behavior, test against PostgreSQL.

Testcontainers is one practical way to run a temporary PostgreSQL database for integration tests.

The goal is not to test every simple repository method against a container. Use PostgreSQL integration tests for the behaviors that depend on PostgreSQL semantics.

<br>

## 14. Measure throughput and latency

When testing concurrent requests, do not look only at whether requests succeeded.

Measure performance too.

### Throughput

Throughput tells you how much work the system completes in a period.

For an HTTP API, a common measure is requests per second (RPS).

For example:

```text
Completed requests: 600
Test duration: 30 seconds

Throughput = 600 / 30
            = 20 requests per second
```

### Latency

Latency measures how long an individual request takes.

Useful measurements include:

- Average latency.
- Median latency (p50).
- 95th percentile latency (p95).
- 99th percentile latency (p99).
- Error rate.

Why are percentiles useful?

Imagine:

- Most booking requests finish in 100 ms.
- A small number take 5 seconds.

The average might hide the fact that some users experience very slow requests.

The p95 tells you the latency below which 95% of requests completed. The p99 tells you the corresponding value for 99% of requests.

### Example result

| Metric | Example |
|---|---:|
| Requests completed | 1,000 |
| Test duration | 20 seconds |
| Throughput | 50 requests/second |
| p50 latency | 120 ms |
| p95 latency | 650 ms |
| p99 latency | 1,800 ms |
| Error rate | 1% |

These numbers are illustrative, not a performance target for Turf.

<br>

## 15. Run a basic load test

A load test sends requests to your application to observe how it behaves under a chosen level of traffic.

You can use tools such as:

- k6
- Apache JMeter
- Gatling

For example, a simple k6 script could look like this:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    vus: 20,
    duration: '30s',
};

export default function () {
    const response = http.get('http://localhost:8080/api/turfs');

    check(response, {
        'status is 200': (r) => r.status === 200,
    });

    sleep(1);
}
```

This example sends requests to a read endpoint.

To test booking concurrency, you need a separate script and controlled test data. Be careful not to let every virtual user repeatedly book the same slot unless that contention is exactly what you intend to test.

A useful load-testing progression is:

1. Start with a small number of concurrent users.
2. Increase the load gradually.
3. Observe throughput and latency.
4. Watch application and database metrics.
5. Identify where latency or errors increase sharply.
6. Repeat after making one targeted improvement.

Do not run load tests against production without an approved plan. They can create real load and may create real bookings or other data changes.

<br>

## 16. What should you monitor?

For a Spring Boot application using PostgreSQL, useful metrics include:

### Application

- HTTP request count.
- HTTP latency percentiles.
- HTTP error rate.
- Active request count.
- JVM CPU and memory.
- Garbage collection activity.
- Executor thread-pool activity, if background work is used.

### Connection pool

- Active connections.
- Idle connections.
- Maximum pool size.
- Pending threads waiting for a connection.
- Connection acquisition timeouts.

### PostgreSQL

- Active sessions.
- Long-running transactions.
- Lock waits.
- Deadlocks.
- Slow queries.
- Query execution time.
- Database CPU and storage activity.
- Connection count.

Spring Boot Actuator and Micrometer can expose application metrics. PostgreSQL's statistics views provide database-side visibility.

Do not collect every metric without a purpose. Start with metrics that help answer a concrete question.

<br>

## 17. Practical project: Turf Database Performance Laboratory

This is your main practical exercise for Lesson 13.

Use your Turf booking API and a PostgreSQL database.

### Part A — Establish a baseline

Choose a representative endpoint, such as:

```text
GET /api/turfs
```

Run a small load test.

Record:

- Number of concurrent users.
- Total requests.
- Throughput.
- p50 latency.
- p95 latency.
- p99 latency.
- Error rate.

### Part B — Test booking contention

Prepare one available slot.

Send multiple concurrent booking attempts for that same slot.

Verify:

- The database invariant remains correct.
- The number of successful bookings is correct.
- Conflict responses are handled properly.
- Latency under contention is recorded.

### Part C — Inspect connection pool behavior

Temporarily use a small pool in your local test environment.

Send enough concurrent requests to create connection contention.

Observe:

- Whether requests wait for connections.
- Whether connection acquisition timeouts occur.
- Whether the database is actually busy or the application is waiting for pool capacity.

Restore sensible settings after the experiment.

### Part D — Investigate a slow transaction

In a test environment, deliberately keep a transaction open.

While it is open:

- Inspect `pg_stat_activity`.
- Check transaction start time.
- Observe lock waits from another session.
- See what happens when the transaction commits or rolls back.

Do not perform this experiment against production data.

### Part E — Inspect a slow query

Choose a query used by your booking or dashboard API.

Run:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM booking
WHERE user_id = 100;
```

Inspect the plan.

If you believe an index is needed, create or adjust it in your development database and compare the measured plan and timing.

Do not add indexes blindly. Indexes also consume storage and add work to inserts, updates, and deletes.

### Part F — Compare before and after

Change one thing at a time.

For example:

- Shorten a transaction.
- Add an index that supports a real query.
- Reduce unnecessary database queries.
- Adjust a connection-pool setting.
- Improve a locking strategy.

Run the same test again and compare the measurements.

The goal is to learn how to prove that an optimization helped, not just assume it did.

<br>

## 18. Common mistakes

### Mistake 1: Increasing the connection pool whenever requests are slow

The bottleneck might be the database, a lock wait, an inefficient query, or an external service. A larger pool can make database contention worse.

### Mistake 2: Keeping transactions open during remote calls

This can hold connections and locks for longer than necessary.

### Mistake 3: Testing concurrency only with H2

Use PostgreSQL for tests that depend on PostgreSQL locking, isolation, or SQL behavior.

### Mistake 4: Measuring only average latency

p95 and p99 can reveal slow experiences that an average hides.

### Mistake 5: Testing only whether requests return success

Verify the final database state and the business invariants.

### Mistake 6: Optimizing without a baseline

Measure before and after. Otherwise, you cannot reliably tell whether the change improved performance.

### Mistake 7: Running load tests against production casually

Load tests can consume real resources and mutate real data. Use an isolated environment and controlled test data.

<br>

## 19. Interview questions

**Q1. Why should database transactions be short?**

Long transactions can hold connections and locks for longer, increase contention, and keep old MVCC row versions relevant.

**Q2. What is a connection pool?**

A connection pool manages reusable database connections so the application does not need to create a new connection for every operation.

**Q3. Does increasing the connection pool always improve performance?**

No. Too many connections can increase database contention and resource usage. Pool size must be measured against database capacity and workload.

**Q4. What is the difference between a connection-pool wait and a database lock wait?**

A connection-pool wait happens before the application obtains a database connection. A database lock wait happens after a database session requests a lock it cannot acquire immediately.

**Q5. What is throughput?**

The amount of work completed per unit of time, often measured as requests per second for an API.

**Q6. What is p95 latency?**

The latency value below which 95% of measured requests completed.

**Q7. Why should PostgreSQL concurrency tests run against PostgreSQL?**

Different databases implement isolation, locking, and SQL features differently. Testing against PostgreSQL verifies the behavior of the database you actually use.

**Q8. What does EXPLAIN ANALYZE do?**

It executes a query and reports the actual execution plan and measurements, including timing and row counts.

**Q9. How can you find sessions blocked by other sessions?**

Use PostgreSQL activity and lock information, including `pg_stat_activity`, `pg_locks`, and `pg_blocking_pids()`.

**Q10. What should you verify in a concurrent booking test?**

That the expected requests succeed or fail and, most importantly, that the final database state respects the booking invariant.

<br>

## 20. How this lesson applies to Turf

As Turf grows, you will need to understand not only whether a booking operation is safe, but also how it behaves under real traffic.

For example:

- Do customers wait too long when many people book popular slots?
- Are database connections exhausted?
- Are transactions holding locks for too long?
- Are dashboard queries scanning too much data?
- Does p95 latency increase sharply when traffic rises?
- Do background workers compete with customer requests for database connections?

For your project, build these habits:

- Measure before optimizing.
- Keep transactions short.
- Monitor connection-pool usage.
- Inspect PostgreSQL lock waits and long-running transactions.
- Test concurrency against PostgreSQL.
- Verify final database state, not only HTTP responses.
- Track throughput and latency percentiles.
- Change one performance variable at a time and measure again.

This lesson completes the core theory and practical engineering topics in Phase 6 before the final project.

You now have the tools to design, test, and investigate database concurrency problems in a Spring Boot application.
