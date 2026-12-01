# DESIGN.md — 2million.htb walkthrough

## Visual thesis
The deck is one terminal session climbing a privilege ladder. Every content slide
carries a persistent **uid rail** on the left showing where the foothold sits right
now (anon → session → www-data → admin → root); the current rung glows, past rungs
are solid, future rungs are dim. The slide body is the terminal viewport for that
rung. The subject (an HTB box owned entirely from a shell) literally lives in a
terminal, so the terminal is the frame, not decoration.

## Palette (phosphor terminal)
Derived from a dark xterm with a green phosphor prompt; amber flags the exploited
weakness, red marks a dead end / ruled-out alternative.

| token | value | role |
|---|---|---|
| `--bg` | `#0a0e0d` | near-black terminal ground |
| `--bg-2` | `#121917` | panel / card |
| `--grid` | `#1b2522` | hairlines, rail track |
| `--fg` | `#c8d3cc` | body text |
| `--dim` | `#5e6f67` | chrome, captions, future rungs |
| `--green` | `#4ade80` | prompt, primary accent, current rung |
| `--green-deep` | `#1f8f4d` | solid past rungs |
| `--amber` | `#f0b429` | the weakness being exploited |
| `--red` | `#e5484d` | ruled-out / dead end |
| `--cyan` | `#56c7d6` | status codes, metadata |

Rule: green = where we stand, amber = the hole we climb through, red = what we tested
and discarded. No other accent. No gradients (a terminal has none).

## Type — mono only
JetBrains Mono (latin-ext bundled → Polish ł ą ę ś ć ż ź ó ń).
- Display / step number: weight 800, 72–104px.
- Headings: 800, 40–52px.
- Body: 400, 30–32px (speaker-led, ≤3 items/slide).
- Code: 400, 24–26px, real curl/nc/su lines from DEMO.md, never shrunk below 22.
- Labels/rail: 400, 20–22px, uppercase for chrome only.
Mono everywhere is authentic to a shell; hierarchy comes from size/weight/color, not
from mixing a second face.

## Composition types (vary per purpose)
1. **boot** — title: fake login banner + box IP + prompt blinking.
2. **recon** — nmap-style port/fact table, scan command at top.
3. **map** — the full 5-hop chain as a horizontal pipeline + the uid ladder legend (hero).
4. **step** — per-hop: left uid rail, "why this step" reasoning block (amber=hole,
   red=ruled out), then the real command block, then the result line.
5. **ledger** — summary table: step | how we knew | weakness | effort + the two flags.

## Motion (restrained, topical)
- Prompt cursor blink on title only (CSS).
- Per step slide: rail rung lights on enter, command types-in is too much — instead
  the result line arrives (fade+translate) after the command, one beat. One sequence
  per slide, from hidden, skipped in print. Read references/motion.md before coding.

## Chrome
Top-right: `2million.htb` + `SlideCurrentNo/SlidesTotal` in dim mono. No section·n/N
editorial kicker (that's a default signature; this deck's locator is the uid rail).

## Default-signature audit
- dark ground + one accent: JUSTIFIED — it is a literal terminal, the tool the whole
  attack runs in; accent green is the phosphor prompt color, not a styling choice.
- mono: JUSTIFIED — shell output is monospace; not a reflex "developer" look, it is the
  medium. No editorial serif, no uppercase letter-spaced kicker, no radial glow, no
  left-half stack / empty right (rail owns the left, body owns the rest).
Swap test: apply this to a cooking talk → the uid rail and status-code palette are
meaningless. Topic-bound. OK.
