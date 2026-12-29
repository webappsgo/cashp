# Contributing

CasHp is a Go project that builds to three single static binaries. Everything
about the build is designed so that the result is reproducible and so that
nobody has to install a toolchain on their workstation.

## Requirements

Build and unit-test targets require **Docker and GNU Make**. The Go toolchain
runs inside a container; you do not need Go installed on the local machine. The Incus
binary integration suite and Python/MkDocs documentation tools are only needed
for those specific checks.

```bash
git clone https://github.com/webappsgo/cashp.git
cd cashp
make build
```

`make build` creates the debug server, CLI, and agent binaries for the local
platform and all eight supported platforms under `$PROJECT_TMP_DIR/go/bin/`.
By default, `$PROJECT_TMP_DIR` is
`${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp`.

!!! warning "Use the project toolchain"
    Go builds, tests, and linters run inside `casjaysdev/go:latest` through
    Docker. The full operating-system integration suite uses Incus separately.

## Repository layout

```text
src/            Go source — server entry point
src/client/     cashp-cli
src/agent/      cashp-agent
docker/         Dockerfile and compose files
docs/           This documentation
```

`src/` is the server's `main` package. `src/client/` and `src/agent/` are the
two additional binaries, and each is built only if its directory exists.

## Make targets

| Target | What it does |
|---|---|
| `make build` | Build debug server, CLI, and agent binaries for the local platform and all eight supported platforms |
| `make test` | Verify generated API snapshots; run Go vet, staticcheck, govulncheck, ShellCheck, shfmt, unit tests with coverage, the isolated 200-request-per-outcome authentication timing contract, then the basic binary checks |
| `make release` | Build production binaries for all eight platforms and create version, source archive, and checksum files in `$PROJECT_TMP_DIR/go/release/`; does not publish |
| `make docker` | Build and load the local-platform container image; does not push |
| `make clean` | Remove `$PROJECT_TMP_DIR/go/bin/` and `$PROJECT_TMP_DIR/go/release/` |
| `make help` | List the available Makefile targets (also the default target) |

The Makefile provides only the six targets listed above. Documentation builds
use the MkDocs tools directly rather than an additional Make target.

`make build` depends on `clean`, so each build starts with empty output
directories. `make release` empties only `$PROJECT_TMP_DIR/go/release/` and
builds production artifacts there without using or modifying
`$PROJECT_TMP_DIR/go/bin/`.

### Build variables

Everything is overridable on the command line.

| Variable | Default |
|---|---|
| `VERSION` | `VERSION` environment/command value, then non-empty `release.txt`, then the short Git commit, then `devel` outside Git |
| `PLATFORMS` | `linux/amd64 linux/arm64 darwin/amd64 darwin/arm64 windows/amd64 windows/arm64 freebsd/amd64 freebsd/arm64` |
| `PROJECT_TMP_DIR` | `$TMPDIR/{org}/{internal_name}` or `$HOME/.local/tmp/{org}/{internal_name}` |
| `BINDIR` | `$PROJECT_TMP_DIR/go/bin` |
| `RELDIR` | `$PROJECT_TMP_DIR/go/release` |
| `REGISTRY` | `ghcr.io/{org}/{project}` |
| `GO_CACHE` | `$PROJECT_TMP_DIR/go/mod` |
| `GO_BUILD` | `$PROJECT_TMP_DIR/go/build` |
| `DOCKER_MEM` | `8g` |
| `DOCKER_CPUS` | `2` |

`PROJECT_NAME`, `PROJECT_ORG`, and `INTERNAL_NAME` are read from `IDEA.md`
first, then inferred from the git remote or directory path as applicable.

```bash
make build VERSION=1.2.0
make test
make build PLATFORMS="linux/amd64 linux/arm64"
make docker REGISTRY=registry.example.com/cashp
```

The memory and CPU caps exist so a single build container cannot starve other
concurrent builds on the same machine.

### Embedded build info

The linker embeds version metadata into every binary:

| Symbol | Source |
|---|---|
| `main.Version` | `VERSION` |
| `main.CommitID` | `git rev-parse --short=7 HEAD` |
| `main.BuildEpoch` | Unix seconds, UTC, captured once |
| `main.BuildDate` | Derived at runtime from `main.BuildEpoch`; not set by an ldflag |
| `main.OfficialSite` | `site.txt` or the `OFFICIAL_SITE` environment variable |

`BUILD_EPOCH` is embedded in the binaries. `BUILD_DATE` is derived from it for
the Docker image label; the server derives its displayed build date at runtime.

`OFFICIAL_SITE` is optional and is never guessed from the project name or a
domain. Self-hosted deployments leave it empty and use `--server`.

Debug builds keep symbols and DWARF, disable optimization and inlining, and do
not use `-trimpath`. Production release builds use `-trimpath` and `-s -w`.
Both use `CGO_ENABLED=0` and `GOFLAGS=-buildvcs=false` inside the toolchain
container.

## Testing

```bash
make test
./tests/incus.sh
```

`make test` already runs the basic Docker binary-validation tier through
`tests/run_tests.sh`; running that script again immediately afterward is
redundant. `tests/incus.sh` is a separate, developer-started full-app check.

`make test` runs the source suite with coverage inside the container and
enforces a **60% coverage floor**. It runs the authentication response-time
contract separately without coverage instrumentation, because instrumentation
changes the latency the contract measures. The contract still runs in the
gate with its 100 ms floor and 25 ms same-endpoint median bound. The target
also runs the basic binary validation tier through `tests/run_tests.sh` and
fails if total coverage drops below the threshold.

`tests/run_tests.sh` runs the basic Docker binary checks and is part of
`make test`. The broader binary-validation scripts are explicit,
developer-initiated checks: `tests/incus.sh` exercises operating-system and
service-manager integration in Incus, and browser tests run through
`tests/e2e.sh`. The E2E and Incus suites are not run by `make test`. The test
scripts accept `BINDIR` and `RELDIR` where supported so their build artifacts
can be directed to project-scoped temporary output directories. The Incus
script writes binaries and Go caches under `$PROJECT_TMP_DIR/go/` by default
and stores run logs under `$PROJECT_TMP_DIR/runs/`.

`tests/incus.sh` builds Linux debug binaries directly inside
`casjaysdev/go:latest`, then installs the server into throwaway Debian Trixie
systemd and Alpine OpenRC Incus system containers and checks service startup,
API access, and the client and agent. It requires both Docker and Incus. Pass
`systemd`, `openrc`, or `all` as the optional positional argument to select
the init system; the default is `all`. For example, run
`./tests/incus.sh openrc` to test only OpenRC. Use `--port PORT` to change the
service port, `--keep` to retain each container for inspection, `--debug` or
`DEBUG=true` to show sanitized progress diagnostics, and
`--color auto|on|off` to control output. `ALPINE_STABLE` selects the pinned
stable Alpine release for OpenRC testing (default `3.25`);
`CASHP_GO_IMAGE` selects the build image and `CASHP_STARTUP_TIMEOUT` sets the
container startup wait. `PROJECT_TMP_DIR` sets the absolute temporary output
root; `BINDIR`, `GO_CACHE`, and `GO_BUILD` override its binary and cache
locations. `CASHP_INIT_SYSTEM` selects the init system when no positional argument
is given, and `CASHP_KEEP_CONTAINER=true` keeps the test containers. Run
`./tests/incus.sh --help` for every option and environment variable.

`tests/test_endpoints.sh` checks a running server without building or starting
it. It reads the live OpenAPI document, exercises each advertised API method
and path, and requires each response status to match an exact status, range,
or default response declared by that operation. GET operations are requested
with JSON, plain text, and HTML negotiation. Their HEAD checks require matching
status, content type, and representation metadata, an empty response body, and
no `Set-Cookie` header. This HTTP suite cannot snapshot application database
state; GET and HEAD state-invariance is covered by Go-side route tests. It also
checks registered browser pages, metrics authorization, and static routes. Set
`CASHP_BASE_URL`, `CASHP_API_VERSION`, and `CASHP_ADMIN_PATH` to target a
different running server.

`tests/e2e.sh` runs the SSR, no-JavaScript, and full-browser tiers through a
Chromium sidecar. It uses the same project-scoped Go caches as the Make targets,
stores browser artifacts under `$PROJECT_TMP_DIR/runs/`, and mounts the source
checkout read-only. The E2E server uses a loopback SMTP capture so registration
and email verification exercise delivered one-shot links without external
network access. Before creating its private browser network, the script
populates the same project-scoped Go module cache used by the Make targets in
a short-lived toolchain container. A cold cache therefore needs access to the
configured Go module proxy; the isolated E2E runner then sets `GOPROXY=off`.
Docker and OpenSSL are required.
OpenSSL creates a
short-lived certificate in the private run directory, and Chromium pins that
certificate's public key for the HTTPS service-worker checks.
The runner and browser use explicit mappings for the test hostname inside
their private Docker network, so the browser flow does not depend on external
DNS resolution.
The named E2E feature workflows currently cover registration, hosted-site
release, managed database provisioning, support ticket lifecycle, and billing
invoice rendering across SSR, no-JavaScript, and full-browser scenarios where
each workflow applies. Managed database validation uses an invalid name and
asserts the server-rendered error; the browser tiers exercise the native
provisioning form. The harness resets run-scoped fixtures between scenarios.
`PROJECT_TMP_DIR`, `GO_CACHE`, and `GO_BUILD` can override those paths. The
script removes its sidecar, network, runner, and temporary
artifacts when the run ends; use `--keep-artifacts` to retain failure artifacts.
Use `--debug` or `DEBUG=true` for sanitized progress diagnostics.
Set `CASHP_E2E_TIMEOUT` to change the Go test and browser-context timeout
(default `3h`), `CASHP_E2E_RUN` to select a Go test pattern, and
`CASHP_LAYOUT_PATH` to filter registered routes in the layout contract.
Set `CASHP_E2E_DOCKER_TIMEOUT` to change the outer wait for the E2E runner
container (default `4h`); keep it longer than `CASHP_E2E_TIMEOUT` so the
container can finish and report its result.
Set `CASHP_E2E_HOST` to change the test hostname mapped inside the private
Docker network (default `cashp-e2e.test`).

### Database compatibility

Run `./tests/database_compatibility.sh` manually after a database driver,
schema, or timestamp mapping change. GitHub Actions, Gitea Actions, Forgejo
Actions, and Jenkins run it on scheduled CI. GitLab's scheduled pipeline runs
the same driver tests inside the Go toolchain image. Configure each provider's
scheduled pipeline at least quarterly. The standalone script provisions
disposable local PostgreSQL, MySQL, MSSQL, and libSQL containers on a private
Docker bridge and removes them when it exits. It requires no database URL,
external service, or user credential. Test temporary data stays in a private
per-run directory under the project temp root and is removed when the script
exits. The suite checks 64-bit Unix seconds and mapped date-time values from
the 2038 boundary through year 9999. It is not part of `make test` or ordinary
push or pull request gates.

Coverage profiles are written to a disposable run directory under
`${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/runs/`, never into
the repository.

Never skip tests to save time. `make test` must pass before every commit.

## Docker

`make docker` builds `docker/Dockerfile` for `linux/amd64` and `linux/arm64`
via buildx. It is a multi-stage build, so Go compilation happens inside the
image build — no pre-built binaries are needed.

The target builds locally and does **not** push. It checks that the image
contains `bash`, `curl`, `tor`, `i2pd`, and `tini`, starts it, and waits up to
180 seconds for `features.tor.status` to become `healthy` in the JSON health
response. The checker removes its temporary container when it exits.

The checker probes outbound access from the container. When there is no
outbound network and Tor remains `starting` or `unavailable`, it prints
`SKIP: no outbound network` and succeeds. Set `REQUIRE_OVERLAY=1` to require
healthy Tor status even without outbound access; release image workflows use
this setting. A Tor `error`, missing runtime command, or unexpected health
status fails the check.

Publishing to a registry is CI/CD's job, not a developer's laptop's.

## CI/CD

The repository carries workflows for GitHub Actions, GitLab CI, Gitea Actions,
Forgejo Actions, and Jenkins. CI uses explicit toolchain commands rather than
Make targets and runs build, test, lint, and security checks. Workflow changes
must preserve the same required checks across providers.

## Documentation

Documentation is MkDocs with the Material theme, and it lives entirely in
`docs/` with `mkdocs.yml` at the repository root.

Run the local documentation server in an ephemeral container, then open
<http://127.0.0.1:8000>:

```bash
PROJECT_TMP_DIR="${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp"
mkdir -p "$PROJECT_TMP_DIR/runs"
RUN_DIR=$(mktemp -d "$PROJECT_TMP_DIR/runs/cashp-XXXXXX")
trap 'rm -r -- "$RUN_DIR"' EXIT
mkdir -p "$RUN_DIR/site"
docker run --rm --name "cashp-docs-$(od -An -N4 -tx1 /dev/urandom | tr -d ' \n')" \
  -p 127.0.0.1:8000:8000 -v "$PWD:/workspace:ro" -v "$RUN_DIR:/output" -w /workspace \
  python:3.14-slim@sha256:6d1ef73b35eb9aa9e2e268517bc82e2e8ec7a74dbac397b46c70b020331084d0 \
  sh -c 'pip install --no-cache-dir -r docs/requirements.txt && mkdocs serve --dev-addr 0.0.0.0:8000 --site-dir /output/site'
```

The documentation gate runs `mkdocs build --strict`; a broken internal link
or a page missing from the navigation is an error, not a warning. Keep generated
site output in the disposable run directory.

When you change behavior, change the docs in the same commit. Documentation
accuracy is a hard rule here: every command, flag, path, port, environment
variable, and config key in these pages must be verifiable in the source. If
you cannot verify it, do not document it.

## Code conventions

- **Go directory names are singular** — `handler/`, `model/`, `middleware/` —
  to match their package names. Tooling directories (`scripts/`, `docs/`) stay
  plural.
- **`gofmt` decides formatting.** Tabs in Go, two spaces in YAML.
- **No `TODO`, `FIXME`, or `HACK` in committed code**, and no commented-out
  code. Every committed line must work as written — no stubs, no placeholders.
- **Comments go above the line they describe**, never inline, and never inside
  pure data formats such as JSON or `KEY=VALUE` files.
- **Reuse before creating.** Search for an existing helper, constant, or
  component before adding a new one.
- **Every text file ends with exactly one trailing newline.**

## Commits

One logical change per commit. Before committing:

1. `git status --porcelain` and `git diff --stat` to see the real change set
2. `make test` — every test must pass
3. Write the commit message from that output, describing every changed file

Never commit credentials, tokens, API keys, or private keys. All repositories
are treated as public.

## Reporting bugs

Open an issue at
<https://github.com/webappsgo/cashp/issues> with the output of `cashp
--version`, the operating system and version, and the steps to reproduce.

For **security** vulnerabilities, do not open a public issue — use the
[private vulnerability reporting page](https://github.com/webappsgo/cashp/security/advisories/new)
instead.
