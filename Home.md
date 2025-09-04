# Auth-Portal Roadmap

Based on community feedback and upcoming needs, this roadmap outlines planned features, phases, and priorities.

---

## 📌 Feature Requests
- ✅ Support for **Emby Connect**
- ✅ Integration with **2FA / MFA** (TOTP, WebAuthn in future)
- ✅ Additional **security hardening** for public deployments
- ✅ **Admin UI** for runtime configuration management
- ✅ **RBAC** (Role-Based Access Control)

---

## 🛠️ Roadmap by Version

### v2.0.6 — Provider Abstraction & Emby Connect
**Goals**
- Finalize clean provider interface for login flows.
- Add **Emby Connect** support alongside Plex.

**Key Deliverables**
- Unified `MediaProvider` interface.
- Emby Connect provider implementation.
- Normalized `/whoami` response.
- DB schema to support multi-provider identities.

---

### v2.0.7 — MFA Phase 1 (TOTP) + Session Hardening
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

### v2.0.8 — Admin UI + Config Store
**Goals**
- Provide a simple web interface for runtime configuration.
- Persist config in DB (instead of environment variables only).

**Key Deliverables**
- `config` table with JSON values.
- Admin API endpoints (`/api/admin/config/*`).
- Minimal Admin UI (General, Providers, Security, MFA).
- Bootstrap admin account via env var.

---

### v2.0.9 — RBAC (Roles & Permissions) + LDAP Group Mapping
**Goals**
- Introduce RBAC for fine-grained access control.
- Support LDAP group → role mapping.

**Key Deliverables**
- Roles, permissions, and user-role DB tables.
- Middleware to enforce permissions.
- Seed roles: `admin`, `viewer`, `user`.
- Optional LDAP group synchronization.

---

### v2.0.10 — Security Hardening Pass + Public Deployment Guide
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

## 🔐 Cross-Cutting Concerns
- Standardized environment variables for providers, MFA, and RBAC.
- Structured JSON logging + audit trail for admin actions.
- CI/CD with dependency scanning and automated OWASP ZAP baseline.
- Documentation for setup, recovery, and proxy integration.

---

## 📅 Development Sequence
1. Provider refactor (no behavior change).
2. Emby Connect provider.
3. Session hardening & CSRF protections.
4. MFA (TOTP).
5. Config store + Admin UI.
6. RBAC core & middleware.
7. Security hardening + docs.
8. (Optional) LDAP group sync.
9. (Optional) WebAuthn support.

---

## ⚠️ Risks & Mitigations
- **Breaking flows** → Feature flags for new providers.
- **MFA lockouts** → Recovery codes + documented recovery path.
- **Proxy misconfiguration** → Trusted proxy settings + sample configs.
- **Secrets sprawl** → Centralized config store, encrypted at rest.

---

## ✅ Success Criteria
- Users can log in with Plex, Emby, or Jellyfin.
- MFA available (opt-in, later mandatory if configured).
- Admin UI can modify settings without redeploys.
- RBAC prevents unauthorized changes.
- Secure defaults suitable for public exposure.

---

*Last updated: September 2025*
