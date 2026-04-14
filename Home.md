# Auth-Portal Roadmap

Based on community feedback and upcoming needs, this roadmap outlines planned features, phases, and priorities.

Support for **Emby Connect** is not viable at this time due to lack of vendor provided API that supports their proprietary auth.

---

## Roadmap by Version

### v2.0.6 — Security Hardening Pass + Public Deployment Guide
**Goals**
- First-class hardening profile (99% complete already)
- Public deployment documentation.

**Key Deliverables**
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

*Last updated: April 2026*
