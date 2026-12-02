# Architecture Overview

## 1. Workspace Organization

HireZilla is structured into three core modules (`frontend/`, `backend/`, `shared/`) plus a root unified development orchestrator (`server.ts`) and test suite (`tests/`):

```text
HireZilla/
├── backend/
│   ├── src/
│   │   ├── app.ts              # Express app factory, security middleware, CORS, CSRF, route mounting
│   │   ├── config.ts           # Environment normalization & production startup validation
│   │   ├── server.ts           # Standalone backend HTTP entrypoint (port 4000)
│   │   ├── db/database.ts      # MongoDB repositories + dev/test LocalJsonStore fallback
│   │   ├── middleware/auth.ts  # JWT session cookie/Bearer hydration, Google ID token verification
│   │   ├── routes/             # Domain REST routers (auth, jobs, applications, interviews, admin, etc.)
│   │   └── services/           # AI, scoring, PDF extraction, resilience, email, audit, seeding
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── entries/            # 23 dedicated MPA entry modules
│   │   ├── pages/              # React page components
│   │   ├── components/         # Shared UI primitives (Layout, StatusBadge, Toast, ConfirmDialog)
│   │   ├── context/            # AuthContext (session hydration via /api/auth/me)
│   │   └── lib/                # apiRequest wrapper, mountPage helper, safe navigation
│   ├── aws/
│   │   └── cloudfront-url-rewrite.js  # CloudFront viewer-request function for S3 static MPA hosting
│   ├── server.ts               # Standalone Express static MPA server + optional /api reverse proxy
│   ├── vite.config.ts          # Multi-input Rollup discovery across frontend/**/index.html
│   ├── Dockerfile
│   └── package.json
├── shared/
│   ├── constants.ts            # Brand metadata, 7 scoring weights, package entitlements, tie reasons
│   ├── mpaRoutes.ts            # Canonical URL-to-HTML route resolver shared by dev & prod servers
│   └── types.ts                # Shared domain contracts across frontend, backend, and tests
├── server.ts                   # Unified local orchestrator (Express API + Vite MPA middleware on :3000)
└── tests/                      # Unit and integration tests (Vitest + Supertest)
```

### Why Separate `package.json` Files?
- **Root `package.json`**: Contains full-stack dev tooling (`tsx`, `vitest`, `supertest`, `typescript`, `vite`) for running `npm run dev`, `npm run lint`, and `npm test` locally.
- **`backend/package.json`**: Contains only backend runtime dependencies (`express`, `mongodb`, `@google/genai`, `argon2`, `pdfjs-dist`, `multer`, `zod`, etc.) and backend build scripts (`esbuild` -> `dist/server.mjs`).
- **`frontend/package.json`**: Contains UI libraries (`react`, `react-dom`, `lucide-react`, `motion`) and `express` for `frontend/server.ts`.

Keeping independent `package.json` and `package-lock.json` manifests allows each container image to install only its own dependency tree with `npm ci` without pulling backend native dependencies (like `argon2` or `pdfjs-dist`) into the frontend container or UI build tools into the backend container.

---

## 2. Multi-Page Application (MPA) Design

Unlike typical React SPAs that bundle a single `index.html` and rely on client-side `react-router-dom` with a wildcard `/* -> /index.html` fallback, HireZilla uses **Vite MPA mode** (`appType: "mpa"`):

1. **Static Entry Discovery**: `frontend/vite.config.ts` runs `collectHtmlInputs(__dirname)` to find every `index.html` under `frontend/` (excluding `node_modules`, `dist`, and `aws`), generating isolated HTML + chunked JS/CSS outputs in `frontend/dist/`.
2. **Explicit Route Mapping (`shared/mpaRoutes.ts`)**:
   - `resolveMpaHtmlPath(rawPathname)` maps static paths (`/`, `/jobs`, `/login`, `/signup`, `/admin`, `/student/dashboard`, `/recruiter/dashboard`, etc.) and parameterized paths (`/jobs/:id`, `/jobs/:id/apply`, `/p/:slug`, `/interview/:token`, `/recruiter/jobs/:id/applicants`, etc.) to their dedicated `index.html` document.
   - Paths starting with `/api/`, `/src/`, `/assets/`, `/@`, `/node_modules/`, or containing a file extension return `null`.
   - Unknown routes return HTTP `404` rather than silently serving an SPA shell.
3. **Shared Parity Across Environments**:
   - **Local unified dev (`server.ts`)**: Rewrites GET paths using `resolveMpaHtmlPath` before passing to Vite middleware.
   - **Standalone frontend container (`frontend/server.ts`)**: Serves `dist/` static assets and resolves HTML routes via `resolveMpaHtmlPath`.
   - **AWS S3 + CloudFront (`frontend/aws/cloudfront-url-rewrite.js`)**: Mirrors the exact same route map as an edge viewer-request function.

---

## 3. Backend Request Lifecycle & Services

### Request Pipeline (`backend/src/app.ts`)
1. **Hardening headers**: Disables `x-powered-by`; sets `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`; configures `trust proxy = 1`.
2. **Tracing**: `attachRequestId` assigns or forwards `x-request-id` on every request and response.
3. **CORS**: Evaluates `Origin` via `isOriginAllowed` against `CORS_ORIGIN`, `FRONTEND_URL`, `APP_URL`, and `localhost` (non-production only), with `credentials: true`.
4. **Cookie CSRF Protection**: Cookie-authenticated mutating requests (`POST`, `PUT`, `PATCH`, `DELETE` without `Bearer` auth) must come from an allowed `Origin`/`Referer` or the same request host.
5. **Auth Hydration**: `hydrateAuthUser` parses `hz_session` cookie (or `Authorization: Bearer`) and verifies JWT signature and `sessionVersion` against the database.
6. **Domain Routers**:
   - `/api/health` — Service readiness, database mode (`mongodb` | `local_file` | `memory`), and cached Gemini health report.
   - `/api/auth` (`authRouter`) — Passwordless/Argon2id signup & login, password reset, Google OAuth, demo presets, role selection, `/me`, logout.
   - `/api` (`dashboardRouter`, `companiesRouter`, `portfoliosRouter`, `jobsRouter`, `applicationsRouter`, `interviewsRouter`, `adminRouter`).

### Data Persistence (`backend/src/db/database.ts`)
- **Production (`NODE_ENV=production`)**: Requires `MONGODB_URI` and connects using the official `mongodb` driver, creating unique and compound indexes via `ensureMongoIndexes()`. Fails closed on connection errors unless `ALLOW_LOCAL_DB_FALLBACK=true` is explicitly set.
- **Development / Test**: Falls back to `LocalJsonStore` (`data/hirezilla-db.json` with atomic write-via-rename in dev, or ephemeral in-memory store when `NODE_ENV=test` / `VITEST`).
- **Concurrency Safety**: `db.atomicCreateApplication` uses per-job async locking (`withJobLock`) plus MongoDB conditional `findOneAndUpdate` (`applicationCount < applicationCap`) to prevent race conditions on job application caps.

### Resume Screening & AI Pipeline
- **Upload & Extraction (`pdfProcessor.ts`)**: Enforces `%PDF-` magic bytes, byte size limits (`RESUME_MAX_SIZE_MB`, default 5 MB), page limits (`RESUME_MAX_PAGES`, default 10), and minimum extracted text thresholds via `pdfjs-dist`.
- **Deterministic Weighted Scoring (`atsScoring.ts`, `shared/constants.ts`)**: Gemini extracts structured evidence and integer category scores (`0..100`) validated strictly against `GeminiResumeEvaluationSchema`. The backend—not the LLM—computes the final weighted score (`RESUME_WEIGHTS`, `qualificationThreshold: 60`) and qualification status (`qualified` vs `not_qualified`).
- **AI Resilience (`aiResilience.ts`, `aiHealth.ts`)**: Supports dual Gemini API keys (`GEMINI_API_KEY_PRIMARY` + `GEMINI_API_KEY_FALLBACK`), bounded timeouts (`AI_REQUEST_TIMEOUT_MS`), retry limits (`AI_MAX_RETRIES`), and token budgeting (`candidateContext.ts`).
