# slide-maker — a Claude Code skill for lecture slide decks

`slide-maker` teaches Claude Code to build a lecture deck as **one self-contained HTML file** in the SlideAI
"L13" house style:

- a **full deck** (~90–120 slides) built first, and a **short deck** (~20–25 slides) cut from it by script;
- hero cover, map, part dividers, continuous scrolling (no zoom-to-fit);
- perception-first **interactive** slides, **pen-and-paper practice** slides with HINT / SOLUTION / CHECK;
- a **KEY IDEA** on every slide, all maths in LaTeX, and a **click-to-explain pop-up for every formula**;
- **real, credited photos** from Wikimedia Commons instead of self-drawn pictures;
- reproducible builds (asserted string patches) and a verification checklist (layout, pop-ups, photos).

## Install

**As a plugin (Claude Code):**

```
/plugin marketplace add bngocdftu/slide-maker-skill
/plugin install slide-maker@slide-maker
```

**Or by hand** — copy the skill folder into your skills directory:

```bash
git clone https://github.com/bngocdftu/slide-maker-skill
cp -R slide-maker-skill/skills/slide-maker ~/.claude/skills/        # every project
# or: cp -R slide-maker-skill/skills/slide-maker <project>/.claude/skills/
```

Then ask Claude for a deck ("make a lecture deck on X like L13", "make the short version of this deck") or type
`/slide-maker`.

## What is in the box

`skills/slide-maker/SKILL.md` — the rules only: deck format, full and short deck structure, slide anatomy,
practice slides, interactives, text and maths rules, formula pop-ups, real photos, verification checklist.

The skill names build and audit scripts (`_src/tools/…`) and reference decks from the original course project.
They are not part of this repository; Claude writes equivalents for your project by following the rules.

## Requirements

Python 3, Node.js with `puppeteer-core`, and Google Chrome for the checks described in the skill.

## Notes

- The skill talks to its original owner in Vietnamese and writes slides in English (B1–B2); change the first
  paragraph of `SKILL.md` if you want another language.
- Photos: only PD / CC0 / CC BY / CC BY-SA / GFDL images, each with a credit line.
