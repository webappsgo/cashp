# CasHp

CasHp is a self-hosted hosting control panel for websites, applications,
containers, virtual machines, email, DNS, databases, security, backups,
monitoring, and support. It includes the `cashp` server, required `cashp-cli`
companion, and `cashp-agent` for remote monitoring.

The server renders public, account, and administration pages with Go
templates. Core forms and navigation work without JavaScript; browser scripts
add progressive enhancements and capabilities that require browser APIs. The
running server exposes versioned APIs and generates its OpenAPI contract from
registered routes.

[![CI](https://github.com/webappsgo/cashp/actions/workflows/ci.yml/badge.svg)](https://github.com/webappsgo/cashp/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsgo/cashp)](https://github.com/webappsgo/cashp/releases)
[![License](https://img.shields.io/github/license/webappsgo/cashp)](LICENSE.md)
[![Docs](https://img.shields.io/badge/docs-repository-blue)](https://github.com/webappsgo/cashp/tree/main/docs)

## 📦 Install

Download a release binary for your operating system and architecture from the
[GitHub releases page](https://github.com/webappsgo/cashp/releases), or run
the published container image. Building from source requires Docker and GNU
Make; prebuilt binaries do not.

See the [installation guide](https://github.com/webappsgo/cashp/tree/main/docs/installation.md)
for Docker, native binary, systemd, persistent data, and first-run setup
instructions. The server creates its default `server.yml` on first run and selects and persists an available
port in the configured range when no port is set. It discloses the one-time
administrator setup token only on an interactive operator TTY. If no secure
TTY is available, root can rotate the pending token with
`cashp --maintenance setup-token` from an interactive TTY. Redeem it at the
setup URL shown in startup output. See the [configuration guide](https://github.com/webappsgo/cashp/tree/main/docs/configuration.md)
for path precedence and settings.

On an installed server, root can use `cashp --maintenance setup` to initiate
typed-confirmation recovery for the primary admin's credentials or MFA. See
the [admin guide](https://github.com/webappsgo/cashp/tree/main/docs/admin.md)
for the recovery flow.

## 🐳 Docker

The published image is `ghcr.io/webappsgo/cashp`. The Compose file is
[`docker/docker-compose.yml`](docker/docker-compose.yml); see the
[installation guide](https://github.com/webappsgo/cashp/tree/main/docs/installation.md)
before deploying and persist both configuration and application data. For a
local image build, use `make docker`. The target verifies required runtime
commands and waits for healthy Tor status; it reports a skip when outbound
network access is unavailable unless `REQUIRE_OVERLAY=1` is set.

## 🖥️ Client CLI: `cashp-cli`

`cashp-cli` is the command-line companion for interacting with a CasHp server.
Use `cashp-cli --help` to list command groups, or `cashp-cli COMMAND --help`
for a command's options. Common examples:

```sh
cashp-cli --server https://cashp.example.com health
cashp-cli --server https://cashp.example.com version
```

| Option | Purpose |
|---|---|
| `--server URL` | Select the server |
| `--config NAME` | Select client configuration |
| `--token TOKEN` or `--token-file FILE` | Authenticate to the server |
| `--user NAME` | Select user or organization context |
| `--output FORMAT` or `--json` | Select output format |
| `--color MODE`, `--lang CODE` | Set terminal color mode and language |

See the [CLI reference](https://github.com/webappsgo/cashp/tree/main/docs/cli.md)
and [API reference](https://github.com/webappsgo/cashp/tree/main/docs/api.md)
for complete options and behavior.

## 🤖 Agent: `cashp-agent`

`cashp-agent` monitors remote machines and connects outbound to the configured
server. See the [installation guide](https://github.com/webappsgo/cashp/tree/main/docs/installation.md#agent-service)
for enrollment and service setup, and the
[CLI reference](https://github.com/webappsgo/cashp/tree/main/docs/cli.md) for
its options.

## Features

- Server-rendered public, account, tenant, and administration pages
- User, organization, custom-domain, and API-token management
- Hosting, managed databases, workloads, billing, and support management
- Scheduling, backups, notifications, metrics, GeoIP, and updates
- Installable PWA with offline copies of eligible public pages in installed-app mode
- Tor hidden-service support and optional I2P hosting
- Overlay pages use privacy-safe contact details: Tor shows only `tor.contact_email`; I2P shows no operator email address
- Static server, client, and remote-agent binaries

Core features are not gated by payment. Billing may enforce resource quotas;
availability of machine-service operations depends on the configured backend and
enabled features. Consult the running server's OpenAPI document for its active
API surface.

The embedded language catalogs support English, Spanish, French, German,
Italian, Arabic, Japanese, and Chinese. The server's
`i18n.available_languages` setting can narrow this list while retaining the
six required languages. The project currently credits no named translators
across its eight supported languages; see the
[translation guide](https://github.com/webappsgo/cashp/tree/main/docs/translating.md)
for the catalog workflow and credit policy.

## Guides

- [Browser pages](https://github.com/webappsgo/cashp/tree/main/docs/browser.md)
- [Admin panel](https://github.com/webappsgo/cashp/tree/main/docs/admin.md)
- [Managed databases](https://github.com/webappsgo/cashp/tree/main/docs/databases.md)
- [Configuration](https://github.com/webappsgo/cashp/tree/main/docs/configuration.md)
- [API](https://github.com/webappsgo/cashp/tree/main/docs/api.md)
- [Security](https://github.com/webappsgo/cashp/tree/main/docs/security.md)
- [Integrations](https://github.com/webappsgo/cashp/tree/main/docs/integrations.md)
- [Translation guide](https://github.com/webappsgo/cashp/tree/main/docs/translating.md)
- [Development](https://github.com/webappsgo/cashp/tree/main/docs/development.md)

## Disclaimer

This software is provided "as is" without warranty of any kind. Review and
test it for your environment before production use. The authors are not
responsible for damage, data loss, or operational issues resulting from its
use. The software is not legal, financial, medical, or other professional
advice. Third-party services remain subject to their own terms, and no
software can be guaranteed free of security vulnerabilities. By using CasHp,
you acknowledge these limitations.

## 🛠️ Development

Run the required test and binary-validation gate with:

```sh
make test
```

The Makefile has six targets: `build`, `test`, `release`, `docker`, `clean`,
and `help`. `make test` verifies generated API snapshots, runs the Go and shell
quality checks, vulnerability scan, unit tests with coverage enforcement, and
the basic Docker binary-validation tier. `make build` creates debug binaries
for the local platform and all eight supported platforms. Build and test
outputs stay under `$PROJECT_TMP_DIR`, outside the checkout.

Build the documentation in an ephemeral Python container with:

```sh
PROJECT_TMP_DIR="${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp"
mkdir -p "$PROJECT_TMP_DIR/runs"
RUN_DIR=$(mktemp -d "$PROJECT_TMP_DIR/runs/cashp-XXXXXX")
trap 'rm -r -- "$RUN_DIR"' EXIT
docker run --rm --name "cashp-docs-$(od -An -N4 -tx1 /dev/urandom | tr -d ' \\n')" \
  -v "$PWD:/workspace" -v "$RUN_DIR:/output" -w /workspace python:3.14-slim \
  sh -c 'pip install --no-cache-dir -r docs/requirements.txt && mkdocs build --strict --site-dir /output/site'
```

The standalone endpoint checks run against an already-running server. They read
the live OpenAPI document, enumerate public and module/admin browser page
routes, and exercise advertised API methods and paths. They check response
statuses and content negotiation; Go-side route tests cover GET and HEAD
state-invariance. The suite also checks metrics and static routes:

```sh
CASHP_BASE_URL=http://localhost:64580 ./tests/test_endpoints.sh
```

Use `--debug` to enable Bash execution tracing and `--color auto|yes|no` to
control colored output. `TEST_ENDPOINTS_COLOR_FLAG` sets the default color
mode, while `NO_COLOR` disables colors when set.

The browser end-to-end suite is separate and runs on demand in Docker. It
requires Docker and OpenSSL to create a short-lived, certificate-pinned test
server:

```sh
./tests/e2e.sh
```

See the [development guide](https://github.com/webappsgo/cashp/tree/main/docs/development.md)
for build, verification, and contribution instructions.

## 📄 License

CasHp source code is licensed under the MIT License. Built binaries are
licensed under GPL-3.0-or-later. See [LICENSE.md](LICENSE.md) for the source
license and third-party attributions.
