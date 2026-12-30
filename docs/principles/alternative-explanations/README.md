# Alternative Explanations

**When several causes fit the same observation, look for evidence that would lead you to choose different fixes.**

## How to apply it

### 1. Identify records that distinguish possible causes

Write down just what you observed. For each explanation, ask what else you would expect to see if it were true. Start with clues that could change your next move.

In the simulated trial in [Analysis and Iteration](../../practice/analytics/README.md#what-should-we-change-next), 50 people in the reminder group tapped the button but had no recorded save within 24 hours. Pick one person and compare when the device saved the ticket with when the server received the record.

| Possible cause | What to check for each person | What to try if confirmed |
| --- | --- | --- |
| A download stopped. | The device logged a download interrupted by a lost connection and no later successful save within the window. | Test resuming on reconnection. |
| A record arrived late. | The device saved the ticket in time, but the server received the record later. | Recalculate using device save times. |

## How to check

Suppose someone lost their connection 23 hours after first opening the wallet and saved the ticket on a retry 10 minutes later. The server received the record at hour 25. Count that person as a success. Only the first attempt failed. If device records are unavailable, leave the cause unknown.

## Related content

Even if a connection dropped, you still need a [testable hypothesis](../testable-hypotheses/README.md) about [whether the reminder changed when people tried to save](../../cases/ticket-saving/README.md#did-the-reminder-make-downloads-less-reliable).

[Reading Guide · Alternative Explanations](../../resources/reading/alternative-explanations.md) Did the download stop or did the record arrive late?
