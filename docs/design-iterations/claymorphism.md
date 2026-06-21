# Claymorphism

## Goals

Create an interface that feels hand-crafted, soft, and joyful — like UI elements are molded from colorful clay that sits on top of the screen surface. Everything should feel bouncy, inflated, and welcoming. This aesthetic should make working out feel fun rather than clinical.

## Design Principles Applied

- **Pastel gradient background**: `#d8e8ff → #e8d8ff → #d8f0f8 → #e8f8d8` — soft, dreamy, multi-hue gradient. Changes subtly as you look at different sections.
- **Inflate shadow system**: The defining technique. `0 8px 0 {color}30` — a hard, flat vertical shadow simulating an element lifting off the page. Combined with `0 12px 24px {color}15` for ambient glow. Codified as `C.inflate(col)` / `C.inflate_sm(col)`.
- **Gradient fills on interactive elements**: Primary buttons use `linear-gradient(135deg, #7c5cfc, #a855f7)`. Week cells worked = violet gradient, rest = mint gradient. The gradients create the sense of painted clay.
- **Thick inflate bars**: Progress bars have `inset 0 3px 6px {ACCENT}15` shadow for depth, muscle score dots have `0 2px 0 {color}50`.
- **Nunito 900 weight**: Extra-heavy rounded sans-serif matches the inflated, puffy character of clay. Numbers at weight 900 feel substantial.
- **Organic border-radius variation**: Card border-radius uses `"32px 28px 36px 24px"` (blob pattern) for key containers, adding subtle organic variation vs. perfect circles.
- **Candy score palette**: `#ff6b9d` (pink) / `#ff9a3c` (orange) / `#ffd23f` (yellow) / `#06d6a0` (mint) / `#9b5de5` (purple) — vivid, saturated, toylike.
- **Active nav icon**: Wrapped in a frosted glass pill (`rgba(124,92,252,0.13)` + box-shadow inflate) rather than flat background.
- **Tab bar**: Inset shadow container + raised white active tab with inflate shadow.
- **Body map**: Fills use the candy palette + `drop-shadow(0 2px 4px {color}80)` on scored paths.

## Changes Made

- Background: `#ffffff` → pastel multi-hue gradient (fixed)
- Theme color: `#1a1060` (deep indigo)
- Font: Inter → Nunito (weight 900 everywhere heavy)
- All box-shadows: flat offset / blur → inflate system (`0 8px 0 color30 + 0 12px 24px color15`)
- Buttons: gradient fills + inflate shadow; press = `translateY(3px) scale(0.98)` (CSS `:active`)
- Cards: white with `border: 2.5px solid accent30` + inflate shadow
- Inputs: `#f4f0ff` (light purple) background + subtle accent border
- Week strip: gradient fills for worked/rest; plain card + inflate for default
- Body map: candy palette colors + drop-shadow on scored paths
- Streak rings: three-ring (violet/mint/yellow) with pastel track colors + springy `cubic-bezier(.34,1.4,.4,1)` animation
- Nav: frosted white `rgba(255,255,255,0.9)` + backdrop-filter, active icon in pill
- Modal: white with `border: 2.5px solid accent20`, no border-radius on bottom, blob radius at top
- Calendar: gradient-filled worked/rest day cells with inflate shadows
- Progress bar: progress fills match score color; trough is `#f0edff` with inset shadow

## UX Improvements

- **Warmth and joy**: the pastel gradient + candy colors create an immediately positive, welcoming feel. This is the most emotionally warm design so far.
- **Button press animation**: `translateY(3px) scale(0.98)` on `:active` gives physical bounce feedback (different from brutalism's lateral press — this one feels springy).
- **Streak ring spring animation**: the `cubic-bezier(.34,1.4,.4,1)` gives an overshoot effect that makes the rings feel alive when data loads.
- **Gradient week cells**: worked days instantly pop as violet; rest days pop as mint. The visual distinction is immediate and positive.
- **Drop-shadow on muscle paths**: same technique as glassmorphism but the glow has more color pop against the light pastel background.

## Accessibility Notes

- **Good primary text contrast**: `#1a1060` on `#ffffff` cards → ~16:1, excellent.
- **INK2 `#5040a0` on `#ffffff`**: ~6.5:1 — passes AA.
- **Score colors on white**: pink `#ff6b9d` ~3.8:1 (fails for small text), orange `#ff9a3c` ~2.8:1 (fails), yellow `#ffd23f` ~1.5:1 (fails entirely). The score colors are used primarily on white card backgrounds for score numbers — several fail WCAG AA for normal text. Used as filled blobs (legend dots, muscle blobs) the failure is less critical, but score numbers in the modal (pink `#ff6b9d` at 72px) are technically non-compliant.
- **Gradient button text**: white on `#7c5cfc → #a855f7` gradient → ~5.8:1 on the lighter end. Passes.
- **No focus styles**: same omission as all prior iterations.
- **Large tap targets**: generous, same as prior.

## Performance Impact

- **backdrop-filter on header and nav**: same concern as glassmorphism. Two persistent elements with blur.
- **Fixed gradient background**: cheap (one paint) but requires `background-attachment: fixed` which on iOS creates compositing issues on some older devices.
- **Inflate shadows**: `0 8px 0 color30 + 0 12px 24px color15` per card — the ambient glow layer (blur:24px) adds compositing cost per element. On pages with many cards visible, this adds up.
- **Score: 7/10** — more complex than brutalism (backdrop-filter + shadow blur), less than glassmorphism.

## Mobile Experience

- The pastel gradient background renders beautifully on modern mobile displays — especially OLED.
- Card inflate shadows make cards feel lifted above the background — strong spatial depth on mobile.
- The rounded Nunito font at 900 weight is highly legible at small sizes.
- Gradient week strip cells are easily distinguished at small sizes.
- Nav frosted pill is compact and doesn't obscure content.
- The body map with candy colors on light backgrounds is the best legibility of any light-mode iteration.
- Minor: the `background-attachment: fixed` gradient may not scroll correctly on some older iOS WebViews — it can appear to slide vs. the content.

## Strengths

- **Most emotionally appealing**: the warmest, most joyful, most motivating design. A fitness app should make you want to open it.
- **Best inflate shadow system**: the `0 Npx 0 colorXX` shadow is a beautiful, underused technique. Better than both glassmorphism's blur and neumorphism's dual-shadow for light-background cards.
- **Streak ring spring animation**: the `cubic-bezier(.34,1.4,.4,1)` overshoot on ring animation is delightful and feels premium.
- **Body map on light background**: candy colors pop against the white card + pastel background in a way that's clearer than any dark-background iteration.
- **Typography character**: Nunito 900 is immediately distinctive and matches the aesthetic perfectly.
- **Gradient week cells**: the best week strip visual design across all iterations.

## Weaknesses

- **Score color accessibility**: orange, pink, and especially yellow score colors fail WCAG contrast on white backgrounds for text use.
- **backdrop-filter cost**: two persistent blurred elements (header + nav) — same concern as glassmorphism.
- **Yellow score (#ffd23f)**: essentially invisible as text on white — only usable as a filled shape.
- **background-attachment:fixed iOS caveat**: may cause background positioning bugs in older mobile WebViews.
- **Potential sensory overload**: the combination of gradient background + candy colors + inflate shadows + heavy typography could overwhelm users who prefer calm interfaces.
- **Radar dots color**: the yellow radar dots (`#ffd23f`) are nearly invisible on the white radar background at small size.

## Components Worth Reusing

- **Inflate shadow system** (`C.inflate(col)` = `0 8px 0 color30, 0 12px 24px color15`): the most reusable CSS technique from claymorphism. Works on any light background. Creates strong spatial hierarchy without blur. Simpler and cheaper than glassmorphism's backdrop-filter approach.
- **Streak ring spring animation** (`cubic-bezier(.34,1.4,.4,1)` overshoot): directly reusable in any ring animation. 3 characters of CSS, significant emotional impact.
- **Gradient week strip cells**: gradient fills on worked/rest day cells with inflate shadow — more expressive than solid colors, reusable in any light-mode design.
- **Button press** (`translateY(3px) scale(0.98)` on `:active`): bouncy, tactile, different from brutalism's translate-only press. Both are worth comparing for the synthesis.
- **Candy scoreColor palette** (`#ff6b9d` / `#ff9a3c` / `#ffd23f` / `#06d6a0` / `#9b5de5`): the most vibrant and emotionally resonant score palette for light backgrounds. Could be used with improved contrast-safe pairing.
- **Nunito 900 for stats**: the ultra-heavy rounded number is a design identity element worth considering for stat cards in synthesis.
- **Tab bar with inset shadow container**: `inset 0 4px 8px accent15` on the tab container + raised active tab is a cleaner inset-container pattern than neumorphism's while being warmer than brutalism's flat divider.
- **Nav icon in frosted pill**: the `background: gradient-tint + inflate shadow` active nav pattern blends glassmorphism and claymorphism approaches — potentially the best nav pattern so far.

## Scores

| Dimension | Score |
|-----------|-------|
| Visual Consistency | 9/10 |
| Typography | 9/10 |
| Spacing | 8/10 |
| Color System | 7/10 |
| Accessibility | 6/10 |
| Responsiveness | 8/10 |
| Animation Quality | 9/10 |
| Usability | 9/10 |
| Performance | 7/10 |
| Faithfulness | 10/10 |
| **Overall** | **8.2/10** |

## Reviewer Notes

Claymorphism is the most emotionally successful design so far — it's joyful, warm, and genuinely inviting. The inflate shadow system, spring ring animation, and Nunito 900 typography are all distinctive and high-quality. The accessibility shortfalls (score color contrast) are its main technical weakness. The aesthetic scores 8.2/10 overall, placing it second behind brutalism's 8.3 — but it may actually be a stronger candidate for the synthesis foundation because of its emotional resonance (brutalism's higher score comes from accessibility/performance, which are fixable implementation choices, whereas emotional warmth is harder to retrofit). The spring animation technique and inflate shadow system should be considered mandatory carry-forwards to the final synthesis.
