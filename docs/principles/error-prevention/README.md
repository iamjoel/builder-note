# Error Prevention

**Error prevention gives people a chance to catch mistakes before the consequences become hard to reverse.**

## How to apply it

### 1. List affected items before confirmation

Identify actions that are difficult to undo. Before asking for confirmation, show exactly what the action will affect, what will happen, and how to go back and make changes.

Your friend can’t make the concert. You want a refund for A2 and still need A1 for yourself. Suppose the organizer offers a full refund of ¥180 per ticket. You accidentally select the whole order.

A prompt asking “Confirm refund?” gives you little reason to pause. Seeing A1, A2, and a refund of ¥360 lets you catch the extra ticket and go back to select just A2.

![The left refund dialog shows only a question mark. The right lists tickets A1 and A2 and a refund of ¥360 above the same buttons.](./assets/refund.svg)

## How to check

Preselect both tickets in a test order and ask someone to return only A2. Can they spot A1 before confirming, correct the selection and verify the new refund of ¥180?

Before paying, people can usually [undo a seat selection](../reversible-actions/README.md) directly. Asking for confirmation on every click can teach people to skip the warning.

## Related content

![Error Prevention branches into Visual and Interaction. All 4 techniques are linked below.](./assets/applications.svg)

### Visual

- **[Locating Errors](../error-location/README.md)** · Flag the row with the missing email address before the tickets go out.

### Interaction

- **[Interaction Targets](../target-size/README.md)** · Make the whole seat row tappable and check that adjacent targets don’t overlap.
- **[Input Constraints](../input-constraints/README.md)** · Disable the plus button at the ticket limit and keep the minus button active.
- **[Reversible Actions](../reversible-actions/README.md)** · Let buyers undo just the extra seat before they pay.

[Reading Guide · Error Prevention](../../resources/reading/error-prevention.md) Can buyers catch and correct a full refund before confirming?
