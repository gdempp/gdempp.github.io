# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static single-page website for "Central Intelligence Agency" (CIA), a Habbo Hotel organization. No build system, package manager, or compilation step — changes to HTML/CSS/JS take effect immediately when opened in a browser.

## Serving Locally

Open `index.html` directly in a browser, or use any static file server:

```bash
python3 -m http.server 8080
```

## Stack

All dependencies are loaded from CDN (no local installs):

- **jQuery 3.4.1** — DOM manipulation and event handling
- **anime.js 2.2.0** — animation library (imported but not yet actively used in script.js)
- **waypoints 4.0.1** — scroll position detection
- **Google Fonts** — Akronim, Cinzel, Lobster, Roboto Slab, Staatliches, Just Another Hand, Bungee

## Architecture

`index.html` is a single page with three full-viewport sections:

1. **Header/hero** — animated perspective text block (`.perspAnimation`) that shifts on hover via a CSS `margin-top` transition. Hidden on mobile and replaced by `#mobileHeaderContainer`.
2. **`#aboutSection`** — two `.subsection` halves side-by-side: `.title` (parallax background image) and `.addition` (solid color content block).
3. **`#venturesSection`** — same `.title`/`.addition` pattern, but `.addition` comes first in DOM and the order reverses on mobile via `flex-flow: column-reverse`.

### CSS conventions

- `.container` sets up each full-viewport section (`min-height: 90vh`, flexbox centered).
- Each section uses two `.subsection` children: `.title` (parallax BG) and `.addition` (content).
- Desktop/mobile breakpoint is **1024px** (`@media only screen and (max-width: 1024px)`).
- Desktop parallax uses `background-attachment: fixed`; mobile must use `background-attachment: scroll` (fixed attachment doesn't work on iOS).
- Section colors: header → `#3F51B5`, about → `#F65058FF`, ventures → `#28334AFF`.

### JavaScript

`script.js` uses a waypoint on `#aboutSection` to track scroll direction, then animates `.addIcon` horizontally (via `margin-left` %) as the user scrolls through that section. The `aboutIcon` element is currently commented out in the HTML.

### Navigation

The four navbar links (`#homeNav`, `#aboutNav`, `#venturesNav`, `#contactNav`) are placeholders pointing to `#` and are not yet wired to their respective sections.

## Design Reference

`MobileWebDesign.xd` is an Adobe XD file containing the original mobile layout design. Use it as a reference when working on responsive layout changes.
