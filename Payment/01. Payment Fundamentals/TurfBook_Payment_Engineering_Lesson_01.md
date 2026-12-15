# Lesson 1 --- Introduction to Online Payment Systems

**TurfBook Payment Engineering --- Phase 1**

## 1. What is an online payment?

An online payment is a way for a customer to pay for something using the
internet instead of handing over cash in person.

For example, imagine someone books a turf on TurfBook:

-   The booking costs ৳1,500.
-   The customer chooses to pay online.
-   They select a payment method, such as a card or mobile financial
    service.
-   They complete the payment process.
-   TurfBook receives confirmation that the payment was successful.

The important idea is that **the customer, TurfBook, and the
organizations that move the money are different participants**. They
need to communicate so the payment can be completed safely.

## 2. Why does online payment need several parties?

When you pay cash at a shop, the process is simple:

1.  You give the shopkeeper money.
2.  The shopkeeper receives it.
3.  The purchase is complete.

Online payment is different. TurfBook cannot simply look at a customer's
browser and know that money has moved. A trusted payment service and
financial institutions help process and confirm the payment.

A typical online payment may involve:

-   **Customer:** The person who wants to pay.
-   **Merchant:** The business selling a product or service. In our
    example, TurfBook is the merchant if it collects the booking
    payment.
-   **Payment gateway or payment service provider:** The service
    TurfBook integrates with to accept and process online payments.
-   **Issuing bank or wallet provider:** The financial institution or
    wallet provider that holds or provides the customer's payment
    account.
-   **Acquiring bank or acquiring partner:** The institution or partner
    that helps the merchant accept and receive payments.
-   **Card network:** A network such as Visa or Mastercard that helps
    route card transactions between participating institutions. This is
    relevant to card payments, not every payment method.

The exact participants and responsibilities depend on the payment method
and provider. A provider may perform several roles or work with partner
institutions.

## 3. A simple example: paying ৳1,500 for a TurfBook booking

Let's follow a simplified card-payment example.

1.  A customer chooses a turf and a time.
2.  TurfBook calculates the price: ৳1,500.
3.  The customer chooses online payment.
4.  TurfBook asks its payment provider to start a payment for ৳1,500.
5.  The customer enters payment details on the provider's checkout page.
6.  The payment provider communicates with the relevant financial
    institutions to process the payment.
7.  The payment is approved or declined.
8.  The provider sends the result back through the mechanisms supported
    by its integration.
9.  TurfBook verifies the result on its backend before treating the
    payment as successful.
10. TurfBook updates the payment and, according to its booking rules,
    confirms the booking.

This is a simplified learning example. Real providers may use different
steps, names, redirects, authentication methods, and confirmation
mechanisms.

### Important: a browser message is not proof of payment

Suppose the customer returns to TurfBook and sees a page saying:

> Payment successful!

That page alone does not prove that the payment succeeded. A user could
manipulate a browser request, a redirect could contain misleading
information, or the browser could return before the backend has verified
the transaction.

TurfBook must verify the payment using trusted server-side information
from the provider before confirming the booking.

## 4. What is a merchant?

A merchant is a business that accepts payments from customers.

Examples:

-   An online clothing store.
-   A restaurant accepting online orders.
-   A ticket-booking website.
-   TurfBook, when it accepts payment for turf bookings.

In a payment integration, the merchant usually has an account or
configuration with a payment provider. The provider gives the merchant
the required integration details, such as merchant identifiers and
credentials.

Do not confuse the merchant with the payment gateway:

-   **Merchant:** The business accepting payment.
-   **Payment gateway/provider:** The service helping the business
    accept and process payment.

## 5. What does a payment gateway do?

Think of a payment gateway as a secure connection between a business's
application and the payment system.

TurfBook needs a way to ask a provider to process a customer's payment.
The provider's integration gives TurfBook a documented way to do that.

Depending on the provider and payment method, it may help with:

-   Starting a payment.
-   Showing a checkout page.
-   Passing payment information securely.
-   Communicating with banks, card networks, or wallet providers.
-   Returning a transaction result.
-   Providing transaction verification.
-   Supporting refunds.
-   Providing transaction reports or settlement information.

A gateway does not mean that money instantly appears in TurfBook's bank
account. Payment processing, settlement, and payout are separate
concepts that we will study later.

## 6. What is the difference between a payment gateway, processor, and bank?

These terms are related, but they do not always mean the same thing.

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  Payment gateway                     The integration layer that lets a
                                      business securely submit payment
                                      requests and receive results.

  Payment processor                   The service or infrastructure that
                                      processes payment transaction
                                      messages.

  Issuing bank                        The bank that issued the customer's
                                      payment card or account.

  Acquiring bank/partner              The institution or partner that
                                      supports the merchant in accepting
                                      payments.

  Card network                        The network that routes card
                                      transactions between participants.

  Payment service provider (PSP)      A provider that may bundle gateway,
                                      processing, and other payment
                                      services.
  -----------------------------------------------------------------------

In real-world products, companies sometimes provide several of these
services together. Their marketing terms may also differ. Always check
the provider's documentation to understand what it actually does.

## 7. What happens after a payment is approved?

A successful payment does not necessarily mean the merchant has already
received the money in its bank account.

There are several separate ideas:

-   **Authorization:** The payment has been approved or the funds have
    been reserved, depending on the payment method.
-   **Capture:** The merchant or provider completes the collection of an
    authorized payment, where the payment method uses a separate capture
    step.
-   **Settlement:** The funds are calculated and transferred through the
    provider's financial arrangements.
-   **Payout:** Money is sent to a merchant or another entitled
    recipient, such as a turf owner.

Not every payment method uses a separate authorization and capture
process. Some methods have a simpler flow.

For now, remember:

**Payment approval, settlement, and payout are not automatically the
same event.**

We will study these carefully in later lessons.

## 8. Why does TurfBook need a backend payment integration?

Imagine TurfBook only uses frontend code to decide whether a customer
paid.

A malicious customer could potentially change a browser response or send
a fake request claiming that payment succeeded.

That is why the backend must be responsible for important decisions.

TurfBook's backend should:

1.  Calculate the booking price itself.
2.  Create and store a payment record.
3.  Initiate the payment with the provider.
4.  Receive the provider's result through the supported integration
    flow.
5.  Verify the transaction using trusted provider information.
6.  Check the amount, currency, merchant reference, and relevant
    transaction details.
7.  Update the payment state safely.
8.  Confirm the booking only when the business rules are satisfied.

The frontend displays information and guides the customer. The backend
makes trusted business decisions.

## 9. A simple architecture picture

``` text
Customer
   |
   | Chooses a turf and clicks Pay
   v
TurfBook Frontend
   |
   | Sends payment request
   v
TurfBook Spring Boot Backend
   |
   | Creates payment record
   | Requests payment from provider
   v
Payment Gateway / Provider
   |
   | Communicates with relevant
   | financial institutions
   v
Bank / Card Network / Wallet
   |
   | Approval or decline
   v
Payment Gateway / Provider
   |
   | Trusted result / verification flow
   v
TurfBook Spring Boot Backend
   |
   | Verifies payment
   | Updates payment and booking
   v
TurfBook Database
```

This is a learning diagram, not a complete protocol sequence. The exact
flow depends on the provider.

## 10. Important terms from this lesson

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Customer                            Person making the payment.

  Merchant                            Business accepting the payment.

  Gateway                             Integration service used to submit
                                      payment requests.

  PSP                                 Payment service provider.

  Issuer                              Bank or institution providing the
                                      customer's payment account/card.

  Acquirer                            Institution or partner supporting
                                      merchant payment acceptance.

  Card network                        Network used to route card
                                      transactions.

  Authorization                       Approval or reservation of funds,
                                      where applicable.

  Capture                             Completing collection of an
                                      authorized payment, where
                                      applicable.

  Settlement                          Financial transfer and accounting
                                      between payment participants.

  Payout                              Sending money to a merchant or
                                      recipient.

  Verification                        Checking trusted information to
                                      establish the actual payment
                                      result.
  -----------------------------------------------------------------------

## 11. Check your understanding

Try answering these questions without looking at the explanations above.

1.  What is an online payment?
2.  Who is the merchant in our TurfBook example?
3.  What is the job of a payment gateway?
4.  Is the payment gateway the same thing as a bank?
5.  What is the difference between the customer and the merchant?
6.  Why can't TurfBook trust a frontend message saying that payment
    succeeded?
7.  What is the difference between payment approval and settlement?
8.  Does a successful payment necessarily mean the money is already in
    the merchant's bank account?
9.  Why does TurfBook need to verify payments on its backend?
10. Name at least four participants that may be involved in an online
    card payment.

### Small practical exercise

Draw the payment journey for this scenario:

-   A customer books a turf on TurfBook.
-   The booking price is ৳1,500.
-   The customer chooses an online payment method.
-   The payment is approved.
-   TurfBook verifies the payment.
-   The booking is confirmed.

Your diagram should show the customer, frontend, Spring Boot backend,
payment provider, relevant financial institution, and database.

Then write two or three sentences explaining why the frontend cannot
decide that a payment is successful.

## 12. What you should remember

If you remember only five things from Lesson 1, remember these:

1.  Online payments involve multiple participants, not just the customer
    and the website.
2.  The merchant is the business accepting payment.
3.  A payment gateway/provider helps the business communicate with
    payment systems.
4.  Payment approval, settlement, and payout are different concepts.
5.  TurfBook's backend must verify payments before confirming bookings.

**You do not need to write payment integration code yet.** First make
sure you understand the people, services, and basic journey involved in
an online payment.

------------------------------------------------------------------------

**Next lesson:** Lesson 2 --- Understanding Payment Gateways.

We'll explore how payment gateways work in more detail, why businesses
use them, how hosted checkout works, and what sandbox and production
environments mean.
