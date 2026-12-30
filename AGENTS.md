# Documentation guidelines

## Writing style

Apply these guidelines to both English and Chinese notes.

- **State the note’s main point in the first sentence.** Put it in bold on its own line immediately after the title. Read it in isolation. It should tell readers the one idea to take away from the whole note. Save background, examples, and the first practical step for later.
- **Highlight what matters.** Use subheadings to organize ideas and reserve bold text for key information.
- **Be concise.** Express one idea per sentence. Cut unnecessary introductions and repetition.

In `docs/`, start the body immediately after the title. Omit navigation links back to the homepage or to the other language version.

### Organizing design knowledge

- **Give each concept one home.** Keep its full explanation, practical steps, and comparison illustrations in one note with English and Chinese versions.
- **Check for overlap before adding a note.** Search by meaning as well as name. If two passages teach the same decision in different settings, combine them. Add a new example only when it teaches a different application.
- **Separate concepts with independent tests.** Visual contrast helps readers tell elements apart. Text contrast has its own measurement and legibility criteria.
- **Connect concepts through topics.** Organize a topic around a task or a framework. Keep the scenario, questions, and reading order. Link to the relevant section of the concept note in the reader’s language instead of repeating the explanation or illustration.
- **Use case studies to show judgment.** Explain what works in the example and where it might fail. Link to the underlying concepts for the general guidance.

### Linking general principles and their applications

- **Keep the README organized by goal.** List each concept once under its primary goal and group. Show connections across goals in the notes. A general principle can inform several techniques, and one technique can apply several principles.
- **End a general principle with “Applications” (具体应用).** Use a table with columns for area, linked technique, and what to do. Group rows by Visual, Interaction, then Writing (视觉、交互、文字), following the README. Use one concrete detail from the linked example to show how the principle works.
- **End a technique with “Related principles” (相关原则).** Link back to each applicable general principle in a short bullet. Explain why it matters in this example or give the reader a question to check their work.
- **Choose links that teach something.** Include only relationships the examples support. Skip empty categories and omit the section if there is no relevant connection. Keep full explanations and illustrations in their original notes.
- **Maintain both directions together.** When adding, changing, or removing a relationship, update both notes in English and Simplified Chinese. Use relative links with the target note’s title in the same language. Verify that every application has a matching return link, every return link has a matching row, and both languages cover the same pairs.

### Explaining a design principle

Use **Principle → Practical steps → Real-world example → Illustration** in both versions of the concept note. State the principle once, then repeat steps 2–4 for each distinct application.

1. **Principle.** Open with one bold sentence explaining what the principle achieves and why it matters. Use the next sentence to explain how it works.
2. **Practical steps.** Name the elements to adjust and explain how to change them.
3. **Real-world example.** Show how the change helps someone complete a specific task.
4. **Illustration.** Place the before-and-after comparison directly below the example. Match its labels and visual changes to the text.

### Curating excellent examples

- **Group examples by the problem they solve.** State the reader’s question for each category. If an example serves several purposes, place it under its main one.
- **Choose representative examples.** Start with familiar situations that cover the main uses of the topic. Within each category, pick examples that demonstrate different techniques. Before adding another, check what it teaches that the others do not.
- **Explain the judgment.** Show the example in context, point out the detail that makes it work, and describe when the same technique could get in the way.

## Assets

- **Note-specific assets** belong in the note's own `assets/` subdirectory, which sits alongside the English and Chinese Markdown files. Store all illustrations and attachments there. Both versions share these files using relative paths such as `./assets/scale.svg`.
- **Shared assets** belong in the repository's top-level `assets/` directory. Reserve it for files used by multiple distinct notes.

### Design principle illustrations

Start with the [illustration catalog](assets/illustrations/README.md). See `docs/principles/contrast/assets/` for finished examples.

- **Group artwork by purpose.** Use `characters/` for recurring characters, `elements/` for individual shapes such as pointers and text placeholders, and `templates/` for reusable layouts under `assets/illustrations/`.
- **Choose a character pose.** Use the face files for portraits and the `characters/*-poses.svg` sheets for full figures. Choose a named group such as `#cat-wave`. Align full figures at ground level and mirror the group to reverse its direction.
- **Share only artwork that works across topics.** Keep scene-specific props and labels such as concert tickets, seat numbers and showtimes in the note, even when several notes use the same example. Add a preview and reusable IDs to the catalog for each new shared SVG.
- **Reuse existing artwork.** Start before-and-after examples with a copy of `assets/illustrations/templates/comparison.svg` in the note's own `assets/` folder. Copy the chosen shapes and their dependencies into the local `<defs>` once. Reference them with `<use xlink:href="#cat"/>` or the corresponding local ID. Keep the original outlines and proportions.
- **Show one change.** Divide a 960 × 400 canvas into equal halves with a dashed vertical line. Repeat the same scene under a red cross (`#db453c`) on the left and a green check (`#13835f`) on the right. Vary only what illustrates the principle.
- **Match the hand-drawn style.** Use slightly uneven charcoal strokes (`#25252a`) with rounded caps and joins on a cream background (`#fffaf0`). Reuse the animal motifs, gray lines for body text, and yellow highlights (`#ffd354`) where helpful.
- **Share one self-contained SVG.** Draw short labels as paths and avoid external assets or fonts. Include a descriptive `<title>`. In each note, explain the comparison in the local language using Markdown alt text.
- **Check the result.** Validate the XML and preview both notes at desktop and mobile widths. Check for clipping, unintended overlaps, and a clear difference between the two halves.

## README indexes

When adding a note under `docs/`, update the corresponding root README in the same commit. Place a relative link under the appropriate category and use the note's title as the link text.

- Link English notes such as `tools.md` from `README.md`.
- Link Simplified Chinese notes such as `tools.zh-CN.md` from `README.zh-CN.md`.

When adding both versions, update both indexes. Before committing, verify that each link opens the correct note in the intended language.

## Git commits

- Split changes by feature. Keep each commit focused on one independent change. Include related English and Chinese notes, assets, and index updates in the same commit.
- Write concise commit messages in English that describe the change.
