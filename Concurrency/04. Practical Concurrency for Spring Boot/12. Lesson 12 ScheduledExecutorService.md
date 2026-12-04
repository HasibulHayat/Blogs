# Practical Concurrency for Spring Boot - Phase 4, Lesson 12 : ScheduledExecutorService

<br>

<br>

## 1. What You Will Learn

In this lesson, you will learn:

- What `ScheduledExecutorService` does.
- The difference between running a task once after a delay and running it repeatedly.
- How to use `schedule()`, `scheduleAtFixedRate()`, and `scheduleWithFixedDelay()`.
- How to cancel scheduled tasks.
- How exceptions affect repeating tasks.
- How to shut down a scheduler safely.
- How to use Spring-managed scheduling in a Spring Boot application.
- Where scheduled work can help your Turf Booking System.
- Why an in-memory scheduler is not a durable or distributed job system.

<br>

## 2. Why Do Applications Need Scheduled Tasks?

Some tasks do not need to run immediately when a user sends a request.

Your Turf application may need to:

- Send a reminder before a booking starts.
- Mark an expired temporary reservation as expired.
- Check for payment attempts that need reconciliation.
- Clean up old temporary data.
- Generate a periodic report.
- Retry a task that should be attempted later.

You could create a new thread and make it sleep before doing the work, but that is usually not a good design for application scheduling.

Java provides `ScheduledExecutorService` for scheduling tasks to run after a delay or repeatedly.

<br>

## 3. What Is ScheduledExecutorService?

`ScheduledExecutorService` is an interface in Java's Executor Framework.

It extends `ExecutorService` and adds methods for scheduling tasks.

The main methods are:

- `schedule()`
- `scheduleAtFixedRate()`
- `scheduleWithFixedDelay()`

You can create one using:

```java
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(2);
```

This creates a scheduler with 2 worker threads.

Those threads can execute scheduled tasks. If both workers are busy, another due task may need to wait until a worker becomes available.

<br>

## 4. `schedule()`: Run a Task Once After a Delay

Use `schedule()` when you want a task to run once after a specified delay.

```java
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(1);

scheduler.schedule(
        () -> System.out.println("Reminder task executed"),
        5,
        TimeUnit.SECONDS
);
```

Understand the arguments:

```java
scheduler.schedule(task, delay, timeUnit);
```

- `task`: what should be executed.
- `delay`: how long to wait before it becomes eligible to run.
- `timeUnit`: the unit for the delay.

In this example, the task becomes eligible to run after 5 seconds.

**Important:** the delay is not a promise that the task will start at the exact millisecond. It may start later if scheduler threads are busy or the JVM is under load.

<br>

### Another example: schedule a Runnable method

```java
Runnable reminderTask = () -> {
    System.out.println("Booking reminder");
};

scheduler.schedule(
        reminderTask,
        10,
        TimeUnit.MINUTES
);
```

This schedules one execution after a delay of 10 minutes.

<br>

## 5. `schedule()` With a Callable

You can also schedule a `Callable` that returns a result.

```java
ScheduledFuture<String> future = scheduler.schedule(
        () -> "Reminder prepared",
        3,
        TimeUnit.SECONDS
);
```

The task returns a `String`.

You can retrieve its result:

```java
String result = future.get();
System.out.println(result);
```

`get()` blocks until the scheduled task has completed.

The return type is `ScheduledFuture`, which extends `Future` and provides cancellation and delay-related functionality.

Do not call `get()` on a request thread if waiting would make the request unnecessarily slow.

<br>

## 6. `scheduleAtFixedRate()`: Run Repeatedly at a Fixed Rate

Use `scheduleAtFixedRate()` when you want executions to follow a fixed schedule.

```java
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(1);

scheduler.scheduleAtFixedRate(
        () -> System.out.println("Checking pending work"),
        0,
        10,
        TimeUnit.SECONDS
);
```

The arguments are:

```java
scheduleAtFixedRate(task, initialDelay, period, timeUnit);
```

- `task`: the work to execute.
- `initialDelay`: how long to wait before the first execution.
- `period`: the target interval between execution start times.
- `timeUnit`: the time unit.

Here:

- The first execution is eligible immediately because the initial delay is `0`.
- The target period is 10 seconds.

<br>

### What does fixed rate mean?

The scheduler aims to start executions according to a fixed-rate schedule.

For example, if the period is 10 seconds, the target start times are approximately:

- 0 seconds
- 10 seconds
- 20 seconds
- 30 seconds

The next execution does not run concurrently with the previous execution of the same periodic task. If one execution takes longer than the period, later executions may start late, but they do not overlap with that same periodic task.

The scheduler does not run multiple copies of the same periodic task simultaneously.

<br>

## 7. `scheduleWithFixedDelay()`: Wait After Each Execution Finishes

Use `scheduleWithFixedDelay()` when you want a delay between the end of one execution and the start of the next.

```java
scheduler.scheduleWithFixedDelay(
        () -> System.out.println("Cleaning temporary data"),
        0,
        10,
        TimeUnit.SECONDS
);
```

The arguments are:

```java
scheduleWithFixedDelay(task, initialDelay, delay, timeUnit);
```

- `task`: the work to execute.
- `initialDelay`: delay before the first execution.
- `delay`: time to wait after one execution finishes before the next begins.
- `timeUnit`: the time unit.

Suppose the task takes 4 seconds and the configured delay is 10 seconds.

The next execution starts about 10 seconds after the previous execution finishes. So the start-to-start time is about 14 seconds.

<br>

### Compare the two repeating methods

| Method | What the interval means |
|---|---|
| `scheduleAtFixedRate()` | Target interval between scheduled start times |
| `scheduleWithFixedDelay()` | Delay after one execution finishes before the next begins |

Use fixed rate when you care about a regular schedule.

Use fixed delay when you want a pause after each execution, regardless of how long the previous execution took.

<br>

## 8. Important: Repeating Tasks Do Not Overlap With Themselves

For a single periodic task submitted using `scheduleAtFixedRate()` or `scheduleWithFixedDelay()`, the next execution will not begin until the previous execution has completed.

For example:

```java
scheduler.scheduleAtFixedRate(
        () -> {
            System.out.println("Task started");
            Thread.sleep(15_000);
            System.out.println("Task finished");
        },
        0,
        5,
        TimeUnit.SECONDS
);
```

The task takes around 15 seconds, while the period is 5 seconds.

The scheduler does not start three copies of this same periodic task at once. Later executions are delayed until the current execution finishes.

However, if you submit the same work as separate independent scheduled tasks, or run it on multiple application instances, those executions can overlap. You still need appropriate coordination for shared work.

<br>

## 9. `ScheduledFuture`: Cancel a Scheduled Task

The scheduling methods return a `ScheduledFuture`.

You can use it to cancel the task.

```java
ScheduledFuture<?> future = scheduler.scheduleAtFixedRate(
        () -> System.out.println("Running periodic task"),
        0,
        5,
        TimeUnit.SECONDS
);
```

Cancel it:

```java
future.cancel(false);
```

The boolean controls whether the scheduler should interrupt the task if it is already running.

- `cancel(false)`: do not interrupt a task that has already started. Prevent future executions.
- `cancel(true)`: request interruption if the task is currently running, and prevent future executions.

Interruption is a request. The task must respond to interruption for it to stop promptly.

For a periodic task, cancellation prevents later executions from being run.

<br>

## 10. What Happens If a Repeating Task Throws an Exception?

This is extremely important.

Suppose you schedule a periodic task:

```java
ScheduledFuture<?> future = scheduler.scheduleAtFixedRate(
        () -> {
            System.out.println("Checking bookings");
            throw new RuntimeException("Unexpected failure");
        },
        0,
        10,
        TimeUnit.SECONDS
);
```

If an execution of a periodic task throws an exception, subsequent executions of that periodic task are suppressed.

In simple terms, the repeating task stops running after that failed execution.

The exception is captured by the scheduled future. You can inspect it by calling `get()` after the periodic task has completed exceptionally; this call will throw an `ExecutionException`.

<br>

### Handle exceptions inside the repeating task

```java
scheduler.scheduleAtFixedRate(
        () -> {
            try {
                checkPendingBookings();

            } catch (Exception exception) {
                // Log the failure.
                System.err.println(
                        "Booking check failed: " + exception.getMessage()
                );
            }
        },
        0,
        1,
        TimeUnit.MINUTES
);
```

This catches the failure so the scheduled execution can complete normally and future executions are not suppressed by that exception.

In production, log the exception with useful context and send failures to monitoring. Do not silently ignore errors.

<br>

## 11. Shut Down a Scheduler Safely

A scheduler uses background threads. You should shut it down when the application no longer needs it.

```java
scheduler.shutdown();
```

`shutdown()`:

- Stops accepting new tasks.
- Allows already submitted tasks to execute.
- Does not immediately interrupt running tasks.

You can wait for termination:

```java
scheduler.shutdown();

try {
    if (!scheduler.awaitTermination(30, TimeUnit.SECONDS)) {
        scheduler.shutdownNow();
    }

} catch (InterruptedException exception) {
    scheduler.shutdownNow();
    Thread.currentThread().interrupt();
}
```

`shutdownNow()` attempts to interrupt running tasks and returns tasks that were waiting to execute.

It does not guarantee that every task stops immediately. Tasks need to cooperate with interruption.

**Spring Boot note:** if Spring manages the scheduler bean, let Spring manage its lifecycle. Do not shut down a shared application scheduler from an ordinary service method.

<br>

## 12. Creating a Spring-Managed ScheduledExecutorService

In Spring Boot, you can define a scheduler bean.

```java
@Configuration
public class SchedulerConfig {

    @Bean(destroyMethod = "shutdown")
    public ScheduledExecutorService scheduledExecutorService() {
        return Executors.newScheduledThreadPool(2);
    }
}
```

Then inject it into a service:

```java
@Service
public class BookingReminderService {

    private final ScheduledExecutorService scheduler;

    public BookingReminderService(
            ScheduledExecutorService scheduler
    ) {
        this.scheduler = scheduler;
    }

    public void scheduleReminder() {

        scheduler.schedule(
                () -> sendReminder(),
                10,
                TimeUnit.MINUTES
        );
    }

    private void sendReminder() {
        System.out.println("Sending booking reminder");
    }
}
```

The configuration creates one scheduler bean. Spring injects that shared scheduler into the service.

Do not create a new scheduler every time a user makes a request. That can create too many threads and make lifecycle management difficult.

For production, configure the scheduler's shutdown and task error handling deliberately. Spring also provides its own task scheduling abstractions, which may be a better fit for application-level scheduled jobs.

<br>

## 13. Spring's `@Scheduled`

Spring Boot provides the `@Scheduled` annotation for recurring tasks.

First, enable scheduling:

```java
@Configuration
@EnableScheduling
public class SchedulingConfig {
}
```

Then define a scheduled method:

```java
@Component
public class BookingCleanupJob {

    @Scheduled(fixedRate = 60_000)
    public void cleanExpiredTemporaryData() {
        System.out.println("Checking expired temporary data");
    }
}
```

This runs the method at a fixed rate of 60,000 milliseconds, or 60 seconds.

<br>

### Fixed rate

```java
@Scheduled(fixedRate = 60_000)
public void runAtFixedRate() {
    // Work
}
```

The fixed rate is measured between scheduled start times.

<br>

### Fixed delay

```java
@Scheduled(fixedDelay = 60_000)
public void runWithFixedDelay() {
    // Work
}
```

The delay is measured from the completion of one execution to the start of the next.

<br>

### Initial delay

```java
@Scheduled(
        initialDelay = 10_000,
        fixedDelay = 60_000
)
public void runAfterStartup() {
    // Work
}
```

This waits 10 seconds before the first execution, then waits 60 seconds after each completion before running again.

**Important:** `@Scheduled` methods are not automatically distributed across your application instances. If three Spring Boot instances run the same scheduled method, all three may execute it.

<br>

## 14. Fixed Rate, Fixed Delay, and Cron

Spring supports cron expressions too.

```java
@Scheduled(cron = "0 0 2 * * *")
public void runEveryDayAtTwoAm() {
    // Work
}
```

This cron expression means the method is scheduled at 2:00 AM every day, using the scheduler's configured time zone.

You can specify a time zone:

```java
@Scheduled(
        cron = "0 0 2 * * *",
        zone = "Asia/Dhaka"
)
public void runEveryDayAtTwoAmDhakaTime() {
    // Work
}
```

Use:

- `fixedRate` for a regular target interval.
- `fixedDelay` for a delay after completion.
- `cron` for calendar-based schedules such as every day at a particular time.

For important business schedules, be explicit about the time zone. Also consider daylight-saving behavior if the application serves regions that observe it.

<br>

## 15. Turf Example: Find Bookings That Need Reminders

A simple scheduled job might periodically search for bookings that are approaching their start time and need reminders.

```java
@Component
public class BookingReminderJob {

    private final BookingReminderService reminderService;

    public BookingReminderJob(
            BookingReminderService reminderService
    ) {
        this.reminderService = reminderService;
    }

    @Scheduled(fixedDelay = 60_000)
    public void processReminders() {
        reminderService.processDueReminders();
    }
}
```

The service could query the database for due reminders:

```java
@Service
public class BookingReminderService {

    public void processDueReminders() {
        // Find reminders that are due.
        // Claim or mark work safely.
        // Send notifications.
        // Record the result.
    }
}
```

This example shows where scheduling fits. It does not provide the full reliability design by itself.

For a real booking system, make sure:

- A reminder is not sent repeatedly.
- Multiple application instances cannot process the same reminder incorrectly.
- A crash does not permanently lose a reminder.
- Failed delivery can be retried safely.
- The reminder is based on committed booking data.

A database-backed job table or transactional outbox can help make reminder processing durable.

<br>

## 16. Very Important: Multiple Spring Boot Instances

Suppose your Turf system runs three application instances.

Each instance starts this scheduled job:

```java
@Scheduled(fixedDelay = 60_000)
public void processDueReminders() {
    // Find and send due reminders.
}
```

All three instances may execute it.

That can cause duplicate work:

- Instance A finds a reminder.
- Instance B finds the same reminder.
- Instance C finds the same reminder.
- More than one instance may send the same notification.

A local scheduler does not coordinate with schedulers in other JVMs.

For work that must be processed by only one worker, use a shared coordination strategy. Common options include:

- Atomically claiming rows in the database.
- Using a distributed lock where appropriate.
- Using a message broker and competing consumers.
- Using a dedicated job scheduler designed for clustered execution.

Even with coordination, design the job to be idempotent. A retry or duplicate delivery should not create an incorrect business result.

<br>

## 17. Scheduled Tasks Are Not Durable Jobs

A scheduled task submitted to an in-memory executor exists in the running application's memory.

If the application stops or crashes:

- A pending in-memory task may be lost.
- A task that was running may be interrupted or abandoned.
- The scheduler does not automatically remember which business jobs still need to run.

This matters for Turf.

For example, if you schedule a booking reminder in memory and the application restarts before the reminder runs, the reminder may never be sent.

For important work, store the work durably in a database or message broker. A scheduler can periodically find due work, but the database or broker should preserve the work across restarts.

<br>

## 18. ScheduledExecutorService vs Spring `@Scheduled`

| Feature | `ScheduledExecutorService` | Spring `@Scheduled` |
|---|---|---|
| API style | Java code | Annotation on Spring bean method |
| One-time delayed task | Yes, with `schedule()` | Not its main use |
| Repeating task | Yes | Yes |
| Fixed rate | Yes | Yes |
| Fixed delay | Yes | Yes |
| Cron schedule | Not directly | Yes |
| Spring dependency injection | Can be injected as a bean | Works naturally on Spring beans |
| Distributed coordination | No built-in coordination | No built-in coordination |
| Durable job storage | No | No |

Use `ScheduledExecutorService` when you need to schedule tasks programmatically in Java.

Use Spring's scheduling support when you need application-level recurring methods, especially calendar-based schedules.

Neither one automatically provides durable, distributed job processing.

<br>

## 19. Common Mistakes

<br>

### Mistake 1: Confusing fixed rate with fixed delay

Fixed rate targets regular start times. Fixed delay waits after the previous execution finishes.

<br>

### Mistake 2: Assuming a task runs at the exact scheduled time

The scheduler makes a task eligible after its delay or at its target schedule. Busy worker threads and JVM load can make it start later.

<br>

### Mistake 3: Allowing an exception to escape a periodic task

An exception from a periodic task suppresses its later executions. Handle and report expected failures inside the task.

<br>

### Mistake 4: Creating a scheduler for every request

This can create excessive threads and make resource management difficult. Use a shared managed scheduler.

<br>

### Mistake 5: Forgetting to shut down a manually managed scheduler

A scheduler owns background threads. Manage its lifecycle correctly.

<br>

### Mistake 6: Assuming `@Scheduled` runs only once across the cluster

Every application instance may run its own copy of the scheduled method.

<br>

### Mistake 7: Using an in-memory scheduled task for critical business work

A process restart can lose pending tasks. Store important work durably.

<br>

### Mistake 8: Sending a reminder without checking current booking state

A booking may have been cancelled or changed after the reminder was scheduled. Recheck the relevant business state before sending.

<br>

### Mistake 9: Assuming cancellation always stops a running task

Cancellation with interruption requests that the task stop. The task must respond to interruption.

<br>

## 20. Interview Questions and Answers

<br>

### Q1. What is ScheduledExecutorService?

It is an extension of `ExecutorService` that supports delayed and periodic task execution.

<br>

### Q2. What is the difference between `schedule()` and `scheduleAtFixedRate()`?

`schedule()` runs a task once after a delay. `scheduleAtFixedRate()` runs a task repeatedly according to a target interval between start times.

<br>

### Q3. What is the difference between fixed rate and fixed delay?

Fixed rate targets regular start times. Fixed delay waits for a specified duration after one execution finishes before starting the next.

<br>

### Q4. Can executions of one periodic task overlap with each other?

No. The next execution of the same periodic task does not begin until the previous execution completes.

<br>

### Q5. What happens if a periodic task throws an exception?

Its subsequent executions are suppressed. The scheduled future completes exceptionally.

<br>

### Q6. What is ScheduledFuture?

It is a `Future` that represents a scheduled task and also provides scheduling-related methods such as delay information.

<br>

### Q7. How can you cancel a scheduled task?

Call `cancel(false)` or `cancel(true)` on its `ScheduledFuture`.

<br>

### Q8. Does `cancel(true)` guarantee that a running task stops immediately?

No. It requests interruption. The task must respond to interruption.

<br>

### Q9. Does Spring `@Scheduled` run only on one application instance?

No. Each application instance may run its own scheduled method.

<br>

### Q10. Are scheduled tasks durable?

No. Tasks submitted to an in-memory scheduler are not automatically persisted across application restarts.

<br>

## 21. Practice Questions

<br>

### Question 1

You want to run a task once after 30 seconds. Which method should you use?

**Answer:**

Use `schedule()`.

```java
scheduler.schedule(
        task,
        30,
        TimeUnit.SECONDS
);
```

<br>

### Question 2

A task should run repeatedly with a target interval of 1 minute between scheduled start times. Which method should you use?

**Answer:**

Use `scheduleAtFixedRate()`.

<br>

### Question 3

A task should wait 1 minute after each execution finishes before running again. Which method should you use?

**Answer:**

Use `scheduleWithFixedDelay()`.

<br>

### Question 4

A periodic task throws an unchecked exception. Will its next scheduled execution run normally?

**Answer:**

No. Later executions of that periodic task are suppressed unless the failure is handled so that the execution completes normally.

<br>

### Question 5

Three Spring Boot instances each run the same `@Scheduled` method. How many instances may execute that method?

**Answer:**

All three may execute it. `@Scheduled` does not provide cluster-wide coordination.

<br>

### Question 6

You scheduled a critical reminder in memory, and the application crashes before it runs. Is the reminder guaranteed to run after restart?

**Answer:**

No. The in-memory scheduled task may be lost. Important work must be stored durably and recovered after restart.

<br>

### Question 7

What is the difference between `cancel(false)` and `cancel(true)`?

**Answer:**

Both prevent future executions. `cancel(false)` does not interrupt a task that is already running. `cancel(true)` requests interruption of a running task.

<br>

## 22. System Design Questions for Turf

<br>

### Question 1: You need to send a booking reminder 30 minutes before the booking starts. Is `ScheduledExecutorService` enough?

It can schedule a one-time task in one running JVM, but that task is not durable. For a production booking system, persist the reminder work and process due reminders from durable storage or a message broker.

<br>

### Question 2: Your application runs on multiple instances. How do you prevent all instances from sending the same reminder?

Use shared work claiming or coordination, such as atomically claiming due reminder rows in the database. Also make reminder processing idempotent.

<br>

### Question 3: You need a daily cleanup task at 2:00 AM Bangladesh time. What Spring feature can you use?

Use `@Scheduled` with a cron expression and `zone = "Asia/Dhaka"`.

```java
@Scheduled(
        cron = "0 0 2 * * *",
        zone = "Asia/Dhaka"
)
public void cleanup() {
    // Cleanup work.
}
```

<br>

### Question 4: A scheduled payment reconciliation job fails once. How should the system recover?

Record enough durable state to know what remains unreconciled. Log and monitor the failure, then retry safely. The reconciliation operation should be idempotent and should not assume that a timeout means a payment failed.

<br>

### Question 5: You want a scheduled task to run every minute, but each execution sometimes takes 90 seconds. What should you consider?

A single periodic execution will not overlap with itself. Later runs may be delayed. Check whether the work is falling behind, whether the scheduler has enough capacity, and whether a durable worker queue is a better design.

<br>

### Question 6: Should a scheduled task directly send all notifications while holding a database transaction open?

Usually not. Keep database transactions short. Claim or read the work, commit the state change, and perform external calls outside the transaction with durable retry and idempotency handling.

<br>

## 23. Phase 4 Final Summary

You have now completed all 12 lessons in Phase 4: Practical Concurrency for Spring Boot.

| Lesson | Topic |
|---:|---|
| 1 | Executor Framework and ExecutorService |
| 2 | Thread Pools |
| 3 | Callable and Future |
| 4 | Future: Timeouts, Cancellation and Exceptions |
| 5 | CompletableFuture Fundamentals |
| 6 | CompletableFuture Chaining and Combining |
| 7 | CompletableFuture Exception Handling |
| 8 | Thread Pool Sizing and Rejection Policies |
| 9 | Atomic Variables and CAS |
| 10 | ConcurrentHashMap |
| 11 | Semaphore |
| 12 | ScheduledExecutorService |

The main ideas from this phase are:

- Do not create uncontrolled threads for application work.
- Use managed executors and configure their capacity.
- Understand when tasks run asynchronously and when your code blocks waiting for a result.
- Handle timeouts, cancellation, exceptions, and interruption deliberately.
- Use atomic operations and concurrent collections for the specific shared-state problems they solve.
- Use semaphores to limit simultaneous operations when appropriate.
- Use scheduled execution for delayed and recurring work.
- Remember that local threads, executors, maps, semaphores, and schedulers exist inside one JVM.
- Use the database, message broker, and distributed coordination patterns when correctness must span multiple application instances.
- Use durable storage and idempotency for important background work.

**Most important for Turf:** Java concurrency tools help you manage work inside one application instance. They do not replace database transactions, unique constraints, idempotency, durable queues, or distributed coordination.

<br>

## 24. Completion Checklist

Before considering Phase 4 complete, make sure you can:

- [ ] Explain what `ScheduledExecutorService` is.
- [ ] Schedule a one-time task with `schedule()`.
- [ ] Explain `scheduleAtFixedRate()`.
- [ ] Explain `scheduleWithFixedDelay()`.
- [ ] Choose between fixed rate and fixed delay for a use case.
- [ ] Cancel a task using `ScheduledFuture`.
- [ ] Explain how exceptions affect periodic tasks.
- [ ] Shut down a manually managed scheduler safely.
- [ ] Configure a Spring-managed scheduler.
- [ ] Use `@Scheduled` with fixed rate, fixed delay, and cron.
- [ ] Explain why scheduled tasks may run on every application instance.
- [ ] Explain why critical background work must be durable.
- [ ] Explain how scheduled work can be made safe to retry and process across multiple instances.

**Phase 4 complete.** You now have a practical foundation for using Java concurrency tools in a Spring Boot application. The next step is to apply these ideas to real Turf workflows—especially booking protection, payment processing, and reliable background jobs.
