# Testing (a11y, browser, component pages)

This doc summarizes how **accessibility**, **browser**, and **component-page** testing work in Rizzo CSS. Site tests use **Playwright**. The React components additionally run through the **Storybook test-runner** (`pnpm test:storybook`), which applies axe to every story. There are no separate unit-test runners. Component coverage is achieved by testing every **component doc page** (Astro, Vanilla, Svelte, React, Vue) with axe, plus keyboard/ARIA checks on interactive components.

## Quick reference

| What | Command | Notes |
|------|---------|--------|
| **A11y (default)** | `pnpm test:a11y` | Build + axe + keyboard + ARIA on Chromium. Covers all doc and block routes. |
| **A11y (fast, local)** | `pnpm test:a11y:fast` | Same as above but runs axe on a **subset** of routes (~25) for quick feedback. Use before full `test:a11y` or in CI use full suite. |
| **A11y (CI)** | `pnpm test:a11y:ci` | Installs Chromium then runs a11y (for CI). |
| **A11y (cross-browser)** | `pnpm test:a11y:ci:cross-browser` | Chromium, Firefox, WebKit (same as CI). |
| **Smoke** | `pnpm test:smoke` | Build + key routes (home, docs, blocks, themes, React/Vue doc index). Pre-push hook runs this. |
| **Visual regression** | `pnpm test:visual` | Screenshot key routes; compare to baselines. Baselines are generated on the CI runner (see [Visual regression](#visual-regression-baselines)); `pnpm test:visual:update` refreshes them locally. |
| **Storybook** | `pnpm test:storybook` | Builds Storybook and runs every React story with axe (65 suites / 124 tests). Not part of CI. |
| **Vue scaffold** | `pnpm test:vue-scaffold` | Generates a Vue project with the real CLI, type-checks/builds it, and exercises every Vue component in a browser (behavior + axe). Needs `pnpm build:css` once. Runs in CI. |
| **Theme contrast** | `pnpm check:contrast` | WCAG AA contrast for all 14 themes. |
| **Bundle size** | `pnpm check:size` | Fail if package CSS exceeds budget (450 kB). |
| **Links and assets** | `pnpm check:links` | After `pnpm build`: every root-relative `src`/`href`/`srcset`/`poster` and CSS `url()` in `dist/` must resolve, and nothing may live under `/icons/` (Apache reserves it). |

**First run:** Install a browser so Playwright can run: `pnpm exec playwright install chromium` (or `pnpm exec playwright install` for all). See [CONTRIBUTING](../CONTRIBUTING.md#running-and-building) and [BROWSER_SUPPORT.md – Testing](./BROWSER_SUPPORT.md#testing).

**Production / deploy readiness:** Before deploying the docs site or publishing the npm package: (1) `pnpm build` and `pnpm build:package` must pass; (2) run `pnpm exec playwright install` once so smoke and a11y tests can run; (3) `pnpm test:smoke` and `pnpm test:a11y` (or `pnpm test:a11y:fast` for a quick pass); (4) `pnpm check:links`. To deploy, see [DEPLOYMENT.md](./DEPLOYMENT.md). See [PUBLISHING.md](./PUBLISHING.md#pre-publish-checklist) for the full pre-publish checklist.

---

## 1. Accessibility (a11y) tests

**Location:** `tests/a11y/`  
**Run:** `pnpm test:a11y` (builds site, starts preview, runs Playwright a11y projects)

### What’s covered

- **Axe (WCAG 2/2.1 A & AA)** — `tests/a11y/docs.spec.mjs`  
  Runs on **every route** of the docs site: homepage, foundation pages, **every component page** for **Astro** (`/docs/components/<slug>`), **Vanilla** (`/docs/vanilla/components/<slug>`), **Svelte** (`/docs/svelte/components/<slug>`), **React** (`/docs/react/components/<slug>`), **Vue** (`/docs/vue/components/<slug>`), all **six block pages** (Landing hero, Pricing, Dashboard, Docs layout, Login, Sign up), and all theme pages. Only **critical** and **serious** violations fail the build.  
  **Browsers:** Axe runs on **Chromium and Firefox** only. On **WebKit** the full docs axe suite is **skipped** in CI (timeouts); keyboard and ARIA still run on WebKit.

- **Keyboard** — `tests/a11y/keyboard.spec.mjs`  
  Focus, Tab order, Escape to close, focus traps. Covers **Astro** and **React** component pages for: Modal, Dropdown, Tabs, Search, Font Switcher, Accordion, Theme Switcher, Settings, Alert Dialog, Sheet. (Vue doc demos don’t expose trigger buttons in the same way; Vue pages are covered by axe only.)

- **ARIA / roles** — `tests/a11y/aria.spec.mjs`  
  Markup checks (roles, aria-modal, aria-labelledby, etc.) for screen readers. Same components and same split: Astro + React doc pages for modal, dropdown, settings, alert-dialog, sheet; plus tabs, accordion, theme switcher, font switcher, footer, search, back to top, tooltip.

Route lists live in `tests/a11y/docs.spec.mjs` (`FOUNDATION_ROUTES`, `COMPONENT_SLUGS`, `BLOCK_ROUTES`, `THEME_SLUGS`). When you add a new **component** or **block** page, add the slug/path there so axe continues to cover it.

See [ACCESSIBILITY.md – Automated accessibility tests](./ACCESSIBILITY.md#automated-accessibility-tests) and the [component a11y matrix](./ACCESSIBILITY.md#component-accessibility-checklist-all-frameworks) for expected ARIA/keyboard/focus per component.

---

## 2. Browser testing

**Config:** `playwright.config.mjs`  
**Projects:** `smoke`, `a11y` (Chromium), `a11y-firefox`, `a11y-webkit`, `a11y-edge`, `a11y-mobile-chrome`, `a11y-mobile-safari`

- **Default (`pnpm test:a11y`):** Runs the **a11y** project only (Chromium). Full route list.
- **Fast local (`pnpm test:a11y:fast`):** Same but with `A11Y_FAST=1` so axe runs on a subset of routes (foundation, blocks, one component per framework, two themes). Use for quick local feedback.
- **CI:** [`.github/workflows/a11y.yml`](../.github/workflows/a11y.yml) runs a11y on **Chromium, Firefox, and WebKit**. Chromium and Firefox use **sharding (2 shards each)** so axe runs in parallel; WebKit runs keyboard + ARIA only (axe skipped). More workers (6) and `waitUntil: 'load'` keep runs faster.
- **Cross-browser locally:**  
  `pnpm test:a11y:ci:cross-browser`  
  Or run a single browser:  
  `pnpm exec playwright test tests/a11y --project=a11y-firefox`  
  `pnpm exec playwright test tests/a11y --project=a11y-webkit`  
  Edge / mobile: `--project=a11y-edge`, `--project=a11y-mobile-chrome`, `--project=a11y-mobile-safari` (install browsers as needed: `pnpm exec playwright install msedge webkit`).

See [BROWSER_SUPPORT.md – Testing](./BROWSER_SUPPORT.md#testing) for required features (OKLCH, etc.) and manual cross-browser checks.

---

## 3. Component (page) and smoke testing

There are **no** framework-level unit tests (e.g. Vitest for React/Vue). “Component” coverage is:

- **A11y axe:** Every component **doc page** (all 58 × 5 frameworks + blocks) is loaded and scanned. So every component is tested in the sense that its doc page must pass axe.
- **Keyboard/ARIA:** A subset of **interactive** components are tested on Astro and React doc pages (modal, dropdown, tabs, settings, alert-dialog, sheet, etc.).

**Smoke tests** — `tests/smoke.spec.mjs`  
Quick checks that key routes return 200 and main content is visible: homepage, docs getting-started, docs components overview, blocks index, blocks landing-hero, blocks login, blocks signup, one component page (button), themes index. Run with `pnpm test:smoke`. Pre-push hook runs build + smoke. To run against a deployed site: `BASE_URL=https://your-domain.com pnpm test:smoke`.

**Visual regression** — `tests/visual.spec.mjs`  
Screenshot tests for layout/theme consistency on key routes (homepage, docs getting-started, docs components, component button page, blocks landing-hero, themes index). They use a fixed viewport (1280×720), reduced motion and a locked theme. A tolerance of `maxDiffPixelRatio: 0.02` absorbs small font/subpixel differences.

<a id="visual-regression-baselines"></a>
**Baselines** live in `tests/visual.spec.mjs-snapshots/` and are named `*-linux.png`. Font rendering differs between machines, and the tolerance can hide a real change (a page can drift for weeks while staying under 2% locally), so **treat the CI runner as the source of truth**:

1. The `visual` job runs on a pinned `ubuntu-24.04` runner (not `ubuntu-latest`, which moves to Ubuntu 26 and would shift fonts).
2. After an intentional UI change, regenerate on CI: GitHub → **Actions → Accessibility (a11y) → Run workflow** and tick **`update_snapshots`**. The run rewrites every baseline (`--update-snapshots=all`) and uploads them as the `visual-snapshots` artifact.
3. Download the artifact (`gh run download <run-id> -n visual-snapshots`), look at the images, copy them into `tests/visual.spec.mjs-snapshots/`, and commit.
4. When the `visual` job fails, it uploads expected/actual/diff images as the `visual-results` artifact so you can see exactly what changed.

`pnpm test:visual:update` still works for a quick local refresh, but note that Playwright only rewrites snapshots that fail the comparison, so changes within the tolerance are not picked up. Use `pnpm exec playwright test --project=visual --update-snapshots=all` locally if you really want every file rewritten.

---

## 4. Theme contrast and bundle size

- **Theme contrast:** `pnpm check:contrast` — Script verifies all 14 themes meet WCAG AA (e.g. text/background, accent). Run when adding or changing theme colors.
- **Bundle size:** `pnpm check:size` — Ensures package CSS stays under the budget (450 kB). CI runs this; run before PRs that change CSS.

---

## 5. Storybook (optional)

Storybook is for **React** components only (no Vue/Svelte/Astro Storybook in this repo). Run `pnpm storybook` for an interactive playground, or `pnpm test:storybook` to build it and run every story through the test-runner, which loads each story in Chromium and applies **axe** via `@storybook/addon-a11y` (65 suites, 124 tests). It does **not** replace the site a11y tests, and it is not part of CI, so run it before releases and after changing React components. See [STORYBOOK.md](./STORYBOOK.md).

---

## 6. Continuous integration

[`.github/workflows/a11y.yml`](../.github/workflows/a11y.yml) runs on every push and pull request to `main`:

| Job | What it does |
|-----|--------------|
| `build` | Install, **dependency audit** (`pnpm audit --audit-level=high`), `pnpm build`, CSS size budget, link/asset check (`check-dist-links.mjs`), README badge check (`readme:tech --check`), upload `dist/` |
| `a11y-browser` | axe + keyboard + ARIA on Chromium and Firefox (two shards each) and WebKit (keyboard/ARIA only) |
| `vue-scaffold` | Generates a Vue project with the CLI, builds it, and runs the Vue component behavior + axe suite (see [section 7](#7-vue-scaffold-end-to-end)) |
| `visual` | Screenshot regression on a pinned `ubuntu-24.04` runner; uploads diff artifacts on failure |

Notes:

- **Node 24** runs every job. Astro 7 needs Node ≥ 22.12 and cssnano 10 needs ≥ 22.22.3 (or ≥ 24.15), so older runners cannot build the site.
- **Audit gate:** the audit only ignores advisories listed in `pnpm-workspace.yaml` (`auditConfig.ignoreGhsas`), each with a comment saying why. Today that is the unpatched dev-only `braces` advisory. Any new advisory fails the job. See [UPGRADE.md](./UPGRADE.md#dependency-upgrade-roadmap).
- **Manual run:** the workflow has a `workflow_dispatch` trigger with an `update_snapshots` input (see [Visual regression](#visual-regression-baselines)).

---

## 7. Vue scaffold (end to end)

The importable Vue components live in `packages/rizzo-css/scaffold/vue/` and are installed into user projects by the CLI, so the test exercises them the way a user gets them: `pnpm test:vue-scaffold` (`scripts/test-vue-scaffold.mjs`)

1. generates a Vue project with the real CLI (Full template, all components),
2. installs it, then runs `vue-tsc -b && vite build` (strict type-check of every component),
3. mounts `tests/vue-scaffold/Demo.vue` (every component) and runs `tests/vue-scaffold/behavior.mjs` against the Vite **dev** server (so Vue runtime warnings surface): modal/sheet/dialog open, Escape and focus restore, focus traps, tabs and accordion keyboard navigation, dropdown and submenu selection, `v-model` on switch/slider/toggle, alert/toast dismissal, table sort/filter, copy to clipboard, theme and font switching with persistence, Search (`Ctrl+K`), Settings (opened from the Navbar's own button), mobile Navbar, resizable panes, and an axe scan (no critical or serious violations). The run fails on any Vue warning or page error.

Run `pnpm build:css` first (the CLI copies the built stylesheet into the project); set `KEEP=1` to keep the generated project for debugging. When you add or change a Vue component, add it to `tests/vue-scaffold/Demo.vue` and a check to `behavior.mjs`.

Two Vue pitfalls this suite has caught: an absent Boolean prop is cast to `false` rather than `undefined` (give it `default: undefined` if you need to tell them apart), and `focus()` is a no-op on elements that are still `visibility: hidden` during a CSS transition (retry for a few frames).

---

## Summary

| Layer | What runs | Where |
|-------|-----------|--------|
| **A11y (axe)** | WCAG on every doc/block/theme route | `tests/a11y/docs.spec.mjs` |
| **A11y (keyboard)** | Focus, Escape, traps on Astro + React component pages | `tests/a11y/keyboard.spec.mjs` |
| **A11y (ARIA)** | Roles/labels on same components | `tests/a11y/aria.spec.mjs` |
| **Browser** | Playwright projects (Chrome, Firefox, WebKit, Edge, mobile) | `playwright.config.mjs` |
| **Component pages** | Covered by axe (all 58 × 5 frameworks) + keyboard/ARIA (subset) | Same a11y specs |
| **Smoke** | Key routes load and show content | `tests/smoke.spec.mjs` |
| **Visual** | Screenshot key routes vs baselines (CI-generated) | `tests/visual.spec.mjs` |
| **Storybook** | Every React story with axe | `pnpm test:storybook` |
| **Contrast** | Theme colors WCAG AA | `pnpm check:contrast` |
| **Size** | Package CSS budget | `pnpm check:size` |

When adding a **new component or block:** update `tests/a11y/docs.spec.mjs` (`COMPONENT_SLUGS` or `BLOCK_ROUTES`) so axe continues to cover the new pages. For new blocks, add a smoke test in `tests/smoke.spec.mjs` if you want them in the quick smoke set.
