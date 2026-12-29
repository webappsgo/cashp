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

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which identity is frozen? | IDEA.md `project_name`, `project_org`, `internal_name`, and existing runtime paths; change only through explicit migration. | PART 3, Naming |
| Where does Go source live? | Under `src/`; Go package directories are singular except named exceptions. | PART 3, Structure |
| Which root files/directories are permitted? | Only the exhaustive PART 3 inventory and explicitly allowed project-specific files. | PART 3, Files |
| Where do source and binary licenses differ? | Source MIT; built binaries/images/packages GPL-3.0-or-later unless declared otherwise. | PART 2, Licensing Policy |
| Which paths apply natively? | OS-specific paths in PART 4; `/config` and `/data` are container-only. | PART 4, OS-Specific Paths |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| `project_name` | Product/project identity and default executable name. |
| `internal_name` | Frozen lowercase runtime/filesystem identity used in service and data paths. |
| `internal_org` | Frozen organization path identity for native OS data/config locations. |
| Rootfs overlay | Committed image build inputs under `docker/rootfs/` and `docker/rootfs-aio/`. |
| Project temp root | Per-project cache/run directory outside the source checkout. |

## QUICK REFERENCE

| Concern | Rule |
|---|---|
| Layout | Source in `src/`, Docker assets in `docker/`, docs in `docs/`, test tooling in `tests/`. |
| Dependency | Approve license before adding; preserve notices, provenance, copyright, and source obligations. |
| Generated/runtime data | Keep binaries, test artifacts, volumes, secrets, and runtime config out of source control. |
| Identity | Resolve from IDEA.md/repository state; never silently rename frozen runtime paths. |
| Loaders | Keep root AGENTS.md and CLAUDE.md as identical short loaders. |

---

For complete details, see AI.md PART 2, 3, 4.
