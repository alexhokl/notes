# AGENTS.md

Personal Markdown notes covering software development, infrastructure, and
spoken languages.

## Japanese Notes

Read `spoken_languages/japanese/AGENTS.md` before editing any file under
`spoken_languages/japanese/` (vocabulary, kanji, grammar patterns, notations,
or topic files).

## Layout and Markdown Style

- Top-level topics live in `<topic>.md` or `<topic>/` (with a `README.md`).
- Wrap bullet text around 80 columns and nest bullets with `-`, `*`, `+`.
- Files with a Table of Contents keep it at the top above a `____` delimiter.

## Cloud Build (`cloudbuild.yaml`)

- Parses `spoken_languages/japanese/vocabulary.md` with `japanese-notes-parser`
  and uploads the resulting `japanese_vocab.db` to
  `gs://alexhokl_public/japanese_vocab.db`.
