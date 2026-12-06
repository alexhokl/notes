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

## Link checking (`Taskfile.yml`)

- `task urls` prints the external URLs of Markdown links (`[text](url)`) in
  all `*.md` files, sorted and deduplicated, one per line. Bare URLs (mostly
  placeholders in code blocks) and non-public hosts (localhost, private IPs,
  `*.ts.net`, `example.*`) are left out.
- `task urls:check` fetches each of them with `curl` (GET, following
  redirects) and prints the ones not ending in 2xx as `<status> <url>`;
  it exits non-zero if any are broken. `000` is a DNS, connection or
  timeout failure. Tune with `PARALLEL=<n>` (default 16) and
  `TIMEOUT=<seconds>` (default 20); a full run takes about 2–3 minutes.
- 403 and 429 are often bot blocking, not dead links; check them in a
  browser before editing a note.

## Cloud Build (`cloudbuild.yaml`)

- Parses `spoken_languages/japanese/vocabulary.md` with `japanese-notes-parser`
  and uploads the resulting `japanese_vocab.db` to
  `gs://alexhokl_public/japanese_vocab.db`.
