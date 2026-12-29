# Ten Dimensions of UI Design

**The most important question when evaluating an interface is whether people can complete their task with ease.**

Imagine you have ¥400 for two tickets to Saturday’s Sunset Jazz show. You want to sit together.

I look at the experience from ten angles. Each comparison changes one aspect of the design. What does that save you from having to find or figure out?

## 1. Information architecture

**Put information where people need it to make a decision.** List what people compare before choosing. Show those details in the list and save the rest for the next screen.

If the list only shows dates, you have to open each show to check availability. Put “Sold out” next to Friday and “3 left” next to Saturday. Now you know which seat map to open to look for a pair.

![The left list hides availability behind each date’s menu. The right list shows “Sold out” for Friday and “3 left” for Saturday.](./assets/information-architecture.svg)

## 2. Visual hierarchy

**Draw attention to the answer people need first.** Write down the question they’re asking. Give the answer the largest type or the strongest highlight. Keep the supporting details visible so people can check the answer.

Do two tickets fit your ¥400 budget? Move the emphasis from “¥180 × 2” to “¥360.” You can see the answer at a glance and still check the price per ticket.

![The left highlights the unit price and quantity. The right gives the same emphasis to the ¥360 total.](./assets/visual-hierarchy.svg)

## 3. Composition

**Give the main task enough room.** Find the area people interact with repeatedly. Place anything they need to check alongside it. Make sure they can see both at once.

On a desktop, finding adjacent seats means seeing the gaps between them. Move the divider to the right to enlarge the seating map. The order summary only needs room for A1, A2, and the total.

![On the left, the order summary crowds the map. On the right, the map gets more space while the seat numbers and total remain visible.](./assets/composition.svg)

## 4. Typography

**Keep details that people read as a unit together.** Keep hours with minutes and currency symbols with amounts. Enlarge the text on the narrowest screen you support and check where the lines break.

If “6/13 19:30” won’t fit on one line, move the whole time to the next line. You can check when the show starts with a quick glance at the ticket.

![The left ticket splits 19:30 across two lines. The right ticket gives the date and time a line each.](./assets/typography.svg)

## 5. Spacing and whitespace

**Leave less space within a group than between groups.** Move each label closer to the item it describes. Increase the gap between groups. Hide the dividers and check whether the groups still stand out.

Both tickets are on your phone. Put A1 and A2 just above their respective barcodes and leave a larger gap between tickets. When the usher asks for A2, you know which barcode to show.

![Even spacing leaves A2 midway between two barcodes on the left. On the right, each seat number sits close to its own barcode.](./assets/spacing.svg)

## 6. Color

**Reserve the accent color for the state people need to track.** Give each color a job and pair it with a symbol or label. Switch to grayscale. Can you still tell the states apart?

You’ve picked A1. Is A2 available? Use yellow with a check mark for selected seats, gray with a slash for sold seats, and an empty outline for open seats. The check mark still identifies your seat without the yellow.

![The left map uses three bright colors. On the right, only the selected seat A1 is yellow. The empty seat next to it is A2.](./assets/color.svg)

## 7. Interaction

**Show the result of each action immediately and let people change their minds.** List everything a click affects. Update those elements together, then reverse the action and check that each change is undone.

With A1 selected, click A2. A check mark appears and the total rises from ¥180 to ¥360. Click A2 again. The check mark disappears and the total returns to ¥180.

![Clicking A2 leaves the seat and price unchanged on the left. On the right, A2 gets a check mark and the total updates to ¥360.](./assets/interaction.svg)

## 8. Consistency

**Show the same state the same way wherever it appears.** Compare how each screen and component shows that state. Check the wording, icons, and colors side by side.

If the map marks your seats with checks but the summary uses stars, you might wonder whether those seats are recommendations. Repeat the checks in the summary so you can match A1 and A2 to the map.

![On the left, the seat map uses checks and the summary uses stars. On the right, both show selected seats as yellow squares with checks.](./assets/consistency.svg)

## 9. Motion

**Help people keep track of what they were looking at as the view changes.** Pick a reference point. Compare the first, middle, and last frames. Does the point stay visible? Is its movement easy to follow?

When you zoom in to check that A1 and A2 are together, center the zoom on those seats. The seats on either side slide out of view while your eyes stay on the pair.

![The left jumps straight from the full row to a close-up. Three frames on the right show a gradual zoom with the checked seats in the center.](./assets/motion.svg)

## 10. Art direction

**Make the same work recognizable in different settings.** Choose distinctive shapes and colors from the main artwork. At smaller sizes, preserve the recognizable silhouette and leave room for essential information.

The Sunset Jazz poster features a cat playing piano against an orange sunset. Carry the cat, sun, and piano keys onto the ticket. You can spot the show while flipping through tickets on your phone and still read the seat number and scan the barcode.

![Both posters show the same artwork. The left ticket has a generic gray star. The right ticket repeats the cat, sunset, and piano keys.](./assets/art-direction.svg)

## Did the changes help?

Ask a friend to find two adjacent seats for Saturday within a ¥400 budget. Have them stop before paying. Without pointing out where to click, watch for pauses, backtracking, and repeated clicks.

Then show them both digital tickets. Ask them to point to the barcode for A2 and tell you when the show starts.

If they can’t find availability, check the information architecture. If they mistake the price per ticket for the total, check the visual hierarchy. If they pick the wrong barcode, check its distance from the seat number. **Find the step where they got stuck before deciding what to change.**

Use the [Four Principles of Design](../design-principles/README.md) to adjust the layout. Then check the reading order and grouping with the [Five Principles of Visual Design](../visual-design-principles/README.md).
