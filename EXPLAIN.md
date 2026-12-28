# Codebase Guide (`EXPLAIN.md`)

A quick map of what each file in CloudWise does.

## Configuration & Database

- `config/params.ts` — Single source of truth for all ABES Cloud prices, scaling parameters, input limits, model assumptions, and built-in workload templates (`College ERP`, `Food delivery`).
- `db/schema.sql` — Creates the `scenarios` table (`id uuid`, `name text`, `input jsonb`, `created_at timestamptz`) and an index on `created_at`.
- `.env.example` — Lists required environment variable names (`DATABASE_URL`, `ROLL_NO`) without secrets.

## Core Logic (`lib/`)

- `lib/schema.ts` — Zod validation schemas for workload payloads and UUID route params, plus a helper that maps validation issues to field-level error messages.
- `lib/scaling.ts` — Pure math functions for needed instances (with floating-point ceil guard), IaaS and circular PaaS 24-hour simulations, SLA breach detection, waste %, and monthly savings.
- `lib/cost.ts` — Computes costs for all three VM sizes (on-demand & reserved), PaaS, SaaS, on-premise, mixed reserved+on-demand blends, and 240-month break-even curves.
- `lib/recommend.ts` — Holds `SERVICE_MODEL_RULES` and `DEPLOYMENT_MODEL_RULES`, executing the first matching rule and exporting the same rule list to `/how-we-decide`.
- `lib/estimate.ts` — Combines `calculateAllCosts` and `recommendArchitecture` into one `buildEstimate()` helper used by both SSR pages and API routes.
- `lib/format.ts` — Formats currency in INR with Indian digit grouping (`en-IN`), numbers, percentages, hours (`00:00`), and timestamps.
- `lib/db.ts` — Stateless Neon Postgres client using parameterized SQL queries (`insertScenario`, `listScenarios`, `getScenarioById`). Throws `DatabaseNotConfiguredError` when `DATABASE_URL` is unset.

## App Routes & API (`app/`)

- `app/layout.tsx` — Root shell with top navigation bar and footer.
- `app/globals.css` — Color variables, clean form/card/button utility classes, and `@media print` styles for PDF export.
- `app/page.tsx` — Main estimator page; precomputes the default College ERP estimate on the server and mounts `EstimateDashboard`.
- `app/how-we-decide/page.tsx` — Renders the live recommendation rules, rate-card table, and assumptions directly from code.
- `app/scenario/[id]/page.tsx` — Loads a saved scenario UUID from Postgres and recalculates its estimate fresh on read.
- `app/compare/page.tsx` — Entry page for side-by-side comparison of two saved scenarios.
- `app/health/route.ts` — `GET /health` returning `{ roll_no, problem: 2, commit }` without touching the database or caching.
- `app/api/estimate/route.ts` — `POST /api/estimate` validating input and returning the full JSON estimate.
- `app/api/scenarios/route.ts` — `GET /api/scenarios` (list) and `POST /api/scenarios` (validate and save with UUID).
- `app/api/scenarios/[id]/route.ts` — `GET /api/scenarios/[id]` returning one saved scenario with a freshly computed estimate.

## UI Components (`components/`)

- `components/Navbar.tsx` — Sticky top bar with links to Estimator, How we decide, and Compare.
- `components/WorkloadForm.tsx` — Editable form with templates, monthly usage inputs, constraint checkboxes, 24 hourly traffic inputs, and inline error display.
- `components/RecommendationCard.tsx` — Shows recommended service/deployment model, plain-English reason quoting inputs, and peak/average traffic stats.
- `components/CostComparisonTable.tsx` — Shows cheapest VM size per IaaS option alongside PaaS, SaaS, and On-premise, with a toggle to inspect all VM sizes.
- `components/ElasticitySimulator.tsx` — Recharts chart comparing needed, ordered, serving, and fixed peak instances across 24 hours, highlighting breach hours and stats.
- `components/MixedPlanCard.tsx` — Bonus chart testing every reserved instance count from `0..peak` (compute only) and highlighting the cheapest blend.
- `components/BreakEvenChart.tsx` — Bonus chart plotting cumulative on-premise vs cheapest cloud cost up to 240 months.
- `components/ReportPrintButton.tsx` — Triggers browser print (`window.print()`) with print styles to save a scenario report as PDF.
- `components/SavedScenariosPanel.tsx` — Lists saved scenarios from Postgres with clear empty and unconfigured states.
- `components/EstimateDashboard.tsx` — Client wrapper connecting the form to `/api/estimate`, `/api/scenarios`, and all result views.
- `components/ScenarioView.tsx` — Read-only report layout for `/scenario/[id]`.
- `components/CompareView.tsx` — Dual selector and side-by-side comparison table for `/compare`.

## Tests & Docs

- `tests/acceptance.test.ts` — Vitest suite verifying all College ERP acceptance numbers, floating-point guards, recommendation rules, validation errors, and edge cases.
- `docs/BUILD_SPEC.md` — Archived build specification.
- `docs/architecture.svg` — System architecture diagram.

## How to change a parameter and redeploy

1. Open `config/params.ts` and update the value you want to change (for example, `PAAS_PARAMS.pricePerHour` or `SAAS_PARAMS.pricePerUserMonth`).
2. Update any affected expectation in `tests/acceptance.test.ts` if you intentionally changed the rate card.
3. Run `npm test` and `npm run build` locally to confirm everything passes.
4. Commit and push your change to GitHub:
   ```bash
   git add config/params.ts
   git commit -m "Update rate card parameter"
   git push
   ```
5. Vercel automatically rebuilds and redeploys. Saved scenarios update immediately because their estimates are recalculated on every read.
