# cashp AI.md Alignment Backlog

AI.md is the implementation authority. Resolve dependencies before sequencing
work. Each item remains until its implementation commit succeeds, per AI.md
PART 0. AI.md itself is read-only; template defects belong only in
`~/Projects/github/webappsgo/TODO.SERVER.md`.

## P0 — Security, data integrity, and core correctness

- [ ] Verify and complete core configuration, path security, runtime modes, startup validation, and binary behavior (PARTS 4–8, 12).
- [ ] Verify and complete authentication, authorization, tenant isolation, credential handling, `app_secrets` consumption and rotation, database access, cluster behavior, rate limiting, and error/logging controls (PARTS 9–11).
- [ ] Complete user and admin MFA to the canonical PART 11 schema: one `totp_secrets` store with explicit enrollment states (no TOTP columns on `admins` or `users`), server-side five-minute WebAuthn challenges and reauthentication proofs, recovery-key acknowledgment and pending-credential expiry, setup-token scoped admin enrollment, shared login partial-session flow, and server-rendered management pages (PARTS 34, 17, 11).
- [ ] Complete cluster join end to end: persist/synchronize all shared area YAML and assets in the remote database, wire the admin identity/settings and one-time token pages to the new routes, and verify file/database rollback plus restart/heartbeat behavior (PART 10, PART 11 Join Cluster Flow).
- [ ] Audit the duplicated `src/admin` and `src/auth` schema and account/session code, then unify schema ownership and runtime flows with the canonical Server Admin account/session contract (PARTS 10–11); do not assume the DDL itself is incompatible without evidence.
- [ ] Implement PART 34 external identity authentication: multiple OIDC, LDAP, and SAML providers, the specified login/onboarding/session flows, admin provider management, and every documented route; SPEC.md activates PART 34 as REQUIRED.
- [ ] Verify and complete API route behavior, content negotiation, health/version endpoints, OpenAPI/GraphQL parity, and endpoint integration coverage (PARTS 13–14, 29).
- [ ] Complete the running HTTP/TLS composition root by wiring shared auth, the complete API, and every configured service alongside the existing middleware, public pages, admin panel, health/readiness/version, metrics, Swagger, and GraphQL handlers (PARTS 8, 12–17).
- [ ] Rebuild the admin route tree and settings/pages to match PART 17's canonical `/server/{admin_path}/...` structure; remove obsolete route aliases and close every required page/form flow.
- [ ] Mount all registered user, organization, custom-domain, billing, support, hosting, backup, notification, security, and integration API handlers and their required server-rendered pages (PARTS 14, 16–23, 32–36; IDEA.md).
- [ ] Verify and complete server rendered public pages, admin pages, no-JavaScript flows, accessibility, content safety, and mobile styling (PARTS 16–17, 31).
- [ ] Verify and complete activated multi-user, organization, and custom-domain flows, including schema, authorization, ownership proofs, routes, admin controls, and tests (PARTS 34–36; activation governed by SPEC.md).

## P1 — Required product features and operations

- [ ] Complete offline support to PART 16: public-page variant eligibility and headers, translated synthesized fallback, variant-keyed Cache API storage, bounded network waits, guaranteed responses, and worker update handover.
- [ ] Implement the server `--maintenance` command parser, authorization gates, typed confirmations, and every documented subcommand; help currently advertises commands that `parseFlags` cannot accept (PARTS 8, 11, 22–25).
- [ ] Verify and complete TLS/ACME, email and notifications, internal scheduling, GeoIP, metrics, backup/restore, and updates (PARTS 15, 18–23), including the email-only `notifications.update_available` setting and once-per-version admin WebUI delivery.
- [ ] Verify and complete privilege/service management for every required platform and init system, including the documented permanent-root exception (PARTS 24–25).
- [ ] Verify and complete the required `cashp-cli` and required `cashp-agent` (`IDEA.md` declares `Component: agent`), including command/API parity, authentication, terminal behavior, and platform builds (PART 33).
- [ ] Verify and complete Tor auto-detection/hidden service and opt-in I2P behavior with overlay-network security and privacy requirements (PART 32).
- [ ] Implement and verify all product capabilities and abuse defenses in IDEA.md, including hosting, deployment, containers, VMs, mail, DNS, databases, security, clustering, billing, backups, monitoring, and support.

## P2 — Build, release, CI/CD, and project structure

- [ ] Verify remaining repository layout, file naming, generated assets, configuration samples, and forbidden-file checks (PARTS 2–4). Third-party license inventory now covers 227 dependencies and the license gate passes.
- [ ] Verify and complete Makefile targets, Docker images/compose files/rootfs overlays, and safe container execution (PARTS 26–27).
- [ ] Align GitHub, Gitea, Forgejo, GitLab, and Jenkins pipelines with required build, test, coverage, security, release, provenance, and platform matrices (PART 28).
- [ ] Verify the full eight-platform build matrix and release artifacts for every required binary (PARTS 7, 28, 33).

## P3 — Documentation, translations, and final consistency

- [ ] Bring README, MkDocs/ReadTheDocs, operator/admin/API/integration/security/CLI docs, generated API references, and examples into sync with implemented behavior (PARTS 3, 14, 30).
- [ ] Complete translation parity, locale selection, pluralization, accessibility, and server/client text coverage (PART 31).
- [ ] Maintain aggregate unit coverage at or above AI.md's 60% gate and reach 100% coverage for all HTTP endpoints. The aggregate unit gate now passes; endpoint coverage remains unverified.
- [ ] Reconcile IDEA.md with AI.md and actual behavior; generate typed GraphQL response objects from OpenAPI schemas with lowerCamelCase fields, sorted `{key,value}` lists for maps, and no JSON scalar; ensure root instruction files and all 14 `.claude/rules/` files accurately load/summarize the authoritative spec.
- [ ] Complete the AI.md FINAL CHECKPOINT, required unit/route/accessibility/security/E2E validation, documentation checks, and provider workflow validation; resolve every failure.
