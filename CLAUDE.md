# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Road Story — project context

A scrollytelling lab about U.S. road deaths, 1975–2024: a sticky D3-scaled chart driven by scrollama steps.

## Commands

```sh
npm run dev          # http://localhost:5173 (add `-- --open` to open a browser)
npm run build
npm run preview      # serve the production build
```

No test runner, linter, or type-check script is configured.

## Stack
- SvelteKit 3 / Svelte 5 / Vite 8. There is no `svelte.config.js`; SvelteKit is configured inside `vite.config.js` via `sveltekit({ ... })`.
- Svelte 5 runes ($state, $derived, $props, {@render children()} — not legacy `$:`, `export let`, or `<slot>`). Runes mode is forced for all project files in `vite.config.js`.
- Imports use the `#lib` alias from `package.json` `"imports"` (`#lib` → `src/lib/index.js`, `#lib/*` → `src/lib/*`), not `$lib`.
- Plain JavaScript (`jsconfig.json`, strict), not TypeScript.
- D3 for SCALES, AXES, and CSV loading only. Svelte owns the DOM: render marks
  with {#each} in markup, NOT d3.select/append.
- Scrollama for scroll steps. It is BROWSER-ONLY (Intersection Observer): call
  scrollama() inside onMount, never at module top level, or SSR crashes with
  "window is not defined". Destroy the instance in the onMount cleanup.

## Scrollytelling architecture (the heart of this project)
- ONE piece of state: `let step = $state(0)`. Scrollama's onStepEnter sets it to
  the active step index. Nothing else writes it.
- The sticky graphic is a pure function of `step`: which measure it plots, the
  x-domain/zoom, and any highlight are all $derived from `step`. The graphic never
  updates itself imperatively.
- Layout: a `.graphic` div with `position: sticky; top: 0; height: 100vh`, and a
  `.steps` column of `<div class="step">` blocks (~90vh each), one per scene.

## Pacing
- Each step changes EXACTLY ONE thing (add a line, swap the axis, zoom, highlight
  a year). If a step needs two changes, it is two steps. Never bundle.

## Honesty (non-negotiable)
`static/road_deaths_README.md` is the authoritative data dictionary — check it before writing step text.
- `fatalities` is a COUNT; `rate_per_100m_vmt` is RISK PER MILE. Every scene must
  make clear which one it shows. They can move in opposite directions.
- Never assert a trend or cause the CSV doesn't contain. No "every year," "always,"
  "kept falling," or "because X" unless a column supports it. Describe, don't infer.
- 2020 is the stress test: miles driven fell (~11%), deaths rose (~7%), the rate spiked
  (1.11 → 1.34). Do not smooth this into a tidier story.
- These are fatal crashes only — say nothing about total crashes or injuries.
- The CSV holds FARS Final values (2020 = 39,007; 2022 = 42,721; 2023 = 41,025), which
  differ from widely reported headlines; 2024 (39,254) is preliminary. Note it, don't hide it.
- `population` splices Census vintages — fine for per-capita sanity checks only.

## Data (in static/, load with d3.csv in onMount)
`static/` is served at the site root: `d3.csv('/us_road_deaths_by_year.csv')`.
- us_road_deaths_by_year.csv: year, fatalities, vmt_billions, rate_per_100m_vmt,
  population. 1975 to 2024 (50 rows). Every value loads as a string — convert all to numbers.
- fatal_crashes_2022_when.csv (stretch): dimension (day_of_week|hour|month),
  bucket, sort_key, deaths. Sort by `sort_key`, not `deaths`. Counts are exposure-blind
  (no "most dangerous hour"). **Not in the repo yet.**

## Git discipline
- Commit on green: after any working scene, remind me to `git add -A && git commit`.
- If a change breaks a working scene, suggest `git restore .` over debugging forward.

## Definition of done
- npm run dev, no console errors, including while scrolling.
- Sticky graphic + >=5 steps; each step changes one thing; builds to count-vs-rate/2020.
- Every text step verified against the CSV; overstated sentences rewritten.
