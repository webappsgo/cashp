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

## Pass 5: Spec Compliance
- [ ] IDEA.md now has a `### Page routes` inventory based on IDEA product scope and registered feature handlers. Verify exact page/action coverage and page-to-API pairings against the route registry; add drift tests so omissions fail validation.
- [ ] `src/web/templates_test.go` applies shared-shell assertions only to `Renderer.PageNames()`, while feature page templates are rendered by separate packages and bypass that conformance coverage.
- [ ] Auth and billing layouts use legacy `page-head`/`lede` markup rather than the required shared `page-header`/`page-title`/`page-lead` shell classes.
- [ ] Hosting, database, workload, and agent pages use separate layouts and classes rather than the shared page shell and component classes required for registered pages.
- [ ] Feature-page form, table, link-resolution, theme, responsive, and accessibility conformance has not been verified against the full registered route inventory.
- [ ] Auth, admin, support, billing, hosting, database, and orchestrator user-facing text remains untranslated, despite PART 31's 100% translation requirement; `docs/translating.md` accurately records the gap.

## Pass 6: Code Flow Trace
- [ ] Translation locale resolution, visible strings, and document `lang`/`dir` coverage have not been traced across all feature pages, CLI, and agent output.
