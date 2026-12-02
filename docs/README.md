# HireZilla Engineering Documentation

This directory documents the system architecture, deployment trade-offs, infrastructure definitions, and security controls implemented in HireZilla.

## Document Index

| Document | Scope |
| :--- | :--- |
| [Architecture Overview](architecture.md) | 3-part workspace layout, Multi-Page Application (MPA) design, backend routes/services, persistence layer, and deterministic scoring pipeline. |
| [Deployment Architecture & Decisions](deployment-architecture.md) | Why decoupled containers were chosen, reverse-proxy (`BACKEND_URL`) vs direct cross-origin (`VITE_API_BASE_URL`) modes, Docker DNS vs host `localhost`, and AWS deployment topologies. |
| [Infrastructure & Configuration Reference](infrastructure-reference.md) | Detailed breakdown of `backend/Dockerfile`, `frontend/Dockerfile`, `.dockerignore` files, `docker-compose.yaml`, `.github/workflows/ci.yml`, `cloudfront-url-rewrite.js`, `.env.example` templates, and TypeScript/Vite/Vitest configs. |
| [Security & Testing](security-and-testing.md) | Authentication, CSRF/CORS, PDF upload & path confinement, URL/redirect sanitization, fail-closed production database rules, and Vitest/Supertest suite coverage. |
