# For Ahya Wiljohn — A Birthday Letter from Mark

**Seven chapters. One year. One brother. A birthday letter from Mark to Wiljohn, told in scroll and light.**

Live: [GitHub Pages](https://marktantongco.github.io/for-ahya-wiljohn/) · [Vercel](https://for-ahya-wiljohn.vercel.app)

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![HTML5](https://img.shields.io/badge/HTML5-single--file-orange.svg)
![Three.js](https://img.shields.io/badge/Three.js-r128-blue.svg)
![GSAP](https://img.shields.io/badge/GSAP-3.12.5-green.svg)

---

## The Story

On November 30, 2025, Wiljohn sent Mark an invitation: lunch on December 7 at "The Heat," EDSA Shangrila — "Lamon Time." Seven names were on it. One family. One table. That invitation opened a door after years of silence. Mark had missed Wiljohn's birthday again, having read "21" on his calendar and worked around the mistake instead of fixing it. Wiljohn's reply taught him the lesson that shaped the year: fix the calendar, don't blame the date; stop working around problems and start working through them.

What followed was a year of quiet, practical love that never kept a receipt: cash slipped into a hand with a joke about the colors of the bills, a laptop fixed and swapped at BGC Central Square, a software subscription registered in Mark's name, and a mini PC they are saving toward together. Then came the technical awakening — from "what's Linux?" to Lubuntu, Ubuntu, and Omarchy — and with it, the return of the builder Mark had been as a boy.

But a speech that only celebrates forgets. Mark apologizes for the years of silence, for the detachment, for scars that were once wounds he could not comprehend — until he looked back and saw that Wiljohn never stopped standing where he could be found. Mark was the one who wandered. This page is both a thank-you and a toast, delivered standing up: a kintsugi heart whose fractures mend with gold, and a cake whose candles light one by one.

## Chapters

| # | id | Type | Title | Content & treatment |
|---|----|------|-------|---------------------|
| 01 | ch-01 | 3D hero (fixed `#gl` canvas shows through) | THE INVITATION | Floating paper invitation card in dark space; seven orbiting name tags: WILJOHN · CHRISTINE · MARK · EUNICE · KARL · MOM · EDDIE; thin gold sunrise line. Headline: "IT STARTED WITH AN INVITATION." Quotes: transcript lines 3 and 20. |
| 02 | ch-02 | Flat scroll (`--p` background) | THE BELATED BIRTHDAY | Giant outlined "21"; "FIX THE CALENDAR. DON'T BLAME THE DATE."; rotated stamp "BELATED, NOT FORGOTTEN"; "Stop working around problems. Start working through them." |
| 03 | ch-03 | Flat horizontal track (6 × 100vw, `.track{width:600vw}`, 640vh) | THE GIFTS | Receipt panels: cash (lines 324, 325, 326); laptop swap (line 715); delivery (lines 694, 696); OPENCODE GO subscription; mini PC (line 725); end cap "1 YEAR · 591 MESSAGES · 0 RECEIPTS KEPT". |
| 04 | ch-04 | Flat (dark) | WHAT YOU UNLEASHED | Terminal types `$ what's Linux?` → Lubuntu → Ubuntu → Omarchy → transcript line 1011; project chips; review quote (line 1044); "YOU HANDED ME BACK MY CHILDHOOD." |
| 05 | ch-05 | 3D (kintsugi) | THE APOLOGY | A cracked paper heart whose fracture lines fill with gold on scroll. "I WAS THE ONE WHO WANDERED." / "You never stopped standing where I could find you." / the sign-off line. |
| 06 | ch-06 | Static still (`--p` background) | THE THREAD | Ecclesiastes 4:9–10 (NIV) set large; four quote cards (lines 170, 259, 1017, 1022). |
| 07 | ch-07 | 3D finale | THE TOAST | 3D cake, candles ignite one by one, one gold confetti burst and a 300 ms flash. Line 970 → "I'M HAPPY TO JOURNEY WITH YOU." → "HAPPY BIRTHDAY, AHYA WILJOHN." plus sign-off. |

## Narration

A fixed `▶ NARRATE` / `■ STOP` button in the bottom right speaks the three-minute letter with `SpeechSynthesisUtterance`. The first click arms narration and speaks the chapter that is more than 50% visible. Changing chapters cancels the in-flight utterance and speaks the new section. Re-entering an already-spoken chapter does nothing until STOP. The first English voice from `onvoiceschanged` is used, with `lang='en-US'` and a rate of about 0.95. If the browser has no speech synthesis, the button disables itself and shows a notice. Narration stays available under reduced motion, since speech is not motion.

| Chapter | Speech section spoken |
|---|---|
| ch-01 | `[PROLOGUE]` |
| ch-02 | `[THE LESSON]` |
| ch-03 | `[THE GIFTS]`, including the "You're five years older…" paragraph |
| ch-04 | `[WHAT YOU UNLEASHED]` |
| ch-05 | `[THE APOLOGY]` |
| ch-06 | `[THE STORM]`, reassigned here to sit with the faith thread |
| ch-07 | `[THE TOAST]` |

The narration source is the plain-text copy in [`docs/SPEECH-3MIN.md`](docs/SPEECH-3MIN.md), which also contains the ready-to-paste Messenger version.

## Tech stack

| Layer | Choice | Version / source |
|---|---|---|
| Markup | Single-file HTML, no build step | `index.html` |
| Type | Bodoni Moda + Space Mono | Google Fonts |
| Motion | GSAP + ScrollTrigger | 3.12.5 (cdnjs) |
| 3D | Three.js | r128 (cdnjs) |
| Narration | Web Speech API | native `speechSynthesis` |
| Hosting | Vercel / GitHub Pages | static |

## Run locally

```bash
cd /home/x1/for-ahya-wiljohn
python3 -m http.server 8091
# open http://localhost:8091/
```

No install, no build, no local assets. Fonts and libraries load from CDNs; the page works as a plain static file. `prefers-reduced-motion` renders a static poster layout, and a no-WebGL fallback keeps the three 3D chapters readable.

## Deploy

**GitHub Pages:** push to `main`, then go to **Settings → Pages → Source: Deploy from a branch → main → Save**. The site serves at the repository's Pages URL (replace `TBD-GITHUB-PAGES` above).

**Vercel:**

```bash
cd /home/x1/for-ahya-wiljohn
npx vercel --prod
```

`vercel.json` sets `framework: null` and `buildCommand: null` and rewrites all routes to `/index.html`.

## Data provenance

The source of truth is `~/Downloads/fb_export/transcript.txt` — **591 messages / 1046 lines**, dated **2025-11-30 → 2026-11-03**. Every quoted line on the page is verbatim from that export or from `docs/SPEECH-3MIN.md`. Transcript quotes carry an HTML comment naming the source line and a matching `data-src` attribute, checked byte-for-byte by the acceptance script in `PLAN.md`. Authored headlines, stamps, counters, and narration UI copy are not attributed as quotes.

## License

MIT — Mark Tantongco (marktantongco), 2026.
