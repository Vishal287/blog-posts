---
title: "Why Did My Customer Get Charged Twice? Duplicates, Retries, and Idempotency"
slug: idempotency-retries-duplicate-payments
date: 2026-12-12
description: "What keeps an online payment from going through twice when the platform goes down mid-checkout: retries, idempotency keys and idempotent webhook handlers."
tags: ["Idempotency", "Payments", "Webhooks", "Node.js", "MongoDB", "Backend"]
cover: "https://raw.githubusercontent.com/Vishal287/blog-posts/main/images/idempotency-retries-duplicate-payments-cover.png"
draft: false
---

You pay for an order, and before the confirmation shows up, the power goes out or the platform goes down. When you open the app again, the order is placed and you were charged once. Why is your payment still successful, why don't you have to pay twice, and how does it still reach the server?

When we order food, shop or pay online with one click, what we see is only about 10% of the engineering. This post is about one piece of the rest: not how a payment is processed, but what keeps you safe when something goes wrong.

For sensitive operations like this, where we need to stop the same thing from happening twice and keep the customer experience good (and it's not only used for payments), we have a concept called **idempotency**.

Idempotency is a design principle, not a library you install. Let's understand what it means.

## An example

Say you're shopping for clothes. You add a few items to the cart, pay, and the platform goes down before the confirmation loads. Two things make sure you still end up with one order and one charge: **retries** and **idempotency**. Most platforms retry failed requests, and those retries are only safe when the API is idempotent.

## What are retries?

A retry means that when a request fails, the system automatically tries the same action again after some time.

When we add retries, we need to check which HTTP method we're using and whether it's idempotent. For sensitive actions, we need to make our retries idempotent, and that has to be handled in the code.

Retries also need some rules, or they cause new problems:

- **Don't retry `4xx` errors.** A wrong card number or a bad request won't become valid on the second try. Retry only timeouts, network errors and `5xx` responses.
- **Set a maximum number of attempts**, usually 3 to 5. After that, show the user an error or push the request to a queue to handle later.
- **Increase the wait each time** (exponential backoff), so you don't flood a server that's already struggling. For example, wait 1 second, then 2, then 4, then stop.
- **Add jitter**, a small random delay on top of the wait. Without it, a thousand clients that failed at the same moment all retry at the same second and take the server down again.

## What is idempotency?

Idempotency (or idempotence) means an operation leaves the server in the same state whether you run it once or multiple times. After the first run, repeating it doesn't change the outcome or cause extra side effects. The response can still differ, as you'll see with `DELETE` below.

A simple way to see it: setting the account balance to 500 is idempotent. Run it ten times and the balance is still 500. Adding 500 to the balance is not idempotent. Run it twice by mistake and the customer has 1000 extra.

## Which HTTP methods are idempotent?

Before choosing a technique, check which HTTP methods are already idempotent:

| Method | Idempotent? | Note |
| :--- | :--- | :--- |
| `GET`, `HEAD` | ✅ | Also safe: it doesn't change any data |
| `PUT` | ✅ | Replaces the whole resource |
| `DELETE` | ✅ | The second call may return `404`, but the state is the same |
| `POST` | ❌ | Creates something new each time |
| `PATCH` | ⚠️ Depends | Set operations are idempotent; increments aren't |

## Common techniques to make an API idempotent

These are the most common techniques. The right one depends on the requirement.

- **Idempotency key on requests:** the client sends a unique key (usually a UUID) in an `Idempotency-Key` header. If the server sees the same key again, it returns the saved result instead of doing the work again.
- **Event ID for webhooks:** every webhook comes with a unique event ID. We store the IDs we've processed and skip any we've already seen.
- **Unique indexes or constraints:** the database itself rejects duplicate data.
- **Atomic upsert:** update the record if it exists, or create it if it doesn't. Do this in one database operation (`updateOne(..., { upsert: true })` in MongoDB), not as a separate check and write. Otherwise two retries that arrive at the same time can both see "doesn't exist" and both create a record.
- **Conditional updates:** only update the record when it's in the expected state. For example, only mark an order as paid while its status is still `pending`:

```js
await Order.updateOne({ _id: orderId, status: 'pending' }, { $set: { status: 'paid' } });
```

If the order is already `paid`, nothing changes.

## Where does this fit in our example?

In the online shopping platform, checkout shows the payment page. For the payment, the platform uses a trusted third-party payment provider. In this flow, three different parties can send the same thing twice:

- **The customer** taps "Pay" again because the page is stuck.
- **Our backend** retries the charge request to the payment provider after a timeout.
- **The payment provider** retries the webhook when our server doesn't respond.

Idempotency protects us in two places.

### 1. Charging the customer only once

When the customer starts checkout, our backend creates the order and an idempotency key tied to that order. When it asks the payment provider to charge the customer, it sends that key with the request. If the request times out and our code retries it, the provider sees the same key and returns the original result instead of charging again. Stripe supports this with the `Idempotency-Key` header; check your provider's docs for its equivalent. This is what stops the customer from being charged twice.

The key only works if you use it correctly:

- **Create the key once per order**, not per tap or per request, and reuse it for every retry of that payment. If you generate a new key on each retry, the provider sees a new request every time and the protection is gone.
- **The server keeps the key and its result for a limited time.** Stripe, for example, keeps keys for 24 hours.
- **The same key with a different request body is an error.** The server should reject it, not process it as a new payment.

The same key also handles the customer tapping "Pay" twice. Disable the button after the first tap, and if a second request still gets through, it's for the same order, so it carries the same key and is ignored.

### 2. Processing the payment only once

After the payment, the provider sends a webhook to our server so we know the status. On the backend, we have an API that we register with the payment provider to receive the webhook. In the webhook handler, we write code to update the order status and do the other work (send the confirmation email, reduce stock and so on).

This handler needs to be idempotent. If our server is temporarily down or times out when the provider sends the webhook, the provider retries after some time and sends the same webhook again. Sometimes our server already processed the first one, but the provider never got our response, so the same event arrives twice. Without idempotency, we'd mark the order as paid twice, send two emails and reduce the stock twice.

To prevent this, we check whether we've already processed this event ID. If we have, we return `200` and skip it. If not, we process it and save the ID.

One catch: if we save the event ID but the order update fails, the next retry will be skipped and the order stays unpaid. In production, run both writes in a MongoDB transaction, or save the event ID only after the work succeeds and rely on the conditional update to make that work safe to repeat.

## What happens when the platform goes down mid-payment

Putting it all together, here's the timeline from our example:

1. The customer starts checkout. Our backend creates the order, saves the payment as `pending` with its idempotency key in the database, and then sends the charge request to the provider.
2. The provider charges the card, but our platform goes down before the response comes back.
3. Our backend comes back up, finds the `pending` payment in the database and retries the charge request with the **same key**. The provider recognises it and returns the original result. The customer is charged once.
4. The provider sends the webhook. Our server is still recovering and times out, so the provider retries it a few minutes later.
5. The webhook arrives, possibly twice. The first one marks the order as paid and saves the event ID. The second one finds the event ID already saved and is skipped.
6. The customer opens the app and sees one order and one payment.

## The takeaway

Whenever an operation can be retried (and in payments, that's almost always), ask what happens if it runs twice. Send an idempotency key when you call the payment provider, and make your webhook handler skip events it has already processed. That's how your customer pays once, even when the platform goes down in the middle of checkout.
