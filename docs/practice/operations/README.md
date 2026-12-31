# Distribution and Operations

**Put a reminder where its intended readers can act on it immediately and remove it once the task is done.**

Imagine that Sunset Jazz takes place in an underground theater with poor reception at the entrance. In [Market Research](../research/README.md), some concertgoers assumed that seeing a ticket in the wallet meant the barcode would work offline. The [Content Creation](../creation/README.md) exercise produced a short guide to saving tickets. Decide who will see the guide, where it belongs and when to remove it.

## Which channel fits the task?

To [choose a channel](../../principles/channel-fit/README.md), picture someone who first opens the wallet at the gate. Which channel could reach them before they head underground?

| Channel | What can the reader do here? | Decision for this trial |
| --- | --- | --- |
| Show page | Check the venue and decide whether to buy a ticket. | Leave the guide off this page. Many visitors have no ticket to save yet. |
| Purchase email | Read the instructions, then open the app and find the ticket. | Hold the email while we test what the wallet reminder can do on its own. |
| Beside the ticket in the wallet | Check the seat number and save the ticket on the spot. | Add an expandable guide beside “Save to phone.” |

Try saving a ticket with one hand. Can someone who knows the steps skip the guide and go straight to the button? Then try showing the barcode. Check whether [the reminder interrupts that task](../../principles/prompt-timing/README.md).

## Who sees the reminder?

Assume each person holds one ticket for this performance. Use [Audience Segmentation](../../principles/audience-segmentation/README.md) to choose who enters the trial. At their first wallet visit, people must hold a ticket for this show, have yet to save it offline and have at least 24 hours before showtime.

Randomly assign eligible people to two groups. The [control group](../../principles/control-groups/README.md) keeps the original save button. The other sees a reminder beside the same button. Hide the reminder if the ticket is absent, already saved or its status is unknown. Everyone outside the trial can still save tickets as usual.

Keep each person in their original group on later visits. Check the ticket and its save status again before each display. To [limit repeated reminders](../../principles/frequency-capping/README.md), keep a single reminder in place while it applies. Leave it collapsed and send no extra notifications.

## When should the reminder stop?

Test each situation separately before launch. Start each test with an unsaved ticket eligible for the reminder.

| What happened? | What should happen when the wallet reopens? |
| --- | --- |
| The save succeeded. | Show “Saved” and remove the reminder. Reopen the app offline and [check that the barcode works](../../principles/benefits/README.md#how-to-check). |
| The save failed. | Explain why and offer a retry. Keep “Saved” off the screen. |
| The person dismissed the reminder. | Stop reminding them about this performance. Keep the original save button. |
| The ticket was refunded or transferred away. | Remove the reminder for that ticket. |
| The first visit was 24 hours ago. | End this reminder even if the ticket is still unsaved. Send no follow-up email. |

Try a failed save just before the 24 hours end. When time runs out, **remove the reminder and keep the manual retry available**. Do the same if the person dismisses the reminder after a failed save.

Pause the launch if a saved barcode fails to open offline during testing. For each person and performance, log the group assignment and the time of each wallet visit. Record when the reminder appeared on screen, when it was dismissed, and [save attempts and results](../../principles/meaningful-outcomes/README.md#1-choose-the-observable-outcome-closest-to-the-goal) for that ticket.

To check [reach](../../principles/reach/README.md), count how many people in the reminder group actually had the reminder on screen. Add a [guardrail metric](../../principles/guardrail-metrics/README.md) for unwanted repeats. Among people who dismissed the reminder and reopened the wallet, what share saw it again? Use these records in [Analysis and Iteration](../analytics/README.md) to decide whether to continue.

[Reading Guide · Distribution and Operations](../../resources/reading/operations.md) Who should be excluded just before sending?
