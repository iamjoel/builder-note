# Alternative Explanations

**When several causes fit the same observation, look for evidence that would lead you to choose different fixes.**

Write down just what you observed. For each explanation, ask what else you would expect to see if it were true. Start with clues that could change your next move.

## Did all 50 downloads fail?

In the simulation in [Analysis and Iteration](../../practice/analytics/README.md), 140 people in the reminder group tapped the save button. Within 24 hours, 90 had a recorded success. That leaves 50 people without one.

| Possible cause | What to check for each person | What to try if confirmed |
| --- | --- | --- |
| A download stopped. | The device logged a lost connection and no later successful save within the window. | Test resuming on reconnection. |
| A record arrived late. | The device saved the ticket in time, but the server received the record later. | Recalculate using device save times. |

One person could lose the connection, retry successfully, and report the save late. Trace events in order for each person and show. Count that person once. If device records are unavailable, leave the cause unknown.

Even if a connection dropped, you still need a [testable hypothesis](../testable-hypotheses/README.md) about [whether the reminder changed when people tried to save](../../cases/ticket-saving/README.md#did-the-reminder-make-downloads-less-reliable).
