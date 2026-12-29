# How to Choose a Color Palette

**A good palette sets the mood, draws attention to what matters, and helps people tell things apart.**

Take Sunset Jazz. Orange on the poster suggests the warmth of the setting sun. Gold on the ticket draws your eye to the date. Blue and orange on the seating map help you tell sections A and B apart.

## How do you adjust a color?

If you’re still looking for a main color, try the six scenes in [What Do Colors Convey?](../color-and-mood/README.md).

Let’s start with orange for the poster. Switch your color picker to [HSL](https://www.w3.org/TR/css-color-4/#the-hsl-notation) and pick a vivid orange, `hsl(30 100% 50%)`. Change one value at a time.

- **Hue (H)** tells you which color you’re looking at. Move from 30° to 60° and orange turns yellow. A full 360° turn brings you back to the starting hue.
- **Saturation (S)** controls how vivid the color looks. Keep the hue and lightness fixed. Lower saturation from 100% to 0% and the orange turns gray.
- **Lightness (L)** controls how light or dark the color is. Set it to 25% for a deep brown or 75% for pale apricot. At the two extremes, 0% gives you black and 100% gives you white.

![The top row steps through hues at 30° intervals. The middle row increases saturation from gray to vivid orange. The bottom row increases lightness from black through brown, orange, and apricot to white.](./assets/hsl.svg)

If the orange feels too intense, try lowering saturation. If it looks too dark, raise lightness. When you’re happy with the color, switch to HEX to copy its code. The vivid orange above is `#FF8000`. The three pairs of digits represent red, green, and blue, in that order.

## How do you use a color wheel?

Join the ends of the hue strip from the first illustration to make a wheel. On this HSL wheel, red sits at 0° at the top. Each clockwise step adds 30°. Find orange at 30° and look at its neighbors, then across the wheel.

![On the left, red and yellow sit one step either side of orange. On the right, a 180° turn takes you from orange to blue.](./assets/color-wheel.svg)

Try [four color schemes](https://www.adobe.com/uk/creativecloud/design/discover/color-wheel.html) starting from the same orange. Pick the hues first, then adjust the lightness and saturation of each.

1. **Monochromatic.** Stay at 30°. Use pale orange for the sky, a deeper orange for the cat, and vivid orange for the sun. Light and dark separate the shapes.
2. **Analogous.** Move one step either way to get red, orange, and yellow. Lighten the red sky so the orange cat and yellow sun seem bathed in the same warm light.
3. **Complementary.** Turn halfway around the wheel to blue at 210°. Against a blue sky, the orange sun stands out.
4. **Triadic.** Take three hues spaced 120° apart for a playful mix of orange, mint green, and purple. Lighten the green and purple to keep the focus on orange.

![From left to right, the posters use shades of orange, neighboring red-orange-yellow, opposite orange and blue, and a triad of orange, green, and purple. The swatches below each show the sky, sun, and cat in that order.](./assets/schemes.svg)

I chose the second scheme and nudged the hues closer together. The sky is peach (`#FFE3CF`, about 25°), the cat is orange (`#FFAE71`, 26°), and the sun is gold (`#FFD354`, 45°). The sky and cat are almost the same hue. Their lightness values of about 91% and 72% keep them distinct.

## How do you put the palette to work?

### Sample colors from the poster

**Borrow colors from the main image to tie related designs together.** Pick a light color for the background and a dark one for the text. Take an accent color from the most recognizable part of the image.

The piano keys on the poster give the ticket its cream background and charcoal lettering. The setting sun supplies the gold behind the day of the week. When you scroll through tickets on your phone, those familiar colors help you spot Sunset Jazz.

![Both sides show the same poster. The blue and purple ticket on the left changes on the right to match the gold sunset and the cream and charcoal piano keys.](./assets/palette.svg)

### Use accents sparingly

**Save the most vivid color for the details readers need to compare.** Lay the tickets side by side. Find the detail that determines which ticket to pick. Keep its bright background and give the rest of the ticket a neutral shade.

Both shows start at 19:30, so the time won’t help you tell them apart. Limit the gold to the strip behind FRI and SAT. Now you can compare the days at a glance and pick Saturday’s ticket.

![On the left, both tickets are gold from top to bottom. On the right, only FRI and SAT have a gold background. The time and barcode sit on cream.](./assets/accent.svg)

### Check text contrast

**Make the text light or dark enough to stand out against its background.** Test the actual text and background colors with a contrast checker. [WCAG 2.2 Level AA](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) calls for a contrast ratio of at least 4.5:1 for normal body text.

White lettering on gold (`#FFD354`) gives a contrast ratio of about 1.43:1. Changing SAT to charcoal (`#25252A`) raises it to about 10.68:1. You can read the day more easily at the same type size.

![Both tickets use the same gold background and type size. SAT is hard to read in white on the left and stands out in charcoal on the right.](./assets/contrast.svg)

### Use colors consistently

**Use the same color for a category wherever it appears.** Pick distinct colors for the seating sections. Check each letter in the legend against the same letter on the map.

Your friend is in section A. The legend sends you to the blue seats, but that row says B. Restore blue to A in front and orange to B in back, and the legend leads you to your friend’s row.

![On the left, the legend shows blue for A and orange for B, but the seat colors are reversed. On the right, only the seats change color to match the legend.](./assets/consistency.svg)

### Add labels or symbols

**Make the information clear even when readers can’t tell the colors apart.** Label each colored area directly or give it a distinct symbol. This follows the [WCAG 2.2 guidance on color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).

On a black-and-white printout, the blue and orange seats look almost identical. Put A and B in the middle of their respective rows so you can still find section A near the stage.

![On the left, only the legend has letters. On the right, the front row is also marked A and the back row B.](./assets/cues.svg)

## Does the palette work?

Cover the title and ask a friend what time of day the poster suggests and what the music might sound like. Then ask them to find Saturday’s ticket and point to section A on the map.

- **Zoom out.** What catches their eye first, the day of the week or the whole ticket?
- **Return to actual size.** Can they read SAT and 19:30?
- **Switch to grayscale.** Can they still point to section A?
