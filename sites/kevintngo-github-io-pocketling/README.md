# Pocketling

https://kevintngo.github.io/pocketling/ · recorded 2026-12-08

> The whole page is one glossy 3D keychain toy photographed on peach paper: no text, no menu, just three rubber keys and a little monster to hatch, feed, play with and put to bed.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Pocketling is a Tamagotchi-inspired virtual pet that lives in the browser: a teal plastic keychain toy with a small
screen, on which a round red monster with mustard horns hatches from an egg and then gets hungry, bored and tired
in real time. You look after it with three keys (berry, ball, light), and its state is saved in the browser, so it
is hungrier when you come back. It is made for phones first and works with mouse and keyboard.

Made by Kevin Ngo ([@kevin_t_ngo](https://x.com/kevin_t_ngo)), open source under MIT at
[github.com/kevintngo/pocketling](https://github.com/kevintngo/pocketling); the repo owner's GitHub profile lists
that X handle. Play it at [kevintngo.github.io/pocketling](https://kevintngo.github.io/pocketling/).

## Why it's nice

It is a web page that does not look like one. One full-bleed WebGL canvas renders the toy as a product photograph:
studio light, clear-coat gloss, a soft shadow on a paper sweep, a ball chain that swings. There is no word on the
page (`headings` and `buttons` are empty in brand.json); the drawings on the keys and the creature's behaviour say
everything. The result is the feeling of holding a real toy, which is the whole point of a pocket pet.

## Palette

![Palette](palette.png)

No CSS tokens: the page is one canvas. The background is the one CSS color; the rest is sampled from the render.

| hex | token | used for |
|---|---|---|
| `#f3cdb8` | `theme-color`, body background | the peach paper backdrop |
| `#2cc0a8` | | the glossy teal shell (render) |
| `#f4e1c1` | | the cream bezel round the screen (render) |
| `#eae2cd` | | the LCD background (render) |
| `#92ae74` | | the grass mound the creature stands on (render) |
| `#f16147` | | the coral berry key (render) |
| `#c18e11` to warm yellow | | the mustard ball key (render) |
| `#7850cd` | | the grape moon key (render) |

Toy-shop colors: a cool saturated teal shell against warm peach, and three primary-ish keys that each mean one
thing. At night the screen turns deep navy and the creature goes lilac.

## Typography

None. The page has no text at all: no loaded fonts, no headings, no labels; the body falls back to the browser
default (Times) and never shows it. The icons on the keys (a berry, a beach ball, a crescent moon) are moulded
drawings in the 3D model, doing the job labels would do.

## Layout and composition

- One screen, no scroll (page height 900 at 900). A fixed 1440x900 canvas fills the viewport.
- The toy sits dead centre, about 40% of the width, lit from the upper left so its shadow falls down and right
  onto the paper. The ball chain hangs from the lug at the top right and breaks the symmetry.
- Mobile keeps the same object and lowers it into the middle of a tall peach frame, slightly larger relative to the
  width, with the keys within thumb reach.

## Signature moves

- **A web page as a product photo.** The toy is rendered with a code-built soft-box studio, clear coat, filmic tone
  mapping, bloom, vignette and grain (per the repo README), so it reads as a photograph rather than "3D on a site".
- **No words.** Every action is a pictogram on a physical key, every state is the creature's body language.
- **A screen inside the render.** The creature is cel shaded with bold outlines and drawn into a low-resolution
  LCD on the toy's screen, a flat cartoon world inside a photoreal object.
- **The egg as onboarding.** The first visit starts with an egg; each knock on the screen cracks it, and it hatches
  on the third, which teaches "tap the screen" without a tutorial.
- **Pick it up.** Dragging off the screen turns the whole toy in your hand so you can see its edge and back.
- **A living chain.** The steel ball chain is simulated and swings with the toy.

## Motion and interaction

At rest the toy breathes: a three.js render loop at 52 `requestAnimationFrame` calls per second, idle pixel change
0.98% inside the toy's box (the creature's idle pose and a gentle sway). Pointer listeners sit on the canvas
(`pointerdown`, `pointermove`, `pointerup`, `pointerleave`) and the repo README says the toy leans toward the
pointer; the pixel cursor test cannot separate that from the idle sway (`reactsToCursor` false). The sweep frames
caught the egg's cracks appearing on their own, before any click.

![Mouse sweep over the hero](motion/hero-mouse.gif)

**Clicking the keys** (Playwright, frames in [buttons-sheet.jpg](motion/buttons-sheet.jpg)):

- **Screen, three knocks:** the egg already had a zigzag crack; the second knock broke it open with the creature
  peeking out, and by the third it stood next to the broken shell. Three seconds later it faced the viewer on the
  mound.
- **Ball key (mustard):** a striped ball drops in from the top left; the creature watches it land, turns and
  nudges it with its body.
- **Berry key (coral):** a purple berry falls in, the creature leans over and eats it, and is left with a happy
  face and a small red mark above it.
- **Moon key (grape):** the screen goes dark navy, the creature turns lilac, squeezes its eyes shut and then
  sleeps with closed eyes. Pressing it again brings the light back and the creature stands up.
- **Dragging beside the toy:** a 600px drag turned the toy edge-on, showing its rounded side and the keys from the
  side; 2.5s after letting go it was still turning back.

Scroll does nothing (one screen):

![Scroll](motion/scroll.gif)

Hover: none (0 `:hover` rules; all feedback is in the render). Reduced motion: no CSS rules, but the page listens
to a media query and the repo README says reduced motion stops the idle sway.

Full recording: [session.mp4](motion/session.mp4) · [sweep-sheet.jpg](motion/sweep-sheet.jpg) ·
measurements: [motion.json](motion/motion.json)

## Voice

There is no copy on the page; the only words are the title and the share description, which calls it a glossy
pocket toy with "a little monster on its screen to feed, play with and put to bed". The voice is the creature: it
peeks, chases, munches, squints and sleeps. The repo README carries the same gentle, precise tone and explains how
everything is built.

## What to learn from it

- When the product is an object, render it as a product photograph (studio light, gloss, one soft shadow on a
  paper sweep) and let it be the entire page.
- Replace labels with pictograms on physical controls, and give each control exactly one meaning and one color.
- Teach the first interaction through the story (an egg that cracks a bit more with each tap) rather than a
  tutorial.
- Put a flat, cel-shaded world on a screen inside a realistic object; the contrast makes both read better.
- Let people pick the thing up: drag to turn it, then ease it back.

## Screens

Scroll story (one screen, nothing scrolls): ![Scroll](screenshots/scroll-sheet.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). No fonts, no CSS variables, no buttons, no radii or shadows in CSS: one
full-bleed fixed canvas (`canvas#stage`) with WebGL context-loss handling, three.js detected, a single
`opacity 0.7s ease-out` transition (the fade-in). Per the repo, the toy model is generated from signed distance
functions at build time into one compressed glTF of about 2 MB, and the creature is raymarched in a fragment
shader. Built with Vite, deployed to GitHub Pages. Assets: [favicon](assets/favicon.svg),
[OG image](assets/og-image.jpg).
