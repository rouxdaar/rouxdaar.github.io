# ARCHITECTURE

This file is the rulebook for this website. Read it before changing anything.
It applies to me and to any AI tool working on this repo.

## Purpose

A personal site that should last decades. It has two parts:
- Work: case studies and a playful homepage, redesigned every year or two.
- Writing: a long-lived blog, published by committing Markdown files.

## Rule 1: No npm

- No `package.json`, no `node_modules`, no bundlers, no build tools besides Hugo.
- No CSS frameworks or preprocessors (no Tailwind, no Sass).
- No frontend frameworks (no React, Vue, Svelte).
- JavaScript is plain vanilla JS, in ES modules where needed.
- Third-party code is allowed only as a single vendored file in
  `static/js/vendor/`, with its name, version, and source URL in a comment
  at the top. Ask before adding anything.
- Fonts are self-hosted in `static/fonts/`. No Google Fonts or other CDNs.

## Rule 2: Three layers that never depend on each other's looks

1. Content (`content/`): Markdown with frontmatter. Plain text, portable.
   It must never contain layout, styling, or Hugo-specific code.
2. Structure (`layouts/`): a few Hugo templates. Keep them small and boring.
3. Expression (`static/`): CSS, JS, fonts, and the playful homepage.
   Redesigning this layer must never require editing content.

## Rule 3: URLs are permanent

- Writing: `/writing/slug/`
- Work: `/work/slug/`
- Lowercase, hyphens, no dates in URLs, trailing slash.
- The slug is the filename (or folder name for work projects).
- Never rename a published slug without adding a redirect.

## Rule 4: Frontmatter is the contract

Writing (`content/writing/slug.md`):
- title, date, summary, tags, status (seedling, budding, evergreen), draft

Work (`content/work/slug/index.md`, images in the same folder):
- title, year, summary, cover, role, draft

Do not invent new fields without updating this file.

## Rule 5: Styles

- `static/css/tokens.css` is the only place raw values live
  (colors, type scale, spacing, widths) as CSS variables.
- All other CSS files use those variables and never hardcode values.
- Load order: tokens, base, then section files (writing, work, home).
- Each section file styles only its own section.

## Rule 6: Images and media

- Web-sized images live in the repo next to their content.
- Original high-resolution files are kept outside the repo, in my own backup.
- Video is hosted externally and embedded.

## Rule 7: Working with AI tools

- Work on one slice or file at a time.
- Comment every file at the top with its purpose, in plain words.
- Explain every change in simple language.
- Prefer 10 lines of plain code over a new dependency.
- Never restructure folders without asking.
- Commit after every working change.

## Deployment

- Hugo (standard edition), version pinned in the GitHub Actions workflow.
- Hosted on GitHub Pages, deployed on push to `main`.
- Backup remote: a second Git host. Originals: external drive plus cloud folder.

## Yearly check

Open the site in current Chrome, Safari, and Firefox. Fix anything broken.