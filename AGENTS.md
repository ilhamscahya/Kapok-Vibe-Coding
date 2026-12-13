# AGENTS.md

## Project Overview

**Kapok Vibe Coding** (*Ngoding Tanpa Halu — Implementasi Spec Biar AI Gak Halu*) is an Indonesian-language e-book about Spec-Driven Development with AI, built with **Hugo (Extended)** and the **`hugo-book`** theme, deployed to GitHub Pages (`https://ilhamscahya.github.io/Kapok-Vibe-Coding/`).

- **Site config**: `hugo.yaml`
- **Theme**: `themes/hugo-book` (Git submodule: `https://github.com/alex-shpak/hugo-book`)
- **License**: Content licensed under CC BY-SA 4.0 (© 2026 Ilham Cahya Suherman)

## Repository Structure

- `hugo.yaml` — Main Hugo and `hugo-book` configuration (`defaultContentLanguage: id`, `BookTheme: "auto"`, `BookSearch: true`, `BookPortableLinks: 'warning'`, `BookServiceWorker: true`, `enableGitInfo: true`, `enableRobotsTXT: true`).
- `i18n/id.yaml` — Indonesian UI translations for `hugo-book`.
- `content/_index.md` — Landing page (`layout: landing`).
- `content/docs/` — Main book chapters and sections (rendered in the sidebar menu).
- `assets/styles/custom.css` — Custom CSS appended to the theme stylesheet bundle (`hugo-book` loads `styles/custom.css`, not `_custom.scss`).
- `static/` — Static files served from `/` (e.g., `cover.jpg`, `favicon.png`).
- `.github/workflows/main.yml` — GitHub Actions workflow that builds with `hugo --gc --minify` and deploys to GitHub Pages on push to `main`.

### Do Not Edit Directly

- `themes/hugo-book/` — Managed as a Git submodule. Override templates via top-level `layouts/` or styles via `assets/styles/custom.css`.
- `public/`, `resources/`, `.hugo_build.lock` — Generated build artifacts (gitignored).

## Commands

Requires **Hugo Extended**.

```powershell
# Local development server (with live reload and drafts)
hugo server -D

# Production build check (matches CI)
hugo --gc --minify

# Initialize/update theme submodule if themes/hugo-book is empty
git submodule update --init --recursive
```

Always run `hugo --gc --minify` after editing templates, config, styles, or content to verify there are no build errors or broken portable links.

## Content & Styling Guidelines

- **Language**: Write user-facing book content in natural, conversational **Indonesian** (English technical terms like *Spec-Driven Development*, *vibe coding*, *agentic coding* may be italicized where appropriate).
- **Front matter**: Use YAML front matter (`---`). Set `title` and `weight` on pages and `_index.md` files to control sidebar ordering. Use `params.bookFlatSection` or `params.bookCollapseSection` under `params:` (Hugo v0.123+ convention) for section display behavior.
- **Links & Subpath Safety**: The site is hosted at a subpath (`/Kapok-Vibe-Coding/`). Avoid hardcoded root-relative `/...` links in raw HTML; use relative paths or Markdown links (`BookPortableLinks: 'warning'` checks them at build time).
- **HTML in Markdown**: `markup.goldmark.renderer.unsafe` is enabled in `hugo.yaml`, allowing inline HTML and shortcodes (Mermaid, KaTeX, `hugo-book` hints/tabs/buttons) when needed.
- **Styling**: Add reusable classes in `assets/styles/custom.css` using `hugo-book` CSS variables (`--gray-100`, `--gray-200`, `--body-background`, `--body-font-color`, etc.) so layouts work cleanly in both light and dark modes (`BookTheme: "auto"`).

## Co-Authoring & Editorial Role

Follow `editorial/book-blueprint.md` for editorial positioning, target audience, and tone, with these strict working agreements:

- **Author writes the prose drafts**: The author (user) writes the actual chapter drafts in `content/docs/`. Do **not** ghostwrite full prose sections unless explicitly requested.
- **Agent provides structure, guidance, and review**: Focus on giving chapter/section frameworks, outlines, guiding questions, brainstormed angles, visual scaffolds (tables, Mermaid diagrams), editorial audits (`egm-comprehension`, `egm-style`), and light polishing (`humanizer`) that preserve the author's own voice.
- **Strict separation from day job**: Keep all book content general, universal, and completely independent from the author's workplace projects, internal taxonomies (e.g., proprietary level numbering), timelines, or case studies. Use varied generic micro-examples or well-known public frameworks instead.
