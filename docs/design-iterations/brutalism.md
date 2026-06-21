# Brutalism

## Goals

Reject decoration entirely. Raw typography, exposed structure, confrontational hierarchy. The interface should feel like a printed form or a terminal — functional utility with zero ornamental concession. Everything that isn't load-bearing is removed.

## Design Principles Applied

- **Cream base `#f5f0e8`**: warm off-white rather than pure white — easier on the eyes while still "raw," avoids clinical sterility.
- **3px black borders everywhere**: every container, input, button, and separator uses `3px solid #0a0a0a`. No shadow other than offset.
- **Offset box-shadow**: `5px 5px 0 #0a0a0a` (sm: 3px, lg: 7px) — flat geometric pop, not soft. The shadow creates depth through displacement rather than blur.
- **Space Mono everywhere for data/labels**: `font-family: 'Space Mono', monospace` for all numbers, labels, section titles, tags. Space Grotesk for muscle names and body copy.
- **ALL CAPS labels**: every label, tab, nav item, tag, and section header is uppercase with letter-spacing. Matches the raw-form aesthetic.
- **Mechanic button press**: `button:active { transform: translate(4px, 4px); box-shadow: none; }` — the button physically moves into its shadow, then the shadow disappears. Extremely satisfying tactile feedback.
- **Geometric score tags**: small `#0a0a0a` filled tags (`BEG`, `NOV`, `INT`, `ADV`, `ELI`) on the muscle table — like stamps on a form.
- **Muscle table instead of radar**: tabular format fits brutalism perfectly. Bar graph with bordered trough, score column, tier stamp.
- **Week strip symbols**: `■` for worked, `□` for rest, `·` for empty — no emoji or icons.
- **Logo**: `IF` monogram in inverted block instead of emoji — text-first.
- **Navigation**: flat white nav with `border-top: 3px solid #0a0a0a`, each item separated by `border-right: 2px solid`. Active item gets cream background.

## Changes Made

- Background: `#ffffff` → `#f5f0e8` (warm cream)
- All border-radius: removed completely (0 everywhere)
- All box-shadows: blur-based → offset-flat `5px 5px 0 #0a0a0a`
- All cards: rounded glass/neumorphic → sharp bordered boxes
- All inputs: glass/neumorphic → `3px solid #0a0a0a` with `border-radius: 0`
- All buttons: pill/rounded → sharp rectangles with offset shadow + press animation
- Typography: Inter/DM Sans → Space Grotesk (body) + Space Mono (data/labels)
- Streak rings: removed entirely → replaced with a flat performance table (3 rows)
- Radar chart: removed → replaced with MuscleTable (bordered rows + bar + tag)
- Logo: 🏋️ emoji → "IF" monogram in black square
- Nav: rounded nav pill → bordered flat strip with dividers
- Modal: rounded glass → sharp cream panel with top border bar
- Week strip: circles → squares with ■/□ symbols
- Calendar: glass → flat bordered grid
- Tab row: rounded segment control → flat bordered strip with `border-right` dividers

## UX Improvements

- **Button press animation**: the `translate(4px,4px)` + `box-shadow:none` press is the best interactive button feedback of any iteration so far — instant, physical, satisfying.
- **Tabular muscle data**: the muscle table is actually more information-dense than the radar. At a glance you can see score, bar, and tier for all 15 muscles without visual decoding.
- **Monospace numbers**: aligning numbers in `Space Mono` creates natural columns in the stats and history views.
- **Maximum readability**: `#0a0a0a` on `#f5f0e8` is approximately 18:1 contrast — the highest contrast of any iteration.

## Accessibility Notes

- **Excellent contrast everywhere**: black on cream `#0a0a0a / #f5f0e8` → ~18:1. White on black `#f5f0e8 / #0a0a0a` → ~18:1. No accessibility failures.
- **Score color on cream background**: the scoreColor palette (`#e63946`, `#f4772e`, `#f7b731`, `#2ecc71`, `#9b59b6`) on cream — yellow `#f7b731` is borderline (~2.5:1) but is only used for colored fill blocks, not text.
- **No backdrop-filter dependency**: entirely CSS-based, no backdrop-filter, works on all browsers.
- **Tap targets**: bold borders make tap zones very obvious, though button sizes are similar to prior iterations.
- **Focus states**: still missing custom `:focus-visible` — same omission as prior iterations.

## Performance Impact

- **Zero GPU compositing cost**: no backdrop-filter, no box-shadow blur, no SVG filters. Just flat fills and borders.
- **Cheapest CSS of any iteration**: offset `box-shadow: 5px 5px 0` without blur is essentially free — the browser renders it as a filled rectangle.
- **Score: 10/10** — the most performant design possible. No compositing layers, no filter effects.

## Mobile Experience

- The raw aesthetic works well at mobile scale — thick borders are easy to see and tap.
- The 3px borders on small elements (week strip cells) can feel slightly heavy at 375px width, but not broken.
- The muscle table is the best representation of this data on mobile — scrollable row list with clear columns.
- ALL CAPS monospace labels are slightly harder to read quickly on small screens vs. mixed-case sans-serif.
- The modal is readable; the cream background and stark borders feel intentional.
- Border-heavy week strip at 7 days with gap:6px works but gets tight at <360px.

## Strengths

- **Best accessibility**: highest contrast of all iterations, no reliance on visual effects.
- **Best performance**: zero compositing cost, plain CSS.
- **Best button feedback**: the press animation is the most satisfying interactive moment across all 4 iterations.
- **Typographic identity**: Space Mono creates a distinctive data-terminal feel that is instantly recognizable.
- **Honest hierarchy**: structure through spacing and borders, not shadows or opacity. The information hierarchy is unambiguous.
- **Muscle table innovation**: replacing the radar with a bordered table was the right call for brutalism — it's more readable and more on-brand.
- **Uniqueness**: easily the most distinctive visual design of the four — no other fitness app looks like this.

## Weaknesses

- **Warmth deficit**: the brutal aesthetic is cold and uninviting. For a personal fitness app that's meant to motivate, it can feel clinical or punishing.
- **ALL CAPS fatigue**: reading all-caps monospace labels for an entire session becomes tiring.
- **Yellow score color contrast**: `#f7b731` (Intermediate fill) on cream fails contrast for text use.
- **No visual celebration**: the design treats elite performance the same as beginner — no glow, no animation, no delight. Milestones feel flat.
- **Logo regression**: "IF" monogram is less recognizable than the 🏋️ emoji logo in glassmorphism.
- **Streak rings removed**: the performance table is less visually engaging than concentric rings. The numeric data is present but the emotional impact is lower.

## Components Worth Reusing

- **Button press animation** (`transform: translate(4px,4px); box-shadow: none` on `:active`): the best button feedback of any iteration. Reusable in any design with flat-offset shadows — including the synthesis.
- **Muscle table with tier stamp**: the tabular layout with colored bar + abbreviated tier tag is information-dense and reusable. Good alternative to the radar for smaller viewports.
- **Space Mono for numeric data**: using a monospace font specifically for numbers, stats, and 1RM values creates natural column alignment. Can be mixed into any design as a "data typeface."
- **3px border + offset shadow pattern**: the `3px solid #000 + 5px 5px 0 #000` card style is a strong design primitive, potentially usable as a card variant in a mixed-aesthetic synthesis.
- **Section header style**: `9px monospace uppercase letter-spaced` labels with a bottom border are clean section separators applicable anywhere.
- **Cream `#f5f0e8` background**: a soft warm off-white that avoids both clinical white and yellow tint — potentially better than pure `#ffffff` in the synthesis.

## Scores

| Dimension | Score |
|-----------|-------|
| Visual Consistency | 9/10 |
| Typography | 8/10 |
| Spacing | 7/10 |
| Color System | 6/10 |
| Accessibility | 10/10 |
| Responsiveness | 7/10 |
| Animation Quality | 8/10 |
| Usability | 8/10 |
| Performance | 10/10 |
| Faithfulness | 10/10 |
| **Overall** | **8.3/10** |

## Reviewer Notes

Brutalism scores the highest overall so far, largely due to perfect marks on accessibility, performance, and faithfulness. The aesthetic is executed without compromise — no rounded corners, no blur effects, no gradients — and it works. The button press animation is the most technically satisfying moment in any of the four designs. The main concern is emotional fit: a fitness tracker that feels like a government form may not motivate users the way glassmorphism's glowing aesthetics do. However, several specific elements (the press animation, Space Mono for data, the muscle table, the cream base) should absolutely influence the final synthesis. The new current leader by overall score, though glassmorphism likely wins on emotional resonance and delight.
