# Changelog

All notable changes to SEAS 2.0 are recorded here. Dates are in `YYYY-MM-DD`.

**Versioning**: `2.0.PATCH` (MAJOR.MINOR.PATCH). `PATCH` increments with each user-visible release; `MINOR` for feature-complete milestones; `MAJOR` for breaking changes. The earlier `2.0.0-beta.N` suffix was dropped in 2.0.17 and prior entries were renumbered to match (beta.N → 2.0.N).

The current version is also displayed in the in-app **About → Release notes** section; keep that `RELEASES` array in `src/app.jsx` in sync with the entries below.

## [2.0.19] — 2026-12-23

### Changed
- **Landing redesign**: the Overview screen is now a minimalist dropzone with two explicit paths — **Try demo** / **Walk me through** — plus a Resume link. The old workspace banner, recent-analyses table, and inline citation block are gone (citation lives on the About screen).
- **Slimmer `PageHeader`**: workflow screens now use a one-line header (pill step indicator + title + Next button) instead of the old two-line title/subtitle block. Existing `subtitle` props are ignored.
- **Minimal footer `StatusBar`**: just dataset name and version; dropped the per-screen label, ready chip, and MCP count.
- **Sidebar**: collapsed by default; preference persisted in `localStorage` under `seas-collapsed`.

### Added
- **Floating Help FAB** (`?`) in the bottom-right, always present. Opens a small per-screen panel with 2–3 bullets and an **Ask Copilot** button; content lives in `helpContent` keyed by screen id.

## [2.0.18] — 2026-12-23

### Changed
- **Typography**: swap `Inter` + `JetBrains Mono` + `Instrument Serif` → `Geist` + `Geist Mono` (and drop the editorial serif). Hero and demo-report titles now use Geist at tight tracking (`-0.03em` / `-0.02em`) instead of the Instrument Serif display face. All `fontFamily` inline styles and SVG axis labels updated.
- **Copy density**: trimmed the Overview hero subtitle, the About opener, the How-to-use step bodies, and Statistical methods notes. `aboutSubtitle` in both `BRANDING` variants shortened to one line.

## [2.0.17] — 2026-11-27

### Changed
- Adopt `2.0.PATCH` versioning convention. Prior entries (`2.0.0-beta.14` through `2.0.0-beta.17`) renumbered to `2.0.14` … `2.0.17` for consistency.
- Replace personal attribution with **AIMED Lab** branding throughout the v2 UI (sidebar lab label, breadcrumb, footer, About subtitle, demo report byline, Methods reference). The 2021 paper citations (Nguyen et al.) are preserved intact — academic attribution is not branding.
- Both `BRANDING` variants (`terrainatlas`, `aimed-lab`) now use `"AIMED Lab"` as `labName`; they differ only in deployment host and demo user email.

### Added
- `labUrl` and `deploymentHost` fields on each `BRANDING` variant; both link out to [aimed-lab.org](https://aimed-lab.org) from the About screen.
- **About → Release notes** card driven by a `RELEASES` array at the top of `src/app.jsx`. Newest first; the current entry gets a *current* chip.
- About summary now shows "Maintained by AIMED Lab · deployed at `<host>`" under the version/release/license stats.

## [2.0.16] — 2026-11-27

### Added
- `BRANDING_VARIANT` config at the top of `src/app.jsx` to swap per-deployment identity in one line. Variants: `"terrainatlas"` (default) and `"aimed-lab"`.
- About screen expanded: promoted Publication card, Statistical methods table (clinotype type → test → notes), seven-step *How to use SEAS* walkthrough, and Resources card.

### Changed
- Overview subheadline rewritten with explicit test names (hypergeometric / Fisher's exact, KS, Wilcoxon, log-rank) and BH-adjusted *q*.

### Fixed
- Source URL in FAQ Reference section: `aimed-uab/SEAS` → `aimed-lab/SEAS`.

## [2.0.15] — 2026-04-22

### Added
- **Light/dark theme** with a sun/moon toggle in the top-right bar. Persists to `localStorage` (`seas-theme`) and respects `prefers-color-scheme` on first load. Pre-paint theme init script in the HTML shell prevents a light-flash on reload.
- **Account menu** (top-right) with avatar, email, profile / settings / MCP connectors / docs shortcuts, inline theme switch, and sign-out action.
- **Full paper citation** front-and-center: Overview footer, About screen, and FAQ *Reference* section. One-click copy for the APA-style citation and BibTeX.
- **FAQ overhaul**: ~20 questions across six sections — *Concepts*, *Workflow*, *Statistics*, *AI features*, *Limitations*, *Reference* — grounded in Nguyen et al. (Front. Big Data, 2021). Covers metadata neighborhoods, clinotypes, hypergeometric vs. Fisher's exact, KS vs. Wilcoxon, BH vs. Bonferroni, embedding requirements, missing-data handling, and out-of-scope claims.

### Changed
- Renamed the organisation from **"AI-Medicine Lab"** → **"AI.MED lab"** everywhere it appears (sidebar, breadcrumbs, overview footer, report byline, About copy, FAQ reference).
- **Sidebar nav icons** enlarged from 15 px to 20 px (22 px collapsed) for better scannability.
- All hardcoded white/near-white backgrounds (`#fff`, `#efede8`, `#d9d7d1`, `#fbf6ee`, `#fffaf0`, etc.) migrated to CSS variables (`var(--surface)`, `var(--line-2)`, `var(--amber-grad)`, …) so the palette flips cleanly in dark mode.
- Topbar Copilot chip, sidebar MCP banner, and AI interpretation panels now use the themeable `--amber-grad` gradient token.

### Fixed
- SVG plot axes, grid lines, and legends are now readable against both light and dark backgrounds.

## [2.0.0-beta.14] — 2026-04-21

### Added
- Initial deployment of the Claude Design handoff bundle into the project root (`SEAS 2.0.html` + `src/*.jsx` + `index.html` redirect).
- Eight workflow screens (Overview, Data Input, Clinotype Relations, Cohort Selection, Discrete Enrichment, Continuous Enrichment, Survival, Final Report) plus FAQ + About.
- AI Copilot panel with agent plan, MCP connector picker, and canned demo conversation.
- Seeded demo dataset (TCGA GBM, 434 samples, 21 clinotypes) and SVG-native plots (UMAP scatter, Kaplan–Meier, KDE, box, volcano, sparkline).

### Known issues / deferred
- In-browser Babel transpilation adds ~200 ms of startup latency. Consider moving to a Vite build when the feature set stabilises.
- No missing-data imputation — consistent with the 2021 paper's scope.
