# Reviewing a Ticket Reminder

**In this simulation, the reminder group had 10 more people who saved a ticket and 30 more who started without finishing, so we chose to investigate before expanding the trial.**

Sunset Jazz is a fictional show and all figures below are simulated. Reception is poor at the underground theater entrance. Some concertgoers assumed that seeing their seat in the wallet meant they could show the barcode offline.

## Why put the reminder beside the ticket?

A purchase email could reach people earlier, but they would have to return to the app and find their ticket. We chose [a short reminder beside the ticket](../../practice/creation/README.md) because people could tap “Save to phone” on the spot. We would miss anyone who left home without opening the wallet.

We expected more people to start saving and more to finish within 24 hours. Following [Distribution and Operations](../../practice/operations/README.md), we randomly split 400 eligible people attending the same show into two groups of 200. Only one group got the reminder. Both could save directly.

## What surprised us?

Using [the same counting rules](../../practice/analytics/README.md#how-do-we-calculate-the-24-hour-save-rate), we counted 80 people who saved their ticket in the original wallet and 90 in the reminder group. The rates were 40% and 45%, a difference of **5 percentage points**. Sorting the 200 people in each group by their final result revealed another difference.

| After 24 hours | Original | Reminder | Gap |
| --- | ---: | ---: | ---: |
| Never started | 100 | 60 | −40 |
| Started but didn’t finish | 20 | 50 | +30 |
| Saved | 80 | 90 | +10 |

The reminder group had 40 more people tap the button. Of the 140 who tapped, 90 finished and 50 did not. We decided to check what happened after the tap before making the reminder more prominent.

## Did the reminder make downloads less reliable?

The people who chose to tap the button could differ across groups. The reminder may have prompted some people to try saving with a weak connection when they would otherwise have waited. Others may have succeeded before their devices could send back a record. The table alone cannot [distinguish those explanations](../../principles/alternative-explanations/README.md).

Even with random assignment, a difference of 10 people at one show could reflect chance. We also lack records from the door to tell us how easily people with saved tickets got in.

## What will we do at the next show?

1. Check incomplete attempts in both groups against save times on the devices and network errors. If successful saves arrived late, recalculate both rates first.
2. If lost connections interrupted downloads, keep the reminder the same for everyone at the next show. Randomly assign one group to resume downloads automatically on reconnection. The other keeps manual retries. Before the trial, agree on [the smallest worthwhile improvement](../../principles/decision-thresholds/README.md) and how many people to observe. If the results are too uncertain to tell, keep manual retries while gathering more evidence.
3. Return to [Market Research](../../practice/research/README.md) and look for reports of barcodes that failed to open at the door despite a “Saved” label. If we can reproduce the problem, fix offline access first. Once both groups have the same save process, test the reminder again. Consider expanding only if the save rate improves again and offline tickets pass a test at the gate.
