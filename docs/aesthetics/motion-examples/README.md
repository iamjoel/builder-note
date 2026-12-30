# Motion Design in Practice

**Good motion makes changes on screen easy to follow and can add a little joy to an ordinary task.**

These 36 examples are grouped by the question each one answers. Each technique has one main demonstration followed by two more uses side by side. Each animation loops unless you’ve enabled reduced motion, in which case you’ll see a still image. The timings describe the demos. Try faster and slower versions in your own interface.

## 1. Feedback

Did the interface register my tap?

### Pressing Send · Scale

![The yellow Send button and its paper plane shrink together under the pointer and return to full size on release.](./assets/press.svg)

**Shrink on press and spring back on release.** The button and its paper plane shrink to 92% of their size in 120 milliseconds. Lift your finger and the button rises with it, returning to full size in 160 milliseconds.

The shrinking button gives [immediate feedback](../../principles/immediate-feedback/README.md) that the app registered the tap. Wait until the message arrives before showing a delivery receipt beside it.

A dip in the shutter tells you the camera registered your tap. On a calculator, only the 8 key shrinks, so the next key stays where you expect it.

![The camera shutter on the left and the calculator’s 8 key on the right shrink on press and return to full size on release.](./assets/press-more.svg)

### Turning on notifications · Position

![The switch beside a bell slides to the right. The track turns yellow and a check replaces the cross.](./assets/toggle.svg)

**Let the resting position tell people which setting is active.** The knob slides to the right in 240 milliseconds as a check replaces the cross. Even if you miss the motion, you can see that notifications are on.

If the change needs a separate Save action, a switch can give the impression that it has already taken effect. Consider a checkbox for that form.

Switch to night mode and the knob travels from the sun to the moon. Change the photo view and only the underline moves. Both icons stay put.

![The knob moves from day to night on the left. The underline slides from grid to list on the right.](./assets/toggle-more.svg)

## 2. State changes

How far along is this? Do I need to do anything?

### Completing an upload · Shape change

![A progress ring fills around an upload arrow. The stroke draws a check mark in the center as the arrow disappears.](./assets/upload.svg)

**Show the result where people are already watching the progress.** As the ring fills, the arrow fades. The line that drew the ring finishes as a check mark. Your eyes can stay in one place.

If a video still needs to be converted, show “Processing” first. Save the check for when the video is ready to watch.

When playback starts, the triangle splits into two bars so you can pause in the same spot. When a menu opens, its outer lines cross to form the close button within reach.

![A play icon becomes a pause icon on the left. Three menu lines become a close icon on the right.](./assets/upload-more.svg)

### Correcting an email address · Shake

![An email field containing only cat@ shakes briefly. A warning icon and the example cat@example.com remain visible.](./assets/error.svg)

**A brief shake draws attention to the mistake.** The field settles after 320 milliseconds. The example stays visible so you can see where to add the missing domain.

Wait until the person finishes typing. Shaking the field as soon as they type @ interrupts a perfectly valid address in progress.

A wrong PIN makes the padlock shake and stay locked. A blocked deletion makes the folder shake and stay put with a warning badge. In both cases, explain the reason and what to do next.

![The lock on the left shakes and shows an exclamation mark. The folder on the right shakes and shows a prohibition symbol.](./assets/error-more.svg)

## 3. Spatial relationships

Where did this come from? Can I find it again when I go back?

### Opening a photo · Shared element

![The cat thumbnail on the left grows toward the center as the rabbit and bear fade away. It returns to its original spot when the photo closes.](./assets/expand.svg)

**Keeping the cat in view gives the transition [spatial continuity](../../principles/spatial-continuity/README.md).** The cat moves from the left to the center and doubles in size. When you close the photo, it returns to its slot. You can pick up with the rabbit next door.

If the gallery has been sorted in the meantime, aim for the photo’s new location. Flying back into a different thumbnail would point to the wrong image.

Watch the album cover grow out of the mini player. Then follow the map pin into the place card. One transition carries an entire picture across, the other just a small marker.

![The album cover grows toward the center on the left. A map pin becomes part of a place card on the right.](./assets/expand-more.svg)

### Going back to a list · Layers

![Tapping Back slides the cat profile off to the right while the animal list beneath it shifts a shorter distance in the same direction.](./assets/back.svg)

**Move the two layers different distances.** The profile slides a full screen to the right. The list underneath moves about a sixth of that distance. It feels as though the list has been there all along, ready for you to keep browsing.

Two tabs at the same level have a different relationship. Moving both the same distance helps them feel like peers.

Dismiss the bottom sheet and the list reappears from the top down. Close the sidebar and the list reappears from right to left. The exit direction hints at where to bring each panel back.

![A sheet slides down on the left. A sidebar slides left on the right. Both uncover a list.](./assets/back-more.svg)

## 4. Gestures

Can I see what will happen before I let go?

### Pulling to refresh · Rebound

![The pointer pulls down the animal list, revealing a refresh arrow. On release the list springs back, pauses as the arrow spins, then returns to the top.](./assets/refresh.svg)

**Leave room for the refresh indicator after release.** The list follows the pointer down, then springs partway back. The spinning arrow stays in view until the refresh finishes and the list returns to the top.

Leave a little room to scroll past the top before triggering a refresh. Otherwise, just trying to read the first row can reload the list.

At the end of an album, the last photo springs back to show there’s nothing beyond it. A card springs back after a short swipe to show the selection hasn’t changed.

![The last photo rebounds on the left. A short swipe on the right returns the cat card to the top of the stack.](./assets/refresh-more.svg)

### Reordering a list · Making room

![As the cat moves from first to last, the rabbit and bear each move up a row, leaving a gap before the pointer releases the cat.](./assets/reorder.svg)

**Use the gap to preview the new order.** Drag the cat past the rabbit and the rabbit moves up. Pass the bear and a space opens at the bottom. You can still change your mind and drag back.

A small wobble at the boundary between rows can make them swap repeatedly. Try waiting until the dragged card crosses the next row’s midpoint.

Move the yellow book from first to third and the next two books shift left in turn. Drag the starred tab and its neighbors do the same. Follow the gap to predict the new position.

![The yellow book on the left and the starred tab on the right move from first to third while their neighbors shift aside.](./assets/reorder-more.svg)

## 5. Guiding attention

Where should I look next?

### Adding to a cart · Arc

![A miniature cat tote arcs from the product to the shopping cart. The basket dips as the count changes to one.](./assets/cart.svg)

**End the motion where people can take the next step.** Tap the plus sign and the original tote stays put. A small copy flies into the cart in 800 milliseconds. The cart dips on impact and the count changes to one. Now you know where to check out.

For several quick additions, just update the count. A stream of flying bags can cover up the next product.

An envelope arcs into an archive box, showing where to retrieve it later. A landscape photo flies into an album pocket, confirming which album received it.

![An envelope arcs into an archive box on the left. A photo follows a curved path into an album on the right.](./assets/cart-more.svg)

### Introducing an event · Staggered entrances

![The Jazz headline appears first, followed by a poster of a cat playing piano and then the event details.](./assets/stagger.svg)

**Let entrances overlap.** The headline, poster, and details each take 480 milliseconds to appear. Their starts are only 200 milliseconds apart, so the poster is already coming into view as the headline settles.

That sequence works for a first visit. When someone returns from the seat map to check the showtime, show the details immediately.

A list unfolds from top to bottom. Bars rise from left to right across a chart. If people need to compare heights immediately, show all the bars together.

![Three list rows appear in order on the left. Four bars rise in sequence on the right.](./assets/stagger-more.svg)

## 6. Delight

Which moments deserve a celebration?

### Liking a post · Particles

![A heart shrinks, pops up and turns red as stars and dots scatter. The red heart stays after the particles fade.](./assets/like.svg)

**Let the stars fade and the red heart stay.** A small burst of stars and dots follows the heart as it springs up. Once the burst fades, the filled heart still tells you that you liked the post.

When someone removes a like, return to the outline. A second burst could make it look as though they liked the post again.

A favorite star scatters tiny stars. A newly unlocked medal sends out colorful dots. Once the particles are gone, can you tell what happened from the icon alone?

![Stars scatter around a favorite on the left. Dots burst around a medal on the right.](./assets/like-more.svg)

### Finishing the last task · Character animation

![The last of three tasks gets a check mark. A tabby jumps between two stars, lands and waves beside the completed list.](./assets/celebrate.svg)

**Save the biggest gesture for a milestone.** The cat waits until the last task gets a check mark, then jumps, lands, and waves. You know you’re done for the day without counting the checks.

For the tasks in between, a check mark leaves you free to move straight to the next one.

The rabbit’s leap at the finish line carries the energy of the race into the celebration. The bear finishes a book with a smile and a small wave, keeping the quiet mood of reading.

![A rabbit jumps beside a finish flag on the left. A bear smiles and waves after finishing a book on the right.](./assets/celebrate-more.svg)

To decide where motion would help in your own interface, try the three checks in [Motion](../../principles/motion/README.md).

[Reading Guide · Motion Design in Practice](../../resources/reading/motion-examples.md) Can you predict which cell the photo will return to?
