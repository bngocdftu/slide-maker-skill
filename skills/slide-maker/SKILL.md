---
name: slide-maker
description: Build or rebuild a lecture slide deck (one self-contained HTML file) in the SlideAI house style of the L13 Computer Vision decks — the FULL deck (~110 slides, built first) and the SHORT deck cut from it — hero cover, map, perception-first interactive slides, pen-and-paper practice slides, the course-pet game and quiz rewards, formula cards with click-to-explain pop-ups, KEY IDEA on every slide, real credited photos from Wikimedia Commons instead of self-drawn pictures, sources, summary, continuous scrolling. Use when the user asks to make a new lecture/deck/slide set "like L13", to make a full lecture deck or a short version of a deck, to add topics from a draft outline to a deck, to put real photos on slides, or to bring a deck up to the L13 standard.
---

# slide-maker — full and short decks in the L13 house style

Project root: the folder that holds the decks (called `<project>` below; every `_src/…` path is relative to it).
The `_src/tools/…` scripts and `_src/PHOTO_BRIEF.md` named below belong to the original project and are NOT
shipped with this skill: where the project does not have them, write the equivalent script following the rule
that mentions it. Reference decks (also project files): `L13 Computer Vision Foundation.html`
(full, ~113 slides) and `L13 Computer Vision Foundation (short).html` (25 slides). Open the reference and copy its
patterns; never invent a new visual language. Talk to the owner in Vietnamese; slide text is in English (B1–B2).

## 1. Deck format (do not break it)
- A deck is ONE HTML file produced by a bundler: the real page is a JSON-escaped string on one line starting with
  `"<!DOCTYPE` inside `<script type="__bundler/template">`. To edit: `json.loads` that line, patch the HTML string,
  write back with `json.dumps(h, ensure_ascii=False).replace("</script>", "<\\/script>")`.
- The bundler re-creates `<script>` tags after load. Scripts placed at the very end of `<body>` (after the framework
  block) can be detached before they run: put new `<script>`/`<style>` blocks before `</head>` or next to the deck's
  own named scripts.
- Never hand-edit only the output. Every change lives in a build script that goes from a base/backup file to the
  output with explicit, asserted string patches (`assert s.count(old) == 1`), so rebuilds are reproducible.
  Pattern: `_src/tools/l13_build.py` (FIXES list, EXTRA_CSS) → full deck; `_src/tools/short13.py` builds the short deck
  FROM the full deck (ORDER list, renumbering). Back up the original into `_src/sync_backup/` before first edit.
- After writing the output, the build calls `_src/tools/flowscroll.py` (`flowscroll.patch_file(OUT)`):
  continuous scrolling (no scroll-snap, slides as tall as their content, content centred). Do NOT add any
  auto-shrink/zoom-to-fit: the owner rejected scaled-down slides.
- Decks that grew by modules after their base was made (L11 agentic part, photos): keep a pristine copy of the
  pre-module output (e.g. `_src/base/pre_agentic/`, `_src/base/photos/`) and make the module script start from it,
  so it can be re-run without patching twice. Never re-run an older generator (e.g. `short11.py`) over a deck that
  was changed after it.
- Injected JS: the bundler re-executes `document.scripts` in order and waits on `src` scripts; a script appended at
  the end of `<body>` may never run. Put it before `</head>`, guard against double mounting
  (`if (window.__x) return;` + a `data-*` flag per mounted element) and mount with `setTimeout(flush,0); setInterval(flush,700)`.
- The deck's own JS re-justifies narrow `div`s (adds `data-justify`, inline `text-align: justify`) and can strip
  classes on re-render. For left-aligned cards, re-apply `style.setProperty("text-align","left","important")` in the
  flush loop, targeting by section id, not only by class.
- Adding a new part to a full deck: update ALL navigation together — part divider numbers, left rail
  (`window.__r12rail`), contents JSON groups, agenda rows ("SEVEN PARTS" → "EIGHT PARTS"), the take-home wheel,
  `window.__r12refs` (ref + sec maps), and renumber `data-screen-label`. Short deck: rail tag + summary column with
  the new slide numbers. Reference script: `_src/tools/l11_agentic.py`.

## 2a. Full deck (~90–120 slides, the master) — build this FIRST
The full deck is the complete lecture; the short deck is cut from it (2b). Order, as in `L13 … .html`:
1. **Opening**: `top` hero · `agenda` (AGENDA · N PARTS, one card per part with minutes) · `s-recap` (what the last
   lecture gave us) · `s-the-frame` (where this lecture sits in the course / AIMA chapter) · a history slide ·
   a "what the model sees" hook · `pet` + `pet-how` (the course pet/game: the student's pet learns with each lecture) ·
   `arc` (the story of the lecture in one line per part).
2. **Parts** `p0 … p8`, each opened by a **part divider**: background `#F6E3EA`, mono label `PART 0k · NN MIN`,
   big Georgia h2 (two lines: name + why it matters), KEY IDEA, one-line pitch, and
   `<div data-viz="partmap" data-items="Label@slideid|Label@slideid…">` (clickable map of the part's slides).
   Register each part in the left rail (`{"tag":"k","name":"…","from":"pk"}`) and in every partmap.
3. **Inside a part**, mix (in this rhythm): concept slide with interactive → `practice-*` (pen and paper) →
   `code-*` (PyTorch/NumPy lab: tabs TASK 1 · LOOP / TASK 2 · VECTORISED / LIBRARY, run button, expected output) →
   `s-*` deeper/annotated slides (step-by-step, "watch" video slides `s-watch-*` with a caption of what to notice,
   annotated figures) → a `qa*` checkpoint (2–4 quick questions) every two parts.
   Perception first: Part 0 starts from what eyes/ears/people experience before any formula.
4. **Closing part**: where it ships (industry/jobs), budget/limits, ethics, `s-group-exercise`,
   take-home + closing slide, `quiz-final` (10 questions with explanations; maths in LaTeX), `refs` (references,
   two columns, with links).
5. Every slide: KEY IDEA, sources panel entries, formula pop-up data (§7). Keep 3–6 slides of practice across the deck
   (numbered `PRACTICE k / K`).

Build it the L13 way: a base HTML in `_src/base/`, a build script with FIXES/EXTRA_CSS (`l13_build.py`), new slide
groups as modules that `inject()` sections + JS + refs + rail/partmap entries and renumber `data-screen-label`
(`l13_seeing.py` is the template), KEY IDEA lines in a keys module (`l13_keys.py`), formula data in `l13_fx.py`.

## 2b. Short deck (~20–25 slides), cut from the full deck
Built by a script (pattern `_src/tools/short13.py`) that reads the FULL deck output and keeps an ORDER list of slide
ids: hero, a new map slide, the perception slides, 1–2 concept slides + 1 practice per part, the summary. It
renumbers labels, rewrites "SLIDES a–b" on the map, rebuilds the rail, appends `· SHORT` to the top-bar name and
`(short)` to `<title>`. Fix layout in the FULL build (the short inherits it); short-only patches go in the short script.

## 2c. Slides the short deck has (detail)
1. `top` hero/cover: the FTU logo `assets/ftu-logo-full.png` (seal + FOREIGN TRADE UNIVERSITY) at top-left of the text column, eyebrow `LECTURE NN · …`, Georgia title, subtitle, hero
   question, KEY IDEA under it.
2. Map slide (`mapNN`): 4 cards "SLIDES a–b · PART NAME" linking to the parts.
3. Parts, each = concept slide(s) with an interactive figure, then a `practice-*` slide.
4. `summaryNN`: one page — 4 cards (one per part) listing ideas with slide numbers in brackets, bold = hand
   calculations; plus an "AND ALWAYS" card (bias/brittleness or the field's caveat).
5. Sources panel per slide (SOURCES n in the top bar) and a references slide in the full deck.
- Top bar: logo mark (the round FTU seal, `assets/ftu-seal.png`) + `LNN · TITLE IN CAPS` (short adds `· SHORT`), prev/next, TOP, PET, SOURCES n, CONTENTS, GRID,
  `SECTION n / N`. Left rail: part numbers (0, 1, 2 … ★). `<title>` = file name without `.html`.
- Perception first: start a topic from what people see/feel (interactive infographic), words last.

## 3. Anatomy of one slide (copy exactly)
```html
<section id="pixels" data-screen-label="08 Pixels, channels, tensors"
  style="box-sizing:border-box;padding:72px 60px 40px;background:#FDF8F5;font-family:system-ui,-apple-system,'Segoe UI',sans-serif;border-bottom:1px solid #ECDFD6;">
 <div style="max-width:1240px;margin:0 auto;width:100%;">
  <div class="lx-eb">THE DIGITAL IMAGE · HOVER ANY PIXEL</div>        <!-- eyebrow: topic · what to do -->
  <h2 class="lx-h2">An image is a tensor of numbers.</h2>             <!-- claim, not a topic name -->
  <div class="k12"><span class="k12-l">KEY IDEA</span>One plain sentence with \(maths\).</div>
  <p class="lx-lede">One or two sentences of context.</p>
  <div data-viz="pixels" style="min-height:120px;"></div>            <!-- interactive, registered in JS -->
  <div class="lx-dark r12-w" style="display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:20px;margin-top:14px;">
   <div><div class="lx-k">CARD TITLE</div><div>$$display formula$$</div><p class="lx-sym lb-sym">what it means.</p></div>
   … (2–3 formula cards)
  </div>
 </div>
</section>
```
- Background `#FDF8F5` for normal slides, `#F9EBF0` for practice slides (eyebrow class `lx-eb pk`).
- `data-screen-label` = two-digit number + title; renumber after inserting/removing slides.
- Optional `<button type="button" class="r13-pt" data-pt="…">&lt;/&gt; PYTORCH</button>` in the eyebrow when code exists.

## 4. Practice slide (pen and paper, then check)
Eyebrow `PRACTICE k / K · PEN AND PAPER · THEN CHECK`; h2 `Practice · <task>`; KEY IDEA; then
`<p class="a9-scn"><b>SCENARIO ·</b> a real situation…</p>`, `<div class="a9-tasks"><div class="h">YOUR TASKS</div><ol><li>…</li></ol></div>`,
`<div data-viz="practice" data-p="<name>">` (left: given data/figure; right: YOUR ANSWER inputs + RESET, HINT,
SOLUTION, CHECK ✓ and the line "Work it out on paper first. HINT nudges you; SOLUTION shows every step."), then the
formula-card row. Numbers must be small enough to do by hand; SOLUTION shows every step.

## 5. Interactives
- Register with the deck's viz registry (`V.def(name, fn)` on `window.L13V`; helpers el, sv, svgRoot, tex, slider,
  tabs, btn, canvas, draw, clamp, rng, svgPt). One IIFE per part; see `_src/tools/l13_seeing.py` (`VIZ_JS`, `inject`).
- Every figure has a caption saying what it shows and what to do ("Drag…", "Hover…", "Keep looking at +…").
- Labels must not collide at any state: test slider extremes, every tab, first/last step of animations.
- Live numbers in a dark readout use KaTeX via `data-r12tex` so the pop-up works on them too.

## 5b. Gamification (the course pet, scores, the quiz berry)
Light game mechanics run through every deck. They reward doing the lecture's own work; none of them is decoration.
- **The course pet** is one character for the whole course: each lecture gives it ONE upgrade, and that upgrade is
  the lecture's main method (L13: "it sees" — it finds berries by template matching). Two slides in the opening:
  - `pet` (background `#F9EBF0`, eyebrow `YOUR COURSE PET · LNN UPGRADE: <WHAT IT CAN DO NOW>`, h2 such as
    "Your pet opens its eyes."): a small playable game, `<div data-viz="petNN">`, with a stated challenge of three
    numbers (L13: eat 3 berries, skip the bright stones, keep 3 hearts) and a chip link `HOW IT … ↓` to `pet-how`.
  - `pet-how` (eyebrow `YOUR COURSE PET · UNDER THE HOOD`): three cards, `1 · THE DATA` (the exact world: sizes,
    values, noise, fixed random seed), `2 · THE MODEL` (the formula and the decision rule the pet really runs),
    `3 · CHALLENGE & SCORE` (what counts, with the score formula). Each card has an `ⓘ MORE`.
- **The game is the method.** The pet decides with the formula taught in the lecture, computed live on the data
  shown; distractors are the cases the naive rule gets wrong (L13: stones brighter than berries defeat a brightness
  threshold, so only shape matching wins). An AUTO button runs the method for the student and shows its steps.
- **Score is a written formula**, small enough to check by hand, e.g.
  \(\text{happiness}=25\%+20\%\cdot b+5\%\cdot h\) (\(b\) berries eaten, \(h\) hearts left); a mistake costs a heart.
  The world is deterministic (fixed seed) so every student gets the same game. Game formulas get pop-ups (§7) too.
- **Quiz berry:** `quiz-final` has 10 questions, a 10-minute timer, one question at a time and a running score
  (`★ n / 10`). A score of 9 or better opens a reward card ("9 or better — a quiz berry!") with a feed button; a
  `Quiz berry ready` chip appears, feeding sets happiness to 100 % and the `pet` slide then shows a badge line.
- **Running scores elsewhere:** each `qa*` checkpoint keeps its own `★` score with verdict + explanation per
  question and a RESET; practice slides give CHECK ✓ feedback per answer. The top bar has a `PET` button that
  jumps to the pet slide from anywhere.
- Rules: no leaderboards, no countdown pressure outside the final quiz, no reward for speed or for clicking; nothing
  is locked behind the game (every slide stays reachable). The short deck keeps `pet` only if it has room.

## 6. Text and maths rules
- All maths in LaTeX (`\( … \)` inline, `$$ … $$` display) — never plain "x = 3", "H×W", "k≈0.04" in prose/captions.
- KEY IDEA on EVERY section: one short sentence stating the slide's point.
- Short multi-line blocks in narrow boxes: left-align (justify makes big gaps).
- Min rendered text ≈ 14px; no text smaller than 10px anywhere (SVG included).

## 7. Explaining every formula in detail (mandatory)
Every formula a student can see — in cards, ledes, captions, practice tasks, quiz explanations, and the live
formulas a slider/button produces — must be explained at three levels. A formula with no explanation is a bug.

### 7.1 On the slide (always visible)
- Each formula card = `lx-k` title (what it is, in caps) + the display formula + one `lx-sym lb-sym` line that says
  in plain words what it computes and names its symbols ("\(H\) rows, \(W\) columns, 3 channels").
- Introduce a formula only after the slide has shown the idea it formalises (figure first, formula second).
- In practice slides SOLUTION shows every substitution step with the numbers, e.g.
  \(I_x = (-1)(20)+0+(1)(60)+\dots = 130\), then the rounded answer and what it means ("below 0.5, so not a hit").
- Optional `ⓘ MORE` (`.lb-more` → `.lb-pop`) for derivations, intuition, edge cases; its formulas get pop-ups too.

### 7.2 Click pop-up (every KaTeX formula is clickable)
The pop-up shows: (1) WHAT — one slide-specific sentence about this exact formula; (2) SYMBOLS — a row for every
symbol and operator in it (letters, Greek, subscripts, \(\sum\), \(\lVert\cdot\rVert\), \(\arg\max\), \(\approx\),
units…), each with a plain meaning; (3) common rows de-duplicated; empty headings hidden.

Data file per deck (L13: `_src/tools/l13fx/base.py` + `p1.py…`, merged in `l13_fx.py`, exported as `window.__FX13`):
```python
from l13fx.base import S, L, COMMON   # L("x") = regex for the bare letter x
FX = {"practice-sobel": {
  "def": "Sobel gradient at one pixel.",                       # fallback WHAT
  "what": [                                                     # first regex (on raw TeX) that matches wins
    (r"^\\nabla I\s*=", "The gradient: two small convolutions give the change left-right and up-down."),
    (r"\\lVert\\nabla", "Edge strength: the length of the gradient vector, rounded to one decimal."),
    (r"atan2", "Edge direction: the angle of the gradient; the edge runs perpendicular to it.")],
  "sym": [
    S("Ix", "I_x", r"I_x|I_\{x\}", "change of brightness from left to right at the pixel", ["I", "x"]),
    S("Sx", "S_x", r"S_x", "Sobel kernel for the x direction: [-1 0 1] times smoothing [1 2 1]", ["S", "x"]),
    S("odot", "\\odot", r"\\odot", "multiply cell by cell, then (with \\(\\sum\\)) add everything up", ["odot"]),
    S("T", "T", L("T"), "threshold: above it the pixel counts as an edge", ["T"])]}}
```
- `S(id, k, r, m, c, f=None)`: `k` TeX shown in the row; `r` JS-compatible regex (no look-behind) on the cleaned TeX
  that decides when the row appears; `m` meaning (may contain `\( \)` maths, B1–B2 English, include units and
  typical values); `c` the TeX tokens this row "covers" (checker uses it); `f` optional regex the raw TeX must match.
- Shared operators/notation go in `COMMON` once (=, \(\times\), \(\sum\), \(\in\), norms, hats, bars, arrows…);
  slide rows override common rows with the same meaning.
- Live formulas: write them with `data-r12tex="…"` so the pop-up reads the TeX; add a WHAT regex for every state
  (e.g. one per tab/step: "No object centre in this cell, so …" / "This cell owns the object: …").
- Letters written side by side (\(HWk^2\), \(HW/P^2\), \(NK\)) are NOT matched by `L("H")` (it needs a non-letter on
  both sides): add the product to the regex, e.g. `r"HW|" + L("[HW]")`, `r"Wk|" + L("k")`. Open such pop-ups by hand.
- Words inside `\text{}` (MACs, COCO, MP…) are removed before row regexes run: match them with `r=r"[\s\S]", f=r"MACs"`.
- One row per symbol: de-duplicate rows by their shown TeX; a common row must not give a wrong meaning
  (e.g. \(x^\ast\) = best value, not convolution).
- Audit with `_src/tools/audit/symaudit.js <deck>`: it clicks every formula (also after poking controls) and lists
  symbols no pop-up row explains. Target 0 (UI words like "press STEP" may stay).
- Meanings explain, not rename: bad "η: eta"; good "η: quantum efficiency — share of photons that free an electron".

### 7.3 Check
Run the deck's checker (`check_fx13b.py` pattern) after a dynamic probe that clicks every control and collects every
formula shown (`dyn.js` pattern): target 0 formulas without a WHAT, 0 uncovered tokens, 0 pop-ups that fail to
open. Open a few pop-ups by hand on the screenshots to read them.

## 7b. Covering a syllabus or draft outline
When the owner sends a draft (e.g. Google Slides screenshots) and asks "does the deck cover all of this?":
grep the decoded template text of every section for each draft term (people, methods, examples), list what is
present / thin / missing, then add the missing ones as new slides (same `section()` helper, cards + formula card +
a real photo) inserted after the related slide, with contents/nav entries. The short deck may grow: copy whole
finished sections from the full deck (with their manifest images) only if they need no JS the short deck lacks.

## 7c. Real photos (Wikimedia Commons) instead of self-drawn pictures
The owner wants real images wherever one honestly fits, and as few self-made illustrations as possible.
- **What gets a photo:** any slide about something that exists outside the slide — the person who introduced the
  method, the original machine or document, a real dataset sample, a real application/product/robot, the physical
  thing a method is named after (annealed steel, a dartboard for bias–variance, a maze for DFS). Skip agenda, part
  dividers, practice, code labs, quiz, Q&A, refs, pet/arc and pure-formula slides: a decorative stock photo is worse
  than nothing. KEEP every interactive; photos are added below the slide content (replace only purely decorative
  drawn icons). No photo more than twice per deck.
- **Licences:** only PD, CC0, CC BY, CC BY-SA, GFDL. Every figure has a credit line `Image: <author>, <licence> ·
  Wikimedia Commons` (override messy author fields with an `ART` dict).
- **Look at every image** before use (contact sheet). Checked failure modes: a file named after a person showing a
  namesake (James F. Allen, Nils Nilsson, John Holland), a photo that does not show what the caption says
  (ChatGPT on a laptop captioned "phone keyboard"), a caption describing another moment than the photo (Go board of
  game 4 captioned as move 37 of game 2). Captions: English, 1–2 plain sentences, true facts only.
- **Tools** (all in `_src/tools/audit/`, network commands need the sandbox off):
  - `cs2.py "term" …` search Commons; `dl.py <build dir> "key=Exact File title.jpg" …` → `img/` originals +
    `credits.json`, `imgc/key.jpg` ≤1100 px.
  - Commons throttles (HTTP 429, "too busy" full-text search): one network command at a time, wait 30 s after a 429,
    prefer exact or prefix file titles; at most ~3 agents searching in parallel.
- **Where photos are declared** (re-runnable, asserted):
  - `_src/tools/photos_patch.py`: `Deck(tag)` with `fig(key, caption, h, fit, bg, pos)`, `strip(figs, maxw, center)`,
    `patch(fname, deck, strips, inplace)`; decks without their own builder (L9, L10, L12) are rebuilt by
    `python3 _src/tools/photos_patch.py L9`, starting from `_src/base/photos/`; decks with a builder call
    `photos_patch.SYNCED["Lk"](inplace=True)` at the end of their build (after `flowscroll`).
  - `_src/tools/photos_extra/<Lk>.py`: per-deck extra photos (`TAG`, `ART`, `strips(D)` → `{section id: html}`);
    short decks pick up the ids they contain automatically.
  - The patch also injects left-aligned captions and silences the bundle's dark error banner for the harmless
    "ResizeObserver loop" notice.
- **Delegating a whole deck** to an agent: brief = `_src/PHOTO_BRIEF.md` + deck name, TAG, build command, slides
  already covered, and concrete ideas per slide (people, machines, applications). Then verify yourself with
  `python3 _src/tools/audit/usedsheet.py <outdir> L2 L3 …` (contact sheet of every used photo with its caption).

## 8. Verify before saying done
Tools: puppeteer-core with `NODE_PATH=<dir>/node_modules` (any folder where `npm i puppeteer-core` was run, e.g. `~/.cache/slide-ai-tools`), Chrome at
`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` (run outside the sandbox if launch fails).
- 0 JS errors, 0 `.katex-error`, KEY IDEA count = section count, correct `<title>` and top-bar name.
- Layout audit (overlaps, text outside its box, SVG labels cut/colliding) at 1440×900 AND at the owner's real
  Safari window (page area ≈1470 px wide, short in height because of the tab and address bars; check with `osascript … do JavaScript` on the open tab when in doubt).
- Poke every control (tabs, buttons, sliders to both ends, STEP/PLAY) and look at screenshots — your eyes decide,
  audits only give leads.
- Formula pop-up checker = 0 problems.
- Screenshots: `NODE_PATH=… node _src/tools/audit/shots.js "<abs deck>" <outdir> id1 id2 …` (env `VW`, `VH`,
  `WAIT` ms; use `WAIT=12000`+ for 20 MB decks like L13), then `python3 _src/tools/audit/sheet.py <outdir> 8` for
  contact sheets. Photo audit per deck: `node _src/tools/audit/photocheck.js "<abs deck>"` → page errors, broken
  images, slides with photos, photos used >2×, justified captions, horizontal overflow: all must be empty.
- Reload the owner's Safari tabs after a rebuild (sandbox off):
  `osascript -e 'tell application "Safari" to repeat with t in tabs of front window` / `if URL of t contains "SlideAI" then set URL of t to (URL of t)` / `end repeat'`.
- Report to the owner in Vietnamese: what changed per slide, the check numbers, what was left and why.
