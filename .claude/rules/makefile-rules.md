# Makefile Rules (PART 26)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never use Makefile targets in CI/CD workflows.
- Never run Go build or test commands directly on the local machine.
- Never leave generated binaries or release artifacts tracked.

## CRITICAL — ALWAYS DO

- Keep Makefile targets for local development and use the prescribed container toolchain.
- Build with `CGO_ENABLED=0`, reproducible metadata, and the complete platform matrix.
- Provide the required build, test, lint, coverage, docs, and cleanup targets with explicit behavior.
- Keep build output in `$PROJECT_TMP_DIR/go/bin/` and release output in `$PROJECT_TMP_DIR/go/release/`, outside the checkout.

## Key rules

- CI expresses each command directly instead of invoking Makefile targets.
- Resolve the official site and build identity only from the sources prescribed by PART 26.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| May local Go commands run on the host? | No. Build/test/lint toolchains run in the prescribed Docker/VM environment. | PART 26, Toolchain |
| May CI call a Makefile target? | No. CI lists explicit commands directly. | PART 26, CI Separation |
| Where do local outputs go? | `$PROJECT_TMP_DIR/go/bin/` and `$PROJECT_TMP_DIR/go/release/`, outside the checkout. | PART 26, Output Paths |
| Which build matrix is required? | Eight OS/architecture targets with `CGO_ENABLED=0`. | PART 26, Build Targets |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Project temp root | Stable per-project temp/cache root outside the checkout. |
| Go module cache | Canonical `go/mod` cache shared by build/test/E2E. |
| Go build cache | Canonical `go/build` cache shared by build/test/E2E. |
| Debug build | Local-symbol build written to the canonical bin output directory. |
| Release build | Reproducible cross-platform output written to the canonical release directory. |

## QUICK REFERENCE

| Target | Rule |
|---|---|
| `build`, `release` | Run in Docker, set metadata explicitly, disable CGO, and keep artifacts out of checkout. |
| `test`, `lint`, `coverage` | Use prescribed container workflow, project temp, and actual exit status. |
| `docs` | Build MkDocs from `docs/` and keep generated site output in temp. |
| `clean` | Remove only exact project-owned generated outputs; never broad host paths. |

---

For complete details, see AI.md PART 26.
