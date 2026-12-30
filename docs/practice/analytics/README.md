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

In the [funnel analysis](../../principles/funnel-analysis/README.md), track guide opens separately. Requiring this optional step would leave out people who saved directly. A device may report a successful save after it reconnects. Use the time of the save on the device to check the 24-hour window.

## What should we change next?

The counts show where the groups differ. The cause needs a separate check. For example, 20 people started saving without finishing in the original wallet, compared with 50 in the reminder group. How many of those 50 saw a download error? What [other explanations](../../principles/alternative-explanations/README.md) fit the same records?

| Observation | What should we check first? | One change to test |
| --- | --- | --- |
| Many open the guide but few start saving. | Is the save button still visible when the guide expands? | Keep the button in place and measure the save rate again. |
| More people start saving but successful saves barely change. | Did devices report errors, did records arrive late or did people leave? | If connections dropped, test resuming the download automatically when the device reconnects. |

If the groups record success differently, fix that discrepancy before comparing them. Write down a decision, an explanation to test and a condition for continuing. Compare your reasoning with [Reviewing a Ticket Reminder](../../cases/ticket-saving/README.md). To find out how people fared at the door, return to [Market Research](../research/README.md) and check the venue’s records.

## Will people save a ticket for their next show?

After this show, some people may go months without buying another ticket. To study [retention](../../principles/retention/README.md), first check who got another ticket they could save offline. When comparing people who first saved in different months, use [cohort analysis](../../principles/cohort-analysis/README.md) to check that each group has had a full calendar month after its first month.
