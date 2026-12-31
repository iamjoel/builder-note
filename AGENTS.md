# Documentation guidelines

## Editorial acceptance

Use the [editorial workflow](editorial/README.md) for new and revised notes in both languages. Keep review records separate from reader-facing notes. For review-only requests, report findings without editing.

1. **Start with the reader's need.** Name the reader, situation, current approach, obstacle and decision. Distinguish observed needs from assumptions.
2. **Match the test to the material.** Choose a [task by note type](editorial/tasks.md). Fix the reading scope, original task, one changed condition, expected results and any inapplicable criteria before scoring. Check handoffs separately across notes.
3. **Review independently.** Have two reviewers assess the same version and scope using the [rubric](editorial/rubric.md) without seeing each other's scores. Use a third reviewer for disagreements as specified in the workflow. Check the evidence, both languages and task results even when the score passes.
4. **Keep changes focused.** Fix demonstrated obstacles to the promised task. Keep optional extensions out of the score. Prefer a precise condition or counterexample over expanding the scope.
5. **Improve through use.** Repeat the original tests and compare revisions blind. Keep improvements that preserve prior successes. Record reader feedback and confirmed author preferences for later reviews. Distinguish simulated results from real outcomes.

## Writing style

Apply these guidelines to both English and Chinese notes.

- **State the note’s main point in the first sentence.** Put it in bold on its own line immediately after the title. Read it in isolation. It should tell readers the one idea to take away from the whole note. Save background, examples, and the first practical step for later.
- **Highlight what matters.** Use subheadings to organize ideas and reserve bold text for key information.
- **Be concise.** Express one idea per sentence. Cut unnecessary introductions and repetition.

In `docs/`, start the body immediately after the title. Omit navigation links back to the homepage or to the other language version.

### Organizing the collection

- **Principles** explain decisions readers can reuse. Use Research (调研) for how to identify user needs and assess evidence. Under Creation (创作), keep the four reader goals and their General, Visual, Interaction, and Writing groups. Use Growth (增长) for how to reach more people and judge whether they continue to benefit.
- **Practice** follows the work. Use `docs/practice/research/`, `planning/`, `creation/`, `operations/`, and `analytics/` for market research, content planning, creation, distribution and operations, and analysis and iteration. Give each stage a decision, a usable output, and a link to the next relevant task. A finding can send readers back to research.
- **Aesthetics** develops judgment through close observation and exercises. **Cases** examine decisions in a specific situation. Put new cases under `docs/cases/`. **Resources and Tools** collects reusable materials and tools.
- Keep working links to existing notes when reorganizing the indexes. A topic can point to a note in another directory. Add a category when it has something readers can use.

### Connecting concepts, methods, and cases

- **Give each concept one home.** Keep its full explanation, practical steps, and comparison illustrations in one note with English and Chinese versions.
- **Check for overlap before adding a note.** Search by meaning as well as name. If two passages teach the same decision in different settings, combine them. Add a new example only when it teaches a different application.
- **Separate concepts with independent tests.** Visual contrast helps readers tell elements apart. Text contrast has its own measurement and legibility criteria.
- **Connect concepts through topics.** Organize a topic around a task or a framework. Keep the scenario, questions, and reading order. Link to the relevant section of the concept note in the reader’s language instead of repeating the explanation or illustration.
- **Use case studies to show judgment.** Explain what works in the example and where it might fail. Link to the underlying concepts for the general guidance.

### Writing about research, practice, and results

- **Market research.** Start with a decision and a question that could change it. Identify whose needs you studied, how you found them, and which alternatives they use today. Separate reported opinions from observed behavior. Include a contrary finding or say what would overturn the recommendation.
- **Planning.** Turn one finding into a brief. Name the audience, the desired action, the promise, the format and the channel. Define success and a possible downside before publishing. Link to the metric definition.
- **Creation.** Show the actual draft or artifact. Explain one consequential edit, how to test it with the intended audience, and what would make you revise it.
- **Distribution and operations.** Explain where and when to reach people, who should be excluded, and when to stop. Cover repeat exposure and at least one failure or recovery path.
- **Analysis.** Define the population, unit, numerator, denominator, counting rules, and observation window. Show the underlying counts and a reproducible comparison. Separate observations from explanations. State what the data cannot establish and what decision comes next.
- **Case studies and retrospectives.** Give the context, alternatives, choice, and trade-off. In a retrospective, compare the expected and observed results, check for competing explanations, and choose a follow-up with a decision criterion. Link to the method instead of repeating it.
- Cite sources for real findings. Label fictional scenarios, simulated data, and assumptions where they first appear. Keep the numbers, sample definitions, dates, and interface labels consistent between stages and languages.
- Use a worked decision, sample brief, or calculation when it best illustrates a method. Reserve the visual comparison template for design changes.

### Structure of every note in `docs/principles/`

Use the same structure for every concept, method, and topic in English and Simplified Chinese. See [Relevance](docs/principles/relevance/README.md) and [相关性](docs/principles/relevance/README.zh-CN.md). Use exactly three second-level headings in the order below.

- **Opening without a section heading.** Put one bold sentence immediately after the title. Explain the idea and why it matters. Add a short explanation of how it works if helpful. Omit “What it is” and “是什么” headings.
- **`## How to apply it` / `## 怎么做`.** Give each distinct method a numbered third-level heading, starting with `### 1. ` even for a single method. Use an action as the heading. Explain what to do first, then show a concrete example. Keep each example and its illustration, table, or calculation with the method it demonstrates. Repeat this sequence for each method.
- **`## How to check` / `## 怎么检验`.** Give readers a task, question, or calculation they can try on the example. State what they should observe and how to judge the result. Explain what to revisit if the check fails.
- **`## Related content` / `## 相关内容`.** End with relevant links and explain how each helps with the task. Keep existing maps and their links together here. For notes without a relationship map, link to a useful concept, practice, or case. Use unnumbered third-level headings for groups within this section.

Keep methods in the same order in both languages. When renaming or numbering headings, update links to those sections in the note, both indexes, and other notes. Verify that each link reaches the intended section in the reader’s language.

### Linking general principles and their applications

These maps and return links apply to the goals under Creation (创作). For methods shared across stages, link to the relevant practice from the method and back to the method where readers use it.

- **Keep the README organized by goal.** List each concept once under its primary goal and group. Show connections across goals in the notes. A general principle can inform several techniques, and one technique can apply several principles.
- **General principles.** Start “Related content” (相关内容) with a hand-drawn knowledge map connecting the principle to its areas and techniques. Share one bilingual `./assets/applications.svg` across both notes. See [Contrast](docs/principles/contrast/assets/applications.svg) for an example.
- **Follow the map with links.** Use a subheading for each area in README order, Visual, Interaction, then Writing (视觉、交互、文字). List the techniques in map order. Give each a clickable Markdown link and one concrete detail from its example so the list also works without the image.
- **Techniques.** Start “Related content” (相关内容) with a hand-drawn map from the technique to its general principles. Share one bilingual `./assets/related-principles.svg` across both notes. Use a single arrow for one principle and a branch for each additional principle. See [Non-Color Cues](docs/principles/non-color-cues/assets/related-principles.svg) for an example.
- **Follow the map with return links.** List each principle in map order as a short bullet with a clickable Markdown link. Explain why it matters in this example or give the reader a question to check their work.
- **Choose links that teach something.** Include only relationships the examples support. Skip empty categories. Keep full explanations and illustrations in their original notes.
- **Maintain both directions together.** When adding, changing, or removing a relationship, update both maps and both notes in English and Simplified Chinese. Use relative links with the target note’s title in the same language. Verify that the maps, application lists, and return links cover the same pairs in both languages.

### Explaining a design principle

For each numbered method, name the elements to adjust and explain how to change them. Show how the change helps someone complete a specific task. Place the before-and-after comparison directly below the example. Match its labels and visual changes to the text.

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
