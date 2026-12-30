# Ten Dimensions of UI Design

**Following a task from start to finish helps you find the design decisions that get in the user’s way.**

Ask a friend to find two adjacent seats for Saturday’s Sunset Jazz show with a budget of ¥400. Hold off on hints. Note where they pause, backtrack, or click twice, then use these ten questions to investigate.

## How to apply it

### 1. Find a show and two seats together

Check availability in the list, then follow the selected seats through layout, color and zoom changes.

1. **Information architecture.** Do they have to open each show to find one with at least two tickets left? Check [what the show list tells them](../information-architecture/README.md).
2. **Composition.** If the order summary fills most of the screen, can they still see which seats are next to each other? Try [giving the map more room](../composition/README.md).
3. **Color.** After they select A1, switch to grayscale. Can they tell whether A2 is available or sold? Check the [symbols on the seats](../non-color-cues/README.md#2-mark-seat-states-with-symbols).
4. **Motion.** When they zoom in to confirm the seats are together, do they have to find A1 and A2 all over again? Replay [the zoom](../spatial-continuity/README.md) and track the pair.

### 2. Check the order before paying

Start with a tap and follow the selection mark, total and result of undoing the tap.

5. **Interaction.** What happens to [the seat and the total](../immediate-feedback/README.md#2-update-the-seat-and-total-together) when they click A2? Can they [undo that choice](../reversible-actions/README.md) with a second click?
6. **Consistency.** Do the stars in the summary mean selected or recommended? Compare the [selection marks on the map and in the summary](../consistency/README.md#4-keep-selection-marks-across-views).
7. **Visual hierarchy.** Stop before payment and ask how much of the budget is left. Did they notice the ¥180 unit price first or [the ¥360 total](../visual-hierarchy/README.md#2-emphasize-the-total-and-keep-the-calculation-visible)?

### 3. Show the tickets at the door

Use the phone at check-in size. Inspect the show icon, start time and barcode in order.

8. **Art direction.** Can they spot Sunset Jazz among several tickets on their phone using [familiar details from the poster](../art-direction/README.md)?
9. **Typography.** Increase the phone’s text size. Can they still read [the 19:30 start time](../typography/README.md) at a glance?
10. **Spacing and whitespace.** Both tickets are on screen. Which [barcode](../proximity/README.md#3-bring-each-seat-number-closer-to-its-barcode) do they show when the usher asks for A2?

If your friend wants to keep A2 on their own phone, try transferring the ticket. Can you recognize them from the [recipient list](../recognition-over-recall/README.md) alone?

## How to check

Suppose your friend showed the barcode for A1. Adjust only the space between each seat number and its barcode. Next time, swap the order of the tickets and ask for A2 again. That helps you tell whether they understood the grouping or remembered the position.

## Related content

Use [Task Observation](../task-observation/README.md) to separate unaided and assisted attempts. Review changes and refunds with [Interaction Design](../interaction-design/README.md).

[Reading Guide · Ten Dimensions of UI Design](../../resources/reading/ui-design-dimensions.md) Which steps did each reviewer miss when checking adjacent seat selection?
