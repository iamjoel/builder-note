# Immediate Feedback

**Immediate feedback tells people their input registered so they’re less likely to tap twice by mistake.**

## How to apply it

Show a change right where the person taps. If the result depends on confirmation from another system, wait for that confirmation before reporting success.

### 1. Show the selection mark on tap

Compare the instant the person taps with the first sign of a check mark. Try starting the stroke as soon as the tap lands.

You’ve picked A1 and tap A2 beside it. If the check waits for the whole row to refresh, you might tap again and accidentally deselect A2. Check A2 immediately to show your selection. Show that the seat is on hold only after the booking system confirms it.

![Both pointers tap A2 together. The check appears after a delay on the left and starts forming immediately on the right. A1 stays checked throughout.](./assets/feedback.svg)

### 2. Update the seat and total together

List the details affected by a tap. Tap once and check that they all update together.

Each ticket costs ¥180. When you select A2, the total rises from ¥180 to ¥360. You can see that both tickets fit your ¥400 budget without leaving the map.

![Tapping A2 leaves the seat and total unchanged on the left. On the right, A2 gets a check mark and the total updates to ¥360.](./assets/interaction.svg)

## How to check

Delay the reservation response. Tapping A2 should show a check and a ¥360 total immediately. A confirmed hold should appear only after the response.

After the hold succeeds, tap A2 again. Does [undoing the selection](../reversible-actions/README.md) restore the total to ¥180?

Repeat the test with a different response from the system. A2 has sold, but A1 is still on hold. Even without another tap, clear the check on A2 and return the total to ¥180. Keep A1 selected and explain beside A2 that the buyer needs to pick another seat.

## Related content

![Knowledge map linking Immediate Feedback to Contrast.](./assets/related-principles.svg)

- **[Contrast](../contrast/README.md)** · A visible difference between states helps people tell whether their tap registered.

[Reading Guide · Immediate Feedback](../../resources/reading/immediate-feedback.md) Can you tell your tap registered before seat confirmation?
