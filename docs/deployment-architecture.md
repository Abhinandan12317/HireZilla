# Deployment Architecture & Engineering Decisions

This document explains the architectural choices behind HireZilla's decoupled containerization, networking model, AWS deployment topologies, and CI pipeline design.

---

## 1. Key Architectural Decisions

### Decision 1: Decoupled Frontend & Backend vs. Unified Monolith
Although local development uses a single Node process (`server.ts` on port `3000`) for developer ergonomics, production deployment splits HireZilla into two independent deployables (`frontend/` and `backend/`) while keeping `shared/` as a compile-time contract layer.

**Why this separation was chosen:**
- **Independent Scaling & Failure Isolation:** CPU- and I/O-heavy operations (PDF parsing via `pdfjs-dist`, Gemini API calls, MongoDB pooling) are isolated from static HTML/asset serving.
- **Minimal Runtime Attack Surface:** The frontend container only requires `express` and static files (`dist/`). Backend secrets (`MONGODB_URI`, `GEMINI_API_KEY_PRIMARY`, `SESSION_SECRET`, `SIGNED_URL_SECRET`) never enter the frontend container or client bundle.
- **Independent Dependency Trees:** `backend/package.json` and `frontend/package.json` have separate lockfiles, preventing native backend packages (`argon2`) or Vite build toolchains from bloating the other runtime image.

---

### Decision 2: Reverse-Proxy MPA Container (`BACKEND_URL`) vs. Cross-Origin Static Hosting (`VITE_API_BASE_URL`)

`frontend/src/lib/api.ts` supports two deployment patterns controlled by build-time vs. runtime configuration:

| Aspect | Pattern A: Frontend Reverse Proxy (`BACKEND_URL`) | Pattern B: Direct Cross-Origin (`VITE_API_BASE_URL`) |
| :--- | :--- | :--- |
| **Topology** | Browser $\rightarrow$ `frontend` (`server.mjs:5173`) $\rightarrow$ `backend` (`4000`) | Browser $\rightarrow$ S3/CloudFront (`app.domain`) & Browser $\rightarrow$ ALB (`api.domain`) |
| **Config Time** | Runtime env var (`BACKEND_URL=http://backend:4000`) | Build-time Vite env var (`VITE_API_BASE_URL=https://api.domain`) |
| **Browser Origin** | Same-origin (`/api/*` on frontend host) | Cross-origin (requires `CORS_ORIGIN` + `FRONTEND_URL`) |
| **Cookies & Auth** | Standard `HttpOnly` same-origin cookies (`SameSite=Lax`) | Cross-origin `HttpOnly` cookies (`SameSite=None; Secure; Partitioned`) |
| **CORS Preflight** | Avoided for browser calls | Triggered on custom headers / non-simple requests |
| **Best Fit** | Docker Compose, ECS + internal ALB, single-domain deployments | S3 + CloudFront static CDN + separate API domain |

**Why both are supported:**
- In containerized environments (Docker Compose / ECS), running `frontend/server.ts` with `BACKEND_URL` eliminates cross-origin cookie friction and keeps the backend off the public internet.
- For serverless static hosting on AWS S3 + CloudFront, `VITE_API_BASE_URL` lets the static MPA call a standalone backend ALB directly, backed by `COOKIE_SAME_SITE=none`, `COOKIE_SECURE=true`, and CHIPS `Partitioned` cookies in `backend/src/middleware/auth.ts`.

---

### Decision 3: Container DNS vs. Host `localhost`

A frequent source of container networking errors is confusing host loopback with container loopback:

```text
Host Machine (Browser / curl)
   └─ http://localhost:5173/api/auth/me  ──(Port mapping 5173:5173)──▶ Frontend Container
                                                                             │
   (Inside Frontend Container, localhost = frontend itself!)                 │
                                                                             │ Docker DNS: http://backend:4000
                                                                             ▼
                                                                      Backend Container (port 4000)
```

1. **Inside a container**, `127.0.0.1` / `localhost` resolves to that container's own network namespace—never a sibling container.
2. **Between containers on a shared Docker network**, Docker's embedded DNS resolves service/container names directly (e.g., `BACKEND_URL=http://backend:4000` in Compose, or `http://hirezilla-backend:4000` on a custom bridge network).
3. **Silent 404 Trap**: In `frontend/server.ts`, the `/api` proxy is conditionally mounted only when `BACKEND_URL` is non-empty:
   ```ts
   if (BACKEND_URL) {
     app.use("/api", createApiReverseProxy(BACKEND_URL));
   }
   ```
   If `BACKEND_URL` is omitted, requests to `/api/*` bypass the missing proxy, fall through to `app.get("*")`, fail `resolveMpaHtmlPath` (which returns `null` for `/api/*`), and return HTML `404 Page not found.` even though container-to-container connectivity is healthy. Checking `GET http://localhost:5173/health` (`"backendProxyConfigured": true | false`) immediately diagnoses this state.

---

### Decision 4: Keeping Backend Port `4000` Private in CI

In `docker-compose.yaml`, `backend` publishes `4000:4000` for convenient local debugging against the API directly. In `.github/workflows/ci.yml`, `docker-compose.ci.yml` overrides this with `ports: !reset []`:
- Ensures the CI smoke tests exercise the **real production request path** (client $\rightarrow$ frontend reverse proxy on `:5173` $\rightarrow$ internal `http://backend:4000` over the Compose bridge network), rather than accidentally bypassing the proxy.
- Mirrors production least-privilege network exposure where only the edge/frontend service accepts host/ingress traffic and the backend + database remain internal.

---

### Decision 5: Throwaway `mongo:7` & Compose Hardening in CI

Instead of connecting CI pipelines to a live MongoDB Atlas cluster via repository secrets:
- CI provisions an ephemeral `mongo:7` container on the Compose network (`MONGODB_URI=mongodb://mongo:27017/hirezilla_ci`), generates ephemeral 256-bit secrets with `openssl rand -hex 32`, and tears down containers and anonymous volumes (`down -v --remove-orphans`) on exit.
- `docker-compose.yaml` enforces explicit startup ordering (`mongo` healthy $\rightarrow$ `backend` healthy $\rightarrow$ `frontend` healthy) via native Node `fetch` healthchecks and `depends_on: condition: service_healthy`.

---

## 2. AWS Deployment Topologies

### Option A: S3 + CloudFront (Static MPA) + ECS Fargate / App Runner (Backend API)

1. **Backend (`backend/`)**:
   ```bash
   docker build -f backend/Dockerfile -t hirezilla-backend:latest .
   ```
   Run behind an HTTPS Application Load Balancer (e.g. `https://api.yourdomain.com`) listening on container port `4000` with:
   - `NODE_ENV=production`, `PORT=4000`
   - `FRONTEND_URL=https://app.yourdomain.com`, `CORS_ORIGIN=https://app.yourdomain.com`
   - `COOKIE_SAME_SITE=none`, `COOKIE_SECURE=true`
   - `MONGODB_URI`, `MONGODB_DB_NAME`, `ALLOW_LOCAL_DB_FALLBACK=false`
   - `SESSION_SECRET`, `SIGNED_URL_SECRET` (each $\ge 24$ chars)
   - `GEMINI_API_KEY_PRIMARY` (and optional `GEMINI_API_KEY_FALLBACK`)

2. **Frontend (`frontend/`)**:
   ```bash
   VITE_API_BASE_URL=https://api.yourdomain.com npm run build:frontend
   ```
   Sync `frontend/dist/` to S3 and attach [`frontend/aws/cloudfront-url-rewrite.js`](../frontend/aws/cloudfront-url-rewrite.js) as a CloudFront **Viewer Request** function so clean MPA routes (`/jobs/123`, `/p/slug`, `/recruiter/jobs/123/applicants`) map to their static `index.html` files without an SPA fallback.

### Option B: Dual Containers on AWS ECS / ALB (Reverse-Proxy Frontend + Private Backend)

1. Build both images from the **repository root**:
   ```bash
   docker build -f backend/Dockerfile -t hirezilla-backend:latest .
   docker build -f frontend/Dockerfile -t hirezilla-frontend:latest .
   ```
2. Place `backend` behind an internal ALB (port `4000`, not publicly exposed).
3. Configure `frontend` with `BACKEND_URL=http://<internal-backend-alb>:4000` and expose port `5173` behind the public HTTPS ALB (`https://app.yourdomain.com`).
4. Because `frontend/server.ts` proxies `/api/*` server-side, browsers stay strictly same-origin and require no cross-origin CORS preflight.
