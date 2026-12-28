# QA checklist

Applied as a second pass over every recreated page, on top of this project's own
[style guide](style-guide.md). Where the two conflict, this project's style guide
wins for project-specific conventions (terminology table, aside usage, page template);
Google's guide governs everything else (grammar, word choice, sentence mechanics).

## Accuracy and completeness

- Every API name, option name, file name, and code sample matches the source
  technical content exactly — no invented behavior, no dropped functionality.
- No fact was silently changed while rewording.
- Every finding about the original page is checked against its published version and its
  source, not from memory.
- Nothing load-bearing was cut for brevity — trimming is for wording, not for facts.

## Google developer documentation style guide (developers.google.com/style)

- **Second person, active voice, present tense** (already required by this project's
  style guide — verify it's actually followed, not just declared).
- **No Latin abbreviations in running prose** — spell out "for example" (not "e.g."),
  "that is" (not "i.e."), "and so on" (not "etc.").
- **No patronizing language** — cut "simply," "just," "easily," "obviously," and
  similar words that imply the task is trivial for the reader.
- **"Can" for capability, "might" for possibility** — don't use "may" for either (it's
  ambiguous with permission).
- **Serial (Oxford) comma** in lists of three or more.
- **Contractions are fine** for an approachable tone ("don't," "it's") — don't force
  overly formal phrasing.
- **Numbers:** spell out zero through nine in prose; use numerals for 10+ and for all
  values in code, units, or version numbers.
- **No first-person plural** ("we recommend," "we'll now look at") — address the
  reader directly instead ("use X," "next, configure Y").
- **Restrictive vs. non-restrictive clauses:** "that" with no comma for restrictive
  clauses, "which" with a comma for non-restrictive ones.
- **UI/proper nouns vs. code:** code, file names, and literal values in code font;
  product/proper nouns in plain text (not code font unless they're literally code).
- **Sentence-case headings**, no trailing punctuation (already in this project's
  style guide — re-verify).
- **Short sentences, one idea each** — flag and split any sentence doing more than one
  job (a condition + an instruction + a caveat, all in one clause).

## Clarity, consistency, conciseness

- No sentence requires re-reading to parse (ambiguous pronoun reference, buried
  subject, stacked subordinate clauses).
- Terminology matches the shared table in the style guide with zero drift, including
  across pages written by different passes (for example, "load function" never becomes
  "loader" three paragraphs later).
- No redundant sentence restates a point already made in the same section.
- Every code block's language tag and file-path comment (where applicable) are
  correct and consistent with neighboring pages.
- Aside usage matches the style guide's note/tip/caution/danger definitions — an aside
  is never used for information that was simply moved for reading order.
