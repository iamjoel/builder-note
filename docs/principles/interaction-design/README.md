# Interaction Design

**Good interactions make it clear what you can do next, whether an action worked, and how to change your mind.**

![Open the wallet, book two seats, change the selection, retrieve both tickets and try refunding just one.](./assets/topic-map.svg)

[Wallet](#open-the-ticket-wallet) · [Booking](#choose-two-tickets) · [Changes](#review-and-change-the-selection) · [Delivery](#get-the-tickets) · [Refunds](#what-if-plans-change)

Try buying two tickets for Sunset Jazz. Then deliberately miss a target, leave the page, and change the order. Notice where you have to guess.

## Open the ticket wallet

Compare a [first visit](../empty-states/README.md#an-empty-ticket-wallet) with [a filter that hides every ticket](../empty-states/README.md#no-tickets-match-the-filter). Can you tell which wallet already has tickets? What would you tap in each one?

## Choose two tickets

- You searched for two people. Does the [ticket count still show two](../defaults/README.md) when you start booking?
- Saturday has three tickets left. Can you press the plus button enough times to [exceed that limit](../input-constraints/README.md)?
- A1 is selected. Try tapping the letters “A2” in the list. [Does the tap register](../target-size/README.md)? Watch for [the check mark and the new total](../immediate-feedback/README.md).

## Review and change the selection

In the order summary, do the [symbols beside A1 and A2](../consistency/README.md#selection-marks) still mean what they did on the map? After switching to chat with a friend, can you tell [how long the seats are on hold](../system-status/README.md)?

Try [deselecting A2](../reversible-actions/README.md). Did you keep A1? Switch to the list. Does [the action you learned on the map](../consistency/README.md#results-of-an-action) still work here?

## Get the tickets

Enter `cat@` in the delivery email field. Can you tell from the [error message](../error-messages/README.md) what to add? When saving several tickets, can you tell [how many are left](../progress-indicators/README.md)?

At the door, show a friend the first ticket. Without hints about how to switch, can they [find the second ticket](../affordances/README.md)?

## What if plans change?

Suppose your friend can’t come and you want to return only A2. Select the entire order and stop before the final confirmation. Can you [spot that A1 is included too](../error-prevention/README.md)?
