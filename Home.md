# Auth-Portal Roadmap

Based on community feedback and upcoming needs, this roadmap outlines planned features, phases, and priorities.

Support for **Emby Connect** is not viable at this time due to lack of vendor provided API that supports their proprietary auth.
---

## Feature Requests
-  Integration with **2FA / MFA** (TOTP, WebAuthn in future)
-  Additional **security hardening** for public deployments
-  **Admin UI** for runtime configuration management
-  **RBAC** (Role-Based Access Control)

---

## Roadmap by Version

### v2.0.1 — Provider Abstraction (Published 2025-09-20)
**Goals**
- Finalize clean provider interface for login flows.

**Key Deliverables**
- Unified `MediaProvider` interface.
- Normalized `/whoami` response.
- DB schema to support multi-provider identities.

---

### v2.0.2 — MFA Phase 1 (TOTP) + Session Hardening (Published 2025-10-6)
**Goals**
- Add **TOTP**-based MFA (Google Authenticator, Authy, 1Password, etc.).
- Harden session and authentication endpoints.

**Key Deliverables**
- MFA enrollment & verification endpoints.
- Recovery codes.
- CSRF protection for admin/API routes.
- Rate limiting on auth endpoints.
- Strict cookie flags (`HttpOnly`, `Secure`, `SameSite`).

---

### v2.0.3 — Admin UI + Config Store (Published 2025-11-9)
**Goals**
- Provide a simple web interface for runtime configuration.
- Persist config in DB (instead of environment variables only).

**Key Deliverables**
- `config` table with JSON values.
- Admin API endpoints (`/api/admin/config/*`).
- Minimal Admin UI (General, Providers, Security, MFA).
- Bootstrap admin account via env var.

**Last Minute Addition by Request**
- Add OAuth2/OIDC authorization server functionality (Issue #11)

---

### v2.0.4 — RBAC (Roles & Permissions) + LDAP Group Mapping (90% work completed in Dev branch)
**Goals**
- Introduce RBAC for fine-grained access control.
- Support LDAP group → role mapping.

**Key Deliverables**
- Roles, permissions, and user-role DB tables.
- Middleware to enforce permissions.
- Seed roles: `admin`, `viewer`, `user`.
- Optional LDAP group synchronization.

---

### v2.0.5 — Security Hardening Pass + Public Deployment Guide
**Goals**
- First-class hardening profile + public deployment documentation.

**Key Deliverables**
- Security headers (CSP, HSTS, Referrer-Policy, etc.).
- Proxy-aware request validation (trusted CIDRs).
- Global + per-IP rate limits.
- Rotating JWT signing keys with grace period.
- Distroless/scratch Docker image, non-root runtime.
- Prometheus metrics & health probes.
- Public deployment guide (NGINX/Traefik examples).

---

## Cross-Cutting Concerns
- Standardized environment variables for providers, MFA, and RBAC.
- Structured JSON logging + audit trail for admin actions.
- CI/CD with dependency scanning and automated OWASP ZAP baseline.
- Documentation for setup, recovery, and proxy integration.

---

## Development Sequence
1. Provider refactor (no behavior change).
2. Session hardening & CSRF protections.
3. MFA (TOTP).
4. Config store + Admin UI.
5. RBAC core & middleware.
6. Security hardening + docs.
7. (Optional) LDAP group sync.
8. (Optional) WebAuthn support.

---

## Risks & Mitigations
- **Breaking flows** → Feature flags for new providers.
- **MFA lockouts** → Recovery codes + documented recovery path.
- **Proxy misconfiguration** → Trusted proxy settings + sample configs.
- **Secrets sprawl** → Centralized config store, encrypted at rest.

---

## Success Criteria
- Users can log in with Plex, Emby, or Jellyfin.
- MFA available (opt-in, later mandatory if configured).
- Admin UI can modify settings without redeploys.
- RBAC prevents unauthorized changes.
- Secure defaults suitable for public exposure.

---

*Last updated: September 2025*
