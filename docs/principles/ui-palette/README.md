# UI Color Scales

**Giving each shade a purpose makes it easier to choose foregrounds and backgrounds on a new screen.**

## How to apply it

### 1. Assign shades to backgrounds, borders and foregrounds

Pick the lightest and darkest shades in the interface itself. Add a shade in between when you find a job that neither end can do well.

Group the colors in the booking flow by purpose. Try each group on a real component, such as the seat picker or the ticket confirmation badge. Record each value and its use.

| Color | Light | Medium | Dark |
| --- | --- | --- | --- |
| Neutral | Page fill | Divider | Seats and prices |
| Primary (gold) | Row fill | Button fill | Text on gold |
| Status (green) | Badge fill | Border | Check mark |

After paying, you want to know whether the ticket for A1 is ready. With three similar greens, the check almost disappears into the background. Keep the border at `#26956F`. Lighten the background to `#D8F5E7` and darken the check to `#10553E`. Reuse that combination on the order page and in the ticket wallet.

![On the left, three similar greens make the check next to A1 hard to see. On the right, the middle green stays on the border. The lightest green fills the badge and the darkest draws the check.](./assets/issued.svg)

## How to check

Find A1 on the order page and in the wallet. In both places the dark green check should stand out against the pale green background.

Try the existing shades on the next message. If you add words, measure the [text contrast](../text-contrast/README.md). Switch to grayscale to check which [non-color cues](../non-color-cues/README.md) still identify each state.

## Related content

![Knowledge map linking UI Color Scales to Contrast.](./assets/related-principles.svg)

- **[Contrast](../contrast/README.md)** · When the check and its background are both green, are they far enough apart in lightness?

[Reading Guide · UI Color Scales](../../resources/reading/ui-palette.md) Does the confirmation check mark stand out on both backgrounds?
