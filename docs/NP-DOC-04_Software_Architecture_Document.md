# NP-DOC-04 — Software Architecture Document (SAD)

| Field | Value |
|---|---|
| Document ID | NP-DOC-04 |
| Version | 1.0 |
| Status | Architecture baseline for review |
| Date | 7 December 2026 |
| Project | NovaProxy |
| Related baselines | NP-DOC-01 Project Charter; NP-DOC-02 Software Requirements Specification; NP-DOC-03 Project Management Plan |
| Delivery model | Solo developer with AI assistance; 12-week MVP; cost-conscious single-region cloud deployment |

> **Architecture principle:** security controls are release requirements, not schedule trade-offs.

## 1. Purpose and scope

This Software Architecture Document defines the logical, runtime, deployment, data, API, security and operational architecture for the NovaProxy MVP. It translates the approved project direction into an implementable design sized for one developer over the approved 12-week plan.

This document is a design baseline. It is not evidence that every control is already implemented in the starter repository. Requirements marked **MUST** are mandatory before the related capability is exposed.

### 1.1 Product definition

NovaProxy is a browser-based application in which a visitor submits an HTTP/HTTPS URL. The server validates the destination against policy, retrieves supported content through a controlled outbound fetch path, transforms the response where required, and presents it in a browser context isolated from NovaProxy's application and administrative origins.

The MVP is deliberately limited to an explicit destination allowlist and a tested compatibility profile. NovaProxy is not a VPN, residential/rotating proxy network, anonymity product, open relay, or a mechanism to bypass paywalls, CAPTCHAs, geo-controls, anti-bot systems or destination access restrictions.

### 1.2 Architecture goals

- Provide a clear, secure path from URL submission to supported proxied content.
- Prevent the fetch service from reaching private, loopback, link-local, multicast, reserved, metadata or internal control-plane addresses.
- Ensure the actual network connection uses an IP address that passed validation.
- Keep remote active content outside the NovaProxy application origin and its credentials/storage.
- Bound request, response, redirect, concurrency and time resources.
- Remain operable by one developer on a cost-conscious VPS.
- Prefer a modular monolith and a small number of deployable components over premature microservices.

### 1.3 Out of scope for MVP

- Arbitrary internet-wide destinations or an unrestricted public relay.
- Residential IP pools, rotating third-party egress or device-level VPN tunnelling.
- Guaranteed compatibility with all websites, streaming services, banking sites, WebSockets or service-worker-heavy applications.
- Bypassing access controls, paywalls, CAPTCHAs or anti-bot defenses.
- Billing, subscriptions, multi-region routing, high availability and advanced analytics.
- Persistent browsing history or page-body retention by default.

## 2. Approved constraints and assumptions

- One developer owns design, implementation, tests, deployment and operations, with AI assistance subject to human review.
- Planning capacity is approximately 25–35 focused hours per week for 12 weeks; dates are estimates, not a guarantee.
- Initial hosting is a single-region Linux VPS using Docker Compose.
- PostgreSQL and Redis are included as architectural options, but may be deferred if the MVP has no corresponding durable or ephemeral state requirement.
- Secrets are injected at runtime and never committed to source control.
- Destination terms, applicable law, privacy notice and acceptable-use rules must be reviewed before public exposure.
- If schedule pressure arises, reduce the supported-site set or defer active JavaScript; do not weaken SSRF, DNS pinning, egress or origin-isolation controls.

## 3. Architecture drivers and quality attributes

| Priority | Attribute | Architecture response |
|---|---|---|
| Critical | Security | URL policy, full A/AAAA validation, connection-time IP pinning, redirect revalidation, origin isolation and network egress filtering |
| High | Reliability | Explicit timeouts, byte caps, cancellation, health checks, backups and rollback |
| High | Maintainability | Typed contracts, modular backend, configuration-driven policy, ADRs and automated tests |
| High | Compatibility | Tested subset of sites/resources and deterministic unsupported-content errors |
| Medium | Performance | Streaming, connection pooling, conservative caching and measurement before optimization |
| Medium | Cost | Single-region VPS, open-source stack, bandwidth limits and alerts |

## 4. System context

### 4.1 External actors and systems

| Actor/system | Interaction | Trust treatment |
|---|---|---|
| Visitor browser | Uses UI, submits URL and views content | Untrusted client; all policy enforced server-side |
| Application origin | Hosts landing page and controls | Trusted application surface |
| Isolated content origin | Delivers proxied remote content | Hostile-content zone; no application credentials or shared storage |
| Destination website | Receives outbound requests and returns content | External and untrusted |
| VPS/cloud provider | Hosts containers, network and volumes | Infrastructure boundary; minimize exposed ports and privileges |
| Operator/developer | Deploys and configures policy | Privileged identity; protect deployment access and secrets |

### 4.2 High-level architecture

```mermaid
flowchart TD
    B[Visitor Browser] -->|HTTPS| UI[Next.js Web UI]
    UI -->|URL submission| API[FastAPI Public API]
    API --> P[Policy and Session Layer]
    P --> D[DNS Resolver and IP Classifier]
    D --> T[Pinned HTTP Transport]
    T --> R[Redirect Controller]
    R --> G[Response Gate]
    G --> C[Content Adapter / URL Rewriter]
    C --> V[Isolated Content Delivery Origin]
    V -->|isolated content| B
    API --> DB[(PostgreSQL: durable metadata)]
    API --> REDIS[(Redis: ephemeral state)]
    API --> OBS[Logs, Metrics and Health]
    T -->|approved public egress only| EXT[Approved Destination]
    EXT --> T
```

The diagram shows logical responsibilities, not a claim that every component currently exists in code. In the MVP, most backend responsibilities should remain modules inside one FastAPI application.

### 4.3 Runtime request sequence

1. Visitor enters an absolute HTTP/HTTPS URL. Client-side validation is for usability only.
2. The UI submits the URL to the versioned API over HTTPS.
3. The API validates the schema, size, request origin/CSRF conditions where applicable, and rate limits.
4. Policy code canonicalizes the hostname and checks scheme, port and exact allowlist boundaries.
5. DNS code resolves all A and AAAA answers and classifies every returned address.
6. The transport connects to a validated IP directly while preserving the original hostname for TLS SNI, certificate verification and HTTP Host.
7. Redirects are handled manually. Every Location target goes through the complete URL, allowlist, DNS and IP validation process again.
8. The response gate enforces status, header, content-type, byte, decompression and time budgets.
9. The content adapter transforms only supported HTML/CSS/resource patterns and removes unsafe or origin-sensitive headers.
10. Content is delivered from the isolated content site using a scoped, opaque, short-lived session/resource handle.
11. Subsequent navigation and resource fetches pass through the same controlled path.

### 4.4 Data-flow summary

| Flow | Data | Allowed path | Prohibited path |
|---|---|---|---|
| DF-01 URL intake | URL and minimal request metadata | Browser → UI → API → policy | Client directly selecting backend socket/IP |
| DF-02 DNS validation | Hostname and A/AAAA results | Proxy resolver → IP classifier | Validating one answer then resolving again at connect time |
| DF-03 outbound fetch | Method and bounded headers/body | Pinned transport → approved public destination | Fetch service → private/internal/metadata network |
| DF-04 response | Status, selected headers and bounded body | Response gate → content adapter | Blind raw header/body pass-through |
| DF-05 browser delivery | Transformed document/resources | Isolated content origin → browser | Remote content → app cookies, storage or admin APIs |
| DF-06 state | Policy, session and quota metadata | API services → PostgreSQL/Redis | Remote page code → database/cache |
| DF-07 operations | Request ID, outcome, timings and byte counts | Services → redacted observability | Secrets, cookies or full sensitive URLs in routine logs |

## 5. Component architecture

### 5.1 Deployable components

| Component | Responsibility | MVP technology |
|---|---|---|
| Web UI | URL entry, loading/error states, result shell and navigation controls | Next.js, React, TypeScript, Tailwind |
| Public API | Request validation, session creation and response shaping | FastAPI, Pydantic |
| Policy service | Canonical URL, allowlist, scheme/port and quotas | Python module |
| DNS/IP safety service | Resolve A/AAAA and classify all answers | Python resolver and IP classification |
| Pinned HTTP transport | Connect to approved IP while preserving TLS identity | HTTPX with controlled custom transport/resolver adapter |
| Redirect controller | Manual redirects, hop budget and per-hop validation | Python module |
| Response gate | Header/content-type/size/time/concurrency controls | Streaming response layer |
| Content adapter | HTML/CSS parsing, URL rewriting and sanitization | Standards-aware parsers |
| Content delivery | Isolated origin, scoped token and resource delivery | Separate host/site routed through reverse proxy |
| PostgreSQL | Durable policy/audit metadata if required | PostgreSQL |
| Redis | TTL session data, counters and short-lived metadata | Redis |
| Operations | Logs, metrics, health, backups and alerts | Structured logs and VPS/provider monitoring |

### 5.2 Recommended backend package layout

```text
backend/app/
  main.py
  api/v1/
  core/config.py
  policy/
    url_normalization.py
    allowlist.py
    destination_policy.py
  network/
    dns.py
    ip_policy.py
    pinned_transport.py
  proxy/
    redirects.py
    response_limits.py
    headers.py
  content/
    html.py
    css.py
    resources.py
  sessions/
  storage/
    postgres/
    redis/
  observability/
tests/
  unit/
  integration/
  security/
```

### 5.3 Dependency direction

API handlers call application services. Application services depend on policy, proxy, content and repository interfaces. Low-level network and storage adapters implement those interfaces. The proxy engine must not depend on FastAPI request objects. The content adapter must not access application secrets or privileged repositories.

Keep the backend as a modular monolith for MVP. Extract services only when measured scaling, team ownership or security isolation requirements justify the operational overhead.

## 6. Proxy engine and outbound network security

### 6.1 URL and destination policy

The server MUST:

1. Accept only absolute `http` and `https` URLs.
2. Reject `file:`, `ftp:`, `gopher:`, `data:`, `javascript:`, `ws:`, custom schemes and malformed authorities.
3. Reject embedded username/password credentials and ambiguous URL forms.
4. Normalize hostname case, trailing dot, IDNA representation and IP literal syntax before policy evaluation.
5. Match allowlist entries on canonical hostname boundaries, never naive substring matching. Allowing `example.com` must not allow `example.com.attacker.invalid`.
6. Apply explicit allowed ports, normally 80 and 443 unless a reviewed destination-specific exception exists.
7. Reject IP literals unless individually approved and processed through the same IP classification and pinning path.
8. Bound URL length, request method, request headers and request body. Prefer GET/HEAD for the initial MVP.
9. Create a request context containing request ID, session scope, canonical hostname, policy version and deadline.

### 6.2 DNS validation and connection-time IP pinning

**A pre-fetch DNS lookup is not sufficient.** If the HTTP client resolves the hostname again when opening the socket, DNS rebinding or a time-of-check/time-of-use race can redirect the connection to a prohibited address.

The actual socket MUST connect to an address from the validated DNS answer set. The original hostname must still be used for TLS SNI, certificate hostname verification and the HTTP Host header.

| Control | Required behavior |
|---|---|
| Complete resolution | Resolve both A and AAAA; do not silently ignore a family, truncated answer or excessive answer set |
| Mixed-answer policy | If any returned address is prohibited, reject the hostname for that request rather than selecting only a public answer |
| Address classification | Reject private, loopback, link-local, multicast, reserved, unspecified, documentation-only and provider-specific metadata/control-plane ranges; normalize IPv4-mapped IPv6 |
| Connection pinning | Connect directly to a validated IP; preserve hostname for TLS verification; assert actual socket peer address |
| Connection pooling | Scope pools by hostname, port, pinned IP and policy context; do not reuse a connection across incompatible policy contexts |
| Implicit proxy settings | Disable inherited HTTP_PROXY/HTTPS_PROXY/ALL_PROXY unless a separately trusted egress proxy is explicitly designed |
| DNS cache | Cache validated answers only for bounded TTL; revalidate on expiry and on every redirect |
| Failure behavior | Fail closed on timeout, malformed answers, unsupported family or inability to prove the connected peer |

**Implementation caveat:** HTTPX's default hostname-based behavior must not be assumed to provide connection pinning. Select a transport implementation that can connect to the validated IP while preserving TLS hostname verification. Integration tests must inspect the actual connected peer address. Do not claim this requirement is met by a DNS lookup performed before an ordinary HTTPX request.

### 6.3 Redirect handling

- Disable automatic redirect following.
- Support only explicitly approved redirect status codes.
- Use a small hop limit (initial proposal: five) and one total request deadline.
- Resolve relative Location values against the current URL.
- Re-run scheme, port, allowlist, DNS and IP checks for every hop.
- Never carry Authorization, Cookie, Proxy-Authorization or other sensitive headers across origins.
- Reject redirect loops, malformed locations, disallowed ports and prohibited protocol downgrades.
- Do not log full query strings by default.

### 6.4 Resource limits

Initial values below are proposals for testing and configuration, not performance guarantees.

| Limit | Starting policy |
|---|---|
| Methods | GET and HEAD initially |
| Connect timeout | 3–5 seconds |
| Read inactivity timeout | 10–15 seconds |
| Total request deadline | 30 seconds default |
| Redirect count | Maximum 5 |
| HTML body | Initial hard cap 5 MiB |
| Static resource | Initial hard cap 10 MiB per resource |
| Decompression | Cap compressed and decompressed bytes; enforce expansion and CPU/time budgets |
| Concurrency | Global and per-session semaphores |
| Headers | Explicit allowlist; strip hop-by-hop and unsafe headers |
| Retries | No blind retry for non-idempotent requests; narrowly scoped retry for safe connection failures only |

All streams must be cancellable. Limits must be enforced while reading, not only after the entire response is buffered.

## 7. Isolated content delivery and rendering

### 7.1 Origin separation

Use two distinct sites. Prefer a separate registrable domain for untrusted content, for example:

- Application: `https://app.novaproxy.example`
- API: `https://api.novaproxy.example` (optional split)
- Content: `https://novaproxy-content.example`

A different path on the same origin is not isolation. A sibling subdomain alone may still share parent-domain cookies if cookies are scoped broadly. Do not set application cookies with a broad `Domain=` attribute.

| Surface | Purpose | Cookie/storage policy |
|---|---|---|
| Application site | UI, account/admin features if added | Host-only Secure/HttpOnly cookies where needed; SameSite; no broad parent-domain cookie |
| API site/path | JSON control API | Restrictive CORS; CSRF controls for cookie-authenticated operations |
| Content site | Untrusted transformed HTML/CSS/resources | No app cookies, authentication cookies or shared storage; short-lived scoped opaque tokens only if unavoidable |

### 7.2 Browser isolation controls

- Serve proxied documents only from the isolated content site; never inject remote HTML into the application DOM.
- Use a sandboxed iframe. Start with the most restrictive sandbox and add permissions only when a tested requirement proves they are needed.
- Apply restrictive CSP with default-deny behavior and narrowly scoped script, style, image, font, frame, form, connect and base URI rules.
- Set `X-Content-Type-Options: nosniff` and a deliberate `Referrer-Policy`.
- Configure frame-ancestors to permit only the intended NovaProxy application embedding context.
- Strip or rewrite `Set-Cookie`, `Location`, `Content-Security-Policy`, `Service-Worker-Allowed`, `Clear-Site-Data` and other origin-sensitive headers under an explicit compatibility policy.
- Block or defer service workers, WebSockets, downloads, popups, file access, camera/microphone, geolocation and clipboard permissions in MVP.
- Never expose backend API keys, environment variables, admin endpoints, internal hostnames or privileged tokens to remote scripts.
- Use opaque, unguessable, short-lived session/resource identifiers bound to a session and destination scope.

### 7.3 HTML, CSS and resource rewriting

1. Parse HTML with a standards-aware parser; do not rely on regular expressions as the primary parser.
2. Resolve relative URLs against the source document URL.
3. Route rewritten resources through the same destination policy and pinned-fetch pipeline.
4. Rewrite supported links, forms, images, srcset and stylesheet references to the isolated delivery endpoint.
5. Rewrite CSS `url()` and `@import` references using a CSS parser or conservative tokenizer.
6. Remove or neutralize meta refresh, unsafe base href, event-handler attributes, javascript URLs, dangerous form actions and unsupported embedding elements.
7. Prefer static HTML with scripts disabled for the earliest MVP. Enabling remote scripts is a separate high-risk milestone.
8. Fail safely with a clear unsupported-content response when transformation cannot be performed within the supported profile.

### 7.4 Cookies and sessions

Destination cookies are scoped to the destination's origin, while the browser interacts with NovaProxy's isolated content site. For MVP, use a server-managed per-proxy-session cookie jar with domain/path/secure/expiry enforcement and no cross-session sharing. The browser receives only an opaque scoped session handle, never raw destination cookies. Strip destination Set-Cookie from delivered responses and never forward NovaProxy application cookies upstream. Authentication-heavy sites may remain unsupported.

### 7.5 Compatibility envelope

| Feature | MVP policy |
|---|---|
| Basic HTML and static assets | Support after transformation and security tests |
| JavaScript-heavy sites | Disabled or tightly constrained initially |
| Service workers | Unsupported |
| WebSockets/streaming | Unsupported unless separately designed |
| Downloads/uploads/forms | Disabled or tightly constrained initially |
| Third-party embeds/cross-origin frames | Block by default; documented exceptions only |
| Origin-bound login flows | Best-effort; no universal compatibility promise |

## 8. Data architecture

### 8.1 Data minimization

- Store configuration and minimal operational metadata; avoid full page bodies or browsing history by default.
- Separate durable records from short-lived operational state.
- Avoid collecting destination credentials.
- Apply TTLs to sessions, quotas, cache entries and temporary resource mappings.
- Define retention and deletion periods before public launch.

### 8.2 PostgreSQL logical model

PostgreSQL may be deferred for a controlled prototype if policy is static configuration and no persistent accounts/audit records are needed. Before public operation, decide whether durable policy history and audit records are required.

| Entity | Purpose and representative fields | Constraints |
|---|---|---|
| `proxy_policy` | `policy_id`, version, allowed_hosts, allowed_ports, content_profile, enabled, created_at | Versioned operator-managed policy |
| `proxy_session` (optional) | session_id_hash, created_at, expires_at, status, policy_version, quota_profile | Store token hash where feasible; short retention |
| `request_audit` (minimal) | request_id, session_id_hash, host, outcome_code, status_class, duration_ms, bytes, created_at | No full URL/query by default; bounded retention |
| `operator_change` (optional) | change_id, actor, action, policy_version, timestamp | Audit allowlist/config changes; no secrets |

Use migrations, parameterized queries, least-privilege database roles and private networking.

### 8.3 Redis logical model

Redis is for ephemeral state, not a security boundary.

| Key family (illustrative) | Value | TTL/notes |
|---|---|---|
| `rl:{scope}:{window}` | Rate counter | Short rolling window; atomic increment/expiry |
| `sess:{opaque_id}` | Session state, policy version, expiry and quota | Short TTL; minimize sensitive fields |
| `dns:{hostname}:{resolver}` | Validated DNS metadata | Bounded TTL; do not use stale prohibited answers |
| `cache:{policy}:{url_hash}` | Optional safe cache entry | Disabled by default for personalized/private responses |
| `lock:{resource_id}` | Coordination lock | Only where necessary; bounded lease |

A Redis outage must fail closed for controls that depend on shared quotas or revocation, or use a documented conservative local fallback. Never expose Redis publicly.

### 8.4 Data ownership and access

| Data class | System of record | Access |
|---|---|---|
| Allowlist/policy | Reviewed environment config initially; PostgreSQL if operator-managed | Policy service only |
| Session metadata | Redis; PostgreSQL only if durable audit required | Session service |
| Rate/concurrency counters | Redis or in-process limiter for one instance | Middleware/policy service |
| Destination cookies | Server-side per-session jar | Proxy session adapter only |
| Request audit | Redacted structured logs; minimal DB audit if required | Observability adapter |
| Page content | Transient bounded stream/cache | Proxy engine and content adapter only |

## 9. API architecture

### 9.1 Public API principles

- Version endpoints under `/api/v1`.
- Publish explicit Pydantic request/response schemas and stable error codes.
- Expose user intent, not raw socket, DNS, arbitrary header-forwarding or network controls.
- Validate every request server-side and enforce body size, URL length, method, origin/CSRF and rate policies.
- Return opaque handles, not internal paths, IP addresses, upstream credentials or storage keys.
- Keep operator/admin APIs separate and inaccessible from the content origin.

### 9.2 Proposed endpoints

| Endpoint | Method | Purpose | Controls |
|---|---|---|---|
| `/api/v1/health/live` | GET | Process liveness | No secrets or dependency detail |
| `/api/v1/health/ready` | GET | Dependency readiness | Detailed diagnostics operator-only |
| `/api/v1/proxy/sessions` | POST | Validate URL and create session/initial fetch | Allowlist, DNS/IP policy, quotas, schema and CSRF/origin as applicable |
| `/api/v1/proxy/sessions/{id}` | GET | Safe session status | Opaque ID, scope, expiry |
| `/content/{token}/{resource}` | GET | Isolated document/resource delivery | Separate host, scoped token, TTL and resource policy |
| `/api/v1/proxy/sessions/{id}` | DELETE | Revoke session | Scope validation; idempotent |
| `/internal/metrics` | GET | Metrics scrape | Private/operator network only |

### 9.3 Illustrative request and response

Request:

```http
POST /api/v1/proxy/sessions
Content-Type: application/json

{ "url": "https://www.example.com/" }
```

Response:

```json
{
  "session_id": "opaque-random-id",
  "status": "ready",
  "content_url": "https://novaproxy-content.example/c/opaque-token/",
  "expires_at": "ISO-8601 timestamp"
}
```

### 9.4 Error model

| Code | Meaning | Client behavior |
|---|---|---|
| `INVALID_URL` | Malformed/unsupported URL | Ask user to correct it |
| `DESTINATION_NOT_ALLOWED` | Host, port or scheme outside policy | Neutral policy message |
| `DESTINATION_BLOCKED` | Rejected by network safety policy | Do not reveal internal IP details |
| `DNS_VALIDATION_FAILED` | DNS could not be safely validated | Fail closed; retry later |
| `REDIRECT_BLOCKED` | Redirect target failed policy | Stop chain |
| `RESOURCE_LIMIT` | Timeout, size, concurrency or hop budget exceeded | Bounded failure; no aggressive retry |
| `UNSUPPORTED_CONTENT` | Type/feature outside supported profile | Explain limitation |
| `SESSION_EXPIRED` | Session expired/revoked | Ask user to submit again |
| `INTERNAL_ERROR` | Unexpected error | Return request ID, not stack trace |

## 10. Security architecture and trust boundaries

### 10.1 Trust zones

| Zone | Assets | Trust | Boundary enforcement |
|---|---|---|---|
| TZ-1 Visitor | Browser, input, local network | Untrusted | TLS, server validation, app CSP |
| TZ-2 Application | Next.js, public API, session bootstrap | Trusted app surface | Secure cookies, CSRF/CORS, strict headers |
| TZ-3 Proxy execution | Policy, DNS, transport, response gate | High-risk privileged service | Least privilege, egress firewall, resource caps |
| TZ-4 Data | PostgreSQL, Redis, backups, secrets | Restricted | Private network, credentials, least privilege |
| TZ-5 Content | Transformed remote HTML/CSS/resources | Hostile | Separate registrable domain, sandbox/CSP, no shared storage |
| TZ-6 Destinations | External websites and responses | Untrusted | Allowlist, pinning, redirect checks, content policy |
| TZ-7 Operations | SSH, deploy pipeline, metrics/admin | Privileged | SSH keys, firewall, MFA where available, secret controls |

### 10.2 Trust-boundary diagram

```mermaid
flowchart TB
    INTERNET[Untrusted Internet / Visitor Browser]
    INGRESS[Boundary A: Public HTTPS Ingress]
    APP[Next.js Application + FastAPI Public API]
    EXEC[Boundary B: Privileged Proxy Execution]
    POLICY[Policy → DNS/IP Check → Pinned Egress → Response Gate]
    DATA[Boundary C: Private Data Network]
    STORES[(PostgreSQL + Redis + Secrets)]
    CONTENT[Boundary D: Isolated Content Origin]
    FRAME[Sandboxed Browser Frame]
    DEST[Boundary E: External Approved Destination]

    INTERNET --> INGRESS --> APP --> EXEC --> POLICY
    POLICY <--> DATA
    DATA <--> STORES
    POLICY -->|approved public egress only| DEST
    DEST --> POLICY
    POLICY --> CONTENT --> FRAME
    FRAME --> INTERNET
```

Boundaries require both application and infrastructure enforcement. The content zone must have no route to databases, Redis, metadata services or operator interfaces.

### 10.3 Threat model

| Threat | Attack path/impact | Primary mitigations | Verification |
|---|---|---|---|
| SSRF | Crafted URL reaches internal service | Strict schemes/ports, full DNS validation, pinning, egress deny rules | SSRF test suite |
| DNS rebinding/TOCTOU | Answer changes between check and connect | Actual socket pinning and peer assertion | Adversarial DNS integration test |
| Redirect SSRF | Allowed host redirects to blocked target | Manual redirect loop and per-hop validation | Redirect-to-private-address test |
| Remote script attack | Remote code reads app storage or calls privileged API | Separate site, sandbox, CSP, no shared storage | Browser isolation tests |
| Open relay abuse | Proxy used for scans, scraping, spam or bandwidth theft | Allowlist, quotas, concurrency caps, abuse contact and kill switch | Abuse simulation |
| Resource exhaustion | Slow/large responses, compression bombs, redirect loops | Deadlines, streaming caps, decompression limits and semaphores | Slow/oversize tests |
| Header/cookie leakage | Sensitive headers forwarded or logged | Header allowlists, isolated cookie jar and redaction | Header/log inspection |
| Request smuggling/parser mismatch | Ambiguous HTTP framing | Trusted client, reject ambiguous framing, normalize headers | Protocol fuzzing |
| Supply-chain compromise | Vulnerable dependency/container | Pinned versions, lockfiles, image updates and scanning | CI dependency scan |
| Operations compromise | Exposed DB, Redis, SSH or metrics | Firewall, private binds, least privilege and secret rotation | Port/config review |

### 10.4 Security invariants

1. No outbound connection before URL policy and all DNS answers pass validation.
2. The connected socket peer must equal a validated address for that hop.
3. Every redirect and resource URL is a fresh policy decision.
4. Proxy containers cannot reach private/control-plane networks except explicitly required data services.
5. Remote content never shares application origin, cookies, storage or credentials.
6. Every resource is bounded and cancellable.
7. Secrets, cookies, authorization headers, tokens, sensitive query strings and page bodies are excluded from routine logs.
8. If a security invariant cannot be proven, fail closed.

## 11. Deployment architecture

### 11.1 Single-region MVP topology

```mermaid
flowchart TB
    USERS[Public Internet]
    FW[Host Firewall: publish 80/443 only]
    RP[Nginx or Caddy + TLS]
    WEB[Next.js Container]
    API[FastAPI Container]
    VIEW[Isolated Content Host/Route]
    subgraph PRIVATE[Private Docker Networks]
      DB[(PostgreSQL)]
      REDIS[(Redis)]
    end
    EGRESS[Outbound Egress Policy]
    DEST[Approved Public Destinations]
    OPS[SSH / Logs / Host Metrics / Backups]

    USERS --> FW --> RP
    RP --> WEB
    RP --> API
    RP --> VIEW
    API --> DB
    API --> REDIS
    API --> EGRESS --> DEST
    OPS -. operator-only .-> FW
```

This is a logical topology. Docker network separation alone does not enforce destination IP policy. Host firewall/egress controls must independently block private, loopback, link-local, multicast, reserved and provider metadata/control-plane ranges.

### 11.2 Container and host baseline

- Run application containers as non-root; use read-only filesystems where practical; drop unnecessary Linux capabilities and enable no-new-privileges.
- Pin image and dependency versions; avoid floating `latest` tags in release deployments.
- Publish only reverse-proxy ports 80/443. Do not publish PostgreSQL, Redis or metrics ports publicly.
- Use private networks for app/data and content delivery; explicitly document allowed service paths.
- Give the proxy execution component a dedicated egress policy.
- Apply CPU/memory limits, restart policies, health checks and log rotation.
- Keep environment files and secrets outside Git; restrict permissions and protect backups.

### 11.3 Resilience and operations

| Concern | MVP approach |
|---|---|
| Process restart | Container restart policy, health checks and graceful cancellation |
| PostgreSQL backup | If enabled, scheduled encrypted off-host backup and tested restore |
| Redis loss | Treat as ephemeral; expire sessions; quota controls fail closed or use conservative fallback |
| Rollback | Versioned images/config; retain last known-good deployment |
| VPS failure | No HA commitment; redeploy and restore required persistent data |
| Monitoring | CPU, memory, disk, bandwidth, request count, latency, upstream errors, blocked requests and saturation |
| Incident response | Kill switch for destination access, preserve minimal redacted evidence, rotate secrets and document remediation |

### 11.4 Observability and privacy

Generate a request ID across API, proxy and content delivery. Log policy outcomes, normalized hostname, status class, duration, byte counts and error category. Avoid full URL paths/query by default. Never log Authorization, Cookie, Set-Cookie, Proxy-Authorization, bearer tokens, secret values or response bodies. Define log retention and access controls before public launch.

## 12. Technology decisions

| Layer | Selected baseline | Rationale and caveat |
|---|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind | Responsive UI and typed client; keep UI thin |
| Backend/API | Python, FastAPI, Pydantic | Rapid solo delivery, typed schemas and OpenAPI |
| HTTP | HTTPX plus controlled pinned transport | HTTPX primitives are useful; default DNS behavior is not proof of pinning |
| Parsing | Standards-aware HTML/CSS parsers | Avoid regex-only rewriting |
| Database | PostgreSQL | Durable configuration/audit where needed; defer if no requirement |
| Ephemeral state | Redis | TTL sessions/counters; private only |
| Reverse proxy/TLS | Nginx or Caddy + Let's Encrypt | TLS and hostname routing; choose one for MVP |
| Packaging | Docker + Compose | Simple single-host deployment; no Kubernetes |
| Host | Ubuntu LTS or equivalent VPS | Cost-conscious; harden firewall and host |
| Testing | pytest, HTTPX test clients, Playwright | Unit, network, security and browser tests |
| Monitoring | Structured logs and provider/host metrics | Add Prometheus/Grafana only if justified |

## 13. Architectural Decision Records (ADRs)

### ADR-001 — Modular monolith for MVP

- **Status:** Accepted
- **Context:** Solo developer and 12-week target.
- **Decision:** One FastAPI deployable with explicit internal modules.
- **Consequences:** Simpler deployment/debugging; module boundaries retain future extraction options.
- **Revisit when:** Independent scaling, team ownership or isolation needs justify separate services.

### ADR-002 — Next.js/TypeScript and FastAPI/Python

- **Status:** Accepted
- **Context:** Approved project stack and rapid MVP iteration.
- **Decision:** Use Next.js for UI and FastAPI for API/backend.
- **Consequences:** Broad ecosystem, typed contracts and productive development.
- **Revisit when:** Runtime/deployment constraints require formal change control.

### ADR-003 — Allowlist destinations in MVP

- **Status:** Accepted
- **Context:** Open relay abuse and SSRF risk are unacceptable for an early solo-operated release.
- **Decision:** Deny by default; permit only reviewed destinations.
- **Consequences:** Smaller attack surface and controlled egress cost; compatibility is intentionally limited.
- **Revisit when:** Each new destination passes legal/terms and security review.

### ADR-004 — Full DNS validation and actual connection pinning

- **Status:** Mandatory security decision
- **Context:** Pre-fetch DNS lookup alone leaves a rebinding/TOCTOU gap.
- **Decision:** Resolve A and AAAA, classify all answers, connect directly to a validated IP and assert the actual peer while preserving TLS hostname verification.
- **Consequences:** Requires a carefully selected/custom transport and adversarial integration tests.
- **Revisit when:** Never waive; implementation approach may change only if equivalent guarantees are proven.

### ADR-005 — Manual redirect processing

- **Status:** Accepted
- **Context:** Redirects can cross from an allowed host to a prohibited destination.
- **Decision:** Disable automatic following and revalidate every hop.
- **Consequences:** More explicit code and predictable policy enforcement.
- **Revisit when:** Only if an alternative provides equivalent verified per-hop checks.

### ADR-006 — Separate registrable domain for untrusted content

- **Status:** Mandatory security decision
- **Context:** Shared origin or broad parent-domain cookies undermine isolation.
- **Decision:** Deliver remote content from a separate registrable domain and sandbox it.
- **Consequences:** Additional DNS/TLS setup and some compatibility constraints.
- **Revisit when:** Do not weaken; change only with a reviewed equivalent isolation model.

### ADR-007 — Scripts disabled or tightly constrained initially

- **Status:** Accepted for initial MVP
- **Context:** Remote script execution increases attack surface and compatibility complexity.
- **Decision:** Start with static content; enable scripts only after sandbox/CSP and adversarial tests.
- **Consequences:** Some sites will not work in MVP.
- **Revisit when:** Required sites justify the risk and tests pass.

### ADR-008 — PostgreSQL durable, Redis ephemeral

- **Status:** Conditional
- **Context:** Durable policy/audit data differs from TTL counters and session state.
- **Decision:** Use PostgreSQL for durable metadata and Redis for ephemeral state where needed.
- **Consequences:** Clear ownership and retention; may add operational cost.
- **Revisit when:** Prototype has no persistence need; defer services rather than operate them without purpose.

### ADR-009 — Single-region VPS and Docker Compose

- **Status:** Accepted
- **Context:** Cost-conscious solo operations.
- **Decision:** Deploy one region/host with Compose.
- **Consequences:** Low operational overhead but no high-availability guarantee.
- **Revisit when:** Measured load, uptime or recovery needs justify managed services/HA.

### ADR-010 — Sanitize rather than raw-pass-through

- **Status:** Accepted
- **Context:** Upstream headers and content may contain origin-sensitive or unsafe directives.
- **Decision:** Apply explicit response-header policy and transform supported content.
- **Consequences:** Some compatibility trade-offs; safer browser boundary.
- **Revisit when:** A narrowly scoped exception has documented threat review and tests.

## 14. Requirements traceability and verification

| Requirement area | Architecture response | Verification evidence |
|---|---|---|
| URL submission/UI | Next.js form and versioned session endpoint | UI and API integration tests |
| Destination policy | Canonical parser, exact allowlist and scheme/port checks | Malformed URL and suffix-host tests |
| DNS/IP safety | All A/AAAA answers classified; mixed prohibited answer rejects; pinned transport | DNS fixtures and actual socket peer verification |
| Redirect safety | Manual loop and per-hop full validation | Redirect-to-private/disallowed host test |
| Resource limits | Streaming caps, deadlines, decompression and concurrency | Slow, oversized and compression-bomb tests |
| Content isolation | Separate site, CSP, sandbox and no shared storage | Browser automation attempting app storage/API access |
| Navigation | Rewritten links/resources map to controlled endpoints | Back/forward/refresh and compatibility tests |
| Logging privacy | Structured redacted logs and request IDs | Automated log scan for secrets/cookies/query leakage |
| Cloud staging | TLS, firewall, secrets, health, backup and rollback | Staging checklist and restore drill |

### 14.1 Required test layers

- **Unit:** URL normalization, allowlist matching, IPv4/IPv6 classification, redirect resolution, header policy and token expiry.
- **Network integration:** fake DNS including mixed public/private sets; actual peer assertion; DNS rebinding between lookup and connect.
- **Security:** loopback, RFC1918, IPv6 ULA/link-local, IPv4-mapped IPv6, metadata IPs, unusual numeric IP encodings, redirects, alternate ports and proxy environment variables.
- **Response:** slow headers/body, oversized content, decompression bombs, invalid content type, malformed HTML/CSS, redirect loops and cancellation.
- **Browser isolation:** attempts to read app cookies/localStorage, call API/admin endpoints, navigate top frame, open popups, register service workers and submit forms.
- **Operations:** restart, secrets absent from image/Git, port scan, backup restore, rollback, log rotation and bandwidth alerts.

### 14.2 Release gates

1. **Architecture/security baseline:** trust boundaries, pinning design, origin separation and threat model reviewed.
2. **Proxy engine complete:** allowlist, complete DNS validation, pinned socket, manual redirects and resource limits covered by automated tests.
3. **Isolated browsing complete:** separate content site; no shared app storage/cookies; supported navigation works under CSP/sandbox.
4. **Release candidate:** SRS acceptance tests pass; compatibility matrix documented; no open critical/high security defects.
5. **Staging ready:** TLS, firewall, secrets, logs, monitoring, backups and rollback verified.
6. **MVP approval:** owner accepts limitations, operations readiness, legal/terms review and cost cap.

## 15. Twelve-week architecture implementation map

| Week | Work package | Deliverable/exit evidence |
|---|---|---|
| 1 | Architecture baseline and threat model | SAD reviewed; data flows, trust boundaries, ADRs and security backlog agreed |
| 2 | UI and browser shell | URL-entry flow, loading/error states and isolated-view shell prototype |
| 3 | API/backend foundation | FastAPI modules, typed schemas, config validation, health endpoints and tests |
| 4–5 | Secure proxy engine | URL policy, allowlist, A/AAAA validation, pinned transport, manual redirects, response caps and adversarial tests |
| 6–7 | Isolated content and supported browsing | Separate content site, CSP/sandbox, HTML/CSS/resource rewriting, session/cookie policy and navigation |
| 8 | Security integration | Threat remediation, SSRF/browser isolation tests and egress firewall review |
| 9–10 | QA and optimization | Compatibility matrix, resource/load tests, performance baseline and release candidate |
| 11 | Cloud staging | VPS, Compose, TLS, firewall, secrets, logs, monitoring, backups and rollback |
| 12 | Release validation | Acceptance evidence, limitations, runbook, owner review and go/no-go |

### 15.1 Solo scope controls

- Keep one backend deployable and one frontend.
- Build the narrowest safe content profile first: static HTML and essential static resources.
- Defer login-heavy sites, service workers, WebSockets, uploads, downloads and complex script execution unless specifically required and reviewed.
- AI-generated code must be manually reviewed, tested and checked for dependency/security issues.
- Preserve weeks 8–12 for security remediation, integration, QA and staging.
- Review risks, effort, cloud spend and bandwidth weekly.

### 15.2 Key risks

| Risk | Impact | Response |
|---|---|---|
| Pinned transport cannot be proven with selected client | Critical | Prototype in weeks 3–4; choose a custom transport or alternative; block release |
| Origin isolation reduces compatibility | High | Start with scripts disabled; expand only for tested destinations |
| DNS edge cases/resolver differences | Critical | Test fixtures and staging checks; fail closed |
| Egress firewall incomplete | Critical | Verify from container and host; independently block metadata/private ranges |
| Bandwidth exceeds budget | High | Quotas, byte limits, allowlist, alerts and kill switch |
| 12-week schedule slips | Medium | Reduce compatibility scope, never mandatory security gates |

## 16. Proposed configuration baseline

These are proposed configuration keys, not a claim that the current starter code implements all controls. Defaults must be conservative.

| Key | Purpose |
|---|---|
| `APP_ORIGIN` | Canonical application origin |
| `API_ORIGIN` | Public API origin/path; restrict CORS |
| `CONTENT_ORIGIN` | Distinct isolated content site |
| `ALLOWED_HOSTS` | Exact canonical destination allowlist |
| `ALLOWED_PORTS` | Explicit ports, normally 80 and 443 |
| `ALLOWED_SCHEMES` | HTTP and HTTPS only |
| `DNS_TIMEOUT_SECONDS` | Resolver deadline |
| `DNS_MAX_ANSWERS` | Bound DNS answer count |
| `CONNECT_TIMEOUT_SECONDS` | Connection deadline |
| `READ_TIMEOUT_SECONDS` | Read inactivity deadline |
| `TOTAL_REQUEST_TIMEOUT_SECONDS` | End-to-end deadline |
| `MAX_REDIRECTS` | Proposed default 5 |
| `MAX_HTML_BYTES` / `MAX_RESOURCE_BYTES` | Per-type streaming caps |
| `MAX_DECOMPRESSED_BYTES` | Post-decompression hard cap |
| `MAX_CONCURRENT_REQUESTS` | Global/per-session concurrency |
| `SESSION_TTL_SECONDS` | Short-lived session lifetime |
| `DATABASE_URL` / `REDIS_URL` | Private service endpoints; secrets injected at runtime |
| `LOG_LEVEL` / `LOG_REDACTION` | Structured logging and redaction policy |
| `EGRESS_DENY_RANGES` | Infrastructure deny ranges aligned with IP policy |

## 17. Glossary

| Term | Definition |
|---|---|
| SSRF | Server-side request forgery: using server-side fetch capability to reach unintended destinations |
| DNS rebinding | Changing DNS answers to redirect a request from a validated public address to a prohibited address |
| Connection-time IP pinning | Ensuring the socket uses the validated IP while retaining correct TLS hostname verification |
| Origin | Browser security boundary defined by scheme, host and port |
| Registrable domain | Cookie/site boundary used to separate application and untrusted content more strongly |
| CSP | Content Security Policy, browser-enforced resource and script restrictions |
| ADR | Architectural Decision Record |
| Egress | Outbound network traffic from NovaProxy infrastructure |

## 18. Review and approval

Approval confirms that this design is suitable to proceed into implementation. It does not waive security acceptance criteria.

| Role | Name/signature | Date | Decision/comments |
|---|---|---|---|
| Project owner |  |  |  |
| Technical/security review |  |  |  |
| Solo developer |  |  |  |

## Revision history

| Version | Date | Description |
|---|---|---|
| 1.0 | 7 December 2026 | Initial architecture baseline aligned to the Charter, SRS and 12-week MVP plan |
