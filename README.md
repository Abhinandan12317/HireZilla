# HireZilla

AI-assisted recruitment and candidate evaluation platform built with a decoupled React Multi-Page Application (MPA) frontend, an Express/TypeScript REST API, and MongoDB persistence.

HireZilla structures hiring around evidence-based evaluation rather than manual resume triage: recruiters define job-specific rubrics, candidates upload validated PDF resumes and build shareable skill portfolios, and the backend coordinates deterministic weighted resume screening, tie-breaking workflows, and AI-assisted technical text interviews.

---

## Core Capabilities

- **Recruiter Workspace:** Company onboarding, job posting management, dynamic job evaluation profiles, applicant ranking, tie-resolution workflows with audit trails, and interview report review.
- **Candidate Workspace:** Student portfolio builder (`/p/:slug`), job discovery, one-click/resume-backed applications, and tokenized AI technical interviews.
- **Evidence-Driven Resume Pipeline:** Server-side PDF validation (`%PDF-` magic bytes, page/size bounds, `pdfjs-dist` text extraction), Gemini-powered category evidence extraction, and deterministic backend weighted scoring across 7 fixed categories (`P1-v1` rubric).
- **Security & Access Control:** `HttpOnly` JWT session cookies, Argon2id password hashing, optional Google OAuth ID token verification, `Origin`/`Referer` CSRF protection, path-confined private resume storage with HMAC-signed download URLs, and fail-closed production database configuration.

---

## Architecture at a Glance

```text
HireZilla/
├── backend/                 # Standalone Express REST API, MongoDB repo, PDF & Gemini services
├── frontend/                # Standalone Vite MPA (26 static HTML entrypoints) + reverse-proxy server
├── shared/                  # Shared TypeScript contracts, scoring weights, and MPA route map
├── tests/                   # Vitest + Supertest unit and integration test suites
├── docs/                    # Architecture decisions, deployment guides, and infra reference
├── docker-compose.yaml      # Hardened local multi-container orchestration
└── server.ts                # Unified local development server (Express API + Vite MPA middleware)
```

The frontend and backend are intentionally decoupled so they can run either behind the frontend container's same-origin `/api/*` reverse proxy (`BACKEND_URL`) or across separate origins (`VITE_API_BASE_URL` + `CORS_ORIGIN`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 19, TypeScript, Tailwind CSS v4, Vite 8 (MPA mode), Motion, Lucide Icons |
| **Backend** | Node.js 22, Express 4, TypeScript, Zod, `esbuild` |
| **Database** | MongoDB 7+ (`mongodb` driver; dev/test local JSON fallback) |
| **AI & Documents** | Google GenAI SDK (`@google/genai`), `pdfjs-dist`, Multer |
| **Auth & Security** | `argon2`, `jsonwebtoken`, `google-auth-library`, `express-rate-limit` |
| **Testing & CI** | Vitest, Supertest, Docker, Docker Compose, GitHub Actions |

---

## Quick Start

### Option 1: Unified Local Development

```bash
npm install
cp .env.example .env
npm run dev
```

`npm run dev` starts `server.ts` on `http://localhost:3000`, serving the Express API alongside Vite MPA middleware. When `MONGODB_URI` is omitted in development, HireZilla uses a local JSON store under `data/`.

### Option 2: Multi-Container Docker Compose

1. Create environment files from templates:
   ```bash
   cp backend/.env.example backend/.env
   cp frontend/.env.example frontend/.env
   ```
2. Set `BACKEND_URL=http://backend:4000` in `frontend/.env` (leave `VITE_API_BASE_URL` unset) and configure `MONGODB_URI`, `SESSION_SECRET`, and `SIGNED_URL_SECRET` in `backend/.env`.
3. Build and start the stack:
   ```bash
   docker compose up -d --build
   ```
   `frontend` waits for `backend` to pass its `/api/health` check before starting and serves the application at `http://localhost:5173`.

---

## Verification Commands

```bash
npm run lint     # Type-check root, backend, frontend, shared, and tests
npm test         # Run Vitest unit & integration suites
```

---

## Documentation

Detailed architectural decisions, deployment blueprints, security controls, and file-by-file infrastructure references live in [`docs/`](docs/README.md):

- [Architecture Overview](docs/architecture.md) — Workspace separation, MPA routing, domain modules, and scoring pipeline.
- [Deployment Architecture & Decisions](docs/deployment-architecture.md) — Container networking, reverse-proxy vs cross-origin trade-offs, and AWS deployment topologies.
- [Infrastructure & Configuration Reference](docs/infrastructure-reference.md) — Complete documentation of Dockerfiles, `.dockerignore` files, `docker-compose.yaml`, GitHub Actions CI, CloudFront rewrites, and `.env` / build configs.
- [Security & Testing](docs/security-and-testing.md) — Implemented security controls and test suite coverage.

---

## License

This project is licensed under the [MIT License](LICENSE).

