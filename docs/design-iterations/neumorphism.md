# Neumorphism

## Goals

Create a soft, tactile interface that feels physically embossed into a monochromatic surface. Every element appears to push out of or sink into the same material, as if the UI were carved from a single slab of frosted clay.

## Design Principles Applied

- **Single background color everywhere**: `#e4e8f0` used for the page, all cards, inputs, buttons, and nav — no contrasting surfaces.
- **Dual shadow system**: dark shadow (`SH_D #b4bac6`) at bottom-right + light shadow (`SH_L #ffffff`) at top-left, simulating a single top-left light source.
- **Raised (outset)**: cards, buttons, streak badge — `6px 6px 14px SH_D, -6px -6px 14px SH_L`
- **Recessed (inset)**: inputs, select dropdowns, body map container, active tab background, tab bar container, active nav icon pill, progress bar troughs — `inset 4px 4px 10px SH_D, inset -4px -4px 10px SH_L`
- **Muted pastel scoreColor palette**: avoids saturated hues that would clash with the monochromatic base; uses `#d47070`, `#d4984a`, `#b8b044`, `#5ca870`, `#9070cc` instead of vivid primaries.
- **Large border-radius throughout**: 18–24px cards, 12–16px inputs and buttons, creates organic softness.
- **CSS :active inset**: global `button:active` override in `<style>` tag applies `inset 3px 3px 8px / -3px -3px 8px` shadow on press for tactile click feedback.

## Changes Made

- Background: `#ffffff` → `#e4e8f0` globally (html, body, root, all components)
- Accent: `#CC0000` → `#6c8dd4` (muted periwinkle blue — vivid red broke the monochrome illusion)
- scoreColor: grayscale → muted pastels keyed to the base hue
- All borders removed; replaced entirely with box-shadow depth cues
- Cards: flat white → raised NEU_OUT with 20–22px border-radius
- Inputs / selects: underline-only → recessed NEU_IN with 12px radius, no border
- Buttons: black-fill / white-text → raised NEU_OUT_SM with accent text color
- Tab bar: border-bottom indicator → full recessed container (NEU_IN) with raised active tab (NEU_OUT_SM)
- Nav bar: flat with `border-top` → floating shadow `0 -6px 18px SH_D`, active icon wrapped in recessed pill (NEU_IN_SM)
- Week strip cells: flat → raised normally, inset when worked/rest
- Body map: plain container → recessed display (NEU_IN, border-radius 24)
- Modal: no backdrop → `backdropFilter: blur(6px)` with drag handle bar
- Streak rings: black/gray → accent blue / muted teal (#5ca8a8) / muted violet (#9878cc)
- Stat cards and info cards: raised with NEU_OUT_LG equivalent
- Progress bars: trough uses NEU_IN_SM; fill is solid color bar

## UX Improvements

- **Consistent affordance language**: raised = interactive/pressable, recessed = input/display — very legible once the user learns the pattern.
- **Button press feedback**: the CSS `:active` inset transition gives immediate tactile response that feels satisfying.
- **Tab selection clarity**: the raised active tab on a recessed container makes active state unambiguous even without color difference.
- **Modal backdrop blur**: provides strong focus cue for MuscleModal overlay.

## Accessibility Notes

- **Low contrast risk**: The monochromatic palette is the primary accessibility concern. The base `#e4e8f0` vs. `TEXT2 #6b7a99` runs approximately 3.4:1 — below WCAG AA (4.5:1) for small body text. Secondary labels like date strings and form labels fall short.
- **Primary text passes**: `TEXT #31394d` on `BG #e4e8f0` scores ~9.5:1 — excellent.
- **Accent on background**: `ACCENT #6c8dd4` on `BG #e4e8f0` is approximately 2.8:1 — fails for text, acceptable for large UI elements (icons, score numbers).
- **Tap targets**: buttons and nav items are generously sized (44px+ effective tap area).
- **Focus states**: no custom `:focus-visible` ring defined — keyboard accessibility is weak (same issue as minimalism-swiss).
- **Shadow-only depth cues**: users who cannot perceive subtle shadow differences (low-vision, display glare) lose most of the affordance language.

## Performance Impact

- **Multiple complex box-shadows everywhere**: each neumorphic element carries two shadow layers. On a mid-range device with 50+ elements on screen, this can cause paint-layer promotion and repaint cost. The transitions on body map fills (`transition: fill 0.3s`) and streak ring dash-offsets (`0.9s cubic-bezier`) are smooth in testing.
- **Backdrop-filter on modal**: `blur(6px)` triggers GPU compositing. Acceptable for modal since it's not persistent, but would be costly if used continuously.
- **No layout shifts**: all sizing is fixed; no loading fonts or async dimensions.
- **Score: 8/10** — heavier than minimalism-swiss due to double-shadow per element, but well within acceptable range.

## Mobile Experience

- The large border-radius and generous padding (16–22px) translate very well to small screens — nothing feels cramped.
- Recessed inputs are easy to identify as touch targets.
- The nav shadow creates a clear bottom-of-screen anchor.
- The week strip with inset active cells is readable at mobile scale.
- The body map in its recessed container feels intentional and premium.
- Minor issue: the streak rings panel compresses on very narrow screens (<360px) — the ring + legend row needs a media query or flex-wrap.

## Strengths

- **Aesthetic coherence**: the strongest execution of a single consistent design language in this exploration so far. Every element participates in the same shadow grammar.
- **Tactile satisfaction**: the button press animation and raised/recessed affordances feel physically satisfying in a way flat UI cannot replicate.
- **Warmth**: compared to minimalism-swiss, the rounded forms and soft shadows create an approachable, friendly character that fits a personal fitness app.
- **Input affordance**: recessed inputs are immediately obvious as interactive even without borders or labels.
- **Depth hierarchy**: the three levels (background → raised cards → recessed inputs) create clear visual hierarchy without color.

## Weaknesses

- **Accessibility failure on secondary text**: `TEXT2 #6b7a99` does not meet WCAG AA contrast on `#e4e8f0`.
- **Monochrome sameness**: without careful attention, pages can look undifferentiated. The progress page in particular (all raised cards) has less visual rhythm than the dashboard.
- **Shadow-dependent**: the design breaks entirely when shadows are suppressed (e.g., prefers-reduced-motion + some system accessibility modes, print view).
- **Score numbers conflict**: `ACCENT #6c8dd4` on `#e4e8f0` for score numbers is readable but fails formal contrast test.
- **No dark mode adaptation**: the dual-shadow technique requires precise knowledge of a fixed background color — dark mode is extremely difficult to implement correctly.
- **Scale fragility**: adding more elements means more shadows; at 100+ elements the page could slow on older hardware.

## Components Worth Reusing

- **Dual-shadow depth system** (NEU_OUT / NEU_IN constants): reusable as a layer of depth in any design that uses a non-white background. Could be blended with glassmorphism or claymorphism.
- **CSS `:active` inset override**: `button:active { box-shadow: inset 3px 3px 8px ...; }` is a one-line tactile press feedback with zero JS.
- **Recessed segment control tabs**: `NEU_IN` container + `NEU_OUT_SM` active tab is a cleaner tab pattern than border-bottom and worth reusing.
- **Active nav icon pill**: wrapping the active icon in a small recessed badge is compact and informative. Easy to adapt to any color scheme.
- **Body map recessed display**: treating the anatomical SVG as a screen/display (inset shadow) is a great spatial metaphor regardless of aesthetic.
- **Muted pastel scoreColor palette**: the softened tier colors (`#d47070` beginner through `#9070cc` elite) avoid visual loudness while remaining distinct — more reusable than the Swiss grayscale.
- **MuscleModal backdrop-filter**: `blur(6px)` with translucent overlay is universally applicable.

## Scores

| Dimension | Score |
|-----------|-------|
| Visual Consistency | 9/10 |
| Typography | 7/10 |
| Spacing | 8/10 |
| Color System | 6/10 |
| Accessibility | 5/10 |
| Responsiveness | 8/10 |
| Animation Quality | 8/10 |
| Usability | 8/10 |
| Performance | 8/10 |
| Faithfulness | 10/10 |
| **Overall** | **7.7/10** |

## Reviewer Notes

Neumorphism is the most technically faithful execution of the assigned aesthetic — every surface participates in the shadow grammar with no shortcuts. The `button:active` inset feedback and recessed input pattern are particularly well executed. The Achilles heel is accessibility: the WCAG contrast shortfalls on secondary text and accent color are real problems for a shipping product, though they are inherent to the neumorphism aesthetic rather than implementation errors. The design is warm and tactile in a way that fits a personal fitness tracker better than the Swiss style, but the monochromatic monotony on information-heavy views (Progress → Muscles tab with 15 identical rows) shows where the aesthetic has limits. The patterns most worth carrying forward are the dual-shadow depth language, the recessed-tab segment control, and the active-icon pill nav pattern.
