# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

IRONFORM is a single-file PWA fitness tracker (`ironform_1.html`). There is no build step — open the file directly in a browser (or serve it with any static server). React 18 + Babel standalone are loaded via CDN, and all JSX is compiled in-browser at runtime.

## Running

```bash
# Any static server works, e.g.:
python3 -m http.server 8080
# Then open http://localhost:8080/ironform_1.html
```

## Architecture

Everything lives in one `<script type="text/babel">` block. The sections are clearly delimited by `// ─── SECTION NAME ───` banners.

### State & Storage

All state persists to `localStorage` under three keys (defined at the top):
- `fittrack_workouts` — array of workout entries
- `fittrack_rest_days` — array of date strings (stored as array, used as `Set` in memory)
- `fittrack_bodyweight` — number (lbs)

Each workout entry shape: `{ id: timestamp, exercise: string, date: "YYYY-MM-DD", sets: [{weight, reps}], notes?: string, cardio?: true }`.

The `App` root component owns all state and passes handlers down. `muscleData` and `workoutDays` are derived via `useMemo` from `workouts`.

### Strength Scoring Pipeline

1. **`calc1RM(weight, reps)`** — Brzycki formula, converts any set to estimated 1RM.
2. **`EXERCISE_MAP`** — maps exercise name → `{ sl: slKey, muscles: [[muscleId, factor]], dumbbell? }`. Dumbbell exercises have `dumbbell:true`; their per-hand weight is doubled before scoring. Cardio entries have `cardio:true` and skip all muscle/1RM logic.
3. **`SL_RATIOS`** — StrengthLevel.com bodyweight-ratio standards, 5 tiers per `slKey`: `[beginner, novice, intermediate, advanced, elite]`. Multiply by bodyweight to get lb threshold.
4. **`MUSCLE_SL_PRIORITY`** — ordered list of `slKey`s per muscle; the scorer picks the first one the user has actually logged (tracked via `loggedSlKeys` set).
5. **`muscleScore(muscle, effectiveRM, bw, loggedSlKeys)`** → 0–100 score.
6. **`scoreColor` / `scoreLabel`** — map score bands (0/20/40/60/80/100) to colors and tier names.

The `muscleData` memo (in `App`) aggregates all workouts: tracks best effective 1RM per muscle (raw 1RM × contribution factor from `EXERCISE_MAP`), then scores each muscle against the user's current bodyweight.

### Components

| Component | Purpose |
|-----------|---------|
| `App` | Root; owns all state, derived data, CRUD handlers |
| `Dashboard` | Body map, streak stats, 7-day week strip, all-time volume, bodyweight input |
| `BodyMap` | Anatomical SVG (front + back); muscle paths are clickable, filled by `muscleData[m].color` |
| `MuscleModal` | Slide-up detail sheet for a muscle: score, best 1RM, contributing exercises |
| `LogWorkout` | Multi-set exercise logger; cardio path skips weight/reps inputs |
| `Progress` | Tabbed view: Muscles (ranked), History (last 50, inline edit), Calendar (35-day), Data (export/import JSON) |
| `StreakRings` | Concentric arc rings showing workout/rest balance |

### Adding Exercises

Add an entry to `EXERCISE_MAP`. Link it to an `sl` key from `SL_RATIOS` (or add a new ratio entry). List muscle contributions as `[muscleId, factor]` where `1.0` = primary, `0.5` = secondary, `0.25` = stabiliser. Set `dumbbell:true` if the user logs per-hand weight. For cardio, just set `{ cardio: true }`.

### Adding Muscles

Add the muscle ID to the `MUSCLES` array, add a display name to `MUSCLE_LABELS`, add a priority list to `MUSCLE_SL_PRIORITY`, and add the corresponding SVG path(s) to `BodyMap` referencing the new muscle ID.

### Dates

All dates are local-time `"YYYY-MM-DD"` strings (not UTC). The `today()` helper constructs this correctly to avoid off-by-one errors near midnight in US timezones.

### Data Export/Import

Export serializes `{ version, exportedAt, workouts, restDays, bodyweight }` as JSON. Import overwrites current state. Users are advised to export before receiving a new version of the file.

## UI Exploration Framework

An 11-style design exploration is in progress. State is tracked in `docs/design-progress.json`.

**At the start of every session:** Read `docs/design-progress.json`. If `current` is non-null, resume that style. If `remaining` is non-empty, take the first item. Invoke the `orchestrator` agent and continue — do not ask the user what to do next.

**Agents** (in `.claude/agents/`): `orchestrator`, `ui-builder`, `ui-reviewer`, `comparison-analyst`.

**Branch naming:** `design/<style-name>` — e.g. `design/glassmorphism`, `design/brutalism`. Branched from `main`.

**11 styles in order:** minimalism-swiss → neumorphism → glassmorphism → brutalism → claymorphism → aurora-mesh-gradient → retro-futurism-cyberpunk → 3d-hyperrealism → vibrant-block-maximalist → dark-oled-luxury → organic-biomorphic.

After all 11 complete, invoke `comparison-analyst` then implement `design/final-synthesis`.

> Legacy branches prefixed `ui/` (e.g. `ui/glassmorphism-dark-theme`) predate this framework and are separate from the `design/` series.
