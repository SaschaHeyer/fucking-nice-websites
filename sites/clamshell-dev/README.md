# Clamshell

https://clamshell.dev/ · recorded 2026-12-08

> A whole pixel-art night world in one indigo palette, where the hero laptop closes its own lid on a loop and the agents keep working in little status tags.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Clamshell is a Mac menu bar app that keeps an Apple Silicon MacBook awake with the lid closed, with no
external display and no sudo, so long coding-agent sessions, builds and downloads keep running. You arm
it by holding Option while closing the lid; 30+ optional modules add things like agent status in the menu
bar, notifications and a battery budget, and your own agent can build new modules from a sentence.

It is made by [Matyas Rathonyi](https://x.com/matyas_rathonyi), an independent developer (his About page
names him as the maker; legal entity Clamshell Kft.). Issues, changelog and the agent skill live on
[GitHub](https://github.com/matyasrathonyi/clamshell-for-mac). Free for 7 days, then a one-time purchase
(€9.99 on the eurozone page), from [clamshell.dev](https://clamshell.dev/), Setapp or
`brew install --cask clamshell`.

## Why it's nice

A keep-awake utility has nothing to show: the product is a black screen. Clamshell turns that into a
story. The page is one continuous pixel-art night, from a desk by a window over a city, through a
building whose windows are the features, to a train pulling into a valley station at the pricing. The
hero laptop actually closes and reopens on a loop, and while the lid is shut, small pixel tags float up
saying "Claude Code running" and "Codex running": the whole pitch in one animation.

## Palette

![Palette](palette.png)

The CSS names a full night-to-ice scale; the art uses the same steps.

| hex | token | used for |
|---|---|---|
| `#0d1534` | `--night` | page background in the hero and pricing, the sky |
| `#142152` | `--dusk` | the next step up in the art |
| `#1f3480` | `--deep` | nav link hover fill, lit surfaces |
| `#345cd6` | `--blue` | nav "Buy Clamshell" button, borders on Copy and ghost buttons |
| `#5476e8` | `--sheen` | highlights in the art |
| `#7d9aff` | `--light` | "agents running" in the headline, hover borders |
| `#d6e0ff` | `--ice` | "Buy" button fill, hover outlines, the moon |
| `#000` / `#0c0d0f` | `--black` / `--n0` | the lower half of the page (modules, FAQ, guides) |
| `#f4f5f6` / `#9aa0a8` | `--tx` / `--tx2` | text and secondary text |

One hue, many steps. The only things outside the blue scale are white text and the white Download button,
so the CTA is the brightest object on the screen.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display (h1) | Geist | 57.5px / 700, line-height 1.0, -2.59px tracking | self-hosted variable font (100 to 900) |
| section heads (h2) | Geist | 25px / 700, -1px | same |
| card titles (h3) | Geist | 15px / 600, -0.3px | same |
| body | Geist | 17px / 400, 27.2px line | same |
| code (`brew install`, agent commands) | `ui-monospace, SFMono-Regular, Menlo` | 13.5px, +0.27px | system |
| pixel lettering in the art | custom 3x5 bitmap font | drawn per cell | hand-made, drawn on 2d canvases (`pxfont.js`) |

Tight, bold Geist for the copy, and a home-made pixel font for every word that lives inside the
illustration (the agent tags, the terminal in the laptop, the "Quiet Slack" window), so text in the
world never breaks the pixel grid.

## Layout and composition

- The hero is a split: copy left (headline, Download/Buy split button, brew line with Copy, trial line,
  download count in a laurel, "Hold Option" keycap hint), the window and desk scene right, a plant
  silhouette in the foreground over the copy.
- The page below is a sequence of scenes rather than sections: the three benefit "rooms" in a building
  (stays awake, screen goes dark, wakes instantly), a 30+ module grid of tiny pixel rooms, a tower where
  a module is built, a mountain valley with a viaduct for pricing, then plain black for the FAQ, "For AI
  agents" and the guides index. Section gap is a token, `clamp(112px, 12vw, 176px)`.
- The nav hides itself at the very top of the page (after a 1.6s peek on load) and comes back once you
  scroll or move the pointer within 90px of the top edge; it is transparent over the hero, solid after.
- **Mobile re-composes the scene** instead of cropping it: the headline sits on top of a portrait room
  with a wall clock and shelf, the window and laptop in the middle, the agent tags visible, and the
  buttons below the art.

## Signature moves

- **The lid loop.** The hero laptop runs open 5s, closing 0.8s through a 24-frame sprite strip, closed 6s
  (the agent tags appear, one agent "pings" with news like "tests passed"), reopening 0.8s. The page
  state (`data-hero`, `data-lid`) drives the copy and turns the nav logo blue while the lid is shut.
- **Status tags in a pixel font.** "Claude Code running" / "Codex running" plates with stepped corners and
  a lit top edge, drawn on small 2d canvases at one canvas pixel per cell.
- **Stepped transitions everywhere.** Hovers and fades use `steps(2)` or `steps(3)` timing (24 elements
  with `color, text-decoration-color 0.15s steps(2)`), so UI changes snap like sprites instead of easing.
- **Features as windows in a building**, taking turns to play one loop each; a module "builds itself" in
  a tower window from a typed prompt, with the agent changing each loop (Claude Code, Codex, Grok Build).
- **Pricing at a train station.** A dawn train pulls into the viaduct station, stands about 16s, leaves,
  and the line stays empty for 9s before the next one.
- **A section written for agents**: install, download URL, arm/disarm/status commands and an `llms.txt`
  link, laid out as a reference table.

## Motion and interaction

Lots moves, all of it ambient and cheap. Measured: 20+ running CSS animations (cloud drift `hr-drift` 60s
alternate, star twinkles `hr-tw-a/b` 11s and 14s, birds `tr-fly*` over 85 to 161s, a cloud sway 84s, a
lamp flicker `tr-lamp-a`), 14 small 2d canvases for the pixel text, no WebGL. Idle pixel change is low
(0.03%) because each animation moves whole pixel cells, often with `steps()` timing. The site's own
comments describe one shared driver: one passive scroll listener, one rAF, transforms only, whole device
pixels, nothing running off screen or in a hidden tab.

![Mouse sweep over the hero](motion/hero-mouse.gif)

**Cursor.** No pointer effect on the art (`reactsToCursor` false); the only `mousemove` listener reveals
the nav near the top edge. The sweep sheet catches the laptop's terminal mid-run (a Claude Code session
deploying a site) and a "Claude Code tests passed" tag, which come from the lid loop, not the cursor.

**Scroll.** Parallax layers in the window view and scenes: 12 elements with `data-px` factors from -0.05
to 0.16, moved by one scroll driver, no CSS scroll timelines. Scenes start their loops only while on
screen (7 IntersectionObservers).

![Scroll](motion/scroll.gif)

**Hover.** Download gets a 2px `--ice` outline at 2px offset; Buy turns white with the same outline; Copy's
border goes from `--blue` to `--light`; FAQ rows brighten to white and their plus icon fills. See
[hover-sheet.jpg](motion/hover-sheet.jpg).

**Reduced motion.** Supported. The scripts fall back to a still for reduced motion, Save-Data or slow
devices: the lid shows closed with the agents running, the train stands in the station. Low-memory
devices (`hardwareConcurrency` or `deviceMemory` under 4) keep only the train, wisps and glint moving.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
[scroll-sheet.jpg](motion/scroll-sheet.jpg) · measurements: [motion.json](motion/motion.json)

## Voice

"Close the lid. Keep your agents running", with the second half in `--light` blue. Short imperative
lines throughout ("Hold Option. Then close the lid.", "Describe a module. Your agent builds it."). The copy
says what to do; the art shows what happens.

## What to learn from it

- When the product's effect is invisible, animate the moment it happens (here a lid closing) and put the
  result on screen as small status labels in the scene.
- Pick one hue and build a named 8-step scale from near-black to ice; use the same steps in the
  illustration and the UI so the page reads as one world.
- Match the motion to the medium: move pixel art in whole cells and give UI transitions `steps()` timing
  instead of smooth easing.
- Turn each section into a scene in one continuous landscape, and start each scene's loop only while it is
  on screen, with a still fallback for reduced motion and slow devices.
- Add a plain reference section for AI agents (install command, download URL, CLI, `llms.txt`) next to
  the human FAQ.

## Screens

Scroll story: ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). One web font, Geist (variable, self-hosted). Thirteen CSS tokens
(`--night` to `--ice`, `--n0` to `--n2`, `--tx`, `--tx2`, `--sec-gap`). Radii mostly 6 to 10px; the hero
CTA is a split control (Download `16px 4px 4px 16px`, Buy `4px 16px 16px 4px`). No shadows. No framework
hints; hand-written scripts per section (`hero.js`, `features.js`, `train.js`, `parallax.js`, `pxfont.js`).
Assets: [logo](assets/logo.png), [favicon](assets/favicon.ico), [OG image](assets/og-image.png).
