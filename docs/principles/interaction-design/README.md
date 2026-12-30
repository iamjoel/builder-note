# Interaction Design

**Good interactions make it clear what you can do next, whether an action worked, and how to change your mind.**

![Open the wallet, book two seats, change the selection, retrieve both tickets and try refunding just one.](./assets/topic-map.svg)

[Wallet](#1-distinguish-why-the-wallet-is-empty) · [Booking](#2-keep-quantity-stock-limits-and-selection-in-sync) · [Changes](#3-review-and-change-the-selection) · [Delivery](#4-support-corrections-and-access-to-every-ticket) · [Refunds](#5-list-affected-seats-before-a-refund)

Try buying two tickets for Sunset Jazz. Then deliberately miss a target, leave the page, and change the order. Notice where you have to guess.

## How to apply it

### 1. Distinguish why the wallet is empty

Check for orders and active filters. Offer a next step that fits the cause.

Compare a [first visit](../empty-states/README.md#1-give-first-time-users-a-starting-point) with [a filter that hides every ticket](../empty-states/README.md#2-offer-a-way-to-clear-the-filter). Can you tell which wallet already has tickets? What would you tap in each one?

### 2. Keep quantity, stock limits and selection in sync

Carry over the party size, cap the quantity at available stock and update the total on selection.

- You searched for two people. Does the [ticket count still show two](../defaults/README.md) when you start booking?
- Saturday has three tickets left. Can you press the plus button enough times to [exceed that limit](../input-constraints/README.md)?
- A1 is selected. Try tapping the letters “A2” in the list. [Does the tap register](../target-size/README.md)? Watch for [the check mark and the new total](../immediate-feedback/README.md).

### 3. Review and change the selection

Keep selection marks and hold status across views and allow changes in place.

In the order summary, do the [symbols beside A1 and A2](../consistency/README.md#4-keep-selection-marks-across-views) still mean what they did on the map? After switching to chat with a friend, can you tell [how long the seats are on hold](../system-status/README.md)?

Try [deselecting A2](../reversible-actions/README.md). Did you keep A1? Switch to the list. Does [the action you learned on the map](../consistency/README.md#5-give-the-same-action-the-same-result) still work here?

### 4. Support corrections and access to every ticket

Place corrections by the error, show progress while saving and reveal the edge of the next ticket at entry.

Enter `cat@` in the delivery email field. Can you tell from the [error message](../error-messages/README.md) what to add? When saving several tickets, can you tell [how many are left](../progress-indicators/README.md)?

At the door, show a friend the first ticket. Without hints about how to switch, can they [find the second ticket](../affordances/README.md)?

### 5. List affected seats before a refund

Show seat numbers and the refund amount before confirmation and provide a way back to edit.

Suppose your friend can’t come and you want to return only A2. Select the entire order and stop before the final confirmation. Can you [spot that A1 is included too](../error-prevention/README.md)?

## How to check

Run through a test order. Select A1 and A2, leave and return to check the hold. Deselecting A2 should leave A1 intact. Select both again and issue the tickets. Return only A2 and check that A1 can still be shown.

## Related content

To transfer A2 to a friend, check what both people see in the [Product Design](../../practice/product-design/README.md#draft-transfer-flow) draft.

Use [Task Observation](../task-observation/README.md) to record pauses on a first attempt and [Motion](../motion/README.md) to investigate repeated taps.

[Reading Guide · Interaction Design](../../resources/reading/interaction-design.md) Can you refund one ticket and verify the other stays valid?
