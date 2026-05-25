---
name: design-language
description: >-
  Use at the START of any UI / visual / theming work (web, mobile, or
  Android/Compose) so the project gets a DISTINCT visual identity instead of the
  generic default "AI app" look. Triggers when building screens, components,
  mockups, landing pages, dashboards, theming a project, or whenever the user
  asks how something should look. The core move: render 4-5 visual preview
  images of candidate design languages, let the user pick one, lock its tokens
  into the project, then build everything in that language.
---

# Design language

Goal: every project looks deliberately different. Never ship the generic
default. Show the user real pictures of options first (Canva-style), let them
choose, then commit to that language consistently.

## The default look to AVOID
If a UI drifts toward these, stop — it's the boring default:
- Inter / system-ui as the only typeface
- indigo / violet (`#6366F1`, `#8B5CF6`) as the accent
- every container = white card, `rounded-2xl`, soft gray blur shadow, on a
  `gray-50` background
- centered hero + gradient CTA button + a row of three feature cards
- on Android: the Material 3 **baseline purple** theme with stock shapes
- emoji used as icons

## Process (always do this for UI work)
1. **Propose visually.** Render **4-5 preview images** of clearly different
   design languages applied to *this* project's actual screen/content (same
   content across all previews so the user compares style, not layout).
2. **Let the user pick** one direction (or merge two).
3. **Lock the tokens** of the chosen language into the project (see below) — a
   `design-language.md` note + the real theme files. From then on, reuse them.
4. **Build consistently** in that language. Re-open this skill if the project
   later needs a second surface so it stays coherent.
- If the user has **Figma** files or a design system, pull real design context
  via the Figma MCP (`get_design_context`, `get_screenshot`, `get_metadata`)
  instead of inventing, and/or push the chosen direction back with `use_figma`.

## How to render the preview images (no browser needed)
Author one self-contained **SVG** per direction at a phone/desktop frame size,
then rasterize to PNG with the pure-JS `@resvg/resvg-js` (installs via npm, no
system browser required):
```js
const { Resvg } = require('@resvg/resvg-js');
const fs = require('fs');
const png = new Resvg(fs.readFileSync('x.svg','utf8'),
  { fitTo:{mode:'width',value:880}, font:{loadSystemFonts:true} }).render().asPng();
fs.writeFileSync('x.png', png);
```
Then send the PNGs to the user. Available local fonts include: serif
`Bitstream Charter` / `DejaVu Serif`, sans `DejaVu Sans` / `Liberation Sans`,
mono `DejaVu Sans Mono`. Avoid color-emoji glyphs (draw icons as vector shapes).
A worked example lives in this repo under `design-previews/`.

## Catalog (rotate — don't reuse the same one twice in a row)
The user's preferred starting set is the first four.

### 1. Editorial / Bold Type
Print-magazine confidence; content-first; dramatic type-scale contrast.
- Type: heavy display **serif** headline (Charter/Fraunces/Tiempos vibe) + clean
  sans body. Huge headlines, tight leading.
- Color: paper + ink monochrome, ONE bold accent (vermilion / cobalt).
- Shape: sharp corners (radius 0-2), hairline rules, no soft shadows.
- Layout: strong grid, generous margins, asymmetry, pull quotes.
- Avoid: shadowed cards everywhere, rounded blobs, gradients.

### 2. Material Expressive (Android M3 Expressive)
Google's lively M3 Expressive: dynamic color, big shaped components, motion.
- Type: Roboto Flex / Google Sans; expressive scale, variable weight.
- Color: a **vibrant non-purple seed** → tonal palette; prominent secondary /
  tertiary; tonal "container" surfaces over shadows.
- Shape: large + varied corner radii, pill buttons, large FAB, pill nav
  indicator, shape morphing.
- Motion: spring-based, container transform.
- Avoid: baseline purple, uniform radii, flat-with-no-motion.

### 3. Neo-Brutalism
Raw, bold, anti-corporate, playful.
- Type: heavy grotesk (Archivo Black / Space Grotesk) + mono labels.
- Color: high-saturation primaries on stark white/black; intentional clashes.
- Shape: 0 radius, thick black borders (3-4px), **hard solid offset shadows**
  (not blurred), sticker-like chunky buttons.
- Avoid: soft blur shadows, subtle gradients, timidity.

### 4. Retro / Terminal / Cyber
Power-user / hacker / CRT — great fit for root, dev, and file tools.
- Type: **monospace** everywhere (JetBrains/IBM Plex/Berkeley Mono vibe).
- Color: dark base, phosphor green or amber, neon cyan/magenta highlights;
  color-coded output; subtle scanlines/glow.
- Shape: sharp, grid/box framing, ASCII feel, command-line surfaces.
- Avoid: illegible contrast, overdone glitch/glow (accessibility).

### Extra directions to draw from (for variety / rotation)
Swiss / International typographic · Glassmorphism / aurora · Claymorphism ·
Bauhaus geometric · Maximalist-playful · Organic / soft-natural ·
Minimal monochrome + one accent · Y2K / vaporwave.

## Tokens to LOCK once a direction is chosen
Write these into the project and reuse them everywhere:
- **Typeface(s) + type scale** (display / heading / body / mono)
- **Color roles**: background, surface(s), ink/on-surface, primary accent,
  secondary, plus semantic (success / warn / danger / root)
- **Radius scale** and **elevation / shadow style** (blurred vs solid vs none)
- **Spacing rhythm** and grid
- **Motion**: durations + easing
- **Icon style** (line / filled / shape language) and one **signature element**

## Android / Jetpack Compose mapping
Translate the locked tokens into `ui/theme/`:
- `Color.kt` + `ColorScheme` (light/dark) — seed from the chosen palette, NOT
  the default purple.
- `Type.kt` — `Typography` with the chosen families (bundle fonts in
  `res/font/`).
- `Shape.kt` — `Shapes` reflecting the radius scale (e.g. sharp for editorial /
  brutalism, large+varied for expressive).
- For Material Expressive use the M3 expressive APIs / motion where available.
