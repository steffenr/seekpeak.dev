# Frontend

**Scope** — The `src/` bundle: pure logic vs. renderers, Tailwind, and the theme system.

**Related knowledge** — [Entry point](../../AGENTS.md) · [Verification](verification.md) · [Design principles](../../DESIGN.md#design-principles) · [Pure-logic inventory](../../DESIGN.md#pure-logic-inventory) · [Theme system](../../DESIGN.md#theme-system)

## Rules and decisions

### Pure logic vs. renderers

Keep every computation in a pure, exported helper; renderers stay thin and read from it. This split is what lets verify.cjs execute the real logic in a Node `vm`. Follow it for any new logic.

- Verdict helpers: `isPeak(now)` (UTC windows + Beijing weekend, [ADR-004](../../docs/ADR-004-weekend-off-peak.md), + Chinese holiday, [ADR-005](../../docs/ADR-005-chinese-public-holidays.md)), `isWeekend(now)`, `isChineseHoliday(now)`, `nextTransition(now)`.
- `nextTransition` is never null for valid config and scans a 20-day lookahead: a Beijing weekend butted against a multi-day holiday can suppress more than ten consecutive calendar days of window boundaries.
- Minute-precision engine: `minuteMask(now, tz)` → `boolean[1440]`, `hourFraction(mask, h)`, `peakRuns(mask)` → half-open `[startMin, endMin]`, `fmtBoundary(mid, tz, min)` → `"HH:MM"` (clamps `min ≥ 1440` to `"24:00"`).
- UI text: `countdownText`, `priceModeText`, `taglineText`, `timelineHourLabel`, `isNowHour`, `badgeMsgText`.

### Rendering

- Renderers read a fresh `isPeak(now)` locally, not `state.peak`, to avoid ordering coupling (`renderCountdown`, `renderTagline`, `renderPriceMode`).
- A 1-second `setInterval` drives `renderCountdown`; on a verdict flip it re-renders badge, tagline, priceMode, priceTable and timeline.
- **Countdown gotcha:** format the transition `Date` via `part(d, tz, "hour"/"minute")`; never reuse `fmtBoundary`, which clamps to `"24:00"`. ICU zero-pads the minute only when the hour is requested too (`{hour:"2-digit", minute:"2-digit"}`) — do not "simplify" it.
- Tailwind JIT: a class used in JS must appear as a **complete literal string** in [src/app.js](../../src/app.js) or [index.template.html](../../index.template.html); interpolated class names get purged.
- No comments unless they explain a non-obvious invariant (e.g. the ICU padding note).
- [config.json](../../config.json) models take an optional `note` rendered under the model id. It is currently unused: `deepseek-v4-pro` keeps serving past Sep 14, 2026 at unchanged billing, so the homepage has no retirement callout.

### Structure

Do not change the IIFE structure of [src/app.js](../../src/app.js) or the export-injection line in [verify.cjs](../../scripts/verify.cjs) carelessly — they must stay in sync.

### Themes

- `[data-theme]` is set on `documentElement` by both the inline `<head>` FOUC script and `src/app.js`. Storage key `deepseek-peak-theme` (localStorage), default `monokai-pro`, invalid → default, wrapped in try/catch.
- Adding a theme requires a `[data-theme=…]` block in [src/style.css](../../src/style.css), an entry in [src/themes.js](../../src/themes.js) (single source of truth, prepended to every page bundle), and optionally the theme list in verify.cjs.
- Palette invariants (ink stays `#19181a`, light themes declare `color-scheme: light`, …) live in [DESIGN.md](../../DESIGN.md#theme-system).

## Pitfalls

- A class built by concatenation (`"text-" + color`) is purged even when every part exists elsewhere.
- The countdown and the timeline both format boundaries; only the timeline may use `fmtBoundary`.

## Verification

Run [the gate](verification.md). For theme changes, verify.cjs asserts every `[data-theme]` block still defines the full token set.
