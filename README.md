# CloudWise — Problem 2 (Cloud Hackathon 2026)

## 1. Project overview

- **Project name:** CloudWise
- **Name:** `[Your Name]`
- **Roll number:** `[Your Roll Number]`
- **Problem chosen:** Problem 2 — Cloud Hackathon 2026 (Fundamental Cloud Computing, `25VA302`)
- **Summary:** Recommends cloud models, compares monthly costs, and simulates 24-hour elastic scaling.

All prices use the fictional **ABES Cloud** rate card. No real billing or payments happen.

## 2. System parameters

Every parameter, price, template, and assumption is defined in one file: **`config/params.ts`**. No rate-card number is hard-coded elsewhere.

| Parameter | Value |
|---|---|
| Target utilisation | 70% per instance |
| Minimum instances | 1 at every hour |
| Scale-up delay | 1 hour (new instance serves from the next hour) |
| Month length | 30 days (720 hours) |
| IaaS VM Small (2 vCPU, 4 GB) | ₹4/hour, 100 req/s |
| IaaS VM Medium (4 vCPU, 8 GB) | ₹8/hour, 200 req/s |
| IaaS VM Large (8 vCPU, 16 GB) | ₹16/hour, 400 req/s |
| Reserved IaaS (any size) | 40% off, billed for all 720 hours |
| PaaS app instance | ₹6/hour, 150 req/s, max +1 instance/hour |
| SaaS subscription | ₹150/user/month, unlimited capacity |
| On-premise server (= VM Large) | ₹2,40,000 over 36 months + ₹3,000/month upkeep, 400 req/s |
| Storage | ₹2/GB-month |
| Data transfer out | ₹5/GB |
| Hybrid spike threshold | peak ÷ avg req/s ≥ 2 |
| Break-even horizon | 240 months |

Formula: `needed = max(1, ceil(rps / (capacity × 0.70)))` with a `1e-9` floating-point guard.

## 3. Technical architecture

Architecture diagram: [`docs/architecture.svg`](docs/architecture.svg) (export or view directly in browser/GitHub).

| Layer | Technology | Where it runs | Service model | Why |
|---|---|---|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, Recharts | Vercel Edge / Serverless | **PaaS** | Zero server patching, automatic preview deploys from GitHub |
| Backend API | Next.js Route Handlers (`/health`, `/api/estimate`, `/api/scenarios`, `/api/scenarios/[id]`) | Vercel Serverless Functions | **PaaS** | Stateless auto-scaling per request, no idle VM cost |
| Database | PostgreSQL via `@neondatabase/serverless` | Neon Postgres (free tier) | **SaaS** (managed DBaaS) | Serverless Postgres with HTTP/TLS pooling, zero VM management |
| Source & CI | Git repository & push-triggered builds | GitHub + Vercel | **SaaS** | Free hosting, commit SHA automatically injected into `/health` |

The application is **stateless**: nothing important is stored in server memory or local disk. Scenarios store only `{ id, name, input, created_at }` and recompute all numbers on read.

## 4. Proof of zero cost

Free-tier services used by the intended deployment:

- **GitHub Free:** public/private repository hosting (₹0)
- **Vercel Hobby:** frontend and serverless API route hosting (₹0)
- **Neon Free Tier:** serverless Postgres database for saved scenarios (₹0)

Confirmation: `[Confirm after deployment: No credit/debit card was entered and no paid plan was started on any service.]`

## 5. Scaling to 800 users

- **What happens:** Higher active user counts raise SaaS cost linearly (`800 × ₹150 = ₹1,20,000/mo`). On compute-based plans (IaaS/PaaS), traffic spikes increase `needed[h]`, which adds more instances during peak hours and increases outbound data transfer and storage demand.
- **What fails first:** Under the 1-hour scale-up delay, sharp morning or evening traffic ramps cause temporary **SLA breaches** (serving instances lag behind needed instances). PaaS feels this longer than IaaS because it can only add 1 instance per hour. After deployment, database connection bursts and free-tier cold starts/quotas would bottleneck before static frontend assets.
- **How elasticity handles it:** The estimator models per-hour scaling against fixed peak capacity to avoid paying for idle overnight servers (e.g., College ERP saves 58.33% instance-hours on Small VMs). A mixed plan (small reserved base + on-demand burst) lowers peak cost further while staying flexible. For real production spikes, pre-warming before known peaks or using faster container autoscaling reduces breach windows.

## 6. Setup and API

### Local setup

```bash
npm install
cp .env.example .env.local
# Edit .env.local with your Neon DATABASE_URL and ROLL_NO
npm run test
npm run dev
```

App runs at `http://localhost:3000`.

To initialize the database table on Neon Postgres, execute [`db/schema.sql`](db/schema.sql).

### Environment variables (`.env.example`)

- `DATABASE_URL=` — Neon Postgres connection string
- `ROLL_NO=` — your student roll number returned by `GET /health`

### Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Returns `{ roll_no, problem: 2, commit }` (no DB, `no-store`) |
| `POST` | `/api/estimate` | Validates workload JSON and returns costs, scaling, breaches, and recommendation |
| `GET` | `/api/scenarios` | Lists saved scenarios (newest first) |
| `POST` | `/api/scenarios` | Validates and saves a workload, returns `{ id }` (HTTP 201) |
| `GET` | `/api/scenarios/[id]` | Fetches one scenario by UUID and recalculates its estimate |

Invalid inputs return HTTP `400` with field-level messages. Unknown scenario UUIDs return HTTP `404`. If `DATABASE_URL` is not configured, scenario endpoints return HTTP `503` while `/health`, `/`, `/how-we-decide`, and `/api/estimate` continue working normally.

## 7. Important links

- **Live demo:** `[Add Vercel URL after deployment]`
- **Health endpoint:** `[Add Vercel URL]/health`
- **GitHub repository:** https://github.com/Shouryatyagi0947/Cloud_computing_project
- **Demo video:** `[Add demo video link]`

## 8. Declaration

`[State clearly that this submission is your own work and list any AI tools used during development.]`

Example:
- Author: `[Your Name]` (`[Your Roll Number]`)
- AI tools used: `[e.g., list the assistant(s) used and what parts you reviewed, edited, and verified yourself.]`
