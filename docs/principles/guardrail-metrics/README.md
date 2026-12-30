# Guardrail Metrics

**A guardrail metric tracks what users might lose as the main metric improves, so you know when to pause a change.**

## How to apply it

### 1. Measure harm among people who could encounter it

Name a possible harm and identify a record that would reveal it. Before launch, agree on how to count it, when to stop, and what to check before resuming.

Suppose you test the ticket reminder at another show. [Distribution and Operations](../../practice/operations/README.md) promises that once someone dismisses it, it stays off for that performance. The promise holds even if more people save tickets.

These simulated counts cover the 24 hours after each person’s first wallet visit. Each person has one ticket for the show. Count each person once. Of 40 people who dismissed the reminder, 25 reopened the wallet during the window. Three of those people saw the same reminder again, across seven repeat displays.

Among those who could encounter the reminder again, **3 ÷ 25 = 12%** did. We can’t check the experience on reopening for the other 15 people who never returned.

## How to check

In this example, one verified incident triggers a pause. Dismiss the reminder, exit, and reopen the wallet under the same account. Check whether the dismissal was saved. Retest after the fix. The rate tells us how many people were affected. It can’t explain a change in the [save rate](../conversion-rates/README.md) on its own.

## Related content

Use [Decision Thresholds](../decision-thresholds/README.md) to agree on when to pause and [Frequency Capping](../frequency-capping/README.md) to check that reminders stop across channels.

[Reading Guide · Guardrail Metrics](../../resources/reading/guardrail-metrics.md) Who could encounter a dismissed reminder again?
