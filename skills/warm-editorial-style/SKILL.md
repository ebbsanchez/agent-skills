---
name: warm-editorial-style
description: Generate web pages in a warm editorial design style — ivory paper background, clay-orange accent, serif headlines with mono labels, 1.5px borders, geometric SVG thumbnails, and a matching dark mode. Use when the user asks for "editorial style", "warm paper-like design", "Anthropic/Claude-like style", or wants an elegant magazine-quality HTML page instead of generic AI-generated styling.
license: Apache-2.0
metadata:
  author: ebbsanchez
  inspired-by: thariqs.github.io/html-effectiveness
---

# Warm Editorial Style

Generate single-file, self-contained HTML pages in a warm editorial design language, in the spirit of Anthropic's brand aesthetic (not affiliated): warm, restrained, magazine-like. This skill exists because unconstrained generation drifts toward blue-purple gradients, pure-white backgrounds, and bold sans headlines — the exact opposite of this style.

## How It Works

1. Read the design tokens and rules below. For the complete specification (component recipes, dark mode rationale, SVG thumbnail technique), read `references/style-guide.md`.
2. For a working reference implementation with light/dark toggle, read `references/template.html`. Reuse its CSS wholesale; replace the content.
3. Generate one self-contained `.html` file: inline CSS, no frameworks, no external fonts, no images (use geometric inline SVG instead).
4. Always include the dark mode variant and toggle unless the user says light-only.

## Core Rules (non-negotiable)

### Color — semantic CSS variables only

```css
:root {              /* light */
  --bg: #FAF9F5;     --paper: #FFFFFF;   --ink: #141413;
  --clay: #D97757;   --oat: #E3DACC;     --olive: #788C5D;
  --g100: #F0EEE6;   --g200: #E6E3DA;    --g300: #D1CFC5;
  --g500: #87867F;   --g700: #3D3D3A;
  --shadow: rgba(20,20,19,.10);
}
[data-theme="dark"] {
  --bg: #1A1917;     --paper: #232220;   --ink: #F0EEE6;
  --clay: #E08B67;   --oat: #57503F;     --olive: #94A878;
  --g100: #23221F;   --g200: #2E2C28;    --g300: #3F3D37;
  --g500: #8F8D84;   --g700: #C6C3BA;
  --shadow: rgba(0,0,0,.45);
}
```

Components reference only these variables, never raw hex. No other colors. No gradients. No photos. Grays are warm (yellow-leaning), never blue-leaning. Dark mode is warm near-black, never `#000`.

### Typography — three families, three jobs

- **Serif** (`ui-serif, Georgia`): h1/h2/card titles. `font-weight: 500`, negative letter-spacing (`-0.018em` on h1). One keyword per h1 wrapped in `<em>` → italic + `var(--clay)`.
- **Mono** (`ui-monospace, "SF Mono", Menlo`): eyebrows, section numbers, filenames, counts. 11–13px, uppercase, `letter-spacing: 0.12em`, color `--g500`.
- **Sans** (`system-ui`): body text, 13.5–16.5px, `line-height: 1.55`, color `--g700`.

### Signature details

- All borders `1.5px solid var(--g300)` — never 1px.
- Eyebrow label preceded by a 24px × 1.5px clay rule (`::before`).
- Section numbers `01` `02` `03` in mono clay; section content indented `margin-left: 50px` (removed under 640px).
- Cards: white/paper bg, radius 14px. Hover = `translateY(-3px)` + `box-shadow: 0 10px 30px var(--shadow)` + border → `--ink` + thumb bg → `--oat` + arrow `→` shifts 3px right and turns clay. All in 150ms.
- Card thumbnails: geometric inline SVG only — 2.5px strokes, rounded rects, dashed circles (`stroke-dasharray: 4 4`), palette classes (`.cl` clay, `.ol` olive, `.oa` oat, `.fl` gray fill, `.wh` paper, `.ln`/`.lc` lines).
- Pill nav: `border-radius: 999px`, 1.5px border, 12.5px text, trailing mono count.
- Links: clay text, `--oat` underline, `text-underline-offset: 3px`; underline turns clay on hover.
- Footer: 1.5px top rule, left side carries a serif-italic aphorism.
- Layout: `max-width: 1120px`, 32px side padding, sections spaced 72px+. Whitespace is a design element.

### Restraint (the actual secret)

Clay orange appears ONLY in: section numbers, the h1 `<em>` keyword, hover states, and small dots/rules. Everything else is warm gray. Forbidden: gradients, photos, icon fonts, a second accent color, pure black/white large surfaces, blue/purple hues.

## Dark Mode Toggle

Pill button top-right of masthead. JS: read `localStorage.theme`, fall back to `prefers-color-scheme`, set `data-theme` on `<html>`, persist on click. Body gets `transition: background 200ms ease, color 200ms ease`. See `references/template.html` for the exact 15-line implementation.

## Output

A single `.html` file the user can open directly in a browser. Verify before delivering: h1 has a clay `<em>` keyword, borders are 1.5px, hover animates the full 5-part card sequence, and the theme toggle persists across reloads.

## Troubleshooting

- **Looks "techy" instead of warm** → you used pure black/white or cool grays; re-check every hex against the token table.
- **Dark mode looks muddy** → clay must be the brightened `#E08B67` variant; oat must drop to `#57503F`.
- **CJK content** → prepend `"Songti TC"` (serif) and `"PingFang TC"` (sans) to font stacks; relax h1 `line-height` to ~1.14.
