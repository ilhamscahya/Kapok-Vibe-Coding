# Shortcodes (`layouts/shortcodes`)

## Overview
Custom Hugo shortcodes usable from Markdown content pages, currently providing the book table-of-contents preview widget (`book-toc`).

## Interface
- `[book-toc.html:shortcode]`: Parameterless Hugo shortcode rendering `<div class="book-toc-preview" id="daftar-isi">`.
- `[book-toc.html:hugo.Data.roadmap]`: Reads `hugo.Data.roadmap` expecting `.parts` items (`.title`, optional `.label`, optional `.description`) and `.chapters` items (`.title`, optional `.path`).
- `[book-toc.html:site.GetPage]`: Resolves roadmap chapter pages via `site.GetPage $ch.path` and fallback root section via `site.GetPage "/docs"`.
- `[book-toc.html:#daftar-isi]`: Root element ID `#daftar-isi` with class `.book-toc-preview`.
- `[book-toc.html:.toc-parts-list]`: Roadmap container and part classes (`.toc-parts-list`, `.toc-part-block`, `.toc-part-header`, `.toc-part-label`, `.toc-part-desc`).
- `[book-toc.html:.toc-chapter-list]`: Chapter list classes (`.toc-chapter-list`, `.toc-chapter-item`, `.is-published`, `.is-upcoming`, `.toc-chapter-link`, `.toc-chapter-num`, `.toc-chapter-title`, `.toc-chapter-dots` with `aria-hidden="true"`, `.toc-status`, `.toc-status-live` `"Tersedia"`, `.toc-status-soon` `"Segera"`).
- `[book-toc.html:.toc-section-heading]`: Fallback-only classes (`.toc-section-heading`, `.toc-empty-note` `"Bab baru menyusul dan langsung muncul di sini."`).

## Invariants
- `[book-toc.html:if and $roadmap $roadmap.parts]`: Renders roadmap mode if and only if `hugo.Data.roadmap` and `$roadmap.parts` are truthy; otherwise falls back to `site.GetPage "/docs"`.
- `[book-toc.html:if $docs]`: If neither `$roadmap.parts` nor `/docs` exists, renders an empty `<div class="book-toc-preview" id="daftar-isi"></div>`.
- `[book-toc.html:if $page]`: In roadmap mode, marks a chapter `.is-published` with an `<a>` link to `$page.RelPermalink` and `.toc-status-live` (`Tersedia`) only when `$ch.path` is truthy and `site.GetPage $ch.path` resolves a page; otherwise renders `.is-upcoming` with `<span class="toc-chapter-link">` and `.toc-status-soon` (`Segera`).
- `[book-toc.html:printf "%02d" (add $idx 1)]`: In roadmap mode, chapter numbers are 1-based, zero-padded to 2 digits, and reset to `01` per part.
- `[book-toc.html:$docs.Pages.ByWeight]`: In fallback mode, lists `$docs` itself as `01`, then iterates `$docs.Pages.ByWeight` and one nested level of `.Pages.ByWeight` when `.IsSection` is true; `.toc-section-heading` entries are unlinked and do not increment `$counter`, while all listed pages are marked `.is-published` with sequential zero-padded `$counter`.
- `[book-toc.html:RelPermalink]`: All generated links use `.RelPermalink` (`$page.RelPermalink`, `$docs.RelPermalink`, `.RelPermalink`) for subpath safety.

## Side Effects
- None

## Verification
- Run: `hugo --gc --minify`
