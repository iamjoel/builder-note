# Text Contrast

**Enough contrast between letters and their background makes key details easier to read.**

Contrast depends on the difference in brightness between the letters and the background directly behind them.

## How to apply it

### 1. Measure text contrast on a solid background

Test the actual text and background colors with a contrast checker. [WCAG 2.2 Level AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) calls for a contrast ratio of at least 4.5:1 for normal body text.

White lettering on gold (`#FFD354`) gives a contrast ratio of about 1.43:1. Changing SAT to charcoal (`#25252A`) raises it to about 10.68:1. You can read the day more easily at the same type size.

![Both tickets use the same gold background and type size. SAT is hard to read in white on the left and stands out in charcoal on the right.](./assets/contrast.svg)

If you need to keep the white lettering, try darkening the background and measuring again. Compare the unrounded ratio with the threshold. A value of 4.49:1 falls short for normal text even if a tool displays 4.5:1.

### 2. Check the least legible stroke over an image

Follow the strokes of each letter to find the spot with the least contrast. For white lettering, pay particular attention to highlights. Check again whenever the crop changes.

On the Sunset Jazz poster, the white letters SAT cross a dark sky and a bright sun. You can read the S and A, but the T almost disappears. A charcoal strip behind all three letters makes the day easy to read.

![On the left, the white T in SAT falls on the bright yellow sun. On the right, a charcoal strip sits behind SAT. The image and lettering stay the same.](./assets/poster.svg)

## How to check

Try a narrow crop and find the lowest contrast under each letter in SAT. When testing against the normal text criterion, even the lowest ratio should reach 4.5:1. If the T falls over the sun, adjust the backing and measure again.

## Related content

![Knowledge map linking Text Contrast to Contrast.](./assets/related-principles.svg)

- **[Contrast](../contrast/README.md)** · The background catches the eye, while the difference in lightness makes the letters legible.

[Reading Guide · Text Contrast](../../resources/reading/text-contrast.md) Where is text hardest to read on the poster?
