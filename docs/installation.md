# Installation and First Run

CasHp can run in Docker or as a native binary. Building from source requires
Docker and GNU Make; the Go toolchain runs in the project's container.

## Docker

The published image includes the server, Tor, and i2pd. This command publishes
the HTTP listener on the Docker bridge gateway address and keeps application
data in a named volume:

```sh
docker run -d \
  --name cashp \
  -p 172.17.0.1:64580:80 \
  -v cashp-config:/config \
  -v cashp-data:/data \
  ghcr.io/webappsgo/cashp:latest
```

Place a TLS reverse proxy in front of the loopback listener when serving
clearnet traffic. The image's default health check reports server readiness.

## Binary

Download the release binary for the target operating system and architecture
from the [GitHub releases page](https://github.com/webappsgo/cashp/releases),
rename the Linux artifact to `cashp`, then mark it executable and run it:

```sh
mv cashp-linux-amd64 cashp
chmod +x cashp
./cashp
```

Use the matching release artifact for other supported platforms. Run
`cashp --help` to see runtime options.

## Build from source

```sh
git clone https://github.com/webappsgo/cashp.git
cd cashp
make build
```

`make build` creates debug binaries with symbols for `cashp`, `cashp-cli`, and
`cashp-agent` for the local platform and all eight supported platforms in
`$PROJECT_TMP_DIR/go/bin/`. The default project output directory is
`${TMPDIR:-$HOME/.local/tmp}/webappsgo/cashp`. Run `make test` for the API
snapshot, lint, vulnerability, unit, coverage, and basic binary checks.
`make release` creates production artifacts under
`$PROJECT_TMP_DIR/go/release/`; neither target writes build artifacts into the
checkout. The server manages Linux machines, as specified in
[IDEA.md](https://github.com/webappsgo/cashp/blob/main/IDEA.md).

The release target does not tag, push, or publish. `make docker` uses Docker
Buildx to build and load an image for the local platform without pushing it to
a registry.

## Start the server

Run the downloaded Linux release binary in the foreground:

```sh
./cashp
```

On first start, CasHp creates `server.yml` in the resolved configuration
directory and initializes its runtime data. The setup token's plaintext is
shown once only on an interactive operator TTY; the server stores only its
SHA-256 hash. Enter the token at `/server/{admin_path}/setup`. Redeeming it
does not consume it; it remains valid until setup completes. If no secure TTY
was available, root can rotate the pending token with
`cashp --maintenance setup-token` from an interactive TTY. Rotation replaces the
stored hash before displaying the new token. If writing or flushing the token
fails, the old token is already invalid; the command exits with status `74`,
setup remains pending, and the operator must run the command again. See
[Configuration](configuration.md) for path resolution, environment variables,
and server flags.

On an installed server, root can start primary-admin recovery with
`cashp --maintenance setup`. Choose `credentials` to reset the primary admin's
password and profile token through the setup page, or choose `mfa` to clear
only that account's MFA material. Both require typed confirmation.

The default listener is dual-stack at `[::]`. On first run outside an
application container, the server selects an unused port from `64000–64999`
and saves it to `server.yml`; inside Docker, Podman, or Kubernetes, the
container listener defaults to port `80` and the machine-side mapping supplies
the external port. Configure `server.address`, `server.port`, and, when
needed, `server.baseurl` before exposing the service.

## Linux systemd service

On a Linux machine running systemd, install the service with the server binary:

```sh
sudo ./cashp --service --install
```

The installer writes and enables the system unit, then starts it. When run
without system privileges, the server installs a per-user service when the
machine supports one. A system service runs as root for its lifetime under the
project-specific AI.md PART 24 exception: the control plane manages native
machine services, firewall and network settings, container engines, and
hypervisors. Tenant workloads remain isolated from the server process. Check
the service manager and current status with:

```sh
cashp --service --help
systemctl status cashp
```

Use `cashp --service restart` to restart after changing settings that require
a restart. `cashp --service --disable` stops and disables the service while
keeping its data. `cashp --service --uninstall` removes the service and its
state after confirmation; it keeps the binary. For a per-user service, use
`systemctl --user status cashp` and the corresponding `systemctl --user`
commands.

## Persistent data

The configuration, database, logs, backups, and cache use the directories
resolved by the shared path package. SQLite stores server data in
`server.db` and user data in `users.db`. Container deployments use
`/config/cashp/` for configuration and `/data/` for application state,
including `/data/db/sqlite/` for SQLite, `/data/log/cashp/` for logs, and
`/data/backups/cashp/` for backups. Persist both `/config` and `/data` with
volume mounts. Native installs use their platform-specific resolved paths.

## Agent service

The `cashp-agent` binary is included. Sign in to the server and
open **Agents** in the server panel. Choose **Add Agent** to set its name,
tags, and token expiry. The panel shows a one-time command containing the
agent-scoped token; copy it to the target machine and run it with the required
service-management privileges. The command pipes the token through standard
input so it does not appear in agent process arguments. The agent registers,
stores its token in owner-only `agent.yml`, and installs itself as a service.
Treat the command as a secret until it has been used, then clear it from shell
history and other temporary locations.

Use `cashp-agent test` to check the server connection and enrollment, and
`cashp-agent status` to inspect the local enrollment state. For manual
registration or service lifecycle commands, run `cashp-agent --help` on the
target machine to see the supported operations and privilege requirements.

## Related

- [Configuration](configuration.md)
- [Command-line reference](cli.md)
- [Integrations](integrations.md)
