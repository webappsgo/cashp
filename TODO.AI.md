# cashp AI.md Alignment Backlog

AI.md is the implementation authority. Resolve dependencies before sequencing
work. Each item remains until its implementation commit succeeds, per AI.md
PART 0. AI.md itself is read-only; template defects belong only in
`~/Projects/github/webappsgo/TODO.SERVER.md`.

## P0 — Security, data integrity, and core correctness

- [ ] Verify and complete core configuration, path security, runtime modes, startup validation, and binary output behavior, including server `output.color`/`output.emoji`, the two project-scoped environment overrides, TTY/TERM/NO_COLOR precedence, and removal of unsupported generic environment variables (PARTS 4–8, 12).
- [ ] Verify and complete authentication, authorization, tenant isolation, credential handling (including equal-cost decoy verification for malformed stored hashes), `app_secrets` consumption and rotation, database access, cluster behavior, rate limiting, canonical error handling, logging controls, and the PART 11 public-output sanitizer chokepoint (allow-listing, sensitive-query redaction, internal IP/path scrubbing, string bounds, development-field removal, and timing padding) (PARTS 9–11).
- [ ] Complete user and admin MFA to the canonical PART 11 schema: one `totp_secrets` store with explicit enrollment states (no TOTP columns on `admins` or `users`), server-side five-minute WebAuthn challenges and reauthentication proofs, recovery-key acknowledgment and pending-credential expiry, setup-token scoped admin enrollment, shared login partial-session flow, and server-rendered management pages (PARTS 34, 17, 11).
- [ ] Complete cluster join end to end: persist/synchronize all shared area YAML and assets in the remote database, wire the admin identity/settings and one-time token pages to the new routes, and verify file/database rollback plus restart/heartbeat behavior (PART 10, PART 11 Join Cluster Flow).
- [ ] Audit the duplicated `src/admin` and `src/auth` schema and account/session code, then unify schema ownership and runtime flows with the canonical Server Admin account/session contract (PARTS 10–11); do not assume the DDL itself is incompatible without evidence.
- [ ] Implement PART 34 external identity authentication: multiple OIDC, LDAP, and SAML providers, the specified login/onboarding/session flows, admin provider management, and every documented route; SPEC.md activates PART 34 as REQUIRED.
- [ ] Complete PART 14 API contract parity: review and maintain the generated OpenAPI/GraphQL snapshots; implement the full embedded optional-route superset with `x-mounted-when` conditions and runtime filtering; compare router + OpenAPI + AI.md/IDEA.md inventories (IDEA.md still lacks the required `### Page routes` inventory); assert HEAD parity for all response headers and no-state-change behavior; assert documented response contracts rather than only rejecting 5xx; and finish 100% endpoint coverage. The live suite now checks all generated OpenAPI GET routes for matching status, content type, and an empty body; centralized HEAD handling replays GET handlers and remains unverified for side effects. The full endpoint suite passes 1,694 checks. Versioned and alias GraphQL GET routes and canonical malformed-JSON errors pass targeted tests; generated GraphQL field names, response types, and map entry representations remain unfinished (PARTS 13–14, 29).
- [ ] Complete the running HTTP/TLS composition root by wiring shared auth, the complete API, and every configured service alongside the existing middleware, public pages, admin panel, health/readiness/version, metrics, Swagger, and GraphQL handlers (PARTS 8, 12–17).
- [ ] Rebuild the admin route tree and settings/pages to match PART 17's canonical `/server/{admin_path}/...` structure; remove obsolete route aliases and close every required page/form flow.
- [ ] Mount all registered user, organization, custom-domain, billing, support, hosting, backup, notification, security, and integration API handlers and their required server-rendered pages (PARTS 14, 16–23, 32–36; IDEA.md).
- [ ] Complete the PARTS 16–17 page conformance audit across every registered public and admin route: shared public page shell and chrome, canonical admin shell, labels/headings/skip targets, error pages, forms without JavaScript, mobile layout, both themes, RTL, and the accessibility review matrix (PARTS 16–17, 31). The admin stylesheet naming/load-order mismatch is fixed in the current working tree; page-wide conformance remains unverified.
- [ ] Verify and complete activated multi-user, organization, and custom-domain flows, including schema, authorization, ownership proofs, routes, admin controls, and tests (PARTS 34–36; activation governed by SPEC.md).

## P1 — Required product features and operations

- [ ] Complete offline support to PART 16: public-page variant eligibility and headers, translated synthesized fallback, variant-keyed Cache API storage, bounded network waits, guaranteed responses, and worker update handover.
- [ ] Implement the server `--maintenance` command parser, authorization gates, typed confirmations, and every documented subcommand; help currently advertises commands that `parseFlags` cannot accept (PARTS 8, 11, 22–25).
- [ ] Verify and complete TLS/ACME, email and notifications, internal scheduling, GeoIP, metrics, backup/restore, and updates (PARTS 15, 18–23), including the email-only `notifications.update_available` setting and once-per-version admin WebUI delivery. The updater still replaces binaries without the required `.previous`/pending-record/readiness lifecycle, 60-second readiness watchdog, fail-closed rollback/audit/notification flow, preexisting-pending guard, or Windows service-writable one-shot `.attempt` marker; `src/update/install.go` currently uses `.old`, and `src/main.go` skips staged-update startup handling on Windows.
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

- [ ] Bring README, MkDocs/ReadTheDocs, operator/admin/API/integration/security/CLI docs, generated API references, and examples into sync with implemented behavior (PARTS 3, 14, 30). `docs/index.md`'s direct host invocation of the debug binary's `--help` was replaced with the CLI reference and prescribed container workflow; the full docs-to-route inventory remains unfinished.
- [ ] Complete translation parity, locale selection, pluralization, accessibility, and server/client text coverage (PART 31). `docs/translating.md` currently records untranslated auth/admin/support/billing/hosting/database/orchestrator templates and CLI/agent output; all user-facing strings, native-name language selection, and screen-reader/RTL coverage remain incomplete.
- [ ] Maintain aggregate unit coverage at or above AI.md's 60% gate and reach 100% contract coverage for all HTTP endpoints. The aggregate unit gate passes at 60.1%, and live OpenAPI enumeration exercised 674 operations (1,694 checks), but enumeration currently accepts any response below 500 and does not prove documented behavior.
- [ ] Reconcile IDEA.md with AI.md and actual behavior; generate typed GraphQL response objects from OpenAPI schemas with lowerCamelCase fields, sorted `{key,value}` lists for maps, and no JSON scalar; ensure root instruction files and all 14 `.claude/rules/` files accurately load/summarize the authoritative spec.
- [ ] Complete the AI.md FINAL CHECKPOINT, required unit/route/accessibility/security/E2E validation, documentation checks, and provider workflow validation; resolve every failure.
