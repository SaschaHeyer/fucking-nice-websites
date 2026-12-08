# Cuewake

https://cuewake.app/ · recorded 2026-12-08

> A pitch-black page with one grayscale storybook scene at the bottom: a tiny ghost on a mossy bridge under a lamp, waiting, which is exactly what the app's notes do.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Cuewake is a Mac app for contextual notes and reminders: you leave a "cue" (a note, checklist, link or
file) on the app, website, page or Finder folder you are working in, and it is waiting there when you
return. It lives in the notch, understands times like "tomorrow at 9", works in several languages and
keeps everything locally on the Mac, with no account. For macOS 14+ on Apple silicon.

Designed and built by [Danny](https://x.com/ImDannydo), credited by name and X link in the site's footer.
A one-time purchase with a 7-day free trial (the structured data lists $9 for one Mac, more for two or
three), sold through Blink at [cuewake.app](https://cuewake.app/).

## Why it's nice

The app is about leaving something behind and finding it later, and the hero says that without a
screenshot: a black night, a lamp on a wall, a small white ghost sitting on the edge of a mossy stone
bridge next to a lantern. Everything else on the page is quiet black and gray product UI, so the one
illustration carries the mood, and the ghost becomes the logo, the mascot peeking up in a feature card,
and a figure under a tree in the footer.

## Palette

![Palette](palette.png)

Pure grayscale. Framer exports the tokens with generated names, so the table uses roles.

| hex | token | used for |
|---|---|---|
| `#000000` | Framer token | page background (76% of the captured pixels) |
| `#121212` | Framer token | section and card backgrounds |
| `#1a1a1a`, `#222`, `#292929`, `#3d3d3d` | Framer tokens | card fills, borders, table rules |
| `#ffffff` | Framer token | headlines, the primary "Get Cuewake" button, the ghost |
| `rgba(255,255,255,.75)` / `.5` | Framer tokens | body copy / tertiary text |
| `rgba(255,255,255,.15)` | | the secondary "Start free for 7 days" button |

No accent color at all. The only color on the page comes from app icons in the feature grid and a soft
gradient in the demo videos, so it reads as a photograph at night.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display (h1) | Inter | 48px / 500, line 1.05, -1.92px tracking | Google Fonts via Framer |
| section heads (h2) | Inter | 32px / 500, -0.96px | same |
| card titles (h3) | Inter | 18px / 500, -0.27px | same |
| small labels (pill, captions) | Inter | 12px / 400 | same |
| Arabic sample in the language card | IBM Plex Sans Arabic | | Google Fonts |

One family at medium weight with tight negative tracking, nothing bold. Geist and Fragment Mono are
declared in the page but were not loaded in the capture.

## Layout and composition

- The hero is centered: a pill ("macOS 14+ · Apple silicon"), a two-line headline, a three-line subhead,
  two buttons side by side, and a "One-time purchase · Fully offline" line. The illustration fills the
  bottom third edge to edge, the bridge dipping in a U so the empty middle sits under the text.
- Below it, a run of centered section heads over dark bordered grids: a four-step "how it works" row,
  an 8-app grid (Framer, Dia, Finder, Safari, Mail, Chrome, Xcode, Figma) each with an example cue, a
  bento of "little things" (file shelf, natural-language times, languages, command palette, local
  storage), a split section with a demo video, a comparison table against Apple Notes and Reminders,
  testimonials, changelog, pricing, FAQ and a closing call to action.
- Cards use 13px radius (75 elements) and hairline borders on black; whitespace between sections is large.
- The footer has its own illustration: a dark tree with the ghost at its foot.
- **Mobile keeps the hero text at full size** and shrinks the scene into a thin strip at the bottom of
  the first screen; the nav collapses to a hamburger.

## Signature moves

- **One illustration, one character.** A single grayscale scene sets the tone; the ghost from it is the
  logo, a feature-card mascot and the footer figure.
- **A lamp as the only light source.** The cone under the wall lamp and the lit edge of the bridge are
  the brightest pixels after the text, pulling the eye from the headline to the ghost.
- **Black and white buttons, no brand color.** Primary is solid white, secondary is 15% white on black.
- **Real apps as examples.** The feature grid shows a cue for each app ("Finish the hero animation" on
  Framer, "Fix this before the next build" on Xcode), so the idea is clear without explanation.
- **A head-to-head table** against Apple Notes and Apple Reminders, the tools the visitor already has.

## Motion and interaction

The hero is a still image: idle pixel change 0.0%, no canvas, no WebGL. Motion lives in the product
sections: six muted, looping MP4 demos (five autoplay, one waits for its turn), loaded with
`preload="none"`, plus Framer Motion entrance animations (a 900ms text reveal on
`cubic-bezier(0.44, 0, 0.13, 0.96)`, a 600ms spring on a card). A `highlightsSliderFill` keyframe
(6s, `scaleX` 0 to 1) drives a progress bar on an auto-advancing slider. `requestAnimationFramePerSecond`
is 38, Framer's own loop.

![Mouse sweep over the hero](motion/hero-mouse.gif)

**Cursor.** No pointer effect on the hero (`reactsToCursor` false, the sweep sheet shows the scene
unchanged). Draggable rows use `grab` / `grabbing` cursors (10 and 104 elements), for the testimonial
carousel.

**Scroll.** No scroll timelines and no pinning; the nav is the one sticky element. Sections fade in as
they enter. In the capture several demo panels are still dark when their frame was taken, because the
videos only load once they are near.

![Scroll](motion/scroll.gif)

**Hover.** "Get Cuewake" drops from white to 75% white; "Start free for 7 days" rises from 15% to 25%
white, with `background-color 0.46s cubic-bezier(0.34, 1.4, 0.64, 1)` (a slight overshoot). See
[hover-sheet.jpg](motion/hover-sheet.jpg).

**Reduced motion.** No `prefers-reduced-motion` rules found.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
[scroll-sheet.jpg](motion/scroll-sheet.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Notes and contextual reminders for Mac": a plain, searchable description as the headline, with the
poetry left to the subhead and the picture. The copy is soft and second person ("Leave something for
later you"), short sentences, no exclamation marks. The quiet words and the still night scene say the
same thing: put it down, it will be here.

## What to learn from it

- Use one illustrated scene with a small character as the whole brand, and reuse the character as logo,
  mascot and footer figure instead of adding more art.
- Let the illustration own the bottom of the hero and leave a gap in its shape (here the dip of the
  bridge) right under the headline.
- Go fully monochrome when the product is about calm; let app icons and demo videos be the only color.
- Write the headline as the plain search phrase for the product and put the feeling in the image.
- Compare against the free tools your visitor already uses, in a table, on the landing page.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). Loaded fonts: Inter, IBM Plex Sans Arabic. Grayscale Framer tokens
from `#000` to `#fff` with alpha steps (.75, .5, .25, .15, .05). Radii 13px (cards), 100px (pills), 12px,
10px (buttons). One soft shadow, `0 5px 5px rgba(0,0,0,.05)`. Built with Framer; fonts from Google Fonts.
Assets: [logo](assets/logo.png), [favicon](assets/favicon.png), [OG image](assets/og-image.png).
