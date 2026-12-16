# Project Audit

Started: 2026-12-04
Last reviewed: 2026-12-16 against the current AI.md, IDEA.md, and SPEC.md.

## Pass 1: Security
- [x] `src/guard/enumeration.go`: malformed stored password hashes returned before the dummy Argon2id verification; malformed hashes now take the decoy verification path.
- [x] `src/admin/auth.go`: admin password and MFA verification lacked the response-time floor; both paths now pad after the rate-limit exemption.
- [x] `src/api/response.go`: successful public JSON responses pass through one encoder that applies tagged-field allow-listing, debug-only stripping, URL query redaction, internal IP/path scrubbing, and field-specific string bounds.

## Pass 2: Code Quality
- [x] `src/dbservice/pages.go`: database page template execution errors were discarded after a 200/status response was committed; rendering now buffers, handles execution failure, and writes only after successful rendering.
- [ ] `src/billing/templates/page/tenant_overview.tmpl`, `tenant_invoices.tmpl`, and `tenant_invoice.tmpl`: invoice tables had duplicated nested wrappers and class names, leaving malformed markup; changed to one shared `.table-wrapper` per table. Primary agent must run the billing template and HTML conformance checks before closing this finding.

## Pass 3: Logic
- [x] `src/admin/auth.go`: MFA completion ignored pending-session deletion failure and could issue a full session while a partial session remained; completion now fails closed.
- [x] `src/admin/auth.go`: a failed `last_login` update returned after setting a session cookie, leaving a successful login with an empty response; it now logs and completes the redirect.

## Pass 4: Documentation Completeness
- [x] `docs/configuration.md` omitted `CACHE_URL` and mislabeled startup and path variables; its environment table now reflects AI.md's init-only/runtime distinction and includes the required directory and feature variables.
- [x] `docs/admin.md` omitted compliance snapshot generation, status and download details; the compliance dashboard section now documents the lifecycle and report route.
- [x] `docs/api.md` omitted the compliance snapshot API and the administrator profile-token API; both route families are now documented with their access and response purpose.
- [x] `security.account_lockout.*` is documented in `docs/configuration.md`, typed and validated in `src/config`, exposed through admin settings, and enforced by the account lockout flow.

## Pass 5: Spec Compliance
- [ ] IDEA.md now has a `### Page routes` inventory, and `TestServeHTTPMountsPublicHealthAndGeneratedDocs` compares its route paths with mounted handlers. The parser requires a non-empty paired-API column but does not verify that each declared API route exists or corresponds to the page/action; add that drift check.
- [ ] `src/web/templates_test.go` applies shared-shell assertions to `Renderer.PageNames()`; feature packages have independent shared-shell, route, and form tests, but there is no single conformance sweep across every registered public, admin, and tenant page.
- [ ] Billing layout lacked the skip-to-navigation link required by the public page shell; the layout and navigation now expose the matching link and target. Primary agent must run billing page accessibility conformance before removing this entry after commit.
- [ ] Hosting and managed-database tenant pages use the shared external page shell with feature stylesheets; workload and agent pages use shared styles. Their packages have selected shell, locale, route, form, and asset checks, but the full set has not been reviewed against the applicable AI.md feature and PART 16 requirements.
- [ ] Form, table, link-resolution, theme, responsive, accessibility, and error-state conformance remains incomplete across the full registered page inventory. Existing tests cover selected paths, not every route.
- [ ] Translation coverage is still incomplete across server and feature pages, CLI, and agent output, despite PART 31's 100% requirement. Many surfaces already use locale keys; `TODO.AI.md` and `docs/translating.md` record remaining untranslated or unreviewed output.
- [x] New profile-token template text uses translation keys present in all eight locales.
- [ ] Compliance control titles, remediation text, severity and breach-status labels now use translation-key families in the template; the stable-ID control/remediation keys are pending in every locale.
- [x] Security-settings duration defaults use translated interpolation fields and locale messages in all eight locales.
- [x] About page: the heading repeated the application brand, and its first card repeated the heading; the heading is now localized as About and the first card as Description.
- [x] Security disclosure policy, acknowledgements, and report-status pages lacked breadcrumbs to their `/server/security` hub; all states now include the required breadcrumb.
- [x] `docs/cli.md` omitted read-only config/scheduler commands, encrypted security report export, and secret rotation; their behavior is now documented.

## Pass 6: Code Flow Trace
- [ ] Translation locale resolution, visible strings, and document `lang`/`dir` coverage have not been traced across all feature pages, CLI, and agent output.
