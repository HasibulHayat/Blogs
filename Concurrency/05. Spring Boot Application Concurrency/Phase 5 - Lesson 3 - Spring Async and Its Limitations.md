# Phase 5 — Lesson 3: Spring `@Async` and Its Limitations

<br>

## 1. What You Will Learn

In Lesson 2, you learned that independent I/O-bound operations can run concurrently instead of making your application wait for each operation one after another.

Now let's bring that idea into Spring Boot.

Spring provides an annotation called `@Async`. It allows Spring to execute a method in the background using a task executor.

By the end of this lesson, you should understand:

- What asynchronous execution means in Spring Boot.
- How to enable and use `@Async`.
- Why `@Async` needs a Spring-managed bean.
- Why calling an `@Async` method from another method in the same class does not work as expected.
- How to configure a task executor.
- How exceptions behave in asynchronous methods.
- The difference between `void` and `CompletableFuture` return types.
- When `@Async` is useful in Turf.

<br>

## 2. First, What Does Asynchronous Mean?

Imagine a customer completes a booking.

Your application needs to:

1. Confirm the booking.
2. Send a confirmation email.
3. Send a notification.

The customer should not necessarily have to wait for the email and notification to finish before receiving the booking response.

You can perform the important booking operation in the request flow, then start notification work asynchronously.

**Synchronous execution** means the caller waits for the method to finish before moving on.

**Asynchronous execution** means the caller can continue without waiting for the background task to finish.

```text
Synchronous:

Request
  |
  v
Send email
  |
  v
Email finishes
  |
  v
Return response
```

```text
Asynchronous:

Request
  |
  +---- Start email task in background
  |
  v
Return response

Background worker:
  |
  v
Send email
  |
  v
Email finishes
```

Asynchronous does not mean the work happens instantly. It means the caller does not have to wait for that work to complete.

<br>

## 3. What Is Spring's `@Async`?

Spring's `@Async` annotation tells Spring that a method should be executed asynchronously.

First, enable asynchronous method execution.

Add `@EnableAsync` to your Spring Boot application class or another configuration class:

```java
@SpringBootApplication
@EnableAsync
public class TurfApplication {

    public static void main(String[] args) {
        SpringApplication.run(TurfApplication.class, args);
    }
}
```

Now create a service:

```java
@Service
public class NotificationService {

    @Async
    public void sendBookingConfirmation() throws InterruptedException {
        System.out.println(
                "Sending email on: " +
                Thread.currentThread().getName()
        );

        Thread.sleep(3000);

        System.out.println("Email sent");
    }
}
```

Call it from another Spring bean:

```java
@Service
public class BookingService {

    private final NotificationService notificationService;

    public BookingService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void completeBooking() {
        System.out.println(
                "Booking started on: " +
                Thread.currentThread().getName()
        );

        notificationService.sendBookingConfirmation();

        System.out.println("Booking method finished");
    }
}
```

When `completeBooking()` calls the Spring-managed `NotificationService`, Spring can arrange for `sendBookingConfirmation()` to run on a task-executor thread.

The caller does not wait for the three-second sleep to finish.

You may see output similar to:

```text
Booking started on: http-nio-8080-exec-1
Booking method finished
Sending email on: task-1
Email sent
```

The exact thread names and output order can vary.

### Important

The `@Async` method is still ordinary Java code. The special behavior is provided by Spring when the method is invoked through the Spring proxy.

We will look at that limitation shortly.

<br>

## 4. Why Does `@Async` Need a Spring-Managed Bean?

Spring manages objects that it creates as beans.

For example:

```java
@Service
public class NotificationService {
    // ...
}
```

Spring creates and manages this service.

When asynchronous execution is enabled, Spring can create a proxy around the bean. That proxy intercepts eligible method calls and submits the work to a task executor.

This is why calling the method through an injected Spring bean works:

```java
@Service
public class BookingService {

    private final NotificationService notificationService;

    public BookingService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void completeBooking() {
        notificationService.sendBookingConfirmation();
    }
}
```

But manually creating the service does not give you the Spring proxy:

```java
NotificationService service = new NotificationService();

service.sendBookingConfirmation();
```

This is just a normal Java object. Spring is not intercepting this call, so `@Async` will not provide asynchronous execution.

**Rule:** If you want Spring's `@Async` behavior, call the method through the Spring-managed bean.

<br>

## 5. A Major Limitation: Self-Invocation

This is one of the most important things to understand about `@Async`.

Consider this service:

```java
@Service
public class NotificationService {

    public void processBooking() {
        sendEmail();
    }

    @Async
    public void sendEmail() throws InterruptedException {
        Thread.sleep(3000);
        System.out.println("Email sent");
    }
}
```

You might expect `sendEmail()` to run asynchronously.

But it will not work as expected when `processBooking()` calls it directly.

Why?

Because `processBooking()` is calling another method on the same object using `this` implicitly.

The call does not pass through Spring's proxy.

Remember:

- A call from another Spring bean can pass through the proxy.
- A direct call from one method to another method in the same bean does not pass through the proxy.

### The recommended beginner-friendly solution

Move the asynchronous method into a separate Spring service:

```java
@Service
public class EmailService {

    @Async
    public void sendEmail() throws InterruptedException {
        Thread.sleep(3000);
        System.out.println("Email sent");
    }
}
```

Then inject it into the caller:

```java
@Service
public class NotificationService {

    private final EmailService emailService;

    public NotificationService(EmailService emailService) {
        this.emailService = emailService;
    }

    public void processBooking() {
        emailService.sendEmail();
    }
}
```

Now the call goes through the Spring-managed `EmailService` proxy.

For this lesson, use the separate-service approach. It makes the execution boundary clear and avoids relying on proxy workarounds.

<br>

## 6. Configure Your Own Task Executor

So far, we have used `@Async` without configuring an executor.

Spring can use a default executor when none is configured, but relying on defaults is not a good habit for an application where you need to control background work.

Let's create a dedicated executor.

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "notificationExecutor")
    public Executor notificationExecutor() {
        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(5);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("notification-");

        executor.initialize();

        return executor;
    }
}
```

Now tell Spring which executor to use:

```java
@Service
public class EmailService {

    @Async("notificationExecutor")
    public void sendEmail() throws InterruptedException {
        System.out.println(
                "Email task running on: " +
                Thread.currentThread().getName()
        );

        Thread.sleep(3000);

        System.out.println("Email sent");
    }
}
```

### Understand the configuration

**`corePoolSize(2)`**

The executor starts with a core capacity of two worker threads. These are the normal workers it keeps available according to its pool behavior.

**`maxPoolSize(5)`**

The pool can grow to five worker threads when its queue is full and additional work arrives.

**`queueCapacity(100)`**

Up to 100 tasks can wait in the queue before the executor needs to consider growing the pool beyond its core size or applying its rejection behavior.

**`threadNamePrefix("notification-")`**

Worker threads receive readable names such as:

```text
notification-1
notification-2
```

This makes logs easier to understand.

### One important detail about queueing

With a `ThreadPoolTaskExecutor`, tasks are generally assigned to core threads first. Once those workers are busy, tasks are queued. When the queue is full, the pool can grow toward its maximum size. If it cannot accept more work, the configured rejection policy applies.

We will study thread-pool sizing, queue capacity, and rejection policies properly in Lesson 4.

<br>

## 7. What Happens When an `@Async` Method Throws an Exception?

Let's start with a `void` asynchronous method:

```java
@Async("notificationExecutor")
public void sendEmail() {
    throw new RuntimeException("Email provider failed");
}
```

The caller does not receive this exception in the normal way because the method is running on another thread.

For a `void` return type, Spring's asynchronous exception handling uses an `AsyncUncaughtExceptionHandler`. Without a custom handler, the exception is typically logged.

The caller cannot use a returned `Future` to inspect the result because the method returns `void`.

### Why does this matter?

Imagine your booking service does this:

```java
emailService.sendEmail();

return "Booking confirmed";
```

The email may fail after the booking method has already returned.

That can be acceptable if email delivery is best-effort and you have a separate way to monitor or retry failures.

It is not acceptable to assume that calling the method means the email was successfully sent.

<br>

## 8. Returning a Result with `CompletableFuture`

Sometimes you want asynchronous work to return a result.

For that, an `@Async` method can return a `CompletableFuture`.

```java
@Service
public class PaymentStatusService {

    @Async("notificationExecutor")
    public CompletableFuture<String> fetchStatus() {
        try {
            Thread.sleep(2000);

            return CompletableFuture.completedFuture("PAID");

        } catch (InterruptedException exception) {
            Thread.currentThread().interrupt();

            throw new IllegalStateException(
                    "Payment status task was interrupted",
                    exception
            );
        }
    }
}
```

The caller can receive the future:

```java
@Service
public class DashboardService {

    private final PaymentStatusService paymentStatusService;

    public DashboardService(
            PaymentStatusService paymentStatusService
    ) {
        this.paymentStatusService = paymentStatusService;
    }

    public String getPaymentStatus() throws Exception {
        CompletableFuture<String> future =
                paymentStatusService.fetchStatus();

        return future.get();
    }
}
```

Notice something important:

```java
future.get();
```

This waits for the result.

So although the method was started asynchronously, the caller has chosen to wait for it.

If you call `get()` immediately and do no other useful work while waiting, you may not gain much from asynchronous execution.

The advantage becomes clearer when you start multiple independent tasks and do other work before collecting their results. You will practice that in a later lesson on `CompletableFuture` in Spring Boot.

### How are exceptions handled with `CompletableFuture`?

When an `@Async` method returns a `Future` or `CompletableFuture`, exceptions can be captured by that future.

When the caller invokes `get()`, the failure is reported through an `ExecutionException`. With `join()`, it is reported through a `CompletionException`.

This gives the caller a way to observe asynchronous failures.

<br>

## 9. `@Async` Does Not Mean Unlimited Background Processing

Suppose 10,000 customers trigger background email tasks at once.

Does `@Async` create 10,000 threads?

No. The tasks are submitted to an executor. The executor controls how many worker threads can run and how many tasks can wait in its queue.

If the executor is overloaded, tasks may wait in the queue or be rejected, depending on its configuration.

This is why executor configuration matters.

Also, background tasks still consume resources. If your email provider is slow, your workers may spend a long time waiting. If you submit tasks faster than they can finish, the queue can grow.

We will learn how to manage this properly in Lesson 4.

<br>

## 10. Practical Exercise 1 — Observe the Thread Names

Create an `EmailService` with an `@Async` method.

Inside the method, print:

```java
Thread.currentThread().getName()
```

Then create another service that calls it.

Your tasks:

1. Print the thread name before calling the asynchronous method.
2. Call the asynchronous method.
3. Print the thread name immediately after the call.
4. Print the thread name inside the asynchronous method.
5. Add a three-second sleep inside the asynchronous method.
6. Observe whether the caller waits for those three seconds.

Write down what you observe.

<br>

## 11. Practical Exercise 2 — Reproduce Self-Invocation

Create a service with two methods:

```java
public void start() {
    sendNotification();
}

@Async
public void sendNotification() throws InterruptedException {
    Thread.sleep(3000);
    System.out.println(
            Thread.currentThread().getName()
    );
}
```

Call `start()` from your controller.

Observe the thread name and whether the request waits.

Then move `sendNotification()` into a separate `@Service` class and inject that service.

Run the test again.

**Your goal:** See the difference between a direct same-class call and a call through another Spring bean.

<br>

## 12. Mini-Project — Turf Background Notification Service

Now build a small Spring Boot feature for Turf.

### Goal

Create an endpoint:

```http
POST /api/bookings/{bookingId}/confirm
```

For this lesson, do not connect a database or a real email provider.

When the endpoint is called:

1. Simulate completing the booking confirmation.
2. Start an email notification task asynchronously.
3. Start an SMS notification task asynchronously.
4. Return the booking confirmation response without waiting for both notification tasks to finish.

### Suggested structure

```text
controller/
    BookingController.java

service/
    BookingService.java
    EmailService.java
    SmsService.java

config/
    AsyncConfig.java
```

### Requirements

1. Enable asynchronous execution with `@EnableAsync`.
2. Configure a named `ThreadPoolTaskExecutor`.
3. Create an `EmailService` with an `@Async` method.
4. Create an `SmsService` with an `@Async` method.
5. Simulate each notification taking approximately three seconds.
6. Print the thread name inside each asynchronous method.
7. Call both notification services from `BookingService`.
8. Return the booking response without waiting for the notifications.
9. Confirm from your logs that notification tasks run on executor threads.
10. Make sure the asynchronous methods are called through injected Spring beans, not through self-invocation.

### Example response

```json
{
  "bookingId": 101,
  "status": "CONFIRMED",
  "message": "Booking confirmed. Notifications are being processed."
}
```

The response is only a simulation for this lesson. We are not implementing real booking persistence or payment processing here.

### Test it

Call the endpoint and observe:

- Does the HTTP response return before the simulated notifications finish?
- Do the email and SMS tasks run on background executor threads?
- Can the two notification tasks run at the same time?
- What happens if you temporarily make one notification method throw an exception?

<br>

## 13. Interview Questions

**Q1. What does Spring's `@Async` annotation do?**

It tells Spring to execute an eligible method asynchronously using a task executor.

**Q2. Why do we need `@EnableAsync`?**

It enables Spring's asynchronous method execution support.

**Q3. Why does calling an `@Async` method from the same class fail to make it asynchronous?**

Because the call does not pass through the Spring proxy that intercepts the method invocation.

**Q4. Why should we configure a task executor?**

To control worker threads, task queueing, thread names, and how background work uses application resources.

**Q5. What happens when a `void` `@Async` method throws an exception?**

The caller does not receive the exception directly. Spring handles it through the asynchronous exception handler, which logs it by default.

**Q6. How can a caller observe the result or failure of an asynchronous method?**

The method can return a `Future` or `CompletableFuture`, which the caller can inspect.

**Q7. Does `@Async` guarantee that a task will always complete?**

No. Tasks can fail, be rejected, or be interrupted during shutdown. Production systems need appropriate failure handling and reliability mechanisms.

<br>

## 14. Practice Questions

Try answering these without looking back.

1. What is the difference between synchronous and asynchronous execution?
2. What does `@EnableAsync` do?
3. Why should an `@Async` method usually be called through another Spring bean?
4. What is self-invocation?
5. Why is it useful to give an executor a meaningful thread-name prefix?
6. What is the difference between an asynchronous `void` method and one returning `CompletableFuture`?
7. Does calling `future.get()` wait for the asynchronous result?
8. What can happen when the executor receives more tasks than it can process?
9. Why is it dangerous to assume that an email was sent successfully just because the `@Async` method was called?
10. Why should booking confirmation not depend on a best-effort email task finishing successfully?

<br>

## 15. How This Applies to Turf

Turf may need to perform work that should not delay a customer's HTTP response:

- Sending booking confirmation emails.
- Sending SMS notifications.
- Sending push notifications.
- Generating reports.
- Processing non-critical background tasks.

`@Async` can be useful for these tasks, but it is not a complete background-job system.

For example, if your application crashes after accepting a notification task but before processing it, an in-memory executor queue does not provide durable storage for that task.

Later, we will study scheduling, failure handling, retries, and more reliable background processing approaches.

For now, remember:

**`@Async` makes it easier to run work in the background, but you are still responsible for managing the executor and handling failures.**

<br>

## 16. Lesson Completion Checklist

Before moving to the next lesson, make sure you can:

- [ ] Explain synchronous and asynchronous execution.
- [ ] Enable `@Async` in Spring Boot.
- [ ] Call an asynchronous method through an injected Spring bean.
- [ ] Explain why self-invocation does not work as expected.
- [ ] Configure a named `ThreadPoolTaskExecutor`.
- [ ] Explain how exceptions behave for `void` asynchronous methods.
- [ ] Explain how `CompletableFuture` can expose asynchronous results and failures.
- [ ] Build the Turf Background Notification Service.
- [ ] Verify the behavior using thread names and execution time.

<br>

## 17. What Comes Next?

**Lesson 4 — Thread Pool Management in Spring Boot**

You will learn how to manage background execution properly: core pool size, maximum pool size, queue capacity, rejection policies, separate executors for different workloads, thread naming, and graceful shutdown.

This is important because using `@Async` without understanding its executor can lead to overloaded applications.
