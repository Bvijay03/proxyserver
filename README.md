# NovaProxy

A cloud-ready starter for a controlled, URL-based web proxy platform.

## Current milestone
- Next.js URL-entry interface
- FastAPI backend
- Destination allowlist and public-IP checks
- Redirect validation
- HTML-to-text preview; remote HTML is not executed in the NovaProxy origin
- Docker Compose with PostgreSQL and Redis services

**Scope note:** This is a secure-foundation prototype, not a full interactive browser proxy. It intentionally displays extracted page text. Full browsing requires a separately isolated rendering origin, URL rewriting, cookie/session handling, CSP, connection-time IP pinning, and further security review.

## Run with Docker
1. Copy `.env.example` to `.env`.
2. Set `ALLOWED_HOSTS` to exact hostnames you control or are authorized to proxy, e.g. `example.com,www.example.com`.
3. Run `docker compose up --build`.
4. Open `http://localhost:3000`.

API health: `http://localhost:8000/health`.

## Security
Do not deploy with a permissive allowlist or expose this as an unrestricted public relay. Before public launch, add connection-time DNS/IP pinning, network egress restrictions, authentication, per-user quotas, abuse reporting, privacy-conscious audit logging, and a separate untrusted-content origin. Revalidate every redirect and block private, loopback, link-local, reserved, and cloud metadata addresses.

See `docs/` for project documentation as it is added.