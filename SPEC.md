# Photon Drift website: build spec

**Visitor:** Android players who like fast games; must see in 5 s that this is not another lane-swiper.
**Mood:** fast, nocturnal, dangerous. **Signature: THE FALL**: a pinned runway where the visitor's scroll plays
the real recorded moment Kai drops through the road into Hell (canvas frame cache, recipe video-and-media 7),
and the page itself turns from neon cyan to ember red (`--heat` 0 to 1). Everything after it is "in Hell".

## Tokens
- bg `#05030d` (the game's boot colour), hell bg `#100302`; fg `#f3f7ff`, steps by opacity 100/72/55/38; hairlines fg 12%.
- accent `#00f5ff` (the game's one cyan button): CTA fill, index numerals, the speed glyph. Hell accent `#ff5a1f`.
- Type (Google Fonts): Orbitron 700 wordmark only (as in the game); Barlow Condensed 600/700 display, uppercase,
  clamp(52px, 9.6vw, 164px), line-height .86, tracking -.015em; Barlow 400/500 body 16-18px / 1.55;
  labels Barlow Condensed 600 12px uppercase +.24em at fg 55% ("01 — SPEED").
- Easing in `cubic-bezier(.16,1,.3,1)`; reveal y 28px, .8s, stagger 80ms, threshold 15%. Grain SVG .06.
- Radii: pills for actions, 22px media cards. Glass: rgba(5,3,13,.55) + blur 14px + 1px fg 10% edge.

## Sections
1. Nav (fixed): wordmark left, 4 links (The run, Hell, Modes, Story), cyan "Download" pill right; glass after 40px.
2. Hero 100dvh: real road footage (landscape on wide screens, portrait on phones), settle 1.06 to 1 / 1.8s,
   bottom + left scrims. Bottom-left: eyebrow, H1 "THE LAST LIGHT / STILL MOVING." (masked line rise), sub,
   CTA "Download for Android" + "Watch it run". Bottom-right: 3 count-up stats (500 km/h, 23 worlds, 100 floors).
3. Speed (pinned 200vh): footage whose playbackRate follows scroll .7 to 2.2, numeral counts 150 to 500 km/h,
   rail with the three real points of the speed curve (start 150, 45 s 300, 35 min 500).
4. Different: comparison rows "Most endless runners" vs "Photon Drift", 6 rows revealed on scroll.
5. THE FALL (pinned 280vh, the signature): scrubbed fall clip; text windows "ONE WRONG STEP." / "THE ROAD
   OPENS." / "WELCOME TO THE UNDERDRIFT."; depth rail fills ember; --heat drives the page palette.
6. Hell: fight footage + first-person footage; weapons, demons, bosses, powers; hell's own fire.
7. Hell Ground: 100-floor tier meter (x1..x10 bars, scroll fill); hordes, champions that dodge, bosses every 10th.
8. Modes: 8 cards with a 5-pip difficulty scale.
9. Story: the Architect footage; Kai's bio from the game; the five runners.
10. Worlds: two scroll-linked opposing marquee rows (16 sectors / 7 real worlds), outline condensed type.
11. Download: APK facts (version, size, Android 7.0+), 3 install steps, the sideload note.
12. Footer: credits exactly as the game's settings list them.

## Rules
Rest state visible without JS (html.js gates hidden states). Reduced motion: no transforms, no smoothing,
videos show posters. Videos load and play only near the viewport and pause off it. No white flash.
