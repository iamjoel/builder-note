# Illustration catalog

**Choose artwork that works across topics.**

Keep scenes, props and labels tied to a specific example in the note’s own `assets/` folder.

[<img src="./cover.svg" width="104" alt="Illustration cards">](./cover.svg)

To reuse the stack of cards, copy `#illustration-cards` and the `#cat` group it references.

## Characters

### Faces

| [Cat](./characters/cat.svg) | [Bunny](./characters/bunny.svg) | [Bear](./characters/bear.svg) |
| --- | --- | --- |
| ![Orange tabby](./characters/cat.svg) | ![White rabbit](./characters/bunny.svg) | ![Brown bear](./characters/bear.svg) |
| `#cat` | `#bunny` | `#bear` |

Each face is centered near its local origin. Scale it uniformly to preserve its proportions.

### Full-body poses

Each sheet uses the same grid. Combine a character name with a pose to get its ID, such as `#cat-wave`, `#bunny-point` or `#bear-sit`.

| Left | Middle | Right |
| --- | --- | --- |
| `front` | `side` | `back` |
| `wave` | `point` | `sit` |
| `walk` | `jump` | `sleep` |

Copy the pose and the groups it references into the template’s `<defs>`. Position the character by the ground beneath its feet. To make a right-facing pose look left, mirror it around that point.

```svg
<use xlink:href="#bunny-point"
  transform="translate(240 285)
             scale(-1 1)"/>
```

#### [Cat](./characters/cat-poses.svg)

![Orange tabby from three angles, waving, pointing, sitting, walking, jumping and sleeping](./characters/cat-poses.svg)

#### [Bunny](./characters/bunny-poses.svg)

![White rabbit from three angles, waving, pointing, sitting, walking, jumping and sleeping](./characters/bunny-poses.svg)

#### [Bear](./characters/bear-poses.svg)

![Brown bear from three angles, waving, pointing, sitting, walking, jumping and sleeping](./characters/bear-poses.svg)

## Elements

| [Placeholder text](./elements/text.svg) | [Pointer](./elements/pointer.svg) |
| --- | --- |
| ![Highlighted heading and three lines of text](./elements/text.svg) | ![Mouse pointer](./elements/pointer.svg) |
| `#heading`, `#paragraph`, `#marker` | `#pointer` |

Draw `#marker` behind the heading. Position `#pointer` by its tip.

## Templates

Copy [comparison.svg](./templates/comparison.svg) into the note’s `assets/` folder. Rename it and replace the title. Copy the shapes you need into its `<defs>` once so the illustration works on its own.

![Cream comparison canvas with a red cross, a dashed divider and a green check](./templates/comparison.svg)

To compare sizes, copy `#cat` from [cat.svg](./characters/cat.svg) and place one `<use>` in each panel. The template already shifts the right panel by 480 units.

```svg
<!-- Inside #before -->
<use xlink:href="#cat"
  x="240" y="225"/>

<!-- Inside #after -->
<use xlink:href="#cat"
  transform="translate(240 225)
             scale(2)"/>
```
