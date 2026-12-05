# koshari-hallmark-trial

A single static page, a recipe for koshari, built with the [Hallmark](https://github.com/Nutlope/hallmark) design skill (v2.0.0) to record what the skill enforces in practice. Front end only: `index.html`, `style.css`, `tokens.css`, `base.css`. No build step, no deployment, no CI.

## Spec

- Subject: koshari, the Egyptian dish of rice, lentils, macaroni, chickpeas, tomato sauce and fried onions.
- Job: the visitor cooks it. Hallmark's draw has no cooking job, so `try` was the nearest.
- Sections: hero with the six layers as a ruled list, a batch switcher (four or eight bowls) that rescales the amounts, the order of the pots as a timeline, two sauces, a closing line.
- No photographs: the skill's photo library has no koshari frame, and it bars unrelated stand-ins. A real photo of the dish is the one missing asset.
- Run locally: open `index.html`. Fonts load from Google Fonts.

## Process

1. `theme.mjs deal` offered three themes: Solstice, Almanac, Loom. Solstice was chosen for its food and almanac keywords.
2. `theme.mjs draw` dealt the shape (Feature Stack), hero (Ledge), nav (slab), footer (mast), and listed compositions to avoid.
3. `theme.mjs scaffold solstice` wrote `tokens.css` and `base.css`. Everything else was written by hand.
4. `sloplint.mjs index.html --genre editorial --render` ran four times. It renders at eight widths in headless Chrome and writes screenshots.

## What the lint flagged

| Round | Result | Findings |
| --- | --- | --- |
| 1 | 2 FAIL, 1 REFLEX, 3 WARN | Gate 48: a hover colour written as a literal outside the token block. Gate 58: 121 words in one screen. Gate 77: three thin sections with no mass. Warnings: a 22ch measure, a 15-word hero sentence, a straight apostrophe in prose. |
| 2 | 1 FAIL, 1 REFLEX | Gate 58: still 105 words on one screen. Gate 77: sauces and closing section thin. |
| 3 | 0 FAIL, 1 REFLEX | Gate 77: sauces section thin. |
| 4 | 0 FAIL, 0 REFLEX, 1 WARN | Gate 58: 90 words in one 900px window, against a budget of about 80. Left as is. |

## What the skill changed in the build

- The hover colour became a token (`--color-accent-hover`).
- Method steps were cut from sentences to fragments of about eight words to get under the word budget.
- The hero sentence was cut to 11 words and the apostrophe removed.
- The ingredients section was rebuilt from a two-column split into a full-width head and a wide table, because the lint measured the narrow body as thin.
- The two sauces became one ruled well with two columns, then enlarged with bigger heads. The closing line was set at display size to count as a statement.
- Before any lint ran, the skill's rules shaped the design: no eyebrows or tracked caps, no photo stand-ins, no middle-dot strings, one filled button style, one band, square surfaces with hard shadows, a stamp comment at the top of `style.css`.

## What was not run

The skill's fresh-context reviewer subagent was not run; this build used the lint and a manual read of the screenshots only. Screenshots: `screenshot-desktop-full.jpg`, `screenshot-desktop-fold.jpg`, `screenshot-mobile.jpg`.
