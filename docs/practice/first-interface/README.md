# Designing an Interface from Scratch

**Let someone complete one task with a rough sketch to find out what the first version of your interface needs.**

Design a seat picker for Sunset Jazz. A friend has ¥400 for two adjacent seats on Saturday. Hand them your sketches and see if they can pick a pair and tell you the price. Stop at the order review.

## What goes on the first sheet?

Write down three decisions your friend has to make. Sketch each on a separate sheet and fill in real numbers.

| Your friend’s question | What to draw | What to watch |
| --- | --- | --- |
| Are there two tickets left for Saturday? | Friday sold out, three left for Saturday | [How many shows do they open to find out?](../../principles/information-architecture/README.md) |
| Which seats are together? | A row with only A1, A2, and A5 available | [Can they tell open seats from sold ones?](../../principles/non-color-cues/README.md#2-mark-seat-states-with-symbols) |
| Can I afford both tickets? | A1 and A2 at ¥180 each, ¥360 total | [Which price do they see first?](../../principles/visual-hierarchy/README.md#2-emphasize-the-total-and-keep-the-calculation-visible) |

Have your friend tap the paper while you swap sheets. When they choose A1, draw a check on the seat and write ¥180 as the total. When they tap A2, where do they look for [the new total](../../principles/immediate-feedback/README.md#2-update-the-seat-and-total-together)?

## What belongs on the same screen?

If your friend keeps flipping between sheets two and three to check the seat numbers and price, try [putting the summary beside the map](../../principles/composition/README.md). Run the task again in black and white. Can they see the cost change as they switch seats?

Make a clickable version that supports selecting, deselecting, and reviewing seats. Narrow the window to phone width. At what point do [the two panels need to stack](../../principles/composition/README.md#2-stack-the-panels-on-narrow-screens)?

## What if they can’t get the seats?

Keep “3 left” but make A1, A3, and A5 the open seats. Can your friend tell there’s no pair? When they switch shows, does the [ticket count stay at two](../../principles/defaults/README.md)?

Now let them pick a pair and wait for [the hold to expire](../../principles/system-status/README.md). Ask whether they can still pay and where they would tap next.

## When should you settle on styles?

Once your friend can pick and change seats without help, decide [which spacing, type sizes, and colors to reuse](../interface-styles/README.md). Run the [Ten Dimensions of UI Design](../../principles/ui-design-dimensions/README.md) review with someone who hasn’t seen the sketches. Note their first hesitation, change one thing, and try again.

This exercise draws on the feature-first approach in the opening chapter of *Refactoring UI* by Adam Wathan and Steve Schoger.

[Reading Guide · Designing an Interface from Scratch](../../resources/reading/first-interface.md) Can a friend find adjacent seats within budget using paper sketches?
