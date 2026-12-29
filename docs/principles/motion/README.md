# Motion

**Good motion gives people immediate feedback and helps them follow what changes on screen.**

You’re booking two seats together for Sunset Jazz. When you tap the second seat, you look for a check mark. When you zoom in, you want to keep both seats in view. At the door, you need the next ticket to settle so the usher can scan it.

Both sides of each animation play in sync. With reduced motion enabled, read the three frames from top to bottom to compare the start, midpoint, and end.

## When should feedback start?

**Respond as soon as someone taps, right where they tapped.** Start the animation on the tap. For example, begin drawing a check mark the moment someone selects an option.

You’ve picked A1 and tap A2 beside it. If the check mark waits for the whole row to refresh, you might tap again and accidentally deselect A2. Check A2 immediately to show your selection. Show that the seats are on hold only after the booking system confirms it.

![Both pointers tap A2 together. The check mark appears after a delay on the left and starts forming immediately on the right. A1 stays checked throughout.](./assets/feedback.svg)

## Where should you zoom in?

**Center the zoom on what people are looking at.** Mark the same point in the first and last frames. Check the middle frame to see whether that point drifts.

Before paying, you zoom in to make sure A1 and A2 are together. Zooming from the left edge pushes both checks off the screen. Center the zoom between the checks so you can inspect the pair without having to find them again.

![On the left, the two yellow seats slide out of view to the right as the map grows. On the right, the map zooms around the midpoint of the pair, keeping both checks in the center.](./assets/anchor.svg)

## How should the motion end?

**Let an item slide in quickly and slow down as it settles.** This is called easing out. Keep the start, destination, and duration fixed. Change only how far the item travels in each half of the animation.

The usher scans A1. You swipe left to bring up A2. Say the switch takes 240 milliseconds. At 120 milliseconds, the ticket on the left has covered just a quarter of the distance and has to speed up to finish. The one on the right has covered three quarters. It slows into place as you line it up with the scanner.

![Both A2 tickets slide from right to left. Halfway through, the left ticket is still near the start and the right ticket is near the destination. They reach the same spot at the same time.](./assets/easing.svg)

The animation plays at one eighth of the original speed. The five dots below each ticket mark its position every 60 milliseconds at full speed. The closer the dots, the slower the ticket moves.

## Did the motion help?

Ask a friend to select two seats, zoom in to check them, and show each ticket in turn. Watch for three things.

- **Did they tap twice?** Remove any delay between the tap and the first visible response.
- **Did they have to look for their seats again?** Replay the zoom and find the first frame where the checks drift.
- **Did they have to wait for the animation to finish?** Reverse the swipe halfway through. Does the ticket follow your finger right away?

Try the same tasks with reduced motion. Switch directly to the enlarged map and the next ticket. Keep the check marks, seat numbers, and barcodes. People should still be able to tell which seats they picked and which ticket they’re showing.
