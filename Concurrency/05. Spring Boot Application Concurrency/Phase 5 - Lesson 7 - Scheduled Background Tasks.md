# Phase 5 — Lesson 7: Scheduled Background Tasks in Spring Boot

<br>

## 1. What You Will Learn

In the previous lessons, you learned how to run work in the background using `@Async`, manage thread pools, combine asynchronous operations with `CompletableFuture`, and limit concurrent access with `Semaphore`.

Now we will learn another common requirement:

**How can your application automatically perform work at a particular time or repeatedly, without someone calling an API endpoint?**

For example, Turf may need to:

- Send a reminder before a booking starts.
- Mark expired, unpaid booking holds as expired.
- Send a daily report to the administrator.
- Run a maintenance task every night.
- Check whether a background task needs to be retried.

These are examples of **scheduled tasks**.

By the end of this lesson, you will understand Spring's scheduling support and build a small scheduled-task feature.

<br>

## 2. What Is a Scheduled Task?

A scheduled task is a method that Spring runs automatically according to a schedule.

Imagine you want to print a message every five seconds.

Without scheduling, you might write a loop:

```java
while (true) {
    doSomething();
    Thread.sleep(5000);
}
```

This is not a good way to manage application scheduling. You would be responsible for the loop, sleeping, stopping it, and handling failures.

Spring provides scheduling support so you can declare when a method should run.

A simple scheduled method looks like this:

```java
@Scheduled(fixedRate = 5000)
public void runTask() {
    System.out.println("Task is running");
}
```

This tells Spring to run the method repeatedly, with a fixed rate of 5,000 milliseconds.

But before this works, you must enable scheduling.

<br>

## 3. Enable Scheduling in Spring Boot

Add `@EnableScheduling` to your main application class:

```java
@SpringBootApplication
@EnableScheduling
public class SpringBootConcurrencyApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                SpringBootConcurrencyApplication.class,
                args
        );
    }
}
```

`@EnableScheduling` tells Spring to look for methods annotated with `@Scheduled`.

Without it, your scheduled methods will not be activated by Spring's scheduling infrastructure.

You normally enable scheduling once in your application configuration.

<br>

## 4. The Three Scheduling Options You Should Know

Spring provides several ways to define when a task should run. Start with these three:

1. `fixedRate`
2. `fixedDelay`
3. `cron`

### 4.1 fixedRate

`fixedRate` schedules executions at a regular interval.

```java
@Scheduled(fixedRate = 5000)
public void runTask() {
    System.out.println("Task started: " + System.currentTimeMillis());
}
```

The interval is measured from the scheduled start time of one execution to the scheduled start time of the next.

For example, imagine a task takes 2 seconds to finish and has a fixed rate of 5 seconds:

```text
0s       Task starts
2s       Task finishes
5s       Next scheduled start
7s       Task finishes
10s      Next scheduled start
```

The goal is to keep the starts five seconds apart.

**Important:** `fixedRate` does not mean that Spring always starts a new copy of the method while the previous execution is still running. Actual concurrency depends on the scheduler configuration and how the task is registered. With Spring Boot's default single-thread scheduler, scheduled executions share one scheduler thread, so a long-running task can delay other scheduled work.

### 4.2 fixedDelay

`fixedDelay` schedules the next execution after the previous execution has finished.

```java
@Scheduled(fixedDelay = 5000)
public void runTask() throws InterruptedException {
    System.out.println("Task started: " + System.currentTimeMillis());

    Thread.sleep(2000);

    System.out.println("Task finished: " + System.currentTimeMillis());
}
```

Here, the task takes about 2 seconds and then waits 5 seconds before the next execution.

```text
0s       Task starts
2s       Task finishes
7s       Next task starts
9s       Task finishes
14s      Next task starts
```

The delay is measured **after the previous execution completes**.

### 4.3 fixedRate vs fixedDelay

| Feature | fixedRate | fixedDelay |
|---|---|---|
| Measures interval from | Scheduled start to scheduled start | Previous completion to next start |
| Does task duration affect the interval? | It can affect whether the schedule falls behind | The delay begins after completion |
| Useful for | Regularly paced polling or periodic work | Work that should rest for a period after finishing |

A useful way to remember:

- `fixedRate`: try to keep a regular start-time rhythm.
- `fixedDelay`: wait this long after the previous run finishes.

### 4.4 cron

A cron expression lets you specify a calendar-based schedule.

For example:

```java
@Scheduled(cron = "0 0 9 * * *")
public void sendMorningReport() {
    System.out.println("Sending the 9 AM report");
}
```

This expression means: run at 9:00 AM every day, using the scheduler's configured time zone.

Spring cron expressions have six fields:

```text
second minute hour day-of-month month day-of-week
```

A few examples:

| Expression | Meaning |
|---|---|
| `0 0 9 * * *` | Every day at 9:00 AM |
| `0 30 18 * * *` | Every day at 6:30 PM |
| `0 0 0 * * *` | Every day at midnight |
| `0 */5 * * * *` | Every five minutes |
| `0 0 9 * * MON-FRI` | Weekdays at 9:00 AM |

Cron expressions are useful when the task must run at a particular time, rather than every fixed number of milliseconds.

For production tasks, be deliberate about the time zone. A server's default time zone may not be the business time zone you intend to use. Spring's `@Scheduled` supports a `zone` attribute:

```java
@Scheduled(
        cron = "0 0 9 * * *",
        zone = "Asia/Dhaka"
)
public void sendMorningReport() {
    System.out.println("Good morning, Turf admin!");
}
```

<br>

## 5. Build Your First Scheduled Task

Let's create a simple task that prints a message every five seconds.

Create this class:

`src/main/java/com/example/springbootconcurrency/service/BookingReminderScheduler.java`

```java
package com.example.springbootconcurrency.service;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class BookingReminderScheduler {

    @Scheduled(fixedRate = 5000)
    public void sendBookingReminders() {
        System.out.println(
                "Checking for upcoming bookings... "
                + Thread.currentThread().getName()
        );
    }
}
```

Let's understand it:

- `@Component`: registers this class as a Spring bean.
- `@Scheduled(fixedRate = 5000)`: asks Spring to run this method at a fixed rate of five seconds.
- `Thread.currentThread().getName()`: shows which thread is running the task.

Now start your application.

You should see the message printed repeatedly in your application console.

You do not need to call an endpoint. Spring runs the method for you.

<br>

## 6. Which Thread Runs a Scheduled Task?

This is an important concurrency detail.

Spring runs scheduled methods using a scheduler thread pool.

In a typical Spring Boot application, if you do not configure a scheduler, Spring Boot's auto-configured scheduler uses a single thread by default.

That means multiple scheduled tasks may share that one thread.

Imagine you have two tasks:

```java
@Component
public class ExampleScheduler {

    @Scheduled(fixedRate = 5000)
    public void taskA() throws InterruptedException {
        System.out.println("Task A started");
        Thread.sleep(10000);
        System.out.println("Task A finished");
    }

    @Scheduled(fixedRate = 5000)
    public void taskB() {
        System.out.println("Task B started");
    }
}
```

Task A takes 10 seconds, while its configured interval is 5 seconds.

With a single scheduler thread, Task B cannot use that same thread while Task A is running. Task B can therefore be delayed.

This is a problem if one scheduled task is slow.

**Do not assume scheduled methods run on separate threads automatically.**

<br>

## 7. Configure a Scheduler Thread Pool

You can configure a scheduler with multiple threads.

Create a configuration class:

`src/main/java/com/example/springbootconcurrency/config/SchedulingConfig.java`

```java
package com.example.springbootconcurrency.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler;

@Configuration
public class SchedulingConfig {

    @Bean
    public ThreadPoolTaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler =
                new ThreadPoolTaskScheduler();

        scheduler.setPoolSize(3);
        scheduler.setThreadNamePrefix("turf-scheduler-");
        scheduler.initialize();

        return scheduler;
    }
}
```

Now Spring has a scheduler pool with three threads available for scheduled work.

What do these lines mean?

```java
scheduler.setPoolSize(3);
```

The scheduler can use up to three scheduler threads to execute scheduled work.

```java
scheduler.setThreadNamePrefix("turf-scheduler-");
```

This makes thread names easier to recognize in logs.

You may see names such as:

```text
turf-scheduler-1
turf-scheduler-2
turf-scheduler-3
```

**Remember:** More scheduler threads allow scheduled tasks to run concurrently. They do not make a task itself automatically parallel. A single method invocation still runs on one thread unless you explicitly arrange otherwise.

Also, increasing the scheduler pool size does not coordinate tasks across multiple application instances. We will study that later.

<br>

## 8. What Happens If a Scheduled Task Throws an Exception?

Consider this:

```java
@Component
public class ReportScheduler {

    @Scheduled(fixedRate = 5000)
    public void generateReport() {
        System.out.println("Generating report");

        throw new RuntimeException("Something went wrong");
    }
}
```

A scheduled task can fail just like any other Java method.

You should not silently ignore failures. Log them with enough context, and handle expected failures appropriately.

For example:

```java
@Component
public class ReportScheduler {

    private static final Logger log =
            LoggerFactory.getLogger(ReportScheduler.class);

    @Scheduled(fixedRate = 5000)
    public void generateReport() {
        try {
            System.out.println("Generating report");

            // Generate report here

        } catch (Exception exception) {
            log.error("Failed to generate report", exception);
        }
    }
}
```

This example catches the exception so the method can finish normally from the scheduler's perspective.

In a real application, do not use a broad catch as a substitute for understanding failures. Decide which failures can be recovered from, which should be retried, and which should be reported for investigation.

<br>

## 9. Important: Scheduling Is Not Distributed

This is especially important for Turf.

Imagine you deploy your Spring Boot application on three servers:

```text
Server A
  BookingReminderScheduler

Server B
  BookingReminderScheduler

Server C
  BookingReminderScheduler
```

Each server has its own Spring application context and its own scheduler.

If all three servers run the same scheduled method, all three may perform the same work.

For example, if the task sends booking reminders, a customer might receive the same reminder more than once.

A scheduler thread pool only manages threads inside one application process.

It does not coordinate multiple servers.

Later, in the distributed-concurrency phase, we will study ways to coordinate scheduled work across application instances, including distributed locks and reliable job-processing patterns.

For now, remember:

**`@Scheduled` schedules work inside each running application instance. It does not guarantee that a task runs only once across your whole deployment.**

<br>

## 10. When Should You Use @Scheduled in Turf?

Some possible use cases:

| Turf requirement | Possible schedule |
|---|---|
| Send reminders for upcoming bookings | Every minute, or another suitable interval |
| Generate a daily admin report | Every day at a configured time |
| Find expired booking holds | Every minute |
| Run routine maintenance | During a quiet period |
| Check for pending notification retries | Periodically |

These are examples, not final production schedules. The right interval depends on the product requirements and how much delay is acceptable.

Also, a scheduled task should not blindly load every record into memory. When you add a database in a later phase, you will need to think about efficient queries, batching, transactions, and how multiple instances claim work safely.

<br>

## 11. Practical Exercises

Complete these exercises before moving to the mini-project.

### Exercise 1 — fixedRate

Create a scheduled method that prints:

```text
Checking upcoming bookings...
```

Run it every three seconds.

### Exercise 2 — fixedDelay

Create another method that:

1. Prints `Task started`.
2. Sleeps for two seconds.
3. Prints `Task finished`.

Set its fixed delay to four seconds.

Observe the time between the end of one run and the start of the next.

### Exercise 3 — cron

Create a method that runs every minute.

Use a cron expression and print the current time.

### Exercise 4 — scheduler thread pool

Create two scheduled methods:

- Task A sleeps for 10 seconds.
- Task B prints a message every two seconds.

First run them with a single scheduler thread. Then configure a pool with two threads.

Observe how the tasks affect each other.

### Exercise 5 — failure handling

Make a scheduled method throw an exception.

Observe what happens, then add appropriate logging and handling. Verify that you understand whether later executions continue.

<br>

## 12. Mini-Project — Turf Maintenance and Notification Scheduler

Build a small Spring Boot feature that simulates recurring Turf background work.

For now, do not use a database. Use in-memory data and console logs.

### Requirements

Create these scheduled tasks:

**Task 1 — Booking Reminder Checker**

- Runs every 10 seconds.
- Simulates checking for bookings that are starting soon.
- Prints a reminder message for each simulated booking.

**Task 2 — Expired Hold Checker**

- Runs every 15 seconds.
- Simulates finding expired booking holds.
- Prints which holds would be marked as expired.

**Task 3 — Daily Admin Report**

- Runs using a cron expression.
- For development, choose a schedule that you can observe without waiting until the next day.
- Prints a simulated daily summary.

**Task 4 — Scheduler Configuration**

- Configure a scheduler pool with at least two threads.
- Give scheduler threads a recognizable name prefix.
- Print the current thread name from every task.

### Suggested class structure

```text
config/
    SchedulingConfig.java

service/
    BookingReminderScheduler.java
    ExpiredHoldScheduler.java
    AdminReportScheduler.java
```

### Acceptance Criteria

Your project is complete when:

- Scheduling is enabled.
- All three scheduled methods run automatically.
- Each method uses the intended schedule.
- You can identify scheduler threads from their names.
- A slow task does not unnecessarily block every other scheduled task when enough scheduler threads are available.
- Exceptions are logged and understood.
- You can explain why running the same application on three servers may cause the same scheduled task to run three times.

<br>

## 13. Common Mistakes to Avoid

1. **Forgetting `@EnableScheduling`:** your scheduled methods will not run.
2. **Using the default scheduler without understanding it:** a slow task can delay other scheduled tasks when they share a single scheduler thread.
3. **Doing too much work inside a scheduler thread:** long-running work can occupy scheduler capacity. A common design is to let the scheduler trigger work and delegate heavier processing to a separate, properly configured executor.
4. **Assuming `@Scheduled` runs once across all servers:** each application instance can run its own copy.
5. **Ignoring exceptions:** failures should be logged and handled deliberately.
6. **Ignoring time zones:** a cron schedule may run at an unexpected local time if the server's time zone differs from the business time zone.

<br>

## 14. Interview Questions

**Q1. What is `@Scheduled` in Spring Boot?**

It tells Spring to invoke a method according to a configured schedule.

**Q2. What is the difference between fixedRate and fixedDelay?**

`fixedRate` measures the interval between scheduled start times. `fixedDelay` waits for the configured delay after the previous execution completes.

**Q3. What is a cron expression?**

A calendar-based expression used to define when a scheduled task should run, such as every day at 9 AM.

**Q4. What does `@EnableScheduling` do?**

It enables Spring's scheduled-task processing.

**Q5. What happens if a scheduled task takes a long time?**

It occupies a scheduler thread. If other tasks need the same limited scheduler capacity, they may be delayed.

**Q6. Does `@Scheduled` guarantee one execution across multiple application servers?**

No. Each running application instance can schedule and execute the method independently.

**Q7. Is a scheduler thread pool the same as an async executor?**

No. A scheduler triggers time-based work. An async executor runs submitted background tasks. They can be configured separately for different responsibilities.

<br>

## 15. What You Should Understand Before Moving On

- [ ] I understand what a scheduled task is.
- [ ] I know why `@EnableScheduling` is required.
- [ ] I understand `fixedRate`.
- [ ] I understand `fixedDelay`.
- [ ] I can read a basic cron expression.
- [ ] I understand that scheduled tasks use scheduler threads.
- [ ] I can configure a scheduler thread pool.
- [ ] I understand how slow tasks can delay other scheduled tasks.
- [ ] I know that `@Scheduled` is local to each application instance.
- [ ] I understand why multi-instance scheduling needs additional coordination.

<br>

## 16. What Comes Next?

In Lesson 8, we will study **Thread Safety in Spring Services**.

We will look more deeply at singleton Spring beans, shared mutable state, immutable objects, atomic variables, `ConcurrentHashMap`, and `ThreadLocal`.

This is important because many Spring services are singletons and can be accessed by many request threads at the same time.
