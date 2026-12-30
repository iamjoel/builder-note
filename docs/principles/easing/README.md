# Easing

**Easing helps people follow where an object starts and stops by changing its speed along the way.**

Keep the start, destination, and duration fixed. Change how far the object travels in each interval. Easing in starts slowly and speeds up. Easing out starts quickly and slows down.

## How to apply it

### 1. Bring a ticket to rest

How soon can you line up the next ticket with the scanner? Try easing out so the ticket gets close to its destination early and has time to settle.

The usher scans A1. You swipe left to bring up A2. Say the switch takes 240 milliseconds. At 120 milliseconds, the ticket on the left has covered just a quarter of the distance and has to speed up to finish. The one on the right has covered three quarters and can slow into place.

![Both A2 tickets slide from right to left. Halfway through, the left ticket is still near the start and the right ticket is near the destination. They reach the same spot at the same time.](./assets/easing.svg)

## How to check

The animation plays at one eighth of the original speed. The five dots below each ticket mark its position every 60 milliseconds at full speed. The closer the dots, the slower the ticket moves. With reduced motion enabled, compare the middle frames to see the difference.

Compare the last gap with the first. The ticket that eases out should cover less distance in the last interval. Both should arrive at the same time.

## Related content

![Knowledge map linking Easing to The Next Step.](./assets/related-principles.svg)

- **[The Next Step](../next-step/README.md)** · Can people anticipate where the next barcode will settle as they line up the phone?

[Reading Guide · Easing](../../resources/reading/easing.md) Which easing brings the barcode closer to its destination halfway through?
