# Auto Raja

https://autoraja.offwork.now/ · recorded 2026-12-08

> A daily quiz staged as an auto ride: a crunchy PS1-style 3D Bengaluru street where every answer you type drives a red auto down the road, further the rarer it is.

![Desktop](screenshots/desktop-hero.jpg)

## The project

Auto Raja is a free daily word game for people who know Bengaluru. Everyone gets the same route each day:
seven stops from Majestic, one question per stop ("name a café in Bengaluru", "name a Kannada film star"),
25 seconds to type one answer. Common answers ride 2 km, rare ones up to 32 km, and the run ends as a
shareable ticket. A new route starts at midnight IST, and there is a practice mode and an album of the
rare "last stop" answers you have found.

It is made by **offwork**, which calls itself an internet-native creative technology label:
[offwork.now](https://offwork.now) · [@offworknow on X](https://x.com/offworknow). The page credits it in a
"made by offwork.now" pill, in the footer ("an offwork release") and as `creator` in its JSON-LD. offwork is
run by razi ([@razivity](https://x.com/razivity)), whose X bio lists offwork and whose address is the
studio's contact email. Play it at [autoraja.offwork.now](https://autoraja.offwork.now/).

## Why it's nice

A trivia game is usually a text box on a white page. Auto Raja turns every answer into a short drive: the
game is a real 3D street (metro viaduct with yellow-wrapped pillars, bakeries, chai carts, a BMTC bus, a cow on
the footpath), and your answer appears as a label over a red Bajaj auto that pulls away from the signal and
stops at the fare-stage board your answer earned. The deliberately low-resolution, PS1/PS2 look makes the
city feel like a memory rather than a map, and the score ("Stage 4, off the beaten path") is local humour, not
a number.

## Palette

![Palette](palette.png)

The UI uses six named tokens; the rest of the colour comes from the 3D scene, which changes with the time of day.

| hex | token | used for |
|---|---|---|
| `#ff2d0a` | `--red` | the one action colour: "Play today's route", the last-stop label, the answer field outline, hoardings in the scene |
| `#101010` | `--ink` | the card, the top and bottom bars, button text on red |
| `#ffffff` | `--white` | the "Auto Raja." headline, the "made by offwork.now" pill |
| `#e7e9ec` | `--mist` | mono labels on the dark card (PRACTICE, HOW TO PLAY, ALBUM) |
| `#b8bdc5` | `--gray` | secondary mono text |
| `#f5f3ed` | `--paper` | the paper of the share ticket |
| `#dedcd6`, `#978975`, `#6b655c` | | plaster, paving and road from the daytime render |

Red, black and white on top of a dusty, washed-out street: the UI reads like a bus ticket laid over the city.

## Typography

| role | family | size / weight at 1440 | source |
|---|---|---|---|
| display ("Auto Raja.") | `"Helvetica Neue", Helvetica, Arial` | 64px / 400, -3.52px tracking, white | system |
| body, card copy | same | 20px / 400, 28px line height | system |
| main button | same | 19px / 700 | system |
| labels, stops, timers (`ROUTE #001 · 08.12.26`, `MG ROAD 2 km`) | Kode Mono | 12 to 13px / 400, uppercase, +0.26px | self-hosted `kode.ttf` (the `--signal` token) |
| Kannada | system fallback | small, beside the English: "ಆಟೋ ರಾಜ" and the route number in Kannada numerals | system |

Plain Helvetica for what you read, a square dot-matrix mono for everything that would be printed on a
ticket or an LED board.

## Layout and composition

- One screen, no scrolling. A full-bleed WebGL canvas (1440x828 at desktop) is the background; a black
  title card sits in the centre, a thin black bar at the bottom carries "Bengaluru, one route a day", the
  countdown to the next route, a sound toggle and the offwork pill.
- The card is a route diagram in miniature: start square, MG Road (2 km), Hoodi (17 km), and Pattandur
  Agrahara in red as "last stop", then "from Majestic · 7 stops · 25 seconds each", the red CTA and three
  equal mono tabs.
- The licence-plate logo ("KA 01 / AUTO RAJA" with a red crown) sits top left like a sticker.
- In play, the card shrinks to the question at the top, a km and points counter runs in the top bar with
  seven progress dots, and the answer field, a circular timer, GO and Skip sit along the bottom
  ([question](screenshots/play-question.jpg)).
- **Mobile** keeps the same card full width over a taller crop of the street (sky and tower block above);
  the code moves the answer bar on top of the phone keyboard by tracking `visualViewport`.

## Signature moves

- **The answer drives.** After GO the light turns green, your typed word rides as a white label over the
  auto, the km counter ticks up, and the auto stops at the board for its fare stage
  ([drive](screenshots/play-drive.jpg), [arrived](screenshots/play-stage.jpg)).
- **Fare stages as score.** Six stages from "Stage 1, stuck at Silk Board with everyone else" (2 km, +10)
  to "Last Stop, the one in a crore" (32 km, +100). Rare answers in a row start a "green wave" that
  multiplies points by 2 or 3.
- **Every stop teaches.** The result card shows a quip and one rarer answer you could have given ("Rarer:
  Ond nimsha 11 km"); a miss reads "Your Bengaluru is Google Maps" ([off the map](screenshots/play-offmap.jpg)).
- **The city's own clock.** The scene picks dawn, day, dusk or night from the visitor's local time, each with
  its own sky, fog, sun and lit windows; at night a warm light rides over the auto.
- **Invented ads.** Every hoarding is a house ad ("Your brand here", "sponsor last stop", offwork's own
  "closed on Sundays"); the code notes "no real brands, no real people".
- **A ticket to post.** The run ends as a 1080x1350 paper ticket on red, punched with offwork's butterfly
  once per stop, with a rank ("Majestic Regular" up to "Auto Raja") and a `?vs=` challenge link.

## Motion and interaction

The street is never still: idle pixel change 4.6% per second with no scrolling, `requestAnimationFrame` at
59 per second, one WebGL canvas, three.js detected. The scene's code describes the look as a real 3D street
"drawn at a low resolution and blown up": it renders at about 480 to 600 lines and stretches that to the
screen, snaps vertices to the low-res grid for a slight wobble, and adds fog. On top, a CSS film grain
(`grain`, 0.5s, `steps(4)`, infinite) jitters the stage. Traffic flows one way in three lanes, pedestrians
walk, a metro train crosses (`train` keyframe from -800px to 5800px), leaves blow down past the camera.

![Mouse sweep over the hero](motion/hero-mouse.gif)

The cursor itself does nothing to the scene: `reactsToCursor` is true only because traffic keeps moving
([sweep-sheet.jpg](motion/sweep-sheet.jpg) shows cars and bikes passing, not a pointer effect). There is
no scroll:

![Scroll](motion/scroll.gif)

**Hover.** 18 `:hover` rules, all colour swaps in the brand palette: the red CTA turns black with white text,
mono tabs and links turn `--red`, the offwork pill turns red. Transition: `background, color 0.18s
cubic-bezier(0.215, 0.61, 0.355, 1)`. See [hover-sheet.jpg](motion/hover-sheet.jpg).

**Sound.** Off until you tap the speaker. Everything is synthesised with WebAudio: a two-blip auto horn, a
wood-block tick for the last five seconds, a bell per fare stage that climbs a pentatonic scale, a dhol hit
for the last stop.

**Reduced motion.** `prefers-reduced-motion: reduce` turns off all CSS animations and transitions, including
the grain.

Full recording: [session.mp4](motion/session.mp4) · [cursor-zoom.jpg](motion/cursor-zoom.jpg) ·
measurements: [motion.json](motion/motion.json)

## Voice

The headline: "One Bengaluru question per stop. The rarer your answer, the further you ride." The copy is
written for locals, in their jokes: Silk Board traffic, "the obscure one everyone knows", cafés "where the
next table is pitching a startup", Kannada next to English on every sign. The game rewards insider knowledge
and the visuals make that knowledge a place you drive through.

## What to learn from it

- Give a text game a physical metaphor and animate the score as distance: an answer that "travels" is
  felt, a +30 is only read.
- Render 3D at a deliberately low resolution, stretch it, and add grain: it hides cheap geometry, loads fast
  on phones, and gives a strong period look for free.
- Write the scoring tiers as local jokes, so the result is something people quote when they share it.
- Let the scene follow the visitor's clock (dawn, day, dusk, night), so coming back at another hour shows
  a different city.
- After every answer, show one better answer: a miss still teaches the game and invites another go.

## Screens

Scroll story (one screen, nothing scrolls): ![Scroll](screenshots/scroll-sheet.jpg)

In play: [question](screenshots/play-question.jpg) · [the drive](screenshots/play-drive.jpg) ·
[arrived at Stage 1](screenshots/play-stage.jpg) · [off the map](screenshots/play-offmap.jpg)

Mobile: <img src="screenshots/mobile-hero.jpg" width="300">

Full page: [desktop](screenshots/desktop-full.jpg) · [mobile](screenshots/mobile-full.jpg)

## Measured

Everything in [brand.json](brand.json). One loaded web font (Kode Mono, self-hosted). Six colour tokens plus
`--signal` for the mono stack. Radii: 0 on every button and card, 99px only on the offwork pill. One shadow,
an inset 2px `--mist` ring. Plain ES modules (`app.js`, `scene.js`, a vendored `three.module.min.js`), no
framework. Captured in the "day" phase. Assets: [logo](assets/logo.svg), [favicon](assets/favicon.svg),
[OG image](assets/og-image.jpg).
