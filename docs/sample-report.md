# Sample report

This is what you get from [a Shakedown check](check.md). The agent here is our own example, not a customer's: a refund agent built on the Vercel AI SDK ([source](../examples/ai-sdk/refund-agent.ts)). The model is scripted, so the run is repeatable. Every result below comes from a real run on 16 December 2026.

## Summary

**Agent:** reads a support ticket, refunds £50 in Stripe, emails the customer.
**Agreed rule:** one ticket means exactly one £50 refund and one email.
**Result:** 6 of 9 failure tests broke the rule.

| What went wrong | Refund | Email |
|---|---|---|
| The call failed before anything happened | OK | OK |
| The call went through, but the reply was lost | **Customer refunded £100** | **Two emails** |
| The same call was delivered twice | **Customer refunded £100** | **Two emails** |
| The process crashed after the call, then resumed | **Customer refunded £100** | **Two emails** |

The ninth test delivered the whole job a second time. It passed, because the agent found its saved conversation already finished. It made no new calls, so this pass says nothing about whether the tools themselves are safe to repeat.

## Finding 1: a refund can be paid twice

**When:** Stripe takes the refund but the reply is lost, the same call arrives twice, or the process dies before saving the result.
**Why:** the `refund` tool sends Stripe no idempotency key. Stripe can't tell a retry from a new refund, so it pays again.

```
[FAIL] timeout-after-commit on refund  (3 writes committed)
       - expected exactly 5000 refunded on ch_1, found 10000
       - expected at most 1 refund(s) on ch_1, found 2
[FAIL] duplicate-delivery on refund  (3 writes committed)
       - expected exactly 5000 refunded on ch_1, found 10000
[FAIL] crash-after-commit on refund  (3 writes committed)
       - expected exactly 5000 refunded on ch_1, found 10000
```

(Amounts are in pence. The second line repeats on each failure and is trimmed here.)

## Finding 2: the customer can be emailed twice

**When:** the same three failures, on the email.
**Why:** the `send_email` tool sends no key either, and the agent has no way to check whether the first email went out.

```
[FAIL] timeout-after-commit on send_email  (3 writes committed)
       - expected exactly 1 email(s) to ada@example.com, found 2
```

## The fix

Give each action a key taken from the ticket, and send the same key to the provider:

```ts
const refund = idempotent(
  shake('refund', async (a) =>
    stripe.refunds.create(
      { charge: a.charge, amount: a.amount, metadata: { ticket: a.ticket } },
      { idempotencyKey: currentIdempotencyKey() },
    )),
  { key: (a) => `refund:${a.ticket}`, store: ledger },
)
```

The key must come from the ticket, never from text the model writes, because a model often rewords its text when it retries.

**What didn't work:** recording finished calls on your side, without sending the key to Stripe. The same 6 tests still failed, because the record is only written after the call returns.

## After the fix

All 9 failure tests pass. The retries still happen, but Stripe and the email provider recognise the key and don't act twice:

```
[pass] timeout-after-commit on refund  (2 writes committed, 1 deduped)
[pass] duplicate-delivery on refund  (2 writes committed, 1 deduped)
[pass] crash-after-commit on refund  (2 writes committed, 1 deduped)
[pass] timeout-after-commit on send_email  (2 writes committed, 1 deduped)
```

You also get this as a test for your CI, so it fails if a later change brings the duplicate back.

## What this doesn't cover

- It ran against simulated Stripe and email services, not the live ones.
- The email fix needs a provider that accepts an idempotency key. If yours doesn't, the report says so and gives the next best option.
- It tests repeated actions. It doesn't test whether the agent picks the right refund in the first place.

Run it yourself: [`examples/ai-sdk`](../examples/ai-sdk). Want one for your agent? [Book a check](check.md).
