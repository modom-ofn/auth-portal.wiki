# AuthPortal roadmap

Updated December 24, 2026 · [Latest reviewed release — v2.0.8](https://github.com/modom-ofn/auth-portal/releases/tag/v2.0.8) · [Open issues](https://github.com/modom-ofn/auth-portal/issues)

**Next up:** Enforce single-use authenticator codes in v2.0.9. OIDC login recovery and configuration changes are tentatively scheduled for v2.0.10.

Unchecked items are pending work. Release targets may change after testing. **PostgreSQL hardening remains optional.**

## Delivered through v2.0.8

- [x] Plex, Emby, and Jellyfin sign-in, optional TOTP MFA, and recovery codes.
- [x] Admin-managed settings, role-based access control, app permissions, LDAP sync, OAuth/OIDC, and audit history.
- [x] Liveness, readiness, and startup probes at `/healthz`, `/readyz`, and `/startupz`.
- [x] Separate AMD64 and ARM64 release scans, software inventories, checksums, and published security reports.
- [x] Official PostgreSQL 15.20 in the standard Compose template, an opt-in hardened build, and automated database upgrade, restore, and rollback tests.

**Upgrading from v2.0.7?** Follow [the application-only upgrade](https://github.com/modom-ofn/auth-portal/blob/v2.0.8/docs/upgrade-2.0.8.md). Keep your existing database, volume, credentials, and keys. v2.0.8 requires no schema migration, PostgreSQL upgrade, or new environment variables.

## Planned v2.0.9 — TOTP replay protection

[Issue #193](https://github.com/modom-ofn/auth-portal/issues/193) reports that AuthPortal can accept an authenticator code more than once during its validity window. After this change, a second sign-in may require waiting for a new code.

- [ ] Enforce single use during MFA enrollment and sign-in, including simultaneous requests.
- [ ] Preserve existing enrollments and recovery codes through an automatic database migration. No PostgreSQL upgrade or new settings are expected.
- [ ] Verify clock drift, resets, recovery codes, restarts and upgrades from v2.0.8. Test MFA with Plex, Jellyfin, Emby and OIDC.

## Next priorities

### 1. Make access requests discoverable

[Issue #17 — Emby/Jellyfin unauthorized user experience](https://github.com/modom-ofn/auth-portal/issues/17)

People without a local Emby or Jellyfin account may never reach the page that offers an access request. They need a way to ask for an account before signing in.

- [ ] Show **Request access** in the Emby and Jellyfin login dialog when an administrator has configured a destination. Hide it when there is no destination.
- [ ] Keep failed sign-in messages generic. Test unknown accounts, incorrect passwords, valid sign-ins, and MFA on desktop and mobile.
- [ ] Verify that Plex users who sign in without access still reach the existing request page.

### 2. Keep PostgreSQL deployments current

[PostgreSQL security notes](https://github.com/modom-ofn/auth-portal/blob/v2.0.8/docs/postgresql-security.md) · [Database workflow](https://github.com/modom-ofn/auth-portal/blob/main/.github/workflows/postgres.yml) · [Optional Compose override](https://github.com/modom-ofn/auth-portal/blob/v2.0.8/compose.postgres-hardened.yml)

- [ ] **Review weekly scan results.** Track outstanding Perl, Kerberos, and libxml2 findings by package and fixed version. Compare the official and optional images on both architectures. Record the scan date and image digest alongside each result.
- [ ] **Test patched images before updating pins.** Exercise fresh installation, existing volumes, backup and restore, and rollback for both deployment options. Verify sign-in and persistent data after restart.
- [ ] **Reduce database privileges.** Test a restricted application role separately from setup and migration privileges. Document which permissions are required at startup and how existing installations can revert.
- [ ] **Document external PostgreSQL.** Provide a certificate-verified TLS example, a credential rotation procedure, and a checklist for backup and monitoring access on private networks.

Keep the standard Compose path available. Switching to the hardened image must remain an explicit operator choice. Document file ownership, networking, and recovery checks before recommending a switch.

### 3. Finish the public deployment guide

- [ ] Publish working NGINX and Traefik examples covering HTTPS, forwarded headers, trusted proxies, secure cookies, and the public OAuth issuer.
- [ ] Add a deployment checklist for restricting direct access to the application port and keeping PostgreSQL and LDAP private.
- [ ] Validate provider sign-in, redirects, MFA recovery, logout, and OAuth callbacks behind each proxy. Include troubleshooting steps for redirect loops and rejected cookies.

## Proposed OIDC releases

These versions are tentative and subject to review. Thanks to [Undeadllama](https://github.com/Undeadllama) for the original proposals.

- **v2.0.10** — Combine [login recovery and cancellation (#177)](https://github.com/modom-ofn/auth-portal/pull/177) with [configuration version checks and atomic updates (#178)](https://github.com/modom-ofn/auth-portal/pull/178) in one maintainer-led PR.
- **v2.1.0** — Per-application media authorization and role and permission claims.
- **v2.1.1** — Automatic role assignment based on Plex library sharing.
- **v2.1.2** — Optional consent bypass for explicitly trusted applications.

## Plan ahead — PostgreSQL 15 retirement

PostgreSQL 15 reaches [upstream end of support on November 11, 2027](https://www.postgresql.org/support/versioning/). The dates below are suggested planning targets. The next major version is still open for evaluation.

| Target | Work | Completion criteria |
| --- | --- | --- |
| Q1 2027 | Compare supported PostgreSQL versions, including 17 and 18. | Record the preferred target and test compatibility with both CPU architectures, storage paths, permissions, and backup tools. |
| Q2 2027 | Rehearse migration on a disposable copy of a populated database. | Measure downtime, validate a logical dump and restore, and prove rollback before accepting new writes. |
| Q3 2027 | Publish and test the migration guide. | Cover Compose, Portainer, and external databases. Verify users, roles, OAuth clients, LDAP settings, audit history, and sign-in after migration. |
| Before November 11, 2027 | Review the default version for new deployments and notify existing operators. | Publish the supported-version policy, upgrade window, and recovery instructions. |

**Migration safeguard:** Keep the original volume intact. Never point a new PostgreSQL major version at an existing PostgreSQL 15 data directory as an upgrade procedure. Treat a new database default and migration of an existing installation as separate decisions.

## Backlog and suggestions

- [ ] **Recovery guide.** Walk through a full restore on a clean host. Explain what an AuthPortal settings export covers and what requires a separate database backup, encryption keys, and signing material.
- [ ] **Automated web security checks.** Evaluate an OWASP ZAP baseline against a disposable test deployment with synthetic accounts. Review findings before making the check mandatory.

### Dashboards, Monitoring and Observability

- [ ] **Built-in admin dashboard.** Build on existing health probes, audit history and live logs to show sign-ins, sessions, MFA and OIDC activity, database health, backups, LDAP syncs and resource use without extra services.
- [ ] **Optional integrations.** Offer Prometheus metrics, a sample Grafana dashboard and redacted JSON logs. Keep personal identifiers and secrets out of metric labels.
- [ ] **Optional alerts.** Evaluate webhooks, Discord and email for sign-in failure spikes, outages, failed jobs and sustained resource pressure.

### Performance Benchmarking and Resource Optimization

**Goal:** Publish tested resource requirements for the application alone and for the full PostgreSQL stack. Current sizing estimates are starting points for testing, not verified minimums.

- [ ] **Establish a baseline.** Record the image digest, hardware, database size, test duration and concurrency. Measure idle and active admin usage on Linux AMD64 and ARM64. Report application and PostgreSQL consumption separately.
- [ ] **Exercise busy periods.** Test concurrent sign-ins, MFA enrollment and verification, OAuth token issuance and refresh, large LDAP syncs, simultaneous log streams, and database backup and restore on disposable data.
- [ ] **Measure performance under limits.** Vary CPU and memory limits. Track throughput, 95th-percentile response time, errors, CPU throttling, peak memory and restarts. Verify data integrity after restore.
- [ ] **Track growth for 7–30 days.** Monitor memory trends, database and audit history growth, transaction logs, Docker logs and retained backups. Report disk I/O and network traffic as rates over stated intervals.
- [ ] **Validate optimizations and publish results.** Repeat the same workloads before and after each change. Document reproducible tests, supported configurations, storage assumptions and recommended headroom in the README and Docker Hub overview. Keep resource limits optional.

## Deferred

**Emby Connect** remains deferred pending a supported vendor authentication flow. Local Emby sign-in remains supported.

## Release checklist

For each release, verify all three providers, MFA and recovery, administrator and restricted-user permissions, database persistence, and rollback. Review both platform scans, publish upgrade notes, and move completed work above with links to the release or issue.
