# CasHp

[![CI](https://github.com/webappsgo/cashp/actions/workflows/ci.yml/badge.svg)](https://github.com/webappsgo/cashp/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/webappsgo/cashp)](https://github.com/webappsgo/cashp/releases)
[![License](https://img.shields.io/github/license/webappsgo/cashp)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/webappsgo-cashp/badge/?version=latest)](https://webappsgo-cashp.readthedocs.io/en/latest/)

## About

CasHp is a self-hosted hosting control panel for websites, applications,
containers, virtual machines, email, DNS, databases, security, backups,
monitoring, and support. It includes the `cashp` server, the required
`cashp-cli` companion, and the `cashp-agent` for remote monitoring.
Product scope and behavior are defined in [IDEA.md](IDEA.md); [AI.md](AI.md)
is the read-only implementation specification.

The server renders public, account, and administration pages with Go
templates. Pages work without JavaScript, with browser scripts used only for
progressive enhancement. The running server exposes versioned APIs and
generates its OpenAPI contract from registered routes.

## Features

- Server-rendered public, account, and administration pages
- User, organization, and API-token management
- Hosting, database, workload, billing, and support management
- Scheduling, backups, notifications, metrics, GeoIP, and updates
- Installable PWA with offline copies of eligible public pages
- Tor hidden-service support and optional I2P hosting
- Static server, client, and remote-agent binaries

Core features are not gated by payment. Billing may enforce resource quotas;
availability of host-service operations depends on the configured backend and
enabled features. Consult the running server's OpenAPI document for its active
API surface.

The embedded language catalogs support English, Spanish, French, German,
Italian, Arabic, Japanese, and Chinese. The server's `i18n.available_languages`
setting can narrow this list while retaining the six required languages.

## Production

Building from source requires Docker and GNU Make; the Go toolchain runs
inside `casjaysdev/go:latest`. Prebuilt release binaries do not require either
tool.

```sh
git clone https://github.com/webappsgo/cashp.git
cd cashp
make build
```

Build outputs stay outside the checkout under `$PROJECT_TMP_DIR/go/bin`; by
default, `$PROJECT_TMP_DIR` is `${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp`.
Use a published image or a release binary for deployment. The server creates
its default `server.yml` on first run and selects and persists an available
port in the configured range when no port is set. It discloses the one-time
administrator setup token only on an interactive operator TTY. If no secure
TTY is available, root can rotate the pending token with
`cashp --maintenance setup-token` from an interactive TTY. Redeem it at the
setup URL shown in startup output. See [installation](docs/installation.md) and
[configuration](docs/configuration.md).

For a container image, use `make docker`. The target verifies the required
runtime commands and waits for healthy Tor status; it reports a skip when
outbound network access is unavailable unless `REQUIRE_OVERLAY=1` is set.
Persistent application data belongs in the configured data and backup
directories; see the installation guide before deploying.

## Client

`cashp-cli` is the command-line companion for interacting with a CasHp server.
`cashp-agent` is a service for remote machines and connects outbound
to the configured server. `make build` builds all three binaries for the local
platform and all eight supported platforms. See the [CLI reference](docs/cli.md)
and run each binary with `--help` for its supported commands and options.

## Configuration

The server reads `server.yml` from its resolved configuration directory.
Command-line directory options and environment variables can override the
default paths. See the [configuration guide](docs/configuration.md) for path
precedence, environment variables, and settings.

## API

The server includes health and readiness probes, client autodiscovery,
account and organization APIs, tenant hosting and managed database APIs,
billing and support APIs, administration endpoints, and anonymous,
rate-limited browser report intake. The running server's generated OpenAPI
document is the exact route contract. See the [API reference](docs/api.md).

## Other

- [Browser pages](docs/browser.md)
- [Admin panel](docs/admin.md)
- [Security](docs/security.md)
- [Integrations](docs/integrations.md)
- [Translation and accessibility](docs/translating.md)
- [Development](docs/development.md)

## Development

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
docker run --rm --name cashp-docs-$(od -An -N4 -tx1 /dev/urandom | tr -d ' \n') \
  -v "$PWD:/workspace" -w /workspace python:3.12-alpine \
  sh -c 'pip install --no-cache-dir -r docs/requirements.txt && mkdocs build --strict --site-dir /tmp/cashp-site'
```

The standalone endpoint checks run against an already-running server and do
not build or start one. They read the live OpenAPI document, enumerate public
and module/admin browser page routes, and exercise every advertised API method
and path. Each response status must match an exact status, range, or default
response declared for the operation. GET routes receive JSON, plain-text, and
HTML content-negotiation requests; HEAD checks require matching status, content
type, and representation metadata, an empty response body, and no
`Set-Cookie` header. The HTTP suite cannot snapshot application database state;
Go-side route tests cover GET and HEAD state-invariance. The suite also includes
explicit metrics and static-route checks:

```sh
CASHP_BASE_URL=http://localhost:64580 ./tests/test_endpoints.sh
```

Use `--debug` to enable Bash execution tracing and `--color auto|yes|no` to
control colored output. `TEST_ENDPOINTS_COLOR_FLAG` sets the default color
mode, while `NO_COLOR` disables colors when set.

The browser end-to-end suite is separate and runs on demand in Docker.

It requires Docker and OpenSSL to create a short-lived, certificate-pinned
HTTPS test server.

```sh
./tests/e2e.sh
```

See the [development guide](docs/development.md) for build, verification, and
contribution instructions.

## Disclaimer

This software is provided "as is" without warranty of any kind. Review and
test it for your environment before production use. The authors are not
responsible for damage, data loss, or operational issues resulting from its
use. The software is not legal, financial, medical, or other professional
advice. Third-party services remain subject to their own terms, and no
software can be guaranteed free of security vulnerabilities. By using CasHp,
you acknowledge these limitations.

## License

CasHp is licensed under the MIT License. See [LICENSE.md](LICENSE.md) for the
full text.
