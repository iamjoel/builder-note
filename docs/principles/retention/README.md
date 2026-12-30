# Retention Rate

**Retention measures the share of people who completed a task initially and did it again in a specified later period.**

## How to apply it

### 1. Fix the starting group and define a repeat completion

Fix the starting group and the return period. Define what counts as repeat use. Divide the number who repeat the task by the size of the starting group. Count each person at most once.

Suppose you want to know whether people keep saving tickets in the wallet. These figures are simulated. In April, 100 people saved a digital ticket offline for the first time. In May, 40 of them received new digital tickets they could save offline for another show. Of those, 30 saved the new ticket in the wallet.

| Question | Calculation |
| --- | --- |
| Of those who first saved in April, how many saved a new ticket in May? | 30 ÷ 100 = 30% |
| Of those who got a new eligible ticket, how many used the feature again? | 30 ÷ 40 = 75% |

The first figure is next-month retention for the whole group. The second counts only people with [an opportunity to use the feature again](../repeat-use/README.md). Opening an old ticket repeatedly doesn’t count as a new save.

## How to check

Reconcile the 100 people in three groups. Thirty saved another ticket, ten received a new digital ticket but did not save it, and sixty received none. The first two groups should account for all 40 people with another opportunity.

## Related content

In [Analysis and Iteration](../../practice/analytics/README.md), start by asking what happened to the ten people who received a new ticket but didn’t save it. The remaining 60 had no new digital ticket. Save records alone can’t tell you whether they would use the feature again.

[Reading Guide · Retention Rate](../../resources/reading/retention.md) Does a later return count as next-month retention?
