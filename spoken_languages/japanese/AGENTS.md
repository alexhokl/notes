# Japanese Notes

## General Guidelines

- Use Japanese script with the reading in parentheses where useful, followed by
  an English explanation.
- Prefer small, focused additions to existing topic files.
- Give new topic files generic names that can hold related future content (e.g.
  `meat_cuts.md` with `## 豚肉`, `## 牛肉`, and `## 鶏肉` sections, not
  `pork.md`). Store supporting diagrams in `./images/`.
- Update `README.md` when adding a new topic file or a substantial new section.

## Vocabulary (`vocabulary.md`)

`cloudbuild.yaml` parses `vocabulary.md` with `japanese-notes-parser` to build
`japanese_vocab.db`. Preserve the exact heading and bullet structure:

- Level headings: `## N5` through `## N1`, plus `## N0`.
- Category headings: `### <category>` (grammatical role or topic). Place each
  entry in the most specific applicable section.
- Verb pairs: in verb-pair sections, place the intransitive verb first (`- `)
  and nest the corresponding transitive verb beneath it (`  * `).
- Entry formats (wrap long English meanings onto 2-space indented continuation
  lines; the parser appends continuation lines to the previous entry):
  * With kanji: `- <kanji> (<kana>) - <English meaning>`
  * Kana-only: `- <kana> - <English meaning>`
  * Marked "Usually written using kana alone":
    `- <kana> - <English meaning>; aka <kanji>`
- Use nested bullets (`  * `) for related forms or supplementary notes.

Within each section, sort entries in standard gojuon order by Japanese reading
(the reading in parentheses, or the kana as written for kana-only entries):

`あいうえお`, `かきくけこ`, `さしすせそ`, `たちつてと`, `なにぬねの`,
`はひふへほ`, `まみむめも`, `やゆよ`, `らりるれろ`, `わをん`

Sort dakuten and handakuten with their base kana, placing voiced forms after
unvoiced (e.g. `か`, `が`; `は`, `ば`, `ぱ`).

## Jisho.org Source

Source every vocabulary entry's reading, JLPT level, category, and English
meaning from Jisho's JSON API, with the Japanese word URL-encoded:

`https://jisho.org/api/v1/search/words?keyword=<the_word>`

Select the entry matching both `japanese[].word` (when kanji is present) and
the intended `japanese[].reading`. For kana-only words, match
`japanese[].reading`. For homographs, verify the reading so metadata from
another reading is not used (e.g. `略`'s N3 tag belongs to `ほぼ`, not
`りゃく`).

Use only JMdict-backed senses; exclude Wikipedia definitions and other
non-dictionary senses unless the note explicitly documents that source:

- `senses[].english_definitions[]`: combine definitions across all applicable
  JMdict senses in source order, deduplicated, separated with `; `.
- `senses[].parts_of_speech[]`: use across the applicable JMdict senses to
  determine or verify the vocabulary section (`Noun`, `Suru verb`,
  `Intransitive verb`, `Transitive verb`, `Expressions (phrases, clauses,
  etc.)`, etc.).
- `senses[].tags[]`: when any applicable sense contains `"Usually written using
  kana alone"`, write the entry as `- <kana> - <English meaning>; aka <kanji>`.
- `jlpt[]`: map `jlpt-nX` to `## NX`. Always take the level from this field:
  when several levels are listed, use the easiest (highest `N` number); when
  empty, place the entry under `## N0`. For verb pairs, use the intransitive
  verb's level.

Omit Jisho URLs from individual vocabulary bullets unless a citation is
specifically needed.

## Kanji (`kanji.md`)

Tracks kanji whose Japanese stroke order or shape differs from Chinese, grouped
by shared stroke-difference pattern with `## Others` for uncategorised entries.

- Check all sections before adding; keep each kanji unique across the file.
- Format:
  `- <kanji> - [mojinavi](https://mojinavi.com/d/u<hex>#i-2) | [jisho](https://jisho.org/search/<encoded>%20%23kanji)`
  where `<hex>` is the lower-case Unicode code point (e.g. `挙` → `6319`) and
  `<encoded>` is the upper-case UTF-8 percent-encoding (e.g. `挙` →
  `%E6%8C%99`).

## Sentence Structures (`patterns.md`)

- Use the placeholders defined in `notations.md` (such as `noun`, `NP`, `Na`,
  `A`, `Aい`, `Aくて`, `R-`, `Vる`, `Vた`, `Vて`, and `Vない`), joined with
  ` + `. Pick the most specific placeholder for the required form (e.g. `Vて`
  rather than `V` when the て-form is required).
- Combine alternatives that share a suffix on one line with `/` (e.g.
  `nounだ/Naだ/Aい/Vる + そうだ`).
- For grammatical polarity, write "affirmative" and "negative", not
  "positive" (e.g. "the verb has to be affirmative"). Keep "positive" only for
  a favourable meaning.
- If a needed form is missing, add it to `notations.md` in the same format
  (notation, description, examples) rather than inventing an undocumented
  placeholder.

## Git Commits

Use these exact subject lines without specifics (put details in the commit body
when needed):

- `vocabulary.md`: `Updated Japanese vocabulary`
- `patterns.md`: `Updated Japanese patterns`
- `kanji.md`: `Updated Japanese kanji`
