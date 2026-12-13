# Project Audit

Started: 2026-12-04

## Pass 1: Security
- [x] `src/guard/enumeration.go`: malformed stored password hashes returned before the dummy Argon2id verification; malformed hashes now take the decoy verification path.
- [x] `src/admin/auth.go`: admin password and MFA verification lacked the response-time floor; both paths now pad after the rate-limit exemption.
- [ ] `src/api/response.go`: public successful response values bypass the PART 11 sanitization pipeline; no central allow-list/redaction/truncation stage was found.

## Pass 2: Code Quality
- [x] `src/dbservice/pages.go`: database page template execution errors were discarded after a 200/status response was committed; rendering now buffers, handles execution failure, and writes only after successful rendering.

## Pass 3: Logic
- [x] `src/admin/auth.go`: MFA completion ignored pending-session deletion failure and could issue a full session while a partial session remained; completion now fails closed.
- [x] `src/admin/auth.go`: a failed `last_login` update returned after setting a session cookie, leaving a successful login with an empty response; it now logs and completes the redirect.

## Pass 4: Documentation Completeness
- [x] `docs/configuration.md` omitted `CACHE_URL` and mislabeled startup and path variables; its environment table now reflects AI.md's init-only/runtime distinction and includes the required directory and feature variables.
- [x] `docs/admin.md` omitted compliance snapshot generation, status and download details; the compliance dashboard section now documents the lifecycle and report route.
- [x] `docs/api.md` omitted the compliance snapshot API and the administrator profile-token API; both route families are now documented with their access and response purpose.
- [ ] `docs/configuration.md` has no reference for the `security.account_lockout.*` keys required by AI.md PART 12; the typed config/runtime implementation is also absent and must land before documenting saved behavior.

## Pass 5: Spec Compliance
- [ ] IDEA.md now has a `### Page routes` inventory based on IDEA product scope and registered feature handlers. Verify exact page/action coverage and page-to-API pairings against the route registry; add drift tests so omissions fail validation.
- [ ] `src/web/templates_test.go` applies shared-shell assertions only to `Renderer.PageNames()`, while feature page templates are rendered by separate packages and bypass that conformance coverage.
- [ ] Auth and billing layouts use legacy `page-head`/`lede` markup rather than the required shared `page-header`/`page-title`/`page-lead` shell classes.
- [ ] Hosting, database, workload, and agent pages use separate layouts and classes rather than the shared page shell and component classes required for registered pages.
- [ ] Feature-page form, table, link-resolution, theme, responsive, and accessibility conformance has not been verified against the full registered route inventory.
- [ ] Auth, admin, support, billing, hosting, database, and orchestrator user-facing text remains untranslated, despite PART 31's 100% translation requirement; `docs/translating.md` accurately records the gap.
- [x] New profile-token template text uses translation keys present in all eight locales.
- [ ] Compliance control titles, remediation text, severity and breach-status labels now use translation-key families in the template; the stable-ID control/remediation keys are pending in every locale.
- [x] Security-settings duration defaults use translated interpolation fields and locale messages in all eight locales.

## Pass 6: Code Flow Trace
- [ ] Translation locale resolution, visible strings, and document `lang`/`dir` coverage have not been traced across all feature pages, CLI, and agent output.
