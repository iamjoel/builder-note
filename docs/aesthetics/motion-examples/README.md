# Motion Design in Practice

**Good motion makes changes on screen easy to follow and can add a little joy to an ordinary task.**

These 12 examples are grouped by the question each one answers. Each animation loops unless you’ve enabled reduced motion, in which case you’ll see a still image. The timings describe the demos. Try faster and slower versions in your own interface.

## 1. Feedback

Did the interface register my tap?

### Pressing Send · Scale

![The yellow Send button and its paper plane shrink together under the pointer and return to full size on release.](./assets/press.svg)

**Shrink on press and spring back on release.** The button and its paper plane shrink to 92% of their size in 120 milliseconds. Lift your finger and the button rises with it, returning to full size in 160 milliseconds.

The press confirms the tap. Wait until the message arrives before showing a delivery receipt beside it.

### Turning on notifications · Position

![The switch beside a bell slides to the right. The track turns yellow and a check replaces the cross.](./assets/toggle.svg)

**Let the resting position tell people which setting is active.** The knob slides to the right in 240 milliseconds as a check replaces the cross. Even if you miss the motion, you can see that notifications are on.

If the change needs a separate Save action, a switch can give the impression that it has already taken effect. Consider a checkbox for that form.

## 2. State changes

How far along is this? Do I need to do anything?

### Completing an upload · Shape change

![A progress ring fills around an upload arrow. The stroke draws a check mark in the center as the arrow disappears.](./assets/upload.svg)

**Show the result where people are already watching the progress.** As the ring fills, the arrow fades. The line that drew the ring finishes as a check mark. Your eyes can stay in one place.

If a video still needs to be converted, show “Processing” first. Save the check for when the video is ready to watch.

### Correcting an email address · Shake

![An email field containing only cat@ shakes briefly. A warning icon and the example cat@example.com remain visible.](./assets/error.svg)

**A brief shake draws attention to the mistake.** The field settles after 320 milliseconds. The example stays visible so you can see where to add the missing domain.

Wait until the person finishes typing. Shaking the field as soon as they type @ interrupts a perfectly valid address in progress.

## 3. Spatial relationships

Where did this come from? Can I find it again when I go back?

### Opening a photo · Shared element

![The cat thumbnail on the left grows toward the center as the rabbit and bear fade away. It returns to its original spot when the photo closes.](./assets/expand.svg)

**Keep the same photo in view across both screens.** The cat moves from the left to the center and doubles in size. When you close the photo, it returns to its slot. You can pick up with the rabbit next door.

If the gallery has been sorted in the meantime, aim for the photo’s new location. Flying back into a different thumbnail would point to the wrong image.

### Going back to a list · Layers

![Tapping Back slides the cat profile off to the right while the animal list beneath it shifts a shorter distance in the same direction.](./assets/back.svg)

**Move the two layers different distances.** The profile slides a full screen to the right. The list underneath moves about a sixth of that distance. It feels as though the list has been there all along, ready for you to keep browsing.

Two tabs at the same level have a different relationship. Moving both the same distance helps them feel like peers.

## 4. Gestures

Can I see what will happen before I let go?

### Pulling to refresh · Rebound

![The pointer pulls down the animal list, revealing a refresh arrow. On release the list springs back, pauses as the arrow spins, then returns to the top.](./assets/refresh.svg)

**Leave room for the refresh indicator after release.** The list follows the pointer down, then springs partway back. The spinning arrow stays in view until the refresh finishes and the list returns to the top.

Leave a little room to scroll past the top before triggering a refresh. Otherwise, just trying to read the first row can reload the list.

### Reordering a list · Making room

![As the cat moves from first to last, the rabbit and bear each move up a row, leaving a gap before the pointer releases the cat.](./assets/reorder.svg)

**Use the gap to preview the new order.** Drag the cat past the rabbit and the rabbit moves up. Pass the bear and a space opens at the bottom. You can still change your mind and drag back.

A small wobble at the boundary between rows can make them swap repeatedly. Try waiting until the dragged card crosses the next row’s midpoint.

## 5. Guiding attention

Where should I look next?

### Adding to a cart · Arc

![A miniature cat tote arcs from the product to the shopping cart. The basket dips as the count changes to one.](./assets/cart.svg)

**End the motion where people can take the next step.** Tap the plus sign and the original tote stays put. A small copy flies into the cart in 800 milliseconds. The cart dips on impact and the count changes to one. Now you know where to check out.

For several quick additions, just update the count. A stream of flying bags can cover up the next product.

### Introducing an event · Staggered entrances

![The Jazz headline appears first, followed by a poster of a cat playing piano and then the event details.](./assets/stagger.svg)

**Let entrances overlap.** The headline, poster, and details each take 480 milliseconds to appear. Their starts are only 200 milliseconds apart, so the poster is already coming into view as the headline settles.

That sequence works for a first visit. When someone returns from the seat map to check the showtime, show the details immediately.

## 6. Delight

Which moments deserve a celebration?

### Liking a post · Particles

![A heart shrinks, pops up and turns red as stars and dots scatter. The red heart stays after the particles fade.](./assets/like.svg)

**Let the stars fade and the red heart stay.** A small burst of stars and dots follows the heart as it springs up. Once the burst fades, the filled heart still tells you that you liked the post.

When someone removes a like, return to the outline. A second burst could make it look as though they liked the post again.

### Finishing the last task · Character animation

![The last of three tasks gets a check mark. A tabby jumps between two stars, lands and waves beside the completed list.](./assets/celebrate.svg)

**Save the biggest gesture for a milestone.** The cat waits until the last task gets a check mark, then jumps, lands, and waves. You know you’re done for the day without counting the checks.

For the tasks in between, a check mark leaves you free to move straight to the next one.

To decide where motion would help in your own interface, try the three checks in [Motion](../../principles/motion/README.md).
