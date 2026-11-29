# IMPLEMENTATION PLAN — "For Ahya Wiljohn" 3D Cinematic Birthday Landing (rev.4)

**Repo root:** `/home/x1/for-ahya-wiljohn/` (already contains `docs/SPEECH-3MIN.md`)
**Executor:** you have NO prior context. Everything you need is in this file plus the three source paths in §0. Follow it literally. Do not redesign, do not widen scope.

---

## 0. Source material (read these first, in order)

1. `/home/x1/for-ahya-wiljohn/docs/SPEECH-3MIN.md` — the 3-minute spoken version and narrative backbone.
2. `/home/x1/sharpening-iron/index.html` (~103KB, single-file) — the style reference the user explicitly wants echoed. Read its markup/JS patterns for: fixed `#gl` canvas visibility switching, altitude meter, chapter sections, 3D scene manager, GSAP ScrollTrigger wiring, `html.reduce` reduced-motion handling, `html.nogl` no-WebGL fallback, `.num`/`.stamp`/`.quote` classes, horizontal track mechanism. **Ignore its base64 `@font-face` blocks — use Google Fonts only (§2).** **Do NOT generate meter ticks in JS (see §3).**
3. `/home/x1/Downloads/fb_export/transcript.txt` — 591 messages / 1046 lines, dated 2025-11-30 → 2026-11-03. All dialogue quoted on the page must be verbatim from here or from `SPEECH-3MIN.md`, each tagged per §0.4.

**§0.3 — API KEY SAFETY (critical):** message lines `2026-06-10T16:00:58Z` and `2026-10-29T11:25:01Z` contain API keys. Never print them. When scanning the transcript, always filter with `grep -vE 'sk-|oc_sk_'` (plain `grep -v 'sk-'` does NOT remove the `oc_sk_` line). Never use any key string as page content.

**§0.4 — Quote provenance rule:** every verbatim dialogue string in `index.html` must (a) have an inline HTML comment `<!-- TRANSCRIPT l.<n> -->` or `<!-- SPEECH -->` immediately above it, and (b) for transcript strings, also carry `data-src="l.<n>"` on the quoting element for mechanical verification. Transcript-tagged strings must match `transcript.txt` exactly in case, spacing and punctuation: a tagged string is either the full message text on line `n` or an exact substring of it (no invented words, no re-casing, `1000` stays `1000`, never `₱1,000`). **Exactly 16 transcript-tagged strings are required** (enumerated in §3). The `data-src` element must contain the quoted string as direct text (no nested elements). Authored headlines, stamps, counters, date metadata, labels and narration UI copy are untagged by design — provenance tags apply only to verbatim dialogue. Copy the exact strings supplied in §3 — do not "clean them up".

## 1. Deliverables (exact file list)

| File | Purpose |
|---|---|
| `index.html` | The entire experience. Single file, no build step. |
| `README.md` | Comprehensive: story, chapter table, tech stack, run instructions, deploy (GitHub Pages + Vercel), credits, MIT license. |
| `vercel.json` | Copy the pattern from `/home/x1/sharpening-iron/vercel.json` (`framework: null`, `buildCommand: null`). |
| `LICENSE` | MIT, holder `Mark Tantongco (marktantongco)`, year 2026. |

Do NOT create anything else. Do NOT commit or push — the orchestrator handles git and deployment.

## 2. Design tokens (locked — family resemblance to sharpening-iron)

```css
:root{
  --y:#FFD400;      /* gold — accent / headlines on dark */
  --k:#0A0A0A;      /* ink — page background */
  --p:#F2EEE3;      /* paper — body panels / light sections */
  --serif:'Bodoni Moda',Didot,'Playfair Display',serif;
  --mono:'Space Mono',ui-monospace,Menlo,Consolas,monospace;
}
```
Load Bodoni Moda + Space Mono via Google Fonts `<link>` only (copy reference head). GSAP 3.12.5 + ScrollTrigger and Three.js r128 via cdnjs (copy exact tags from reference). Tone: broadsheet/poster editorial, hard 4–5px borders, uppercase display type, stamps rotated −8deg, big outline numerals (`.num` style: transparent fill, stroked).

`<title>For Ahya — A Birthday Letter from Mark</title>`; `<meta name="theme-color" content="#FFD400">`; `<meta name="description" content="Seven chapters. One year. One brother. A birthday letter from Mark to Wiljohn, told in scroll and light.">`.

## 3. Page structure — meter + 7 chapters

Top fixed meter: left label `FOR AHYA`, center exactly 7 chapter ticks, right percentage. **Ticks must be static markup: exactly 7 elements with `class="tk ..."` plus one separate `class="fill"` element. Do NOT generate ticks in JS.** One tick per `<section id="ch-01">`…`ch-07`; ch-03's tick stays active for its entire horizontal track; `pct`/`.fill` = document scroll progress `scrollY/(docHeight-vh)`. Label collapses ≤560px (copy reference media queries).

| # | id | Type | Title | Content & treatment (quotes exact + tagged) |
|---|----|------|-------|---------------------|
| 01 | ch-01 | **3D hero** (fixed `#gl` canvas shows through transparent section — copy reference pattern) | THE INVITATION | Floating paper invitation card in dark space; seven name tags orbit: WILJOHN · CHRISTINE · MARK · EUNICE · KARL · MOM · EDDIE; thin gold sunrise line under card. Headline: "IT STARTED WITH AN INVITATION." Sub: `Sent Nov 30, 2025 · Lunch Dec 7, 2025 · 'The Heat at EDSA Shangrila' · 'Lamon Time'`. **Only the two quoted fragments carry `data-src`: `'The Heat at EDSA Shangrila'` (l.3) and `'Lamon Time'` (l.20). `Sent Nov 30, 2025` and `Lunch Dec 7, 2025` are authored date metadata — untagged.** |
| 02 | ch-02 | Flat scroll (`--p` bg) | THE BELATED BIRTHDAY | Giant outlined "21" numeral; headline "FIX THE CALENDAR. DON'T BLAME THE DATE."; rotated stamp "BELATED, NOT FORGOTTEN"; body line "Stop working around problems. Start working through them." **All four strings are authored display copy — untagged by design.** |
| 03 | ch-03 | **Flat horizontal track** | THE GIFTS | **6 panels × 100vw → `.track{width:600vw}`; section height `640vh`; scrub maps scroll to `translateX(0 → -500vw)`; sticky `.run-stage` copied from reference lines 111–114.** Five receipt panels, each with exact tagged strings: (a) `tanky, meron 1000 and 100 yung bigay ko ha.` (l.324) / `same kasi color nila. baka maging 100 yung 1000 pag hindi mo mapansin hehe` (l.325) / `yan lang kasi nadukot ko sa wallet :)` (l.326); (b) `ayusin ko nalang muna laptop mo, tapos gamitin mo yung isa ko?` (l.715; context BGC Central Square); (c) `padala ko dyan?` (l.694) / `order kita.` (l.696); (d) opencode go subscription registered under Mark's name — display label `OPENCODE GO · REGISTERED UNDER MARK · JUNE 9–10, 2026` (authored provenance label, no invented dialogue); (e) `ipon lang ako, tapos try natin mini pc next time` (l.725). End cap panel: counter strip `1 YEAR · 591 MESSAGES · 0 RECEIPTS KEPT` (authored). |
| 04 | ch-04 | Flat (dark) | WHAT YOU UNLEASHED | Fake terminal card types on scroll: `$ what's Linux?` → `lubuntu` → `ubuntu` → `omarchy` → exact message text (TRANSCRIPT l.1011): `Ahya ganda omarchy Linux.. getting more and more loving it the more I use it.. it's been a week now`. Project chips: elite-animation-studio · kiro-proxy-ecosystem · owl-orca · ai-visual-synthesis · sharpening-iron. Review quote `nice tanky, good website` (TRANSCRIPT l.1044). Punchline headline: "YOU HANDED ME BACK MY CHILDHOOD." (authored/SPEECH, untagged). **Do NOT use "better than any OS I've tried" — it appears in no source.** |
| 05 | ch-05 | **3D** | THE APOLOGY (kintsugi) | Cracked paper heart/panel whose fracture lines fill with molten gold as scroll progresses (scars mended with gold). Headline: "I WAS THE ONE WHO WANDERED." Sub: "You never stopped standing where I could find you." Sign-off: "I love you, ahya. You've read it in the chat. Now hear it standing up." (authored/SPEECH, untagged). |
| 06 | ch-06 | Static still (`--p` bg) | THE THREAD | Ecclesiastes 4:9–10 (NIV), large serif: "Two are better than one… if either of them falls down, one can help the other up." Four exact tagged quote cards: `like good or bad , give thanks. and you will see the favor of God.` (TRANSCRIPT l.170); `keep it up. keep growing with God. he will guide you one step at a time. :)` (TRANSCRIPT l.259); `thank you for being positive and focusing on God . blessing will follow :)` (TRANSCRIPT l.1017); `amen amen amen tanky :D` (TRANSCRIPT l.1022). |
| 07 | ch-07 | **3D finale** | THE TOAST | 3D birthday cake; candle flames ignite one by one on scroll; at end one gold confetti burst and one yellow flash capped at 300ms (skip under reduced-motion). Headline sequence: `kaya go go go lang mark, im happy to journey with you :)` (TRANSCRIPT l.970) → `"I'M HAPPY TO JOURNEY WITH YOU."` (authored display line, untagged; derived from SPEECH l.32) → "HAPPY BIRTHDAY, AHYA WILJOHN." Footer: "— Tanky / Marky · Your mentee. Your brother. Your emergency contact in reverse." (authored/SPEECH, untagged). |

**Tagged transcript strings (16 total):** l.3, l.20 (ch-01); l.324, l.325, l.326, l.715, l.694, l.696, l.725 (ch-03); l.1011, l.1044 (ch-04); l.170, l.259, l.1017, l.1022 (ch-06); l.970 (ch-07).

## 4. Narration ("narrated" requirement) — exact mapping

Source text = the **MESSENGER COPY-READY block** in `docs/SPEECH-3MIN.md` (the plain-text version). Strip `[...]` labels and emoji before constructing `SpeechSynthesisUtterance`.

| Chapter | Speech section spoken |
|---|---|
| ch-01 | `[PROLOGUE]` |
| ch-02 | `[THE LESSON]` |
| ch-03 | `[THE GIFTS]` including the "You're five years older…" paragraph |
| ch-04 | `[WHAT YOU UNLEASHED]` |
| ch-05 | `[THE APOLOGY]` |
| ch-06 | `[THE STORM]` (reassigned here — the storm quote also lives in this chapter's faith thread) |
| ch-07 | `[THE TOAST]` |

Narration engine rules:
- Fixed bottom-right button `▶ NARRATE` / `■ STOP` (mono, bordered, `aria-label`).
- First click (user gesture) = arm + immediately speak the chapter currently >50% visible.
- On any chapter change: `speechSynthesis.cancel()` then speak the new section. Re-entering a chapter already spoken is a no-op until STOP.
- Resolve voice via `speechSynthesis.onvoiceschanged`; pick first `v.lang.startsWith('en')`, else proceed voice-less; `lang='en-US'`, rate ≈ 0.95.
- Toggle off and `visibilitychange` hidden ⇒ `speechSynthesis.cancel()`. Narration unaffected by reduced-motion (speech is not motion).
- If `speechSynthesis` undefined: button shows toast "Narration not supported in this browser" and disables itself.

## 5. Engineering constraints

- Single `index.html`; zero local assets; CDN only (Google Fonts, cdnjs GSAP/ScrollTrigger 3.12.5, cdnjs Three.js r128).
- One shared WebGL canvas fixed behind page, visible only in ch-01/05/07 — mirror reference `#gl` visibility switch. No per-chapter canvas.
- Clamp-based fluid type; passes at 360px wide.
- `prefers-reduced-motion`: mirror reference exactly — add `html.reduce` CSS block + JS `reduce` flag, keep `.chapter` at 100vh, call `frame(0)` once so scenes show resolved end state, skip typing/confetti/flash; narration stays enabled. Also port reference `html.nogl` no-WebGL fallback classes so 3D chapters are never empty.
- Semantic HTML: exactly one `h1` (ch-01), `h2` per chapter (≥7), `<section>` landmarks ≥7, `aria-label` ≥3 (meter, button, canvas); `:focus-visible` outline 4px.
- No lorem, no TODO, no placeholder names, no API keys anywhere in output.
- Target size ≤ 400KB for index.html.

## 6. Verification (run all; print pass/fail for each)

1. `cd /home/x1/for-ahya-wiljohn; python3 -m http.server 8091 >/dev/null 2>&1 & PID=$!; curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8091/; kill $PID` → expect `200`.
2. `grep -c 'id="ch-0' index.html` → exactly `7`. `grep -oE 'class="tk[^"]*"' index.html | wc -l` → exactly **`7`** (static ticks only).
3. `grep -E 'sk-[A-Za-z0-9]{10,}|oc_sk_' index.html` → expect no output.
4. `grep -c 'prefers-reduced-motion' index.html` → ≥1. `grep -c 'speechSynthesis' index.html` → ≥1. `grep -c 'nogl' index.html` → ≥1.
5. `wc -c index.html` → ≤ 409600.
6. CDN/font string checks (each expect ≥1): `grep -c 'three.js/r128/three.min.js'`; `grep -c 'gsap/3.12.5/gsap.min.js'`; `grep -c 'gsap/3.12.5/ScrollTrigger.min.js'`; `grep -c 'Bodoni+Moda'`.
7. A11y checks: `grep -c '<h1'` → `1`; `grep -c '<h2'` → ≥7; `grep -c 'aria-label'` → ≥3; `grep -c ':focus-visible'` → ≥1.
8. Deliverable checks: `test -f README.md && test -f LICENSE && echo OK`; `python3 -m json.tool vercel.json >/dev/null && echo OK`; `python3 -c "import json;d=json.load(open('vercel.json'));assert d['framework'] is None and d['buildCommand'] is None"`.
9. Quote fidelity, exact reproducible check (expect `checked 16 bad 0 comments 16`):
```bash
python3 - <<'PY'
import re, html
page=open('/home/x1/for-ahya-wiljohn/index.html').read()
raw=open('/home/x1/Downloads/fb_export/transcript.txt').read().split('\n')
lines=['' if re.search(r'sk-[A-Za-z0-9]{10,}|oc_sk_',l) else l.rstrip() for l in raw]
def msg(n):
    return lines[n-1].split(' | ',2)[-1].rstrip()
bad=[]
tags=re.findall(r'data-src="l\.(\d+)"[^>]*>(.*?)<', page, re.S)
for n,s in tags:
    s=html.unescape(re.sub(r'<[^>]*>','',s)).strip()
    if s and s not in msg(int(n)): bad.append((n,s,msg(int(n))))
comments=re.findall(r'<!-- TRANSCRIPT l\.(\d+) -->\s*<[^>]*data-src="l\.(\d+)"', page)
print('checked',len(tags),'bad',len(bad),'comments',len(comments))
assert len(tags)==16, 'expected exactly 16 tagged transcript strings'
assert len(comments)==len(tags), 'every data-src needs a matching TRANSCRIPT comment'
assert all(a==b for a,b in comments), 'comment and data-src line numbers must match'
assert not bad
PY
```
A tagged string is valid when it equals or is an exact case-sensitive substring of the full message text on that line (both forms allowed; prefer full text).

## 7. README.md required sections

Title + one-line pitch; live links placeholders `TBD-GITHUB-PAGES` / `TBD-VERCEL`; badges (License MIT, HTML5, Three.js, GSAP); "The Story" (2 paragraphs from SPEECH prologue + apology chapter); chapter table (same 7 rows as §3); "Narration" section (mapping table from §4); tech stack table (versions); "Run locally" (`python3 -m http.server`); "Deploy" (GitHub Pages: Settings→Pages→main; Vercel: `npx vercel --prod`); "Data provenance" (591 messages / 1046 lines, 2025-11-30 → 2026-11-03, quotes tagged TRANSCRIPT/SPEECH per §0.4); MIT license note.
