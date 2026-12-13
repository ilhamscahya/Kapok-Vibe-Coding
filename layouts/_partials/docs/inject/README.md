# Docs Inject Partials (`layouts/_partials/docs/inject`)

## Overview
Hugo `hugo-book` theme injection partials that customize `<head>`, sidebar footer, pre-content chapter chrome, and end-of-`<body>` client-side behavior without modifying the `themes/hugo-book` submodule.

## Interface
- `[head.html:link[rel="preconnect"]]`: Preconnect hints to `https://fonts.googleapis.com` and `https://fonts.gstatic.com` (`crossorigin`).
- `[head.html:link[rel="stylesheet"]]`: Loads Google Fonts stylesheets for `IBM Plex Mono`, `IBM Plex Sans`, and `Newsreader`.
- `[head.html:localStorage("kvc-theme")]`: Reads `"kvc-theme"` from `localStorage` and sets `[head.html:document.documentElement[data-theme]]` early during `<head>` parsing.
- `[menu-after.html:button.theme-toggle-btn[data-theme-toggle]]`: Renders `.sidebar-theme-toggle` containing the theme toggle button with `.theme-toggle-icon` and `.theme-toggle-label` spans.
- `[content-before.html:.Section,.Ancestors.Reverse,.RelPermalink,.IsHome,.Title,.WordCount,.ReadingTime]`: Consumes Hugo page variables to render `.reading-progress > #reading-progress-bar` and `.chapter-meta` (`nav.chapter-breadcrumb`, `.chapter-breadcrumb-sep`, `.chapter-breadcrumb-current`, `.chapter-reading-time`).
- `[body.html:getEffectiveTheme,updateToggleUI,updateProgress,showCopied]`: Internal IIFE functions and SVG icon string constants `[body.html:ICON_SUN]`, `[body.html:ICON_MOON]`.
- `[body.html:[data-theme-toggle],.theme-toggle-icon,.theme-toggle-label,#reading-progress-bar,.book-article pre,code]`: DOM selectors queried by the client script.
- `[body.html:.code-block-wrapper,.code-copy-btn,.is-copied]`: DOM classes created and toggled for code block copy controls.
- `[body.html:localStorage("kvc-theme")]`: Reads/writes theme state under `"kvc-theme"` and updates `[body.html:document.documentElement[data-theme]]`.

## Invariants
- `[head.html:saved === "light" || saved === "dark"]`: Applies stored `"kvc-theme"` to `data-theme` only when strictly `"light"` or `"dark"`; `localStorage` access is guarded by `try`/`catch`.
- `[content-before.html:if eq .Section "docs"]`: Renders `#reading-progress-bar` and `.chapter-meta` only when `.Section` equals `"docs"`.
- `[content-before.html:if .IsHome]`: Renders `"Beranda"` instead of `.Title` for the home ancestor in `.Ancestors.Reverse`.
- `[content-before.html:if gt .WordCount 0]`: Renders `.chapter-reading-time` only when `.WordCount > 0`.
- `[body.html:getEffectiveTheme]`: Uses `document.documentElement[data-theme]` only when `"dark"` or `"light"`; otherwise falls back to `window.matchMedia("(prefers-color-scheme: dark)").matches`.
- `[body.html:mq.addEventListener("change")]`: Reacts to OS color-scheme changes only when `document.documentElement[data-theme] === "auto"`.
- `[body.html:updateProgress]`: Clamps reading progress percentage to `[0, 100]`, outputs `0` when `docHeight <= 0`, and throttles scroll updates via `requestAnimationFrame` with a `ticking` guard.
- `[body.html:codeBlocks.forEach]`: Skips `.book-article pre` elements that do not contain a descendant `<code>` element.
- `[body.html:navigator.clipboard.writeText]`: Uses the Clipboard API when available; otherwise falls back to a hidden fixed-position `<textarea>` with `document.execCommand("copy")` inside `try`/`catch`.
- `[body.html:localStorage.setItem("kvc-theme")]`: Wrapped in `try`/`catch` so storage failures do not throw.

## Side Effects
- `[head.html:link[rel="stylesheet"]]`: Initiates external HTTP requests to `fonts.googleapis.com` and `fonts.gstatic.com`.
- `[head.html:document.documentElement.setAttribute("data-theme")]`: Synchronously mutates `data-theme` on `<html>` during `<head>` parsing when a valid saved theme exists.
- `[body.html:updateToggleUI]`: Mutates `.theme-toggle-icon` (`innerHTML`), `.theme-toggle-label` (`textContent`), `aria-pressed`, and `title` on all `[data-theme-toggle]` buttons.
- `[body.html:toggleButtons.forEach(addEventListener("click"))]`: Registers click listeners on `[data-theme-toggle]` buttons that mutate `document.documentElement[data-theme]` and persist `localStorage.setItem("kvc-theme", next)`.
- `[body.html:mq.addEventListener("change")]`: Registers a media query change listener on `(prefers-color-scheme: dark)`.
- `[body.html:window.addEventListener("scroll")]`: Registers a passive scroll listener (when `#reading-progress-bar` exists) that mutates `#reading-progress-bar.style.width` via `requestAnimationFrame`.
- `[body.html:codeBlocks.forEach]`: Mutates DOM by wrapping each eligible `.book-article pre` in `<div class="code-block-wrapper">` and appending `<button class="code-copy-btn">Salin</button>`.
- `[body.html:btn.addEventListener("click")]`: Registers click listeners on each `.code-copy-btn` that write `code.innerText` to the clipboard (or append/remove a temporary `<textarea>` on `document.body` for `document.execCommand("copy")`), toggle `"Tersalin"` / `.is-copied`, and schedule an `1800ms` `setTimeout` to restore button state.

## Verification
- Run: `hugo --gc --minify`
