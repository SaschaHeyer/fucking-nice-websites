# runcycle

https://runcycle.wasmer.app/ · recorded 2026-12-08

> A plain SaaS hero made unforgettable by one real-time 3D cherry-blossom canopy that sways, sheds petals and lets your cursor knock blossoms loose.

![Desktop](screenshots/desktop-hero.jpg)

(The Resources menu is open in the capture because the headless cursor was resting on it.)

## The project

runcycle is a design demo, not a product you can buy: a landing page for a made-up health-integration tool,
built to show what a current AI model can do with three.js. The point is the hero, a live 3D cherry-blossom
canopy that sways, sheds petals and reacts to your cursor.

Made by [@thebuggeddev on X](https://x.com/thebuggeddev), who shared it as a showcase
([the post](https://x.com/thebuggeddev/status/2124033700350525497)). See it at
[runcycle.wasmer.app](https://runcycle.wasmer.app/).

## Why it's nice

Everything except the canopy is a standard, almost template SaaS hero: Inter, a muted blue gradient, a
two-tone headline, two pill buttons. Then the top half of the screen is a live 3D cherry-blossom branch
lit like late afternoon, gently swaying, dropping the odd petal, and reacting when your cursor brushes
through it. One physical, touchable object turns a generic page into one you remember. It was posted as a
demo of what a current model can build ("87 procedural branches, 470 detachable petals"), not a real
product, which makes it a clean study of the technique.

## Palette

![Palette](palette.png)

The CSS names its tokens:

| hex | token | used for |
|---|---|---|
| `#405e91` → `#446296` → `#4c699b` → `#556fa0` | `--sky-top` / `--sky-mid` / `--sky-lower` / `--sky-bottom` | the vertical sky gradient behind everything |
| `#ffffff` | `--ink-white` | headline first half, primary button fill |
| `rgba(255,255,255,.90)` | `--ink-soft` | body copy |
| `rgba(218,229,248,.56)` | `--ink-muted` | the second half of the headline ("Skip the busywork.") |
| `#181b20` | `--ink-dark` | text on the white button |
| `rgba(114,138,178,.16)` / `rgba(255,255,255,.34)` | `--glass-bg` / `--glass-border` | the frosted dropdown and the outline pill |
| pinks `#f4a9a0`-ish, leaf greens, near-black bark | | the canopy (from the 3D materials, not CSS) |

A dusty, desaturated blue that makes the pink blossoms the only warm thing on the page.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| headline | Inter | 68px / 400, tracking -2.17px | Google Fonts |
| body | Inter | 15px / 400, tracking -0.09px | Google Fonts |
| nav | Inter | 14px / 450 | Google Fonts |
| wordmark | Inter | 19px, "run" bold + "cycle" light | Google Fonts |

One family, regular weight at display size, tight tracking. The headline's second sentence is set in the
muted token, so one line reads as statement and answer.

## Layout and composition

- One full-bleed screen. The canopy occupies the top ~55%, entering from both edges; the content sits in
  the bottom third: headline bottom left, a short paragraph and two buttons bottom right.
- A huge, faint version of the asterisk logo (about 5% white) sits centre stage behind the copy, a
  watermark that fills the empty sky.
- Frosted-glass dropdown menus (`--glass-bg`, blur) so the blossoms show through the nav.
- On mobile the camera re-frames: the canopy lifts to the top third, the nav becomes "Menu" + "Get
  started", and headline, paragraph and buttons stack below the watermark. The source comments say the
  portrait framing exists so blossoms never cover the headline or buttons.

## Signature moves

- **A real 3D object as the hero art**, not a video or a picture: Blender-modelled petals, branches and
  whole blossoms rendered live with three.js (WebGPU first, WebGL2 fallback).
- **Wind**: five independent spring-damper oscillators sway the branches, so the motion never loops
  visibly.
- **Petals fall, sparsely**: a pool of 224 falling petals in 4 shapes plus 20 whole blossoms that tumble,
  with a calm ambient shedding rate ("never rains flowers", per the code).
- **The cursor knocks blossoms loose**: moving through the canopy releases petals along your path; a
  resting cursor releases nothing. Taps do the same on touch.
- **Lighting that matches a reference photo**: warm upper-left sun, cool sky ambient, a peach bounce from
  below and a backlight rim, so the petals glow at the edges.
- **The page stays clickable**: the pointer is tracked at page level, so the canvas never blocks the nav or
  buttons.

## Motion and interaction

A full-bleed 1440x900 canvas runs a render loop (about 178 `requestAnimationFrame` calls a second in the
capture) and changes about 2.8% of the screen every second with no input: the branches sway and petals
drift down. `reactsToCursor` is true: the sweep frames show petals breaking off where the cursor passed.

![Mouse sweep over the hero](motion/hero-mouse.gif)

Cropped around the cursor during the sweep: [sweep-sheet.jpg](motion/sweep-sheet.jpg). The page is one
screen, so the scroll recording shows the idle sway and falling petals, not scroll effects:

![Scroll](motion/scroll.gif)

**Hover.** Glass-style: outline pills brighten (`--pill-outline-hover`), menu items get a faint white fill
(`--glass-hover`). See [hover-sheet.jpg](motion/hover-sheet.jpg).

**Reduced motion.** Supported: the scene checks `prefers-reduced-motion` and calms the animation.

Full recording: [session.mp4](motion/session.mp4) · measurements: [motion.json](motion/motion.json)

## Voice

Headline: "Connect the dots. Skip the busywork." Generic B2B copy for a health-stack integration tool,
two short sentences and two buttons. The copy is deliberately quiet so the canopy does the talking.

## What to learn from it

- Keep the page conventional and spend the whole budget on one beautiful, physical hero object that
  answers the cursor.
- Make idle motion feel natural by summing several independent springs instead of one looping animation.
- Spawn particles only on cursor *movement* and keep the ambient rate sparse, so the effect stays a
  delight and never turns into noise.
- Re-frame the 3D camera per aspect ratio so the object never covers the headline or buttons on mobile.
- Put a giant, 5%-opacity version of the logo behind the copy to fill an empty sky.

## Screens

Scroll story (one screen): ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Inter from Google Fonts. Sky, ink, glass and pill tokens on
`:root`. Radii 8px, 12px, 9999px (pills). three.js detected; React (via `htm`) for the UI. Asset:
[logo](assets/logo.svg).
