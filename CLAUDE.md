# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A client-side monthly budget tracker PWA, written in Lithuanian (`lang="lt"`). Markup, styles and logic all live in one file, `index.html`. There is no build step, no package manager and no server: it is opened directly in a browser (or hosted via GitHub Pages) and persists everything in `localStorage`.

Supporting files:

| File | Purpose |
|---|---|
| `index.html` | The whole app. |
| `manifest.webmanifest` | PWA metadata (name, icons, standalone display). |
| `sw.js` | Service worker: network-first for navigations, cache-first for assets. **Bump `CACHE` on every release** or clients keep the stale copy. |
| `icon-*.png`, `apple-touch-icon.png` | Home-screen icons, generated from inline SVG (see git history for the generator). |
| `budget-tracker.html` | Redirect stub for the old URL. Do not add logic here. |

## Development

No build/lint/test tooling. To work on it:

- **Run it**: open `index.html` in a browser, or serve the directory statically. The service worker needs `http(s)`, so use a server when testing PWA/offline behaviour.
- **Syntax check**:
  ```bash
  node -e "
  const fs=require('fs');
  const s=fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1];
  new Function(s); console.log('OK');
  "
  ```
- **Functional checks**: drive the page with Playwright/Chromium (`/opt/pw-browsers/chromium`; the module lives at `/opt/node22/lib/node_modules`, so prefix `NODE_PATH=/opt/node22/lib/node_modules`). Seed `localStorage` with several months, then assert on `textContent`. Test at 402×874 (iPhone 16 Pro) — the bottom nav is the tightest layout constraint.
- **Deployment**: GitHub Pages serves `main` from the repo root, so the live URL is the directory root.

## Architecture

`index.html` has three parts: a `<style>` block, a static HTML shell (header, `#summaryArea`, `#mainContent`, bottom nav, the modals), and one `<script>` with all logic. No framework, no modules.

### Data model

Everything lives in `localStorage`:

| Key | Contents |
|---|---|
| `bt_{year}_{month}` | `{ expenses: [], income: [] }` for one calendar month. |
| `bt_categories` | User's expense category list (defaults to `EXP_CATS`). |
| `bt_budget_plan` | Planned monthly amount per category. |
| `bt_fixed_expenses` | Recurring costs (see below). |
| `bt_fixed_overrides` | `{ "<monthIdx>": { "<fixedId>": amount } }` — actual amount for a recurring cost in one month. |
| `bt_invest_cats` | Categories treated as wealth transfer, not consumption. |
| `bt_mig_housing`, `bt_last_backup` | Migration and backup bookkeeping. |

Each entry has `id` (`Date.now()`), `cat`, `amount`, `desc`, `date` (`YYYY-MM-DD`).

### Two invariants that the analysis depends on

**1. Investments are not expenses.** Categories in `getInvestCats()` are wealth transfers. `splitFlows(data)` separates `consumption` from `invested`, and every behavioural rule, budget check and tip must run on consumption only. Suggesting the user cut an investment category is a bug, not a style choice — there is a regression assertion for exactly this.

**2. A recurring cost only exists between its start and end month.** Fixed expenses carry `from`/`to` as absolute month indices (`monthIdx(d) = year*12 + month`; `null` means unbounded). `fixedActiveIn(f, d)` gates injection. Without this, adding rent today would retroactively rewrite every past month and corrupt all month-over-month comparisons. `stopFixed()` sets `to` rather than deleting, precisely to keep history intact.

Fixed costs may also set `varies: true` (utilities, heating), in which case `bt_fixed_overrides` holds the real amount per month and `fixedAsExpensesFor(d)` substitutes it, flagging the result with `overridden`.

`getEffectiveData()` / `getEffectiveMonthData(d)` return a month's stored entries **plus** its active recurring costs. Prefer these over `getData()` / `getMonthData()` anywhere totals are shown; use the raw ones only when mutating stored entries.

### Rendering model

No virtual DOM — every render replaces its container's `innerHTML` wholesale. `render()` is the single entry point: it updates the month label and `#summaryArea`, then dispatches on `currentPage` to `renderExpenses`, `renderIncome`, `renderFixed`, `renderBudget` or `renderReport`. Any state change calls `render()`. Inline `onclick` handlers are used throughout; string values passed into them go through `escQ()`.

### Report

`renderReport()` composes: summary rows, `trendChart()` (6-month grouped bars, inline SVG), `computeScore()` (a 0–100 heuristic over surplus rate, investment rate, budget adherence and fixed-cost burden), `housingCard()`, `generateInsights()` and a category ranking.

`generateInsights(data)` returns `{ comparison, patterns, tips }`. Each observation is one self-contained threshold block appended to the relevant array — follow that pattern when extending. Housing is deliberately special-cased: a three-month rise in `Komunaliniai` is reported as seasonality, not as a forming habit.

The tips array is an intentional priority ladder: solvency → emergency fund → deploying idle cash → time to financial independence → housing → other fixed costs → budget overruns → small recurring purchases → lifestyle inflation. Savings are framed as compounded opportunity cost (`futureValue`, `yearsToFI`), not as abstract thrift.

### Charts

Chart series use `--c-inc` / `--c-inv` / `--c-con` (`#16a34a`, `#3b82f6`, `#ef4444`). That order matters: blue separates green from red, which is what makes the palette pass colour-vision-deficiency checks on the `#1a1a1a` surface. Re-validate if you change them.

### Styling conventions

Colours are CSS custom properties in `:root`. Per-category dot colours are a separate map in `getColor(cat)` — add new categories there or they fall back to grey. Anything fixed-position near the bottom needs `pointer-events: none` while hidden, or it silently swallows taps on the bottom nav.

### Backup

`collectBackup()` / `applyBackup()` round-trip every `bt_*` key as JSON. Import **merges** by entry `id` and category name, so re-importing the same file is a no-op. Keep it that way.
