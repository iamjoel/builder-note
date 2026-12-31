# Content Creation

**A useful reminder tells people what to do and helps those who are ready see that they can skip it.**

Take the fictional Sunset Jazz show from the [content brief](../planning/README.md). Reception is poor in the underground theater. The ticket app supports offline entry. Write a reminder for people who open their wallet with an unsaved ticket.

## What belongs beside the ticket?

The first draft reads “For a better concert experience, please prepare for entry in advance.” Hand it to a friend. Would they save the ticket or leave home earlier?

Keep the two details that affect the decision. **Why act now? What will that make possible?** Put the answer beside the ticket and use [the same button label](../../principles/consistency/README.md#1-use-the-button-label-in-instructions) people see in the app.

> **Sunset Jazz · Saturday 19:30**<br>
> Reception is poor underground. Need an offline ticket? Save it now to show the barcode without a signal.<br>
> **Save to phone**　　How do I check that it’s saved?

## What can wait until someone asks?

Tapping “Save to phone” starts the save immediately. People who want to [verify offline access](../../principles/addressing-concerns/README.md#1-answer-the-concern-beside-the-option) can expand the instructions.

> **How do I check that it’s saved?**<br>
> When “Saved” appears beside your ticket, turn on airplane mode and check that Wi-Fi is off. Close and reopen the app. Go to My Tickets and open Saturday’s show. If the barcode appears, you can show it offline. Turn airplane mode off when you finish.

After a successful save, remove the reminder. Keep “How do I check that it’s saved?” beside “Saved” so people can verify the ticket later.

If the app needs a live connection to show the barcode, replace the promise with a ticket pickup option the venue actually supports.

## How do you test the draft?

Give two people who have bought digital tickets a test ticket each. Both wallets show an unsaved ticket. Say only, “Imagine you’ll lose reception inside the theater. Get ready to go in.” When they say they’re ready, ask them to go offline and show the barcode.

**Both check their email first.** See what they find. Whether or not they can show a barcode, ask each person “What else do you think you need to do before you go in?”

| Test setup | What counts as success? | What to check if they struggle |
| --- | --- | --- |
| A has only an order confirmation | They find “Save to phone” unaided, wait for “Saved” and show the barcode after reopening the app offline. | If they miss the reminder, check [which ticket it sits beside](../../principles/relevance/README.md). If they leave after tapping, check [progress and completion cues](../../principles/progress-indicators/README.md). |
| B has downloaded an attachment the venue accepts | They show the barcode in the attachment offline and know they can skip saving. | If they think a second save is required, try “Already have a valid barcode you can show offline? You can skip this step.” |

If A only discovers the missing barcode offline, reconnect and give them a fresh unsaved test ticket. Without pointing out the button, watch where they look and when they stop. Go offline and reopen the app to check. Record the second attempt separately from the first.

If A misses the button, check [how they find the control](../../principles/interaction-design/README.md). If they spot it but hesitate over what it does, review [the label](../../principles/call-to-action/README.md).

After an edit, repeat both tests with people who haven’t seen the draft. When both pass, send the reminder, expandable instructions and saved state to [Distribution and Operations](../operations/README.md).

[Reading Guide · Content Creation](../../resources/reading/creation.md) Can guests display the barcode offline using only the reminder?
