# Handoff: voicedbysonal portfolio — push to GitHub + deploy to Vercel

## Overview
A single-file voice-over artist portfolio site (design system lifted from squareme.si: off-white/ink palette, Archivo Black display type, acid-yellow highlight, orange accent, Space Mono labels). Built as one static HTML file, no build step required.

## About the design file
`VoicedBySonal.dc.html` is a **design reference** authored in an internal DC format (inline styles, template placeholders resolved at export time) but the copy of the file in this bundle is already a plain, self-contained static HTML page — it opens directly in any browser with no build step. Treat it as the finished static site, not something to re-implement in a framework, unless you want to port it into Next.js/Vite for future maintainability.

## Fidelity
High-fidelity. Final colors, typography, spacing, copy and hover/scroll animations are final. Recreate pixel-for-pixel if porting to a framework.

## Task
1. Initialize (or use existing) git repo, add this HTML file as `index.html` at repo root.
2. Push to GitHub repo **Tad-2Anti/sonal**, branch `main`.
3. Deploy to Vercel as a static site (no framework/build command needed — output directory = root, or add a trivial `vercel.json` with `{"cleanUrls": true}` if desired).
4. Confirm the live Vercel URL back to the user.

## Design tokens
- Background (paper): #FAF7F2
- Ink / text: #111010
- Accent orange: #E4552C
- Highlight yellow: #D8F24B
- Muted text: #6F6A62 / #8C877E / #A9A49B
- Borders: #DCD6CB (light) / #2E2C29 (dark sections)
- Display font: Archivo Black (Google Fonts)
- Body font: Archivo (400/500/600/700)
- Mono/label font: Space Mono (400/700)

## Sections (top to bottom)
Fixed header w/ mobile menu → Hero (headline w/ strikethrough+highlight treatment, portrait, stat row) → marquee ticker → Domains grid (6 items) → "Why brands keep coming back" dark section → Demo reels grid (4, animated waveform bars) → Featured projects horizontal scroll rail (prev/next buttons) → Specs + process dark section → social proof / testimonials → Contact CTA → Footer.

## Interactions
- Scroll-reveal fade/rise on section entry (CSS keyframe `sq-rise`, staggered via nth-child delays)
- Infinite marquee ticker (`sq-marquee`)
- Animated waveform bars on demo reel cards (`sq-bar`)
- Rotating "Studio ready" badge (`sq-spin`)
- Hover states: background invert on cards, underline color swap on links, image grayscale→color + scale on project thumbnails
- Horizontal project rail scrolls via prev/next buttons (JS `scrollBy`)
- Mobile hamburger menu toggle below 760px

## Assets
All images are hosted externally (Gamma CDN URLs) — already absolute URLs, no local asset copying needed.

## Files
- `VoicedBySonal.dc.html` — the complete site, rename to `index.html` on push.
