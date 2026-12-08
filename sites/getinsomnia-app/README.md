# Insomnia

https://getinsomnia.app/ · recorded 2026-12-08

> A menu bar utility sold as a story: the page wakes from sunrise into a starry ASCII night as you scroll, and your cursor parts the clouds.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Insomnia is a free, open-source macOS menu bar app that keeps a MacBook awake with the lid closed for a set
time, so coding agents like Claude Code or Codex keep running while you are away. It handles the risky parts
for you: it freezes apps that should not run, mutes audio, watches battery and heat, and undoes everything
when the session ends.

Made by Krish Garg ([@krishhgg on X](https://x.com/krishhgg)). Code on GitHub:
[krishhgg/Insomnia](https://github.com/krishhgg/Insomnia) (about 2.2k stars). Get it at
[getinsomnia.app](https://getinsomnia.app/).

## Why it's nice

The product keeps a Mac awake, and the whole page is built on that one idea. It opens on a warm sunrise
with a closed eye and "scroll to wake it", then flips to a deep navy night sky for the rest of the page.
The art is all ASCII characters (`+ x * #`), which ties it to the people it is for: developers running
coding agents in a terminal. A huge classic serif next to monospace everything else makes it feel
crafted rather than "dev tool template".

## Palette

![Palette](palette.png)

The CSS names its own tokens, so these are the real ones:

| hex | token | used for |
|---|---|---|
| `#de4b2c` → `#f59a3b` | `--sky-top` → `--sky-bottom` | the sunrise gradient behind the hero (also `theme-color`) |
| `#fffaf3` | `--ink` | text on the sunrise |
| `#0e1450` / `#121a5e` | `--night` / `--deep` | the night background, the rest of the page |
| `#101656` at 58% | `--glass` | translucent panels (log window, cards) |
| `#eef1ff` | `--text` | body text at night |
| `#a9b6ff` | `--muted` | secondary text, inactive step numbers |
| `#f4d33a` | `--yellow` | the accent: step numbers, keyboard hints, `$` prompts, inline code |
| `#2f8bff` | `--blue` | secondary accent token |

Two moods, two palettes: warm orange for "asleep", cold indigo for "awake". The single yellow accent
works on both.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| hero wordmark | Times New Roman, drawn as an SVG with a soft glow | fills the width | system font in SVG |
| section headings | Times New Roman (`"Times New Roman", Times, serif`) | 64 to 84px / 400, tracking -0.01em, line-height 0.98 | system |
| body, nav, captions, UI | `ui-monospace` → SF Mono | 15px / 400, line-height 1.65 | system |
| tagline | SF Mono | 23px, tracking +0.04em | system |
| menu bar mock | Helvetica Neue | 14px / 500 | system |

No web fonts at all. Times New Roman at a huge size with tight leading turns the most default font there
is into a choice, and the monospace body makes the serif look even more deliberate.

## Layout and composition

- Full-bleed ASCII sky behind everything (a WebGL2 canvas, see Motion); content floats on top in translucent "glass" panels with a
  soft deep shadow (`0 18px 50px rgba(4,6,40,.38)`) and 6 to 8px radii.
- The top section is a pinned scroll sequence: "01 the menu bar" shows a fake macOS menu bar, and six
  numbered steps ("Click the eye." / "Type 8, press Enter." / ...) play as you scroll, with a numbered
  pill nav (`01 02 03 04 05 06`) to jump between them.
- After that, classic alternating two-column rows: a terminal-style panel on one side, a big serif
  heading with a short mono paragraph on the other.
- A fixed footer bar works like a terminal status line: keyboard shortcuts on the left
  (`h top · m menu bar · l lid · b battery · r recovery · i install`), a live "awake 7:59:49" timer on the
  right. The header shows the current section as a path (`~/sunrise`, `~/lid-closed`, `~/install`).
- On mobile the hero keeps its full composition (eye, wordmark, tagline, "scroll to wake it"); the ASCII sky still reads at 390px.

## Signature moves

- **The eye.** Closed eyelashes in the sunrise hero, an open eye icon at night. The logo is the state of
  the product.
- **The cursor parts the clouds** of the ASCII sky, and the hole heals in a second. The background is
  something you can touch, not wallpaper.
- **ASCII landscape** as the background, with denser characters (`#`, `*`) for light and sparse ones
  (`+`, `.`) for shadow; stars twinkle in the clear parts of the night sky.
- **The log window as a feature list.** "Lid closed. Still running." is explained by a fake
  `insomnia.log` that shows what gets frozen (`SIGSTOP`), muted and resumed, with timestamps.
- **Keyboard-first navigation** printed in the status bar, and the header path changing per section.
- **Live countdown** in the footer ("awake 7:59:49"), so the page itself is running a session.
- **Install as a prompt**: the install section gives you a prompt to paste into your coding agent,
  with a "copy" button, instead of only a download button.

## Motion and interaction

The page is a live ASCII sky rendered on the GPU: a WebGL2 canvas draws a grid of characters
(`· + x * #`, denser for brighter vapour) from a cloud noise field, with the eye and the serif wordmark
as sharp SVG on top. `requestAnimationFrame` runs at about 80 calls a second and about 1.4% of the
screen changes every second with no input: the clouds drift and the stars twinkle.

**The cursor parts the clouds.** Moving the pointer through a cloud bank opens a hole in it, the
vapour is pushed outward and dragged along the path, the edge bunches up brighter, and the hole
refills over about a second with a ragged edge. It reacts to movement, not position: a resting cursor
does nothing, and over clear sky there is nothing to part. (Measured: 5.3% of pixels changed near the
moving cursor vs 2.1% elsewhere; described in the site's own `app.js` as "the cursor parts the clouds".)

![Mouse sweep over the hero](motion/hero-mouse.gif)

Cropped around the cursor (red ring, added for the recording) during the sweep:
[sweep-sheet.jpg](motion/sweep-sheet.jpg)

**Scroll drives the whole story.**
- The first screen of scrolling sets the sun: the sky goes sunrise → dusk (purple) → night blue, the
  moon rises and the big eye opens. The header path follows (`~/sunrise`, `~/dusk`, `~/night`).
- When the eye is fully open the status line flips from "asleep" to an 8-hour countdown
  ("awake 7:59:58") that keeps ticking while you read.
- Then the menu bar pill pins in place and the scroll plays its six steps *sideways*: captions slide
  horizontally about one-for-one with the scroll and slow down as each reaches the centre, while the
  pill acts out that step (click the eye, type 8, the countdown, hold × to end).
- A yellow `ring` pulse (1.6s, infinite) marks the thing to click in each step; a `nudge` animation
  bobs the "scroll to wake it" arrow.

![Scroll](motion/scroll.gif)

**Hover.** Quiet: the menu bar items get a white 16% glass fill with a hairline inset ring
(`background, box-shadow 0.2s ease`). Content reveals use `opacity, transform 0.35s ease` on 22
elements. See [hover-sheet.jpg](motion/hover-sheet.jpg).

**Reduced motion.** It respects `prefers-reduced-motion`: the cursor wake is switched off, step jumps
stop smooth-scrolling and the sky stops animating. Without WebGL2 it falls back to a plain CSS gradient.

Full recording of the visit: [session.mp4](motion/session.mp4) · measurements: [motion.json](motion/motion.json)

## Voice

Headline: "Caffeinate for the agentic era." Short imperative steps ("Click the eye.", "Hold × to end."),
dry and confident, written for people who run Claude Code or Codex overnight. The copy is as terse as
the monospace it is set in.

## What to learn from it

- Find the one metaphor in the product (here: asleep vs awake) and let it drive palette, logo state and
  the scroll story.
- Pair a huge system serif (Times / Georgia) with monospace body text: zero web fonts, strong character.
- Explain a feature with a fake log or terminal transcript instead of bullet points.
- Put a status line in the footer with keyboard shortcuts per section and a live value from the product.
- Number the steps of a pinned scroll sequence and give them a pill nav so people can jump.
- Make the background answer the pointer with one physical effect that heals itself (a wake, a ripple),
  only on movement, and turn it off under `prefers-reduced-motion`.
- Let scroll change the time of day: one gradient journey that ends in the page's main palette.
- For dev tools: offer "paste this into your coding agent" as an install path.

## Screens

Scroll story (one frame per screen at 1440x900):

![Scroll](screenshots/scroll-sheet.jpg)

Mobile:

<img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg).
The pinned scroll section renders as empty navy space in the full-page shots; the scroll frames show it.

## Measured

Everything in [brand.json](brand.json). No loaded web fonts, all system stacks. 14 CSS custom
properties on `:root` (colors, `--mono`). Radii 6px (panels), 8px (menu items), 999px (pills).
No framework: one hand-written `app.js` (WebGL2 shaders, SVG eye, scroll logic) and Vercel analytics. Assets: [logo](assets/logo.svg),
[favicon](assets/favicon.svg), [OG image](assets/og-image.jpg).
