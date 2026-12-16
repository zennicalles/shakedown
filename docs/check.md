# Shakedown

**The first 3 teams: free. After that, $99 per agent.**

Your agent refunds, charges, books or emails people. When one of those calls times out *after* it went through, the agent (or your framework, or your job queue) retries, and the customer is refunded twice or emailed twice. With deliberately naive tools on a real model, a crash and resume refunded twice in 22 of 28 runs, and a timed-out email was re-sent in 25 of 28 ([method and results](results/haiku-5-5-2026-11-05.md)).

The same harness found bugs that are fixed in OpenAI Agents SDK 0.22.0 and Mastra 1.83.0 (Mastra had merged that fix the day before we reported it), and three that Google reproduced in its TypeScript ADK. [The list](../README.md).

## What you get, within 48 hours

1. **A crash test of your agent's real loop.** Your agent runs against fake backends that behave like Stripe and your email provider, while Shakedown injects the failures that cause duplicates: a timeout after the side effect, the same call delivered twice, a crash then resume, the whole job delivered again.
2. **A report**: every action that can happen twice, under which failure, with the exact run that shows it. [See a sample report](sample-report.md).
3. **The fix**, as a pull request or a patch: idempotency keys on the actions at risk, sent through to your provider, keyed on the operation (the ticket, the order), never on text the model wrote.
4. **A test that keeps it fixed**: the crash test added to your CI, so a later change can't bring the duplicate back.

## What I need from you

Read access to the agent's code (or a copy of the tool-calling part), and 15 minutes to agree what "done" looks like: for example "exactly one refund per ticket, at most one email per customer". No production access, no customer data: everything runs against fakes.

## Why free, then $99

I'm looking for 3 teams to check for free, in exchange for a 15-minute call about what you found useful and a short quote I may publish. After that it's $99 per agent. The tool behind it is open source ([github.com/zennicalles/shakedown](https://github.com/zennicalles/shakedown)); you're paying for someone to do it for you, today.

## Book it

Message me on [LinkedIn](https://www.linkedin.com/in/alexskeggs/) or [X (@zennicalles)](https://x.com/zennicalles), or [open an issue titled "check"](https://github.com/zennicalles/shakedown/issues/new?title=check) and I'll reply within a day. Paid checks: once we have agreed the job, you can [pay US$99 here](https://buy.stripe.com/9B6aEW8vSdI0eK1dJf5ZC00).

Want to try it yourself first? `npx agent-shakedown demo` runs a refund agent under every fault in 10 seconds, and `npx agent-shakedown scan -- <your MCP server command>` lists the tools that can repeat on a retry.
