# Analysis and Iteration

**Measure how many people reached the goal, then find where they stopped to decide what to change next.**

In the fictional [Sunset Jazz wallet trial](../operations/README.md), concertgoers can expand the guide or tap “Save to phone” directly. What helps at the underground theater with poor reception is a ticket they can open offline. Following [Meaningful Outcomes](../../principles/meaningful-outcomes/README.md), we’ll measure successful saves.

## How do we calculate the 24-hour save rate?

We’re measuring [conversion](../../principles/conversion-rates/README.md) from the first eligible wallet visit to a successful save. If someone retries three times, how many times do they count in each total below?

| Decision | Rule for this trial |
| --- | --- |
| Denominator | People who held a ticket for this performance, had yet to save it offline and had at least 24 hours until showtime when they first opened the wallet. Assume one ticket per person. |
| Numerator | People in the denominator who successfully saved that ticket offline within 24 hours of their first visit. Count success when the device confirms the offline save. |
| Counting | Divide the numerator by the denominator for each group. Count each person once, even after multiple visits, taps or retries. |

If someone first opens the wallet at 3 pm Wednesday and returns at 10 am Thursday, the window still closes at 3 pm Thursday. Wait until the last person has had a full 24 hours before comparing groups.

## Where did people stop?

Match records by person and performance. Count people at three successive steps within the same 24 hours. Keep everyone in their original group, including those who dismissed the reminder. These figures are **simulated**.

| Step | Original | Reminder |
| --- | ---: | ---: |
| Eligible | 200 | 200 |
| Tapped “Save to phone” | 100 | 140 |
| Saved offline | 80 | 90 |
| 24-hour save rate | 40% | 45% |

The original group saved at a rate of 80 ÷ 200 = 40%. The reminder group reached 90 ÷ 200 = 45%, **5 percentage points higher**.

What share of people who tapped the button finished saving? This question [changes the denominator](../../principles/data-context/README.md). The original group reached 80 ÷ 100 = 80%, compared with 90 ÷ 140 ≈ 64.3% in the reminder group. Use these rates to investigate the save process.

In the [funnel analysis](../../principles/funnel-analysis/README.md), track guide opens separately. Requiring this optional step would leave out people who saved directly.

**Check when the device saved the ticket.** Suppose two records arrive at hour 26. A saved at hour 23 and counts as a success. B saved at hour 25 and falls outside the window. Both stay in their original group denominators.

If reports are still pending after the window closes, label the figures with the reporting cutoff. When more records arrive, deduplicate and recalculate under the same rules.

## What should we change next?

Match records by person first. Everyone with a recorded save here also has a tap, so we can subtract the two counts. If some taps are missing, start with the people who have a recorded tap and count those without a recorded save.

- In the original group, 100 − 80 = 20 people tapped the button but had no recorded save.
- In the reminder group, 140 − 90 = 50 people had no recorded save after tapping, 30 more than in the original group.

Start by looking at what happened after the tap. Did both groups record saves the same way? To find out whether downloads failed, use [Alternative Explanations](../../principles/alternative-explanations/README.md#1-identify-records-that-distinguish-possible-causes) to check each person’s records.

Suppose a different trial shows that many people opened the guide but few tapped the button. Look one step earlier. Did the expanded guide hide the button? If so, try keeping the button in place and compare save rates again.

Choose one change to test and write down how you’ll judge it. Compare your plan with [the decision for the next show](../../cases/ticket-saving/README.md#what-will-we-do-at-the-next-show). To find out how people fared at the door, return to [Market Research](../research/README.md) and check the venue’s records.

## Will people save a ticket for their next show?

After this show, some people may go months without buying another ticket. To study [retention](../../principles/retention/README.md), first check who got another ticket they could save offline. When comparing people who first saved in different months, use [cohort analysis](../../principles/cohort-analysis/README.md) to check that each group has had a full calendar month after its first month.

If some shows require the wallet, does saving again tell you whether people want to use it? Follow the example in [Product-Market Fit](../../principles/product-market-fit/README.md) to examine guests who could also use an email attachment. Record which method they chose and whether the ticket passed the scan.

[Reading Guide · Analysis and Iteration](../../resources/reading/analytics.md) Which funnel step should you inspect first?
