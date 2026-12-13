# Kapok Vibe Coding

**Ngoding Tanpa Halu — Implementasi Spec Biar AI Gak Halu**

*E-book* berbahasa Indonesia tentang **Spec-Driven Development** bersama AI, dibangun menggunakan [Hugo](https://gohugo.io/) dan tema [hugo-book](https://github.com/alex-shpak/hugo-book).

- **Situs**: https://ilhamscahya.github.io/Kapok-Vibe-Coding/

## Menjalankan Secara Lokal

Membutuhkan **Hugo Extended**.

```bash
# Clone beserta submodule tema
git clone --recurse-submodules https://github.com/ilhamscahya/Kapok-Vibe-Coding.git
cd Kapok-Vibe-Coding

# Jalankan server lokal (termasuk draft)
hugo server -D
```

Jika tema `themes/hugo-book` belum terunduh:

```bash
git submodule update --init --recursive
```

## Build Produksi

```bash
hugo --gc --minify
```

## Lisensi

© 2026 Ilham Cahya Suherman. Konten dilisensikan di bawah [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

---

## System Overview

Static e-book site built with **Hugo (Extended)** and the `hugo-book` theme submodule (`themes/hugo-book`), configured via `hugo.yaml` for Indonesian (`defaultContentLanguage: id`) and deployed to GitHub Pages at subpath `/Kapok-Vibe-Coding/` via `.github/workflows/main.yml`. Custom UI behavior, layout overrides, and shortcodes live in `layouts/` without modifying the theme submodule.

## Subdirectories & System Boundaries

- `layouts`: [./layouts/README.md](./layouts/README.md) - Custom Hugo landing layout, `robots.txt` template, `book-toc` shortcode, and `hugo-book` injection partials (`<head>`, sidebar toggle, chapter breadcrumbs/reading progress, and client-side scripts).
- `content/` (non-contract): Markdown e-book pages (`_index.md`, `docs/_index.md`) rendered directly by Hugo.
- `assets/styles/` (non-contract): Custom theme CSS (`custom.css`) bundled by `hugo-book`.
- `archetypes/` (non-contract): Hugo content archetypes (`docs.md`).
- `i18n/` (non-contract): Indonesian UI translation strings (`id.yaml`).
- `static/` (non-contract): Static assets (`cover.jpg`, `favicon.png`) served verbatim from `/`.
- `themes/hugo-book/` (external submodule): Third-party `hugo-book` theme managed via `.gitmodules`; do not edit directly.

## Global Invariants

- `[hugo.yaml:baseURL]`: The site is hosted under subpath `/Kapok-Vibe-Coding/`; template links use `.RelPermalink` or `absURL` (and `BookPortableLinks: 'warning'` checks Markdown links at build time) to preserve subpath safety.
- `[.gitmodules:themes/hugo-book]`: Theme customizations are applied via top-level `layouts/` overrides and `assets/styles/custom.css` rather than editing `themes/hugo-book/`.
- `[layouts/_partials/docs/inject/head.html:localStorage("kvc-theme")]` & `[layouts/_partials/docs/inject/body.html:localStorage("kvc-theme")]`: Light/dark theme state across landing and docs pages shares the `"kvc-theme"` `localStorage` key, `document.documentElement[data-theme]`, and `[data-theme-toggle]` button contract.
- `[hugo.yaml:markup.goldmark.renderer.unsafe]`: Unsafe HTML rendering is enabled for inline HTML and shortcodes; `enableGitInfo: true` and `enableRobotsTXT: true` are active for commit/edit footers and `robots.txt` generation.

## Global Side Effects

- `[layouts/_partials/docs/inject/head.html:link[rel="stylesheet"]]`: Loads external Google Fonts (`IBM Plex Mono`, `IBM Plex Sans`, `Newsreader`) from `fonts.googleapis.com` and `fonts.gstatic.com`.
- `[layouts/_partials/docs/inject/body.html:localStorage.setItem("kvc-theme")]`: Persists user theme selection to browser `localStorage` and writes code snippets to the system clipboard on `.code-copy-btn` click.
- `[.github/workflows/main.yml:Build and Deploy to GitHub Pages]`: Pushes to `main` build `./public` with `hugo --gc --minify` and deploy artifacts to GitHub Pages.

## System Verification

- Run: `hugo --gc --minify`
