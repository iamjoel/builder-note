# Building a Set of UI Styles

**Record recurring design decisions by purpose so you can reuse them on the next screen.**

Put the Sunset Jazz show list and order summary side by side. Try designing a digital ticket with the styles you find on those two screens. Which choices carry over?

## Collect the values already in use

Circle elements that serve the same purpose. Suppose one screen uses 15 px for supporting text and the other uses 16 px. Try both at 16 px. Does the full showtime still fit on a phone? If so, keep one size.

When two choices look alike, compare neighboring steps. Can the [spacing separate shows](../../principles/size-scales/README.md#1-choose-spacing-within-and-between-groups)? Can the [type sizes distinguish the day from the time](../../principles/size-scales/README.md#2-choose-type-sizes-by-importance)?

## Give each value a job

Here’s one style sheet for this exercise. Start with values from your own screens when you try it on another project.

| Purpose | Style for this project | Try it on the ticket |
| --- | --- | --- |
| Within a group | 8 px | Between a seat number and its barcode |
| Between groups | 24 px | Between two tickets |
| Primary text | 24 px, bold | The seat number the usher needs |
| Supporting text | 16 px, regular | Section name beside the seat |
| Day to verify | Charcoal on gold | Saturday on the ticket |

Should the gold from the poster also mean “Scanned”? Pick [shades for the status](../../principles/ui-palette/README.md#1-assign-shades-to-backgrounds-borders-and-foregrounds), then turn off color. Do the [symbol and wording](../../principles/non-color-cues/README.md) still convey the status?

## When is a new step worth adding?

Show both tickets together. Ask a friend to point to [the barcode for A2](../../principles/proximity/README.md#3-bring-each-seat-number-closer-to-its-barcode). Increase the device text size and try a longer section name.

If only long names crowd out the seat number, try [changing where the text wraps](../../principles/typography/README.md). Suppose the same problem persists across several tickets. One gap leads to mismatched barcodes and the next pushes a barcode off screen. Try an intermediate value and record when to use it.

[Reading Guide · Building a Set of UI Styles](../../resources/reading/interface-styles.md) Can secondary text share one size across both pages?
