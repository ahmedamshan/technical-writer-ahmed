# SEO checklist

Apply this checklist to every page.

- Unique, descriptive `title` in frontmatter (renders as `<title>` and page H1)
- Unique `description` in frontmatter, ≤160 characters, summarizes the page (not the
  category)
- Exactly one H1 (from `title`); no manual `# Heading` duplicating it in body content
- No skipped heading levels (H2 → H3, never H2 → H4)
- Slug is lowercase-kebab-case and stable (matches `astro.config.mjs` sidebar entry)
- Internal links use descriptive anchor text, not "click here" / "this page" / bare
  URLs
- Any image has meaningful `alt` text
- Page is reachable from the sidebar (no orphan pages)
- `astro.config.mjs` → `site` is set to the real deployed URL before publishing, so
  `@astrojs/sitemap` emits correct canonical URLs
- No duplicate `title`/`description` pairs across pages in the same category
- Every internal link and heading anchor works on the published site
