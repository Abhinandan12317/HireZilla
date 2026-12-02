# Security Architecture & Testing

## 1. Security Controls

### Authentication & Session Management
- **Session Storage (`backend/src/middleware/auth.ts`, `frontend/src/lib/api.ts`)**: Sessions use signed JWTs (`7d` expiry) stored in `HttpOnly` cookies (`hz_session`) rather than browser `localStorage` or `sessionStorage`. When cross-origin HTTPS (`COOKIE_SAME_SITE=none`, `COOKIE_SECURE=true`) is configured, cookies include the `Partitioned` (CHIPS) attribute.
- **Session Invalidation**: `hydrateAuthUser` checks the JWT `sessionVersion` against the stored user record so password resets or forced revocations invalidate active sessions.
- **Password Hashing (`backend/src/services/passwordAuth.ts`)**: Passwords use Argon2id hashing and constant-time verification (`verifyPasswordConstantTime`).
- **Admin Privilege Protection (`backend/src/routes/auth.ts`)**: Unverified email `/signup`, `/signin`, and `/login` requests targeting existing `admin` accounts or `ADMIN_BOOTSTRAP_EMAILS` are rejected with HTTP `403`. Admin sign-in requires verified Google OAuth ID tokens (`verifyGoogleIdToken`) or explicit demo preset flows.

### Transport, CORS & CSRF Protection (`backend/src/app.ts`)
- **HTTP Headers**: Disables `x-powered-by`; sets `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`; configures `trust proxy` (`1`) for accurate client IP handling behind ALBs/reverse proxies.
- **CORS**: `isOriginAllowed` restricts cross-origin credentialed requests to configured `CORS_ORIGIN`, `FRONTEND_URL`, and `APP_URL` origins (allowing arbitrary `localhost` ports only when `NODE_ENV !== "production"`).
- **CSRF Guard**: Cookie-authenticated mutating requests (`POST`, `PUT`, `PATCH`, `DELETE` without `Bearer` auth) validate `Origin` / `Referer` against `isOriginAllowed` and `isSameRequestHost`, blocking unauthorized cross-site mutations with `403`.

### File Upload Security & Path Confinement (`backend/src/services/pdfProcessor.ts`)
- **Upload Validation**: Enforces non-empty buffers, configurable max size (`RESUME_MAX_SIZE_MB`, default `5 MB`), `%PDF-` magic-byte header verification, and max page count (`RESUME_MAX_PAGES`, default `10`).
- **Path Traversal Prevention**: `readPrivateResumeFile` rejects null bytes, resolves against `config.privateStorageDir`, and requires `safePath.startsWith(baseDir + path.sep)` to prevent sibling-directory prefix collisions.
- **Signed Downloads**: Resume downloads require short-lived HMAC-signed tokens (`SIGNED_URL_SECRET`, `180s` TTL).

### Input, URL & Production Database Hardening
- **Safe External Links & Redirects**: Backend Zod schemas reject non-`http:`/`https:` schemes (`javascript:`, `data:`), frontend anchors apply `safeExternalUrl` with `rel="noopener noreferrer"`, and post-auth redirects use `sanitizeReturnTo` to block protocol-relative (`//evil.com`) and backslash redirects.
- **Fail-Closed Production Database (`backend/src/db/database.ts`, `backend/src/config.ts`)**: In `NODE_ENV=production`, startup throws immediately if `MONGODB_URI` is missing, if `SESSION_SECRET`/`SIGNED_URL_SECRET` are under 24 characters, or if MongoDB connection fails (unless `ALLOW_LOCAL_DB_FALLBACK=true` is explicitly set).
- **Prompt Defense & Interview Integrity (`backend/src/services/candidateContext.ts`, `backend/src/routes/interviews.ts`)**: Candidate text is wrapped as untrusted data (`wrapUntrustedCandidateData`), token-budgeted before Gemini calls, and interview submissions enforce `deadlineAt` expiration (`410 Gone`), question ID bounds, and `X-Interview-Session-Nonce`.

---

## 2. Test Suite (`tests/`)

Run all unit and integration suites via `npm test` (`vitest run`, Node environment):

| Test File | Scope |
| :--- | :--- |
| [`tests/security.unit.test.ts`](../tests/security.unit.test.ts) | Path traversal confinement, external URL scheme filtering, and `returnTo` open-redirect sanitization. |
| [`tests/resumeScoring.unit.test.ts`](../tests/resumeScoring.unit.test.ts) | Fixed 7-category weights, deterministic weighted score math, Gemini payload schema validation, and referral-first ranking policy. |
| [`tests/aiResilienceAndContext.unit.test.ts`](../tests/aiResilienceAndContext.unit.test.ts) | Dual-key Gemini resilience/failover, context token budgeting, prompt-injection wrapping, and deployment health reporting. |
| [`tests/authPassword.integration.test.ts`](../tests/authPassword.integration.test.ts) | Argon2id password signup/login, password reset TTLs, `sessionVersion` invalidation, and admin escalation blocking. |
| [`tests/interviewSecurity.integration.test.ts`](../tests/interviewSecurity.integration.test.ts) | Interview invitation token lifecycle, session nonces, deadline expiration, and access control boundaries. |
| [`tests/pdfAndApi.integration.test.ts`](../tests/pdfAndApi.integration.test.ts) | `%PDF-` upload validation, signed download URLs, referral-first ordering, application cap concurrency, and API integration flows. |
