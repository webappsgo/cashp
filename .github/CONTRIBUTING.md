# Contributing to CasHp

## Local setup and checks

CasHp builds, tests, and lints Go code in Docker using `casjaysdev/go:latest`;
GNU Make and Docker are required. `make test` runs the lint, vulnerability,
unit, coverage, and basic binary checks. The documentation build uses an
ephemeral Python container.

```sh
make test
make build
make docker
PROJECT_TMP_DIR="${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp"
mkdir -p "$PROJECT_TMP_DIR/runs"
RUN_DIR=$(mktemp -d "$PROJECT_TMP_DIR/runs/cashp-XXXXXX")
trap 'rm -r -- "$RUN_DIR"' EXIT
docker run --rm --name "cashp-docs-$(od -An -N4 -tx1 /dev/urandom | tr -d ' \n')" \
  -v "$PWD:/workspace" -v "$RUN_DIR:/output" -w /workspace python:3.14-slim@sha256:6d1ef73b35eb9aa9e2e268517bc82e2e8ec7a74dbac397b46c70b020331084d0 \
  sh -c 'pip install --no-cache-dir -r docs/requirements.txt && mkdocs build --strict --site-dir /output/site'
```

See the [development guide](../docs/development.md) for the repository layout,
test suites, and build variables.
See the [translation guide](../docs/translating.md) to update the shared locale
catalogs or contribute a new language.

## Changes

The long-lived branch is `main`. Maintainers and automation push changes to
`main` through the repository's `gitcommit` workflow. External contributors
should work in a fork and open a pull request against `main`. Do not force-push
or delete `main`.

Include tests for behavior changes and update the relevant documentation,
configuration examples, and API inventory with code changes. Keep changes
focused and describe the commands and results used to verify them. Pull
requests must complete the checklist in the repository's pull request template.

## Vulnerabilities

Do not report security vulnerabilities in public issues or pull requests. Use
[GitHub private vulnerability reporting](https://github.com/webappsgo/cashp/security/advisories/new)
and follow the process in [SECURITY.md](SECURITY.md). Deployed instances also
publish `/.well-known/security.txt`, `/server/security`, and
`/server/contact?security_id=...` for their security-reporting flow.
