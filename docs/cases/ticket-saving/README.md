# Reviewing a Ticket Reminder

**Despite the higher save rate in the simulated reminder group, we decided to investigate missing save records before expanding the trial.**

Sunset Jazz is a fictional show and all figures below are simulated. Reception is poor at the underground theater entrance. Some concertgoers assumed that seeing their seat in the wallet meant they could show the barcode offline.

## Why put the reminder beside the ticket?

A purchase email could reach people earlier, but they would have to return to the app and find their ticket. We chose [a short reminder beside the ticket](../../practice/creation/README.md) because people could tap “Save to phone” on the spot. We would miss anyone who left home without opening the wallet.

We expected more people to start saving and more to finish within 24 hours. Following [Distribution and Operations](../../practice/operations/README.md), we randomly split 400 eligible people attending the same show into two groups of 200. Only one group got the reminder. Both could save directly.

## What surprised us?

The reminder group’s [24-hour save rate](../../practice/analytics/README.md#where-did-people-stop) was **5 percentage points higher**. We expected an increase. What surprised us was that the reminder group had 10 more people with a recorded save and 30 more who tapped without one.

| After 24 hours | Original | Reminder | Gap |
| --- | ---: | ---: | ---: |
| Never started | 100 | 60 | −40 |
| Tapped without a recorded save | 20 | 50 | +30 |
| Recorded save | 80 | 90 | +10 |

A more prominent reminder might attract more taps, but it wouldn’t help anyone who ran into trouble afterward. We chose to investigate the save process first.

## Did the reminder make downloads less reliable?

We assigned people at random before showing the reminder. Those who later chose to tap may differ across groups. The reminder may have prompted some people to try saving with a weak connection when they would otherwise have waited. Even with identical software, the two groups of people who tapped could have different completion rates.

A difference of 10 people at one show could reflect chance. We also lack records from the door to tell us how easily people with saved tickets got in.

## What will we do at the next show?

1. Use [Alternative Explanations](../../principles/alternative-explanations/README.md#1-identify-records-that-distinguish-possible-causes) to investigate missing records in both groups. If late reporting alone explains the gap, correct the counts and keep the current download process.
2. If lost connections interrupted downloads, keep the reminder the same for everyone at the next show. Randomly assign one group to resume downloads automatically on reconnection. The other keeps manual retries. Before the trial, agree on [the smallest worthwhile improvement](../../principles/decision-thresholds/README.md) and how many people to observe. If the results are too uncertain to tell, keep manual retries while gathering more evidence.
3. Return to [Market Research](../../practice/research/README.md) and look for reports of barcodes that failed to open at the door despite a “Saved” label. If we can reproduce the problem, fix offline access first. Once both groups have the same save process, test the reminder again. Consider expanding only if the save rate improves again and offline tickets pass a test at the gate.

[Reading Guide · Reviewing a Ticket Reminder](../../resources/reading/ticket-saving.md) Does a missing success record prove a failed download?
