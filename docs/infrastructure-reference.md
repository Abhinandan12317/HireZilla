# Infrastructure & Configuration Reference

This reference documents every container definition, ignore file, Compose manifest, CI workflow, edge rewrite script, environment template, and build configuration in HireZilla.

---

## 1. Container Definitions

### `backend/Dockerfile`
Multi-stage build targeting `node:22.14.0` (~port `4000`):

- **Build Context Requirement:** Must be built from the **repository root** (`docker build -f backend/Dockerfile -t hirezilla-backend:v1 .`) because backend modules import contracts from `../shared/*`.
- **Stage 1 (`build`)**:
  - `WORKDIR /app/backend`
  - Copies `backend/package.json` and `backend/package-lock.json` first for layer caching, then runs `npm ci`.
  - Copies `backend/tsconfig.json`, `backend/src`, and `shared` into `/app/shared` so relative imports (`../../../shared/...`) resolve identically to local development.
  - Runs `npm run build` (`esbuild src/server.ts --bundle --platform=node --format=esm --packages=external --outfile=dist/server.mjs`), bundling all local TypeScript + `shared/` modules into a single ESM file while leaving `node_modules` external.
- **Stage 2 (`runtime`)**:
  - `WORKDIR /app`, `ENV NODE_ENV=production`
  - Copies `backend/package.json` and `backend/package-lock.json` and runs `npm ci --omit=dev` (excludes `esbuild`, `tsx`, `typescript`, and `@types/*`).
  - Copies only `/app/backend/dist` from `build`.
  - `EXPOSE 4000` and `CMD ["node", "dist/server.mjs"]`.

### `frontend/Dockerfile`
Multi-stage build targeting `node:22.14.0` (~port `5173`):

- **Build Context Requirement:** Must be built from the **repository root** (`docker build -f frontend/Dockerfile -t hirezilla-frontend:v1 .`) so `shared/mpaRoutes.ts` and `shared/types.ts` are accessible.
- **Stage 1 (`build`)**:
  - `WORKDIR /app/frontend`
  - Copies `frontend/package-lock.json` and `frontend/package.json`, then runs `npm ci`.
  - Copies `frontend/` to `/app/frontend` and `shared/` to `/app/shared` to preserve `../shared` relative imports.
  - Runs `npm run build` (`vite build`), outputting all 26 MPA `index.html` pages and hashed assets into `/app/frontend/dist`.
  - Compiles `frontend/server.ts` via `npx esbuild server.ts --bundle --platform=node --format=esm --packages=external --outfile=server.mjs` so runtime does not require `tsx` (a `devDependency`).
- **Stage 2 (`runtime`)**:
  - `WORKDIR /app`, `ENV NODE_ENV=production`
  - Runs `npm ci --omit=dev` (retaining `express` at runtime).
  - Copies `dist/` and `server.mjs` from `build`.
  - `EXPOSE 5173` and `CMD ["node", "server.mjs"]`.

---

## 2. `.dockerignore` Files

When invoking `docker build -f <service>/Dockerfile .`, Docker BuildKit checks `<service>/Dockerfile.dockerignore`, then falls back to `.dockerignore` at the build context root.

| File | Rules & Rationale |
| :--- | :--- |
| [`.dockerignore`](../.dockerignore) | Excludes `**/node_modules`, `**/dist`, `.git`, `**/.env`, and `**/.env.*` (with `!**/.env.ci`). Prevents local secrets and build-time `VITE_API_BASE_URL` values from leaking into images. |
| [`backend/.dockerignore`](../backend/.dockerignore) | Excludes `.env*`, `node_modules`, `dist`, `.git`, and `data` (local JSON dev database). |
| [`frontend/.dockerignore`](../frontend/.dockerignore) | Excludes `.env*`, `frontend/.env*`, `node_modules`, `dist`, `.git`, and `data`. Crucially does **not** ignore `index.html` files, which `frontend/vite.config.ts` scans recursively. |

---

## 3. Orchestration: `docker-compose.yaml`

[`docker-compose.yaml`](../docker-compose.yaml) defines two hardened services on Compose's default bridge network:

- **`backend`**:
  - Built from `backend/Dockerfile` with repo root context; tagged `hirezilla-backend:v1`.
  - Publishes `4000:4000` for local API access; loads `./backend/.env`.
  - `restart: unless-stopped`.
  - `healthcheck`: Uses Node's built-in `fetch` (`http://127.0.0.1:4000/api/health`) so no extra HTTP client (`curl`/`wget`) is required inside the container. Configured with `interval: 10s`, `timeout: 5s`, `retries: 5`, and `start_period: 20s` (allowing MongoDB connection, index creation, seeding, and initial Gemini check before failing healthchecks).
- **`frontend`**:
  - Built from `frontend/Dockerfile` with repo root context; tagged `hirezilla-frontend:v1`.
  - Publishes `5173:5173`; loads `./frontend/.env` (`BACKEND_URL=http://backend:4000`).
  - `restart: unless-stopped`.
  - `depends_on: backend: condition: service_healthy`: Delays frontend startup until `backend` passes `/api/health`.
  - `healthcheck`: Probes `http://127.0.0.1:5173/health` (`interval: 10s`, `timeout: 5s`, `retries: 5`, `start_period: 10s`).

---

## 4. CI/CD Pipeline: `.github/workflows/ci.yml`

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on pushes to `main` and all `pull_request` events across two sequential jobs:

### Job 1: `checks`
1. Checks out repository (`actions/checkout@v6`) and configures Node.js `22` with npm caching (`actions/setup-node@v6`).
2. Installs dependencies (`npm install -D esbuild` and `npm ci`).
3. Runs `npm run lint` (`tsc --noEmit`) and `npm test` (`vitest run`).

### Job 2: `docker` (`needs: checks`)
Validates the full containerized stack in isolation without external database credentials:
1. **Environment & Compose Override Generation**:
   - Generates random 32-byte hex `SESSION_SECRET` and `SIGNED_URL_SECRET` via `openssl rand -hex 32`.
   - Writes `backend/.env` (`NODE_ENV=production`, `MONGODB_URI=mongodb://mongo:27017/hirezilla_ci`, `ALLOW_LOCAL_DB_FALLBACK=false`) and `frontend/.env` (`BACKEND_URL=http://backend:4000`).
   - Writes `docker-compose.ci.yml` to:
     - Add an ephemeral `mongo:7` service with a `mongosh` `ping` healthcheck.
     - Override `backend` with `ports: !reset []` (ensuring port `4000` is **not** published on the runner host), `restart: "no"`, and `depends_on: mongo: condition: service_healthy`.
     - Override `frontend` with `restart: "no"`.
2. **Build & Database/Backend Startup**:
   - Builds images (`docker compose -f docker-compose.yaml -f docker-compose.ci.yml build`).
   - Starts `mongo` and `backend` (`up -d --wait mongo backend`).
3. **Backend Health, DB Connection & Port Isolation Assertions** (before starting `frontend`):
   - Asserts `backend` Docker health status equals `healthy`.
   - Inspects `.NetworkSettings.Ports` and fails if any `"HostPort"` binding exists on `backend`.
   - Executes `fetch('http://127.0.0.1:4000/api/health')` inside `backend` and asserts `status === 'ok'` and `dbMode === 'mongodb'`.
   - Executes `mongosh` inside `mongo` to verify `hirezilla_ci.users.countDocuments() >= 1` (proving `ensureSeedData()` wrote to MongoDB).
4. **Frontend Startup & Proxied Smoke Tests**:
   - Starts `frontend` (`up -d --wait frontend`) after backend verification succeeds.
   - Verifies through `http://localhost:5173`:
     - `/health` contains `"backendProxyConfigured":true`
     - `/api/health` contains `"dbMode":"mongodb"`
     - `/api/auth/me` contains `"authConfig"`
     - `/api/public/jobs` contains `"jobs"`
5. **Diagnostics & Cleanup**:
   - Prints `docker compose ... logs` on failure.
   - Runs `docker compose ... down -v --remove-orphans` and deletes temporary CI files under `if: always()`.

---

## 5. AWS Edge Routing: `frontend/aws/cloudfront-url-rewrite.js`

[`frontend/aws/cloudfront-url-rewrite.js`](../frontend/aws/cloudfront-url-rewrite.js) is an ES5-compatible CloudFront Function (`viewer-request` trigger) for Option A (S3 + CloudFront static hosting). It leaves `/assets/*` and extensioned files untouched, maps exact paths and dynamic regex routes (`/jobs/:id`, `/p/:slug`, `/interview/:token`, `/recruiter/jobs/:id/*`, etc.) to their `/.../index.html` key in S3, and preserves `404` behavior for unknown paths.

---

## 6. Environment Templates & Build Configs

### Environment Templates
- [`.env.example`](../.env.example): Full-stack reference covering AI keys & resilience (`AI_REQUEST_TIMEOUT_MS`, `AI_MAX_RETRIES`, `AI_MAX_CONTEXT_TOKENS`, `AI_MAX_OUTPUT_TOKENS`), Auth (`AUTH_PASSWORD_ENABLED`, `GOOGLE_CLIENT_ID`, `ADMIN_BOOTSTRAP_EMAILS`), Ports & URLs (`BACKEND_PORT`, `APP_URL`, `FRONTEND_URL`, `CORS_ORIGIN`, `VITE_API_BASE_URL`, `BACKEND_URL`), Database (`MONGODB_URI`, `MONGODB_DB_NAME`, `ALLOW_LOCAL_DB_FALLBACK`), Security (`SESSION_SECRET`, `SIGNED_URL_SECRET`, cookie flags), and PDF limits.
- [`backend/.env.example`](../backend/.env.example): Standalone backend container template (`PORT=4000`, `NODE_ENV=production`, `COOKIE_SAME_SITE="none"`, `COOKIE_SECURE="true"`, `ALLOW_LOCAL_DB_FALLBACK="false"`).
- [`frontend/.env.example`](../frontend/.env.example): Standalone frontend template (`PORT=5173`, `VITE_API_BASE_URL`, `BACKEND_URL`).

### Package & Compiler Configurations
- **TypeScript**:
  - [`tsconfig.json`](../tsconfig.json): Root `noEmit` check across `server.ts`, `vite.config.ts`, `shared/`, `backend/src/`, `frontend/src/`, `frontend/server.ts`, `frontend/vite.config.ts`, and `tests/`.
  - [`backend/tsconfig.json`](../backend/tsconfig.json): Strict ES2022 Node types covering `src/**/*.ts` and `../shared/**/*.ts`.
  - [`frontend/tsconfig.json`](../frontend/tsconfig.json): Strict ES2022 DOM/Vite types covering `src/**/*.ts(x)`, `../shared/**/*.ts`, `server.ts`, and `vite.config.ts`.
- **Vite & Vitest**:
  - [`vite.config.ts`](../vite.config.ts): Root Vite config used by `server.ts` (`root: "frontend"`, `outDir: "dist"`, copies `frontend/src/assets`, respects `DISABLE_HMR`).
  - [`frontend/vite.config.ts`](../frontend/vite.config.ts): Standalone frontend Vite config (`outDir: "frontend/dist"`, dev `/api` proxy to `BACKEND_URL || "http://localhost:4000"`, MPA dev middleware using `resolveMpaHtmlPath`).
  - [`vitest.config.ts`](../vitest.config.ts): Node-environment test runner targeting `tests/**/*.test.ts` with `@` alias mapped to repository root.
