# Shendure Lab website

## Adding publications

- When adding a new paper, identify all collaborating labs (the corresponding authors, marked with the envelope icon on the paper, other than Shendure) and include them in the `collaboration` field, e.g. `"with Platt, Chiou, Snyder-Mackler Labs"`. Never use a vague "with multiple labs".
- Set `collaboration` in `src/content/publications/<slug>.json` and in the matching entry in `src/pages/research/*.astro` (and `_all-publications.json` where applicable).
- If it's unclear which labs are involved, ask before guessing.
- Format: `with Name, Name Labs` (comma-separated, no "and", capital "Labs"); a single lab is `with Name Lab`.

## Keeping research areas in sync with Featured Research

- The Featured Research Articles entry (`src/content/publications/<slug>.json`, shown on `/publications/research`) is the main format for every paper.
- A paper can appear under several research areas (`src/pages/research/*.astro`). Every one of those entries must match the Featured Research entry: author list (`authors` = citation prefix), `collaboration`, title, journal, year, PMID, article URL, thumbnail and PDF.
- Whenever you change a paper in one place, change it in all places, and mirror it in `_all-publications.json` and `public/data/publications-search.json` where they carry the field.
- Use the clean article URL (no tracking params such as `?cookieSet=1`, `?ijkey=...`, `?via%3Dihub`).
- If the research-area entries and Featured Research disagree, Featured Research wins unless the user says otherwise.
