# CasHp

CasHp is a self-hosted hosting control panel for web hosting, applications,
containers, virtual machines, email, DNS, databases, security, backups,
monitoring, and support. It runs as a Go server and includes the required
`cashp-cli` companion plus the `cashp-agent` for remote monitoring.

The server renders its public pages and administration interface with Go
templates. Core forms and navigation work without JavaScript; browser scripts
add progressive enhancements and capabilities that require browser APIs. The
versioned REST API, OpenAPI document, and GraphQL explorer are served by the
running server.

## Build and run

Requirements: Docker and GNU Make. Builds run in the project Go toolchain
container.

```sh
git clone https://github.com/webappsgo/cashp.git
cd cashp
make build
```

The debug build writes local binaries and server, CLI, and agent binaries for
all eight supported platforms under `$PROJECT_TMP_DIR/go/bin/`. By default,
`$PROJECT_TMP_DIR` is `${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp`. See the
[CLI reference](cli.md) for server options. Use a published image or release binary for deployment. The server
creates its configuration and runtime directories on first start. See the
[installation](installation.md) and [configuration](configuration.md) guides.

## Features

- Self-hosted websites, applications, mail, DNS, databases, and workloads
- Server-rendered operator and customer pages with no-JavaScript form flows
- Cluster-aware configuration, monitoring, backups, security, and support
- Required `cashp-cli` companion and required remote monitoring agent

Core features are not gated by payment; billing may apply resource quotas.
Machine-service operations depend on the configured backend and enabled
features.
The running server's OpenAPI document describes the API surface active for
that instance.

## Guides

- [Installation](installation.md)
- [Configuration](configuration.md)
- [Browser pages](browser.md)
- [API reference](api.md)
- [CLI reference](cli.md)
- [Admin panel](admin.md)
- [Hosting](hosting.md)
- [Managed databases](databases.md)
- [Security](security.md)
- [Integrations](integrations.md)
- [Development](development.md)
- [Translation and accessibility](translating.md)

## Live API contract

The server generates OpenAPI from its registered routes. Use the versioned
document for the complete method, path, authentication, and response
information. Its URL is `/api/{api_version}/server/swagger`; the interactive
explorers are at `/server/docs/swagger` and `/server/docs/graphql`. The
configured API version and base path apply to all generated links.

## Project resources

- [Source repository](https://github.com/webappsgo/cashp)
- [Documentation source](https://github.com/webappsgo/cashp/tree/main/docs)
- [Issue tracker](https://github.com/webappsgo/cashp/issues)
- [Product requirements](https://github.com/webappsgo/cashp/blob/main/IDEA.md)

## License

Source code: MIT. Built binaries: GPL-3.0-or-later. See
[LICENSE.md](https://github.com/webappsgo/cashp/blob/main/LICENSE.md) for the
source license and third-party attributions.
