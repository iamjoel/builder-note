# Conversion Rate

**A conversion rate tells you what share of people at a given starting point reached the goal within a specified time.**

## How to apply it

### 1. Define the start and deadline and count each person once

Define the starting point, [what counts as success](../meaningful-outcomes/README.md), and the deadline. Divide the number of people who succeeded by the number who started. Count each person at most once in each total, even if they retry.

Suppose you’re checking ticket saves for another show. These simulated records cover the 24 hours after each person first opened the wallet. Each held one unsaved ticket for the show and had at least 24 hours before it started.

| Person | Save taps | Device confirmed save |
| --- | ---: | --- |
| A | 1 | Yes |
| B | 3 | Yes |
| C | 2 | No |
| D | 1 | Yes |
| E | 0 | No |

Three of the five saved a ticket, giving a conversion rate of **3 ÷ 5 = 60%**. If you ask how many of those who tapped the button succeeded, the [denominator](../data-context/README.md) changes to four people. That rate is 75%.

## How to check

Dividing three people by seven taps mixes units. One fewer retry by B would change the tap count while the same three people would still have saved a ticket.

## Related content

In [Analysis and Iteration](../../practice/analytics/README.md), check overall conversion by person. Then use [Funnel Analysis](../funnel-analysis/README.md) to find where people stopped.

[Reading Guide · Conversion Rate](../../resources/reading/conversion-rates.md) How should three retries affect the numerator?
