# Layouts (`layouts`)

## Overview
Top-level Hugo template overrides for the `Kapok Vibe Coding` e-book, providing the custom landing page layout, `robots.txt` template, shortcodes, and `hugo-book` injection partials.

## Interface
- `[layouts/landing.html:define "menu-container"]`: Overrides the Hugo `menu-container` block with an empty HTML comment (`<!-- -->`).
- `[layouts/landing.html:define "toc-container"]`: Overrides the Hugo `toc-container` block with an empty HTML comment (`<!-- -->`).
- `[layouts/landing.html:define "footer"]`: Overrides the Hugo `footer` block to render `<footer class="landing-footer">` displaying `.Site.Copyright` and static text `Spec-Driven Development`.
- `[layouts/landing.html:define "header"]`: Overrides the Hugo `header` block to render `.landing-header-bar` with brand link (`.Site.Home.RelPermalink`, `.Site.Title`, `ED. 2026`), `<nav aria-label="Navigasi utama">` invoking `partial "docs/menu-hugo"` with `.Page` and `.Site.Menus.home`, and `<button type="button" class="theme-toggle-btn" data-theme-toggle aria-label="Ganti tema tampilan">`.
- `[layouts/robots.txt:User-agent]`: Hugo `robots.txt` template emitting `User-agent: *`, `Allow: /`, and `Sitemap:` resolved via `"sitemap.xml" | absURL`.
- Subdirectories:
  - `_partials`: [./_partials/README.md](./_partials/README.md) - Custom Hugo partials and `hugo-book` injection hooks.
  - `shortcodes`: [./shortcodes/README.md](./shortcodes/README.md) - Custom Markdown shortcodes (`book-toc`).

## Invariants
- `[layouts/landing.html:define "menu-container"]`: Sidebar menu container is intentionally suppressed on the landing layout.
- `[layouts/landing.html:define "toc-container"]`: Table-of-contents container is intentionally suppressed on the landing layout.
- `[layouts/landing.html:.Site.Home.RelPermalink]`: Brand link uses `.Site.Home.RelPermalink` for subpath-safe home navigation.
- `[layouts/landing.html:partial "docs/menu-hugo"]`: Header navigation expects `docs/menu-hugo` to accept `(dict "Page" .Page "Menu" .Site.Menus.home)`.
- `[layouts/landing.html:data-theme-toggle]`: Theme toggle button carries the `data-theme-toggle` attribute contract consumed by `layouts/_partials/docs/inject/body.html`.
- `[layouts/robots.txt:Allow]`: Grants crawl access (`Allow: /`) to all crawlers (`User-agent: *`).
- `[layouts/robots.txt:Sitemap]`: Sitemap directive resolves `sitemap.xml` through Hugo's `absURL` function.

## Side Effects
- None

## Verification
- Run: `hugo --gc --minify`
