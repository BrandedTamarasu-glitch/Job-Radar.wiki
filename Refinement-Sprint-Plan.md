# Refinement Sprint Plan

Created: 2026-05-13

This plan tracks the completed post-v2.2.0 refinement work. Job Radar v2.5.0 introduced richer GUI search controls, an application pipeline, performance/source diagnostics, and faster report review workflows. The later Product Iterations F-Y expanded onboarding, saved searches, search review, source strategy, release readiness, and feedback loops. The historical plan below is retained for continuity.

## Review Squad Audit Remediation: Active

Updated: 2026-05-20

Current focus is v2.9.0 post-release monitoring and next-slice selection: Sprint 3 architecture cleanup and Sprint 4 UX polish have shipped, improving minimum-window GUI resilience, Applications action layout, report status-sync messaging, and docs accuracy while preserving existing behavior.

- **Report renderer decomposition:** `job_radar/report.py` now delegates focused behavior to report safety, assets, text, filtering, source warnings, tiers, matching, stats, profile/tracker, manual link, job detail, controls, job attribute, result table, result row, card, and Markdown modules.
- **Source and search decomposition:** source metadata, API dispatch, manual URLs, progress accounting, and shared search orchestration now live in focused helpers instead of long mixed-responsibility branches.
- **GUI maintenance decomposition:** maintenance, dashboard, Search feedback, Applications feedback, API status, and Settings feedback work now delegates to smaller helpers while keeping existing Profile, Search, Applications, and Settings flows stable.
- **Profile schema consolidation:** profile years parsing, compensation parsing, range constants, and level derivation now share one helper across CLI, GUI, editor, and validation paths.
- **Compatibility preserved:** private compatibility wrappers remain in `report.py` where existing tests or downstream imports rely on them.
- **Sprint 4 UX polish:** welcome/search states are scroll-safe; Applications header, row, and follow-up queue actions use wrapped grid layouts; report copy clarifies offline viewing and manual JSON export/import for status updates.
- **Docs truth sweep:** README/wiki-facing source counts, macOS portable paths, and status-sync claims now match current source registries and packaged app layout.
- **Validation:** v2.9.0 shipped after full regression passed `1205 passed, 8 skipped`; live CustomTkinter construction smoke passed at `700x500`, `900x600`, and widget scales `1.0`/`1.25`; GitHub Actions Release run `26164927148` passed tests, platform builds, installers, and release publishing.

## Product Iteration U-Y: Complete

Completed: 2026-05-15

- **Sprint U: Adaptive Command Center** — dashboard recommendations now surface readiness, follow-up, review queue, saved-search, source-quality, and local maintenance signals.
- **Sprint V: Workflow Shortcuts & Bulk Actions** — review-state helpers support bounded clearing, and Settings can clear dismissed review items without touching shortlist or maybe-later entries.
- **Sprint W: Source Strategy & Preset Intelligence** — Settings and Search controls now provide source/preset strategy guidance, source-selection recommendations, and normalized readable source names.
- **Sprint X: Release Readiness & Regression Sweep** — release support checks, full regression, release-note drafting, Windows build script drift fixes, and local Linux artifact verification are complete.
- **Sprint Y: Post-Release Feedback Loop** — Settings can copy redacted feedback diagnostics, and the next-product-slice candidates are documented for post-release iteration.

Validation highlights:

- Full automated regression: 1205 passed, 8 skipped.
- Focused feedback diagnostics and release-note/metadata checks: 47 passed.
- Local Linux artifact build verification: `job-radar-v2.9.0-linux.tar.gz` plus checksum manifest.

## Sprint 0: Baseline & Hygiene

Goal: make the repo coherent before changing behavior.

- Set up or confirm a local development environment.
- Install development dependencies with `pip install -e .[dev]`.
- Run `pytest tests/` and capture the baseline.
- Sync release metadata across `pyproject.toml`, `job_radar/__init__.py`, docs, and CLI output.
- Replace stale repository links with `BrandedTamarasu-glitch/Job-Radar`.
- Add a lightweight guard so version drift is caught by tests.

Status: completed.

## Sprint 1: Reliability Fixes

Goal: remove obvious runtime hazards and environment-sensitive behavior.

- Fix the CLI source-progress callback mismatch so it accepts the same callback contract as the GUI.
- Reduce broad silent startup exception swallowing in `job_radar/__main__.py` by logging recoverable failures.
- Move HTTP response cache storage away from the current working directory and into the existing app data path.
- Add focused tests for callback compatibility, startup logging where practical, and cache path behavior.

Status: completed.

## Sprint 2: Documentation Accuracy

Goal: make user-facing and maintainer docs match the application.

- Correct the FAQ scoring table to match the actual six scoring components and weights.
- Align source lists, version references, update behavior, and repository links across README, FAQ, WORKFLOW, installer docs, and CLI help.
- Add a concise developer validation section with setup, test, smoke-test, and release-check commands.

Status: completed.

## Sprint 3: Source Integration Cleanup

Goal: make job sources easier to maintain and debug.

- Introduce a source registry or lightweight `JobSource` interface.
- Replace long source dispatch branches in `fetch_all` while preserving behavior.
- Normalize source display names and progress accounting.
- Surface per-source failures in CLI, GUI, and reports without failing the whole search.

## Sprint 4: Match Quality & Transparency

Goal: help job seekers understand and tune ranking decisions.

- Expand score explanations in reports.
- Show matched skills, missing important skills, title rationale, compensation uncertainty, and parse confidence notes.
- Improve dealbreaker matching with phrase and word-boundary handling.
- Add scoring regression fixtures with expected score bands.

## Sprint 5: Maintainability Refactor

Goal: reduce future change cost without rewriting the app.

- Split `gui/main_window.py` into focused GUI modules.
- Split `report.py` into Markdown, HTML, template, CSV, and status helpers.
- Split `sources.py` into API sources, scraper sources, and shared parsing utilities.
- Keep behavior stable with focused tests around each extraction.

## Sprint 6: Product Polish

Goal: improve first-run and daily-use value.

- Add a sample/demo mode so users can see a report without API keys.
- Improve zero-results explanations and suggested next actions.
- Add saved search presets for common target role/market combinations.
