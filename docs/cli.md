# Command-line Reference

CasHp builds three binaries: `cashp` (server), `cashp-cli` (client), and
`cashp-agent` (remote monitoring agent). Each binary accepts `--help` and
`--version`; its help output is the definitive command list for that build.

## Server: `cashp`

| Flag | Description |
|---|---|
| `-h`, `--help` | Show flag help |
| `-v`, `--version` | Print build identity, build date, Go version, and OS/architecture |
| `--status` | Probe the local health endpoint; healthy returns `0`, unhealthy or unreachable returns `1` |
| `--mode production\|development\|debug` | Select the application mode for this run |
| `--debug` | Enable debug logging and debug endpoints |
| `--color auto\|on\|off` | Select terminal color behavior; `on` and `off` also accept the project's truthy/falsey values |
| `--lang CODE` | Select the language for command output |
| `--config DIR` | Set the configuration directory |
| `--data DIR` | Set the data directory |
| `--cache DIR` | Set the cache directory |
| `--log DIR` | Set the log directory |
| `--backup DIR` | Set the backup directory |
| `--pid FILE` | Set the PID file path |
| `--address ADDR` | Set the listen address |
| `--baseurl PATH` | Set the URL path prefix |
| `--port PORT` | Set one HTTP port or an `HTTP,HTTPS` pair |
| `--daemon` | Run detached from the terminal |
| `--i2p` | Enable the I2P eepsite |
| `--shell ACTION [SHELL]` | Print shell completions or initialization instructions |
| `--service CMD` | Start, stop, restart, reload, install, disable, or uninstall the service |
| `--maintenance CMD` | Run a maintenance operation |
| `--maintenance setup` | Initialize missing first-run setup state, or start root-confirmed primary-admin credential or MFA recovery |
| `--maintenance setup-token` | Rotate a pending first-run or recovery setup token (root and interactive stdin/stdout TTY required) |
| `--maintenance token` | Show the operator token as `adm_...` plus its last four characters |
| `--maintenance config show` | Print merged configuration values and the source layer for each key; secret values are masked |
| `--maintenance scheduler list` | Print task state as JSON from the existing database |
| `--maintenance scheduler show <id>` | Print one task's state as JSON |
| `--maintenance scheduler history <id>` | Print up to 100 newest runs as JSON |
| `--maintenance security export TRACKING_ID [--output FILE]` | Export the encrypted maintainer notification for a report; requires `server.token` or root |
| `--maintenance secret rotate {installation_secret\|encryption_key}` | Rotate one supported root secret; requires `server.token` or root, a reason, and typed confirmation |
| `--update [CMD]` | Check for or apply a server update |

Use `cashp --service --help` to inspect the service manager and available
commands. `cashp --status` reports uptime, mode, cluster and overlay-network
state on stdout when healthy. When I2P is enabled and running, it reads the
local `.b32.i2p` hostname file for the status output even if `i2p.expose` is
false; public health and autodiscovery keep the address hidden in that case.
It writes its failure reason to stderr and returns `1` when the local server
is unhealthy or unreachable. Directory overrides reject control characters and `..` path
segments, then create the resolved directory tree with owner or system
permissions before server startup.

The server, `cashp-cli`, and `cashp-agent` expose the same shell integration.
Use `--shell completions [SHELL]` to print completions for Bash, Zsh, Fish, or
PowerShell (`powershell` or `pwsh`); omitting `SHELL` detects it from `$SHELL`.
`--shell init [SHELL]` prints the corresponding profile command. For `sh`,
`dash`, or `ksh`, initialization prints a comment that evaluates as a no-op;
`completions` returns a usage error (exit 2).

`cashp --update check` checks the configured release channel without
installing. `cashp --update` or `cashp --update yes` installs an available
server update; `cashp --update branch stable|beta|devel` changes the server's
channel. `--maintenance update` is an alias. Scheduled update checks honor
`update.defer_days`; manual checks do not. Scheduled auto-install is
off by default and requires a system-privileged server process. Windows service
updates stop and start the service through the Service Control Manager.

`cashp-agent --update check` checks the agent release published by its server.
An agent update downloads the platform binary over HTTPS with its agent token,
verifies the advertised SHA-256, replaces the installed binary atomically, and
exits so its service manager can restart it. Automatic installation is
controlled by the agent's `update.auto` setting.

`cashp --maintenance setup` initializes only missing first-run setup state. On
an installed server, root selects `credentials` or `mfa` recovery and types the
displayed confirmation. Credential recovery prints a one-time setup token;
the browser flow changes the primary admin password and profile token while
preserving the account and MFA state. MFA recovery clears only the primary
admin's MFA material and sessions. Neither operation resets configuration,
user accounts, resources, or unrelated tokens.

`cashp --maintenance setup-token` atomically replaces only the pending setup
token hash in `setup_token.txt`, retaining its recovery scope, and prints the
replacement once. It requires administrator privileges and an interactive
terminal on both stdin and stdout; it refuses when setup is complete.

`cashp --maintenance token` displays only the masked operator token. It never
prints the full credential; use the owner-only `secrets.yml` file to retrieve
the token when its raw value is needed.

`cashp --maintenance config show` reads the effective configuration without
creating, migrating, or repairing configuration files. Each key includes its
winning source (`server.yml`, a drop-in, `secrets.yml`, environment, flag, or
default); credential values and database/cache URLs are masked.

The scheduler maintenance commands are read-only and do not initialize the
database or create a missing SQLite file. They use the existing scheduler
tables and print machine-readable JSON; error text is sanitized before it is
included in task details or history.

`cashp --maintenance security export TRACKING_ID` writes the report's encrypted
maintainer notification to `TRACKING_ID.asc` in the current directory with
mode `0600`. Use `--output FILE` to choose a path or `--output -` to write the
unchanged encrypted message to stdout. The command never decrypts the report;
it logs only the tracking ID. Non-root operators enter `server.token` at the
interactive prompt, never as a command-line argument or environment variable.

`cashp --maintenance secret rotate installation_secret --reason "..."` and
`cashp --maintenance secret rotate encryption_key --reason "..."` require a
10–500 character reason and typed confirmation of the secret name. A
non-root operator enters `server.token` at an interactive prompt. Rotation is
refused when cluster safety checks fail; encryption-key rotation is also
refused in Cluster Mode until the key-transport contract can be completed.

Without overrides, the server reads `server.yml` from the resolved config
directory. See [Configuration](configuration.md) for directory precedence and
environment variables. `output.color` and `output.emoji` in
`server.yml` and `CASHP_OUTPUT_COLOR` / `CASHP_OUTPUT_EMOJI` control terminal
output under the TTY, `TERM`, and `NO_COLOR` rules described there.

## Client: `cashp-cli`

The client provides account and server commands plus resource command groups.
Use `cashp-cli --help` and `cashp-cli COMMAND --help` for the available groups
and command-specific arguments.
When `tui.enabled` is active and the client starts without a command on an
interactive terminal, it opens directly into the TUI without a startup banner.
The TUI title shows the executable name, version, and effective server URL.

Global options can appear before or after command words:

| Option | Description |
|---|---|
| `-h`, `--help` | Show help |
| `-v`, `--version` | Print the build identity, build date, Go version, and OS/architecture |
| `--server URL` | Select a server |
| `--config NAME` | Select a client configuration |
| `--token TOKEN` | Supply an API token |
| `--token-file FILE` | Read an API token from a file |
| `--user NAME` | Select user or organization context |
| `--output`, `--format` | Select output format |
| `--json` | Use JSON output |
| `--limit N` | Limit returned items |
| `--color MODE`, `--no-color` | Select or disable color |
| `--lang CODE` | Select output language |
| `--quiet`, `--verbose`, `--debug` | Adjust output detail |
| `--yes` | Accept supported confirmation prompts |
| `--admin` | Include administrator-only command groups |
| `--shell [ACTION] [SHELL]` | Print shell completion or initialization instructions |
| `--update [ACTION]` | Check for or apply a client update |

The output formats and command groups are defined in `src/client/cmd`; the
live API reference describes the server routes used by commands.

The server's CLI updater discovers platform versions through
`/api/autodiscover` and downloads the selected release from
`/api/{api_version}/cli/binaries/{filename}`. For self-hosted deployments,
operators provision one release channel in the configured
`cli.binary_download.dir` directory by copying its `cashp-cli-{os}-{arch}`
files, `version.txt`, and `sha256.txt`. The server verifies each file against
the checksum manifest before publishing or serving it. Downloads are public by
default; private deployments can enable `cli.binary_download.require_auth`,
which requires a bearer token for the download route. The CLI updater sends
its configured bearer token with the binary request.

`cashp-cli --update check` checks for a newer server-published CLI release.
`cashp-cli --update` applies the update according to the client's interactive
or configured automatic-update policy; `--update yes` explicitly accepts an
interactive update.

The client environment overrides are `CASHP_SERVER_PRIMARY`,
`CASHP_SERVER_TIMEOUT`, `CASHP_TOKEN`, `CASHP_OUTPUT_FORMAT`,
`CASHP_OUTPUT_COLOR`, `CASHP_OUTPUT_EMOJI`, and `CASHP_DEBUG`. When
`CASHP_SERVER_PRIMARY` is unset, `DOMAIN` supplies the server host or full URL;
`PORT` supplies its port when `DOMAIN` is a host. When `CASHP_TOKEN` is unset,
`TOKEN` supplies the authentication token. These environment values are never
copied into `cli.yml`. Client output preferences are stored in `cli.yml` and
the two output variables override their corresponding preferences. Color and
emoji output require a TTY. A non-empty `NO_COLOR` disables both and cannot be
overridden; `TERM=dumb` disables emojis and configured color, while explicit
`--color=on` can enable ANSI color on a TTY unless `NO_COLOR` is set.

The client uses shared exit codes: `0` success, `1` general failure, `2` usage,
`65` invalid input, `66` not found, `69` unavailable server, `77` authentication
or permission failure, and `78` invalid configuration. `cashp-cli --help` lists
the nonzero codes returned by client commands.

## Remote agent: `cashp-agent`

| Option | Description |
|---|---|
| `-h`, `--help` | Show help |
| `-v`, `--version` | Print version |
| `--shell completions [SHELL]`, `--shell init [SHELL]` | Print shell integration |
| `--config DIR`, `--data DIR`, `--log DIR` | Set agent directories |
| `--server URL`, `--token-file PATH`, `--org SLUG` | Set enrollment and connection details; use `-` to read the token from standard input |
| `--mode MODE`, `--debug`, `--color MODE`, `--lang CODE` | Configure runtime and output |
| `--status` | Show agent health |
| `--service CMD` | Install, uninstall, start, stop, restart, or inspect the agent service |
| `--update [CMD]` | Check for or apply an update |
| `--force` | Allow supported registration operation to replace existing state |

The positional agent commands are `status`, `test`, and `register`. The agent
opens outbound connections to the configured server and does not listen for
incoming commands. Its environment overrides are `CASHP_AGENT_SERVER_PRIMARY`,
`CASHP_AGENT_TOKEN`, `CASHP_AGENT_ORG`, `CASHP_AGENT_HOSTNAME`,
`CASHP_AGENT_COLLECTION_INTERVAL`, and `CASHP_DEBUG`. Its output preferences
are stored in `agent.yml`; the shared output policy also honors
`CASHP_OUTPUT_COLOR` and `CASHP_OUTPUT_EMOJI` as specified in AI.md PART 8.
When `CASHP_AGENT_SERVER_PRIMARY` is unset, `DOMAIN` and optional `PORT`
provide the server address. When `CASHP_AGENT_TOKEN` is unset, `TOKEN` supplies
the authentication token. These environment values are never copied into
`agent.yml`.
Its shared exit codes include `0` for
success, `1` for a
general failure, `2` for usage, `65` for invalid input, `66` for not found,
`69` for an unavailable server, and `77` for authentication or permission
failure. A successful self-update exits with `75` so the service manager
restarts the new binary; `cashp-agent --help` lists command-specific codes.

The agent checks `/api/autodiscover` at startup, after a server failover, and
every six hours by default. `update.auto` in `agent.yml` defaults to `false`;
when enabled, the agent installs a newer published release and exits with
`75` so its service manager restarts it. `cashp-agent --update check` reports
without installing, while `cashp-agent --update yes` installs for that run and
also exits with `75` after a successful replacement. If the server requires a
newer minimum version, the agent pauses collection but keeps sending
heartbeats.

Before replacing its binary, the agent sends queued report samples in
oldest-first batches, bounded by `server.timeout`. A failed flush prevents the
replacement and retains unaccepted samples. The queue and pinned signing keys
are stored in `{data_dir}/db/agent.db`; when its configured buffer is full, the
agent drops the oldest samples first.

## Related

- [Installation](installation.md)
- [Configuration](configuration.md)
- [API reference](api.md)
