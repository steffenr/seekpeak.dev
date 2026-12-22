# Verification

**Scope** — The build → verify gate, the test suite, and the conventions for extending it.

**Related knowledge** — [Entry point](../../AGENTS.md) · [Frontend](frontend.md) · [Status API](status-api.md) · [Provider audit](provider-audit.md) · [Design: verification strategy](../../DESIGN.md#verification-strategy)

## Rules and decisions

### The gate

Run `npm run build` first: [verify.cjs](../../scripts/verify.cjs) reads the built artifacts, never the sources. `npm run build && node scripts/verify.cjs` is the standard check (`yarn validate` runs the same pair) and must be green before finishing any task. There is no separate lint/typecheck target.

The suite covers verdict logic, timezone math, countdown and price-mode helpers, themes, static template and SEO/GEO head expectations, dist assets, the referral sub-page, the generated gist, and the offline tests below.

### Extending the suite

- Add a pure helper to the `window.__t = { … }` injection line in [verify.cjs](../../scripts/verify.cjs) **and** assertions for it. Helpers are reached by original name, so the minifier keeps `keep_fnames` + `mangle.reserved` (see [build.mjs](../../scripts/build.mjs)).
- DOM-bound renderers are not unit-tested (the `elem()` mock is a no-op). Test their pure logic instead (`taglineText`, `priceModeText`, `timelineHourLabel`, …).
- Static template expectations are string/regex checks on `html`. `dist` inlines `src/app.js`, so identifier-presence checks scan the JS too.
- Assertion style: `if (!cond) { console.log("FAIL …"); process.exit(1); }` followed by `console.log("… ✓")`.
- Reference-based cross-checks (an independent Intl reference for `isPeak`, the Beijing-anchored holiday list, a Colombo UTC+5:30 minute mask) exist so hand-written expectations cannot silently pass.

### What the static checks pin

- Head: canonical, og:url/og:image, twitter:card, JSON-LD (`WebSite`/`FAQPage`/`speakable`), `<noscript>` and `theme-color`; extra dist files (`og-image.png` PNG signature, `robots.txt`, `site.webmanifest`, no `sitemap.xml`). Each sub-page has its own head block check, and the minify check asserts the inlined `app.js` is smaller than [src/app.js](../../src/app.js).
- Cross-page wiring: the homepage footer links `/free-credits/` (the offers hub), there is no prominent `#creditCta` block on the homepage, no page links `/agentrouter/`, and every footer carries the icon-only GitHub repo link and the release tag (`v<package.json version>`, linked to the GitHub release). All of it is enforced, so removing or reviving a page means updating the assertions deliberately.

### Adding a sub-page

A sub-page (`<slug>.template.html` → `dist/<slug>/index.html`) needs the `/*__CSS__*/` and `/*__SUB_APP__*/` placeholders, an `@source` line in [src/style.css](../../src/style.css), a watch target in [build.mjs](../../scripts/build.mjs), an assertion block in verify.cjs, and a row in the [README table](../../README.md#project-layout). It uses [src/subpage.js](../../src/subpage.js) and the theme list from [src/themes.js](../../src/themes.js).

### Offline tests run by the gate

verify.cjs runs `node --test` on [tests/audit-credits.test.mjs](../../tests/audit-credits.test.mjs) and [tests/check-knowledge.test.mjs](../../tests/check-knowledge.test.mjs), and executes [scripts/check-knowledge.mjs](../../scripts/check-knowledge.mjs) against this repository (knowledge links, headings and reachability).

## Pitfalls

- A placeholder added to [index.template.html](../../index.template.html) must be wired end-to-end or the build throws on the leftover token.
- Site URL and brand flow `config.json` → `build.mjs` → head tokens (`__SITE_URL__`, `__OG_IMAGE_URL__`). Never hardcode the domain.
- `dist` inlines `src/app.js`: a check for a removed identifier still matches if it survives anywhere in the template or the JS.

## Verification

Run the gate itself: `npm run build && node scripts/verify.cjs`. For API changes also run `cd api && vendor/bin/phpunit` (see [Status API](status-api.md)).
