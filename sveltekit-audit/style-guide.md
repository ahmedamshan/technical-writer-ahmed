# Style guide: SvelteKit docs (recreated)

This guide governs every page recreated in this project. It exists so the docs read as
one voice instead of six separately-translated categories. Apply it uniformly; deviations
should be a deliberate, noted exception, not an accident.

## Voice and tone

- **Second person, imperative mood.** "Create a file at `src/routes/+page.svelte`," not
  "You can create a file..." or "The developer should create a file...".
- **Present tense.** "SvelteKit renders the page on the server," not "will render."
- **Active voice.** "The adapter generates a Node server," not "A Node server is generated
  by the adapter."
- **No marketing language.** Never "blazing fast," "seamlessly," "just works," "powerful."
  State what the thing does and let the reader judge.
- **Say "you," not "the user" or "developers."** The reader is the one writing code.

## Page structure (template every page follows)

1. **Frontmatter** — `title`, `description` (used for SEO meta description; one sentence,
   unique per page, ≤160 characters), and `sidebar.order` where the position within a
   category isn't alphabetical.
2. **One-paragraph lead** — what the page covers and why it matters, before any heading.
   No "In this guide, we will..." — just say what the feature does.
3. **H2 sections** — no H1 in body content (the frontmatter `title` renders as the page's
   H1 automatically). Never skip a heading level (no H2 → H4).
4. **Code examples before or immediately after the concept they illustrate**, never
   batched at the end of a page.
5. **"Next steps" or related-page links at the bottom**, not scattered inline, so the main
   text stays uninterrupted.

## Terminology (use consistently — do not vary for "readability")

| Use this | Not this |
|---|---|
| load function | loader, data loader |
| route | page (unless specifically discussing rendered output) |
| endpoint / `+server.js` file | API route (only on first mention, then "endpoint") |
| form action | action handler |
| adapter | deployment adapter, deploy target |
| the `<script>` block | script tag (in prose; `<script>` in code) |

## Code blocks

- Always tag the language: ` ```svelte `, ` ```js `, ` ```bash `, ` ```diff `.
- Show the file path as the first comment line when the snippet is a whole file:
  `// src/routes/+page.server.js`.
- Keep examples runnable — no `// ...` elisions that would break copy-paste, unless the
  elision is clearly mid-function and marked `// ...`.
- Prefer one focused example over one exhaustive one; link to a second page for edge cases
  rather than cramming them into the same block.

## Admonitions (Starlight asides)

Use sparingly — more than one per page dilutes their signal.

- `:::note` — supplementary context that isn't essential to follow along.
- `:::tip` — an optional shortcut or better approach.
- `:::caution` — a common mistake or foot-gun (for example, "this runs on every request").
- `:::danger` — data loss, security, or breaking-change risk only.

## Headings

- Sentence case: "Loading data on the server", not "Loading Data On The Server".
- No punctuation at the end of a heading.
- Headings describe the task or concept, not the mechanism: "Redirect after a form
  submission" beats "Using the redirect() function".

## SEO requirements (every page, no exceptions)

- Unique `title` (becomes `<title>` and H1) and `description` (becomes `<meta
  name="description">`) in frontmatter — see the [SEO checklist](seo-checklist.md).
- Exactly one H1 per page (from `title`), sequential H2/H3 nesting.
- Internal links use descriptive text ("see Form actions"), never "click here" or "this
  page".
- Internal links use the full path with a final slash, such as `/core-concepts/routing/`.
  Relative paths, such as `../core-concepts/routing`, break on the published site.
- Images (if any) carry `alt` text describing content, not "image" or the filename.
- Slugs are lowercase-kebab-case and match the sidebar entry in `astro.config.mjs`.

## What "recreate" means here

Do not copy Svelte's docs text and reformat it. Read the source page, identify its
structural/clarity problems (see the per-category audit notes), and rewrite the content
from that understanding — restructured headings, tightened prose, consistent terminology,
and this style guide applied throughout. Technical accuracy must match the source; wording
and structure should not.
