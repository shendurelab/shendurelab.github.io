# Shendure Lab website

## Adding publications

- When adding a new paper, identify all collaborating labs (the corresponding authors, marked with the envelope icon on the paper, other than Shendure) and include them in the `collaboration` field, e.g. `"with Platt, Chiou, Snyder-Mackler Labs"`. Never use a vague "with multiple labs".
- Set `collaboration` in `src/content/publications/<slug>.json` and in the matching entry in `src/pages/research/*.astro` (and `_all-publications.json` where applicable).
- If it's unclear which labs are involved, ask before guessing.
- Format: `with Name, Name Labs` (comma-separated, no "and", capital "Labs"); a single lab is `with Name Lab`.
