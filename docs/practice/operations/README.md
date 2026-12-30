# Distribution and Operations

**Put a reminder where its intended readers can act on it immediately and remove it once the task is done.**

Imagine that Sunset Jazz takes place in an underground theater with poor reception at the entrance. In [Market Research](../research/README.md), some concertgoers assumed that seeing a ticket in the wallet meant the barcode would work offline. The [Content Creation](../creation/README.md) exercise produced a short guide to saving tickets. Decide who will see the guide, where it belongs and when to remove it.

## Which channel fits the task?

| Channel | What can the reader do here? | Decision for this trial |
| --- | --- | --- |
| Show page | Check the venue and decide whether to buy a ticket. | Leave the guide off this page. Many visitors have no ticket to save yet. |
| Purchase email | Read the instructions, then open the app and find the ticket. | Hold the email while we test what the wallet reminder can do on its own. |
| Beside the ticket in the wallet | Check the seat number and save the ticket on the spot. | Add an expandable guide beside “Save to phone.” |

Try saving a ticket with one hand. Can someone who knows the steps skip the guide and go straight to the button? Then try showing the barcode. Check whether [the reminder interrupts that task](../../principles/prompt-timing/README.md).

## Who sees the reminder?

Assume each person holds one ticket for this performance. Use [Audience Segmentation](../../principles/audience-segmentation/README.md) to choose who enters the trial. At their first wallet visit, people must hold a ticket for this show, have yet to save it offline and have at least 24 hours before showtime.

Randomly assign eligible people to two groups. One keeps the original save button. The other sees a reminder beside the same button. Hide the reminder if the ticket is absent, already saved or its status is unknown. Everyone outside the trial can still save tickets as usual.

Keep each person in their original group on later visits. Check the ticket and its save status again before each display. Keep a single reminder in place while it applies. Leave it collapsed and send no extra notifications.

## When should the reminder stop?

Before launch, use a test ticket to check each of these situations.

| What happened? | What should happen when the wallet reopens? |
| --- | --- |
| The save succeeded. | Show “Saved” and remove the reminder. Reopen the app offline and [check that the barcode works](../../principles/benefits/README.md#can-you-keep-the-promise). |
| The save failed. | Explain why and offer a retry. Keep “Saved” off the screen. |
| The person dismissed the reminder. | Stop reminding them about this performance. Keep the original save button. |
| The ticket was refunded or transferred away. | Remove the reminder for that ticket. |
| The first visit was 24 hours ago. | End this reminder even if the ticket is still unsaved. Send no follow-up email. |

Pause the launch if a saved barcode fails to open offline during testing. Once the trial starts, record the first visit, group assignment, reminder display, [save attempts and results](../../principles/meaningful-outcomes/README.md#which-step-counts-as-success) for each person and performance. Use these records in [Analysis and Iteration](../analytics/README.md) to decide whether to continue.
