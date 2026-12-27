# Project Rules (PART 2, 3, 4)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never commit runtime data, credentials, generated build output, or test artifacts as source.
- Never put application source outside `src/`, Dockerfiles outside `docker/`, or MkDocs/ReadTheDocs content outside `docs/`.
- Never change frozen internal names or filesystem paths without an explicit migration.
- Never add an unapproved dependency, omit required license attribution, or embed third-party data without its required provenance and license review.
- Never create root files or directories outside AI.md's exhaustive allowed lists.

## CRITICAL — ALWAYS DO

- License source under MIT by default and built binaries/images/packages under GPL-3.0-or-later unless the project explicitly declares an allowed distribution license; include third-party notices.
- Keep Go package directories singular, except the named `src/paths/` and `src/server/metrics/` exceptions.
- Resolve project and frozen internal names from IDEA.md and repository state; keep `AGENTS.md` a real-file copy of the root `CLAUDE.md` loader.
- Use the platform-specific config, data, cache, log, security, database, and backup paths in PART 4; `/config` and `/data` are container-only paths.
- Keep `docs/` exclusively for the MkDocs/ReadTheDocs documentation set and keep all operator, admin, API, and integration documentation current.

## Key rules

- Keep team AI configuration committed and personal settings, credentials, and runtime state ignored.
- Use `$PROJECT_TMP_DIR/go/{bin,release}/` outside the checkout for local outputs; do not create build output in the project tree.
- Every shipped binary supports all four required operating systems and both amd64 and arm64; use Go libraries compatible with `CGO_ENABLED=0`.
- Preserve third-party license terms, notices, copyrights, provenance, and required source availability.

For complete details, see AI.md PART 2, 3, 4.
