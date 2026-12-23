# Project Audit

Started: 2026-12-04
Last reviewed: 2026-12-19 (targeted rate-limit/auth scope, multipart classification, 429 response, security-settings rendering, admin alert contrast, Nodes/Rate Limits and `/users` browser layout, and a failing 49-route user/org layout run; AI.md SHA-256 `93c872e43e1c2ea603c9784d0d75bdc1f49ac756ba2b3f3f6f906340bedff0c5`). The exhaustive AI.md requirement walk remains open.

## Pass 1: Security
- [x] `src/auth/avatar.go`: Gravatar URLs used MD5 instead of the AI.md-required SHA-256 digest of trimmed, lowercased email; switched the digest and added a normalization regression.
- [x] `src/diagnostics/diagnostics.go`, `src/app/public_reports.go`: inline credentials in public-report free text bypassed the canonical diagnostics sanitizer; report fields now pass through the shared sanitizer before path scrubbing/truncation, with password-redaction coverage.
- [x] `src/web/handlers.go`: DPO HTML/API responses fell back to clearnet contact email on Tor and I2P; Tor now uses only `tor.contact_email`, I2P suppresses contact details, and an overlay regression covers both.
- [x] `src/auth/service_user.go`: username reminders and TOTP setup confirmation incorrectly consumed login/password-reset submission budgets; limiter scopes now match their operation classes, with a regression test for reminder isolation.
- [x] `src/auth/service_reauthenticate*.go`, `src/auth/service_admin.go`: security reauthentication, initial admin bootstrap, and admin TOTP setup incorrectly consumed the interactive login budget; those non-login operations no longer do.
- [x] `src/server/middleware/ratelimit.go`: upload budget classification covered only the legacy attachment route; multipart form uploads now share the upload budget across support, branding, and SAML upload paths.
- [x] `src/auth/errors.go`, `src/errors/errors.go`, `src/api/response.go`, and `src/support/service.go`: rate-limit retry timing was exposed in JSON details and error text; responses now use the canonical safe message and `Retry-After` header without body details. Focused auth/API/support/middleware/error package checks passed.
- [x] `src/guard/enumeration.go`: malformed stored password hashes returned before the dummy Argon2id verification; malformed hashes now take the decoy verification path.
- [x] `src/admin/auth.go`: admin password and MFA verification lacked the response-time floor; both paths now pad after the rate-limit exemption.
- [x] `src/api/response.go`: successful public JSON responses pass through one encoder that applies tagged-field allow-listing, debug-only stripping, URL query redaction, internal IP/path scrubbing, and field-specific string bounds.

## Pass 2: Code Quality
- [x] `src/security/ip_blocks.go`: allowlist deletion discarded `RowsAffected()` errors; it now propagates the error and uses a tracked serializable transaction, with delete/repeat-delete coverage.
- [x] `src/dbservice/pages.go`: database page template execution errors were discarded after a 200/status response was committed; rendering now buffers, handles execution failure, and writes only after successful rendering.
- [ ] `src/billing/templates/page/tenant_overview.tmpl`, `tenant_invoices.tmpl`, and `tenant_invoice.tmpl`: invoice tables had duplicated nested wrappers and class names, leaving malformed markup; changed to one shared `.table-wrapper` per table. Primary agent must run the billing template and HTML conformance checks before closing this finding.

## Pass 3: Logic
- [x] `src/security/ratelimit_store.go`: durable rate-limit cleanup used a strict cutoff and retained a row at `window_start + shared_max_window == now`; cleanup now uses the AI.md inclusive boundary and has exact-boundary coverage.
- [x] `src/admin/auth.go`: MFA completion ignored pending-session deletion failure and could issue a full session while a partial session remained; completion now fails closed.
- [x] `src/admin/auth.go`: a failed `last_login` update returned after setting a session cookie, leaving a successful login with an empty response; it now logs and completes the redirect.
- [x] `src/app/mixed_mode.go`: concurrent replication health updates could apply an older aggregate state after a newer update; the database health update now remains serialized with the state map update.
- [x] `src/database/replication_event.go`: schema compatibility comparison ignored prerelease precedence, allowing a replica at a prerelease to accept a stable-release event as equal; comparison now follows SemVer precedence and has regression cases.

## Pass 4: Documentation Completeness
- [x] `docs/configuration.md` omitted `CACHE_URL` and mislabeled startup and path variables; its environment table now reflects AI.md's init-only/runtime distinction and includes the required directory and feature variables.
- [x] `docs/admin.md` omitted compliance snapshot generation, status and download details; the compliance dashboard section now documents the lifecycle and report route.
- [x] `docs/api.md` omitted the compliance snapshot API and the administrator profile-token API; both route families are now documented with their access and response purpose.
- [x] `security.account_lockout.*` is documented in `docs/configuration.md`, typed and validated in `src/config`, exposed through admin settings, and enforced by the account lockout flow.
- [x] `src/auth/templates/page/admin_users.tmpl:4` used the hardcoded label “Manage user invitation codes”; the page now uses the existing `admin.nav.user_invites` translation key, and `TestAdminUsersInvitationLinkUsesLocalizedLabel` renders it across every supported locale.

## Pass 5: Spec Compliance
- [x] `src/admin/user_invites.go`, `src/admin/templates/page/user_invites.tmpl`: the invite form lacked the required configured-default `expires_in` selector and conflict validation; added the server-rendered duration selector, validation, translation coverage, and focused regression cases.
- [x] `src/delivery/delivery.go`: `token_cleanup` pruned expired delivery records outside the tracked transaction API; pruning now uses a tracked serializable transaction and propagates affected-row errors, with expired/live-row coverage.
- [x] `src/admin/security_settings.go`: a field translation prefix was duplicated, causing raw rate-limit field keys to render; the renderer now preserves already-prefixed keys. `TestRateLimitPageUsesTranslatedFieldLabels` passes.
- [x] `src/admin/static/css/admin.css`: admin info-alert links used a low-contrast inherited link color; they now use the existing info text token. Selected Nodes and Rate Limits layout E2E passed theme, RTL, contrast, responsiveness, and layout-shift assertions.
- [ ] `tests/e2e/layout_test.go`: selected Nodes/Rate Limits, `/users`, `/users/dns`, and all 12 user/org domain routes pass the responsive/theme/RTL/contrast/layout-shift checks. The account email is block-level with its verification badge on a separate row. Router wildcard dispatch uses `ServeMux.ServeHTTP`; its regression test passes and domain detail pages render. Shared domain titles/headings apply `.long-string`, and DNSSEC uses the shared 44px check label. The 69-route user/org run failed after fixture appearance-form POSTs exceeded the default 10-write-per-minute limit. The isolated E2E config now raises read/write/health budgets, pending rerun. Security-report metadata has no public form URL; invite, tenant role/resource, and report fixtures remain incomplete.
- [x] IDEA.md's `### Page routes` inventory now has paired-API validation in `TestServeHTTPMountsPublicHealthAndGeneratedDocs`; each declared API method/path must exist in the IDEA or AI API inventory, including composite routes and enabled `{base}` agent scopes.
- [ ] `src/web/templates_test.go` applies shared-shell assertions to `Renderer.PageNames()`; feature packages have independent shared-shell, route, and form tests, but there is no single conformance sweep across every registered public, admin, and tenant page.
- [ ] Billing layout lacked the skip-to-navigation link required by the public page shell; the layout and navigation now expose the matching link and target. Primary agent must run billing page accessibility conformance before removing this entry after commit.
- [ ] Hosting and managed-database tenant pages use the shared external page shell with feature stylesheets; workload and agent pages use shared styles. Their packages have selected shell, locale, route, form, and asset checks, but the full set has not been reviewed against the applicable AI.md feature and PART 16 requirements.
- [ ] Form, table, link-resolution, theme, responsive, accessibility, and error-state conformance remains incomplete across the full registered page inventory. Existing tests cover selected paths, not every route.
- [ ] Translation coverage is still incomplete across server and feature pages, CLI, and agent output, despite PART 31's 100% requirement. Many surfaces already use locale keys; `TODO.AI.md` and `docs/translating.md` record remaining untranslated or unreviewed output.
- [ ] PART 10 owner-key migration remains incomplete. The explicit phase-3 migration now covers account references in the shared remote schema and rebuilds users.db SQLite owner tables with snapshots, preserving indexes/triggers and checking row counts/foreign keys; regression coverage includes opaque and numeric-shaped text keys. SQLite startup now runs users.db owner migrations first, caches stored key types, and then rebuilds server.db owner columns; coverage exercises both database files. MSSQL constraint/index and remote-driver behavior remain unverified. Existing INTEGER-affinity rows may already have lost leading zeroes from numeric-shaped text account IDs, which cannot be reconstructed without an AI.md rule for the ambiguous mapping; the template inbox records that conflict.
- [x] New profile-token template text uses translation keys present in all eight locales.
- [ ] Compliance control titles, remediation text, severity and breach-status labels now use translation-key families in the template; the stable-ID control/remediation keys are pending in every locale.
- [x] Security-settings duration defaults use translated interpolation fields and locale messages in all eight locales.
- [x] About page: the heading repeated the application brand, and its first card repeated the heading; the heading is now localized as About and the first card as Description.
- [x] Security disclosure policy, acknowledgements, and report-status pages lacked breadcrumbs to their `/server/security` hub; all states now include the required breadcrumb.
- [x] `docs/cli.md` omitted read-only config/scheduler commands, encrypted security report export, and secret rotation; their behavior is now documented.

## Pass 6: Code Flow Trace
- [ ] Translation locale resolution, visible strings, and document `lang`/`dir` coverage have not been traced across all feature pages, CLI, and agent output.
