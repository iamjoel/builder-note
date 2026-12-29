# Documentation guidelines

## Writing style

Apply these guidelines to both English and Chinese notes.

- **Lead with the conclusion.** Open with the main point.
- **Highlight what matters.** Use subheadings to organize ideas and reserve bold text for key information.
- **Be concise.** Express one idea per sentence. Cut unnecessary introductions and repetition.

In `docs/`, start the body immediately after the title. Omit navigation links back to the homepage or to the other language version.

## Assets

- **Note-specific assets** belong in the note's own `assets/` subdirectory. Both language versions should reference the same files using relative paths such as `./assets/contrast.svg`.
- **Shared assets** belong in the repository's top-level `assets/` directory. Reserve it for files used by multiple distinct notes.

## README indexes

When adding a note under `docs/`, update the corresponding root README in the same commit. Place a relative link under the appropriate category and use the note's title as the link text.

- Link English notes such as `tools.md` from `README.md`.
- Link Simplified Chinese notes such as `tools.zh-CN.md` from `README.zh-CN.md`.

When adding both versions, update both indexes. Before committing, verify that each link opens the correct note in the intended language.

## Git commits

- Split changes by feature. Keep each commit focused on one independent change. Include related English and Chinese notes, assets, and index updates in the same commit.
- Write concise commit messages in English that describe the change.
