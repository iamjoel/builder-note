# Reach Rate

**Measure the share of the intended audience that encountered a message to see how far it traveled.**

## How to apply it

### 1. Fix the audience and deduplicate impressions by person

Define the audience, time window, and qualifying exposure. Count each person once. If the only record is an on-screen impression, whether the reader understood the message remains an open question.

Suppose 100 people need a ticket reminder. These simulated records cover the day before the show. Fix the audience at the start of the day and count one impression each time the reminder comes into view.

| Exposure | Impressions | People reached |
| --- | ---: | ---: |
| 40 people once each | 40 | 40 |
| 20 people three times each | 60 | 20 |
| 40 people never | 0 | 0 |

The 100 impressions reached (40 + 20) ÷ 100 = **60%** of the audience. The denominator is the 100 people on the list. One more impression for each of the 60 people already reached would bring impressions to 160 and leave reach at 60%.

## How to check

Reduce each person’s impressions to a yes or no. The counts should add up to the original audience. Here 60 people had at least one impression and 40 had none, accounting for all 100.

## Related content

Here the list was fixed at the start of the day. Check whether the 40 people without an impression opened the wallet. If they didn’t, revisit the [channel](../channel-fit/README.md).

The trial in [Distribution and Operations](../../practice/operations/README.md) assigns people to groups when they first open the wallet. For reach in the reminder group, divide the number of members with an impression by the size of that group. People who never opened the wallet never entered the trial. To see how many of those reached then saved a ticket, calculate the corresponding [conversion rate](../conversion-rates/README.md).

[Reading Guide · Reach Rate](../../resources/reading/reach.md) How many people do a hundred impressions represent?
