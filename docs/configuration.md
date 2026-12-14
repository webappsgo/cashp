# Configuration

The server merges built-in defaults with configuration files, environment
variables, and command-line flags. `server` contains process identity and
listener settings; other settings use their own top-level sections, such as
`db`, `ssl`, `user`, `web`, and `security`.

## Files

| File | Purpose |
|---|---|
| `{config_dir}/server.yml` | Base configuration; any setting may be stored here. |
| `{config_dir}/server.d/*.yml` or `*.yaml` | Optional drop-ins; any filename is accepted and files are applied in byte-wise filename order. Hidden files, backups, other extensions, and subdirectories are ignored. |
| `{config_dir}/server.d/cluster.yml` | Generated shared-settings snapshot in Cluster Mode; it is applied after all other drop-ins. Do not edit it. |
| `{config_dir}/secrets.yml` | The single credentials file. Values are encrypted at rest where supported and are never printed by configuration views. |

The server creates `server.yml` on first run when it does not exist. The
`server.d/` directory is optional. `server.d/cluster.yml` is generated only in
Cluster Mode and must not be edited. Credentials belong in `secrets.yml`, not
in ordinary drop-ins. The platform-specific `{config_dir}` values are listed
in [Paths](#paths): `/etc/webappsgo/cashp` on Linux/BSD system installs,
`~/.config/webappsgo/cashp` for Linux/BSD users,
`/Library/Application Support/webappsgo/cashp` for macOS system installs,
`~/Library/Application Support/webappsgo/cashp` for macOS users,
`%PROGRAMDATA%\webappsgo\cashp` for Windows system installs,
`%APPDATA%\webappsgo\cashp` for Windows users, and `/config/cashp` in the
application container.

The agent signing key is generated lazily when an agent first registers (or a
signed instruction first needs it). Its Ed25519 private key is stored as an
`enc:v1:` value at `agents.signing_key` in `secrets.yml`; it is shared through
cluster secret synchronization and re-encrypted during encryption-key
rotation. The public key and its SHA-256-derived key ID are returned during
agent registration.

## Precedence

The full order from lowest to highest is built-in defaults, `server.yml`,
`server.d/` drop-ins in byte-wise filename order, generated
`server.d/cluster.yml` in Cluster Mode, `secrets.yml`, every-start environment
variables, and command-line flags. Maps merge recursively; a higher layer
replaces a scalar or list as a whole.

For example, if `server.port` is `64580` in `server.yml`, `8080` in
`server.d/listener.yml`, and `9000` in `PORT`, the server listens on `9000`.
Removing `PORT` exposes the drop-in value; removing that entry exposes the
base-file value.

## Missing, empty and invalid values

Missing and `null` values fall through to the next lower layer. Empty values
(`""`, `[]`, `{}`) do too, except where empty has a documented meaning. In
this project, `web.cors: ""` disables CORS; `web.security.keyservers: []`
publishes no public key; an empty `ssl.letsencrypt.domains` uses the
resolved FQDN and `DOMAIN` values; empty `update.cli_min_version` and
`update.agent_min_version` mean no client or agent minimum is enforced;
an empty `contact.general.email` falls back to
`contact.admin.email`; an empty `builds.egress_proxy` gives
builds no network access; an empty `geoip.allow_countries` allows all
countries; and an empty `tracking.type` disables tracking. Empty
`server.token`, `security.encryption_key`, metrics service tokens, and
`contact.{role}.webhooks.{transport}_secret` values whose webhook URL
is set are generated at startup when missing. These meanings override lower
layers.

The default `web.cors: "*"` allows every origin without credentials and does
not consult `DOMAIN` or hosts learned from trusted reverse proxies. For a
restricted list, set `web.cors` to `fqdn`, `remote`, or a comma-separated list
of explicit origins; keywords can be combined with explicit origins. When no
keyword is present, configured origins are combined with the configured FQDN,
`DOMAIN`, and trusted-proxy-learned hosts. Credentialed CORS is enabled only
for matching origins in the resulting list. An empty value disables CORS.

An invalid value is ignored with one warning naming its file, line, and key;
the next lower layer applies. A value shadowed by an every-start environment
variable or flag is not validated until that override is removed. A file that
cannot be parsed contributes nothing; while running, the last good copy stays
active.

## Where changes are saved

Setup, the admin panel, the CLI, and the API write a setting to the file that
currently supplies it. A setting using only its built-in default is written to
`server.yml`; credentials go to `secrets.yml`. In Cluster Mode, shared
settings are written to the database and replicated through
`server.d/cluster.yml`. The writer preserves the rest of the file and its
comments, and refuses the change if the source is read-only. Settings are not
moved between files, except that a credential is moved to `secrets.yml`.
Values supplied by an environment variable or flag are read-only in the admin
panel and name their source.

Shared page content belongs in drop-ins under `{config_dir}/server.d/`.
Public Help Markdown and the MCP guide's
project section are stored at `page.help.content` and
`page.help.mcp` in `pages.yml`. Operator-authored About, Privacy,
Terms, header, and footer content belongs under `branding.content` in
`branding.yml`; page bodies use `{format: md, body: ...}` and header/footer
fragments use `{format: html, body: ...}`. Body may be one string or a map of
language codes to strings with an optional `default`. About and Privacy extend
their built-in pages; Terms replaces its built-in United States text. Header
and footer content is sanitized before rendering. Drop-ins use private
permissions (`0700` directory and `0600` files).

## Paths

Directory flags take precedence over their matching environment variables,
which take precedence over operating-system defaults. The process chooses the
system or per-user path set from its privileges at startup.

| Path | Linux/BSD system | Linux/BSD user | macOS system | macOS user | Windows system | Windows user | Container |
|---|---|---|---|---|---|---|---|
| Configuration | `/etc/webappsgo/cashp` | `~/.config/webappsgo/cashp` | `/Library/Application Support/webappsgo/cashp` | `~/Library/Application Support/webappsgo/cashp` | `%PROGRAMDATA%\webappsgo\cashp` | `%APPDATA%\webappsgo\cashp` | `/config/cashp` |
| Data | `/var/lib/webappsgo/cashp` | `~/.local/share/webappsgo/cashp` | `/Library/Application Support/webappsgo/cashp/data` | `~/Library/Application Support/webappsgo/cashp` | `%PROGRAMDATA%\webappsgo\cashp\data` | `%LOCALAPPDATA%\webappsgo\cashp` | `/data/cashp` |
| Cache | `/var/cache/webappsgo/cashp` | `~/.cache/webappsgo/cashp` | `/Library/Caches/webappsgo/cashp` | `~/Library/Caches/webappsgo/cashp` | `%PROGRAMDATA%\webappsgo\cashp\cache` | `%LOCALAPPDATA%\webappsgo\cashp\cache` | `/var/cache/webappsgo/cashp` |
| Logs | `/var/log/webappsgo/cashp` | `~/.local/log/webappsgo/cashp` | `/Library/Logs/webappsgo/cashp` | `~/Library/Logs/webappsgo/cashp` | `%PROGRAMDATA%\webappsgo\cashp\logs` | `%LOCALAPPDATA%\webappsgo\cashp\logs` | `/data/log/cashp` |
| PID file | `/var/run/webappsgo/cashp.pid` | under the data directory | `/var/run/webappsgo/cashp.pid` | under the data directory | SCM-managed | SCM-managed | Not used |

`DATABASE_DIR` selects the SQLite directory and defaults to `{data_dir}/db`
on every platform. The application container sets it to `/data/db/sqlite`.
`BACKUP_DIR` defaults to `/mnt/Backups/webappsgo/cashp` when writable, then
falls back to `{data_dir}/backup`. Flags and environment variables can override
these locations.

## Main settings

```yaml
server:
  mode: production
  address: "[::]"
  port: 64580
  public_origin: https://accounts.example.com
  admin_path: administration
  api_version: v1
output:
  color: true
  emoji: true
db:
  driver: sqlite
security:
  password:
    min_length: 8
    require_uppercase: false
    require_lowercase: false
    require_number: false
    require_special: false
    max_age_days: 0
    history_count: 0
user:
  enabled: true
  registration:
    mode: open
  auth:
    partial_session_ttl: 5m
i18n:
  default_language: en
  available_languages: [en, es, fr, de, it, ar, ja, zh]
update:
  branch: stable
  auto_install: false
  defer_days: 0
debug:
  pprof: true
  log_queries: true
  log_cache: true
  log_bodies: false
  max_body_log_size: 10KB
  block_profile_rate: 1
  mutex_profile_fraction: 1
  runtime_endpoints: true
tor:
  binary: ""
  expose: false
  use_network: false
  startup_timeout: 60
  bootstrap_timeout: 180
i2p:
  enabled: false
  expose: false
notify:
  database_error:
    enabled: true
    failures: 3
    repeat: 24h
  webui:
    position: top-right
    duration: 3
    warning_duration: 5
web:
  ui:
    theme: dark
```

Tor has no enable toggle: a detected Tor binary starts the hidden service.
I2P is opt-in on bare metal and virtual machines and defaults on in a
container. The example above explicitly disables I2P.

Password policy applies to administrator and regular-user password creation,
reset, activation, and change flows. The default minimum is eight characters;
complexity requirements, maximum age, and history are disabled. Set
`max_age_days` to require a change after that many days and `history_count` to
reject any of the most recent N passwords. Password history stores Argon2id
hashes, isolated by account kind and ID. Enabling HIPAA, SOC 2, or PCI-DSS
automatically raises the minimum length to 12, requires uppercase, number, and
special characters, sets a 90-day maximum age, and retains 12 previous hashes.
The minimum and history can be made stricter, not weaker, while one of those
standards is enabled.

`user.roles` sets the default role for new accounts and seeds custom
regular-user roles that are not already stored in the database:

```yaml
user:
  roles:
    available: [admin, moderator, user, readonly]
    default: user
    permissions:
      readonly: [read]
```

The built-in `admin`, `moderator`, and `user` permission sets are fixed. Custom
roles may use only `read`, `write`, `delete`, and `moderate`. The role-management
page and API save edits to the database; a restart does not overwrite existing
role records from YAML.

The `debug` values configure diagnostics but do not enable debug mode.
Diagnostics require the explicit `--debug` flag or `DEBUG` environment
variable. Request body logging is off by default and remains subject to the
configured size limit and log-value sanitization.

In a cluster, `cluster.prune_after` defaults to `1h`. Use `0` to
disable automatic removal, or a whole number of minutes, hours, or days (for
example `5m` or `2d`). A bare number is hours. Values below `1m` and invalid
values fall back to `1h`; the primary checks for stale nodes once per minute.

Database connection notifications use the `database_check` scheduler task
(default: every minute). Local database alerts wait for the configured number
of consecutive failures; a remote database outage switches to its local mirror
immediately. Notifications repeat no more often than `repeat` while the
outage continues. Set `enabled` to `false` to disable these notifications.

The web UI notification settings control toast position and auto-dismiss time.
Set either duration to `0` to require manual dismissal; errors always require
manual dismissal. The schema includes listener and URL detection, TLS, request limits, trusted
proxies, sessions, rate limits, security, privacy, database, logging,
scheduler, backup, compliance, updates, metrics, GeoIP, notifications,
maintenance, feature, user, organization, I2P, web UI, and CORS settings. The
admin panel exposes field-driven server settings; restart-required values take
effect after restart. Scheduler settings are loaded from persisted admin
settings when the scheduler starts.

`server.public_origin` is the absolute origin used for account activation links
that must be independent of the incoming request. It has no path, query,
fragment, or user information; clearnet origins require HTTPS. An IP literal
is accepted only for a loopback/private address or an address assigned to this
node. It has no environment-variable equivalent. When unset, activation links
use the first valid `DOMAIN` hostname. Their scheme comes from the server's
HTTPS listener, the latest scheme reported by a trusted proxy, or HTTP as the
final fallback. Trusted-proxy host and scheme observations persist in
`learned_origins` across restarts. Daily security cleanup removes entries older
than 30 days and keeps at most 1,000. The URL Detection page warns when the
requestless scheme is HTTP and no fixed origin is set. The request `Host` is
never an activation-link origin.

For request-scoped URLs, the server resolves `{fqdn}` from a matching Tor
address, trusted proxy headers, then a request `Host` that is a valid hostname
and belongs to the server's own-origin set. That set includes
`server.public_origin`, configured `DOMAIN` hosts and their inferred wildcard,
exposed Tor and I2P addresses, and hosts learned through trusted proxies. When
both `DOMAIN` and `server.public_origin` are empty, it also includes the node's
system hostname. An arbitrary request host is never copied into a URL,
including when `DOMAIN` is unset. If no request host qualifies, fallbacks are
`DOMAIN`, `os.Hostname()`, `HOSTNAME`, then public IP discovery; when none
resolves, `{fqdn}` stays empty and no URL is built from a guessed host.
`server.fqdn` is informational and is not used as a fallback. Configure
trusted proxy addresses before relying on forwarded host or scheme headers.

`url_detection` controls trusted-proxy hostname learning. It defaults
to enabled, requires three samples in a five-minute window, logs changes, and
applies new patterns immediately. These controls and `server.public_origin`
are editable at `/server/{admin_path}/url`; observed hosts and the inferred
wildcard are read-only. The admin saves each setting to its current supplying
file and refreshes URL resolution without a restart.

Compliance standards are separate booleans under `compliance`; all are
disabled by default. Enable only standards that apply to the deployment. Any
enabled standard activates compliance mode, which requires encrypted backups.
The admin dashboard writes a changed value to its effective supplying file.

```yaml
compliance:
  gdpr: false
  ccpa: false
  hipaa: false
  soc2: false
  pci_dss: false
  iso27001: false
  fedramp: false
  lgpd: false
  pipeda: false
  appi: false
  pdpa: false
```

For page and document URLs, a direct request's `Host` must be a valid hostname
and, when `DOMAIN` is set, match one of its entries or its inferred wildcard.
An unlisted host resolves to the first valid `DOMAIN` entry. Forwarded host
headers are accepted only from configured trusted proxies and must also pass
hostname validation.

External IP and domain blocklists are configured under
`security.blocklists`. The built-in FireHOL source is active when the
master setting is enabled; operator sources belong in `extra_sources` with a
unique `id`, `type` (`ip` or `domain`), HTTPS `url`, optional `format`, and
`enabled` flag. Lists are stored in `{data_dir}/security/blocklists/`. The
master keys `auto_update`, `action`, `reject_message`, and `log_blocked` apply
to every source.

Runtime IP blocking is controlled by `security.ip_block`:

```yaml
security:
  ip_block:
    enabled: true
    escalation: true
    first_duration: 1h
    max_duration: 7d
    history_retention_days: 90
```

The first duration and maximum must be positive, no longer than 365 days, and
the maximum must be at least the first duration. History retention accepts 1
through 3650 days. The fixed brute-force threshold is ten failed credential
checks from one IP within five minutes; it is not configurable. Daily security
cleanup retains active and permanent blocks and prunes only released or expired
history older than the configured retention period.

`output.color` and `output.emoji` apply only when stdout is a
TTY. A non-empty `NO_COLOR` disables both and nothing overrides it. Omitted
values follow terminal detection. `TERM=dumb` blocks configured color and all
emoji; on a TTY, `--color=on` may restore ANSI color under `TERM=dumb`, but
never under `NO_COLOR` and never enables emoji. The `--color` flag accepts
`auto`, `on`, `off`, and the project's other truthy/falsey boolean values.
`NO_COLOR` does not affect Unicode table borders.

`user.auth.partial_session_ttl` controls how long the post-password,
pre-MFA login continuation remains valid. It defaults to `5m`; values outside
`1m` through `15m` are reset to `5m` with a validation warning.

`i18n.default_language` selects the fallback for server-rendered pages.
`i18n.available_languages` defaults to every embedded locale; operators
may narrow the list while keeping English, Spanish, French, German, Italian,
and Arabic enabled. The available list drives request negotiation and the
language selector. The embedded languages are English, Spanish, French,
German, Italian, Arabic, Japanese, and Chinese; see the
[translation guide](translating.md) for locale details.

`update.branch` selects `stable`, `beta`, or `devel`. The scheduled
update check only installs automatically when `auto_install` is enabled and
the server started with the required system privileges; otherwise it notifies
administrators. `defer_days` delays scheduled stable and beta updates until the
release has been public for that many days. Manual update commands bypass this
delay. The `devel` channel ignores the delay because its release is rebuilt
nightly.

Source builds use `builds.egress_proxy` for the upstream proxy URL and
`builds.egress_proxy_token` for its bearer credential. The token is
stored in `secrets.yml`; configure both values to enable build networking.

## Privacy and consent

Privacy settings are under `privacy` and can be edited in the protected
admin page at `/server/{admin_path}/privacy`. The page validates and saves
changes to the file that supplies each setting and applies them to public
pages immediately. A representative configuration is:

```yaml
privacy:
  data:
    sold: false
    stored_on_server: true
    sharing: []
  consent:
    show_until_acknowledged: true
    policy:
      text: Privacy Policy
      url: /server/privacy
      version: "1"
    buttons:
      decline: Decline
      accept: I Agree
    show_preferences: true
  cookies:
    preferences_enabled: true
    analytics_enabled: true
```

Non-essential cookie categories remain off until a visitor accepts them.
Setting `preferences_enabled` or `analytics_enabled` to `false` hides that
category's control and forces its effective consent state off. Descriptions come from the
visitor's translated locale and are not configurable. The `data.sold` setting
selects the consent and analytics wording and
whether the privacy page displays the California opt-out control. The
`consent.policy.version` value is included in consent-update audit events. The
built-in data-collection, data-usage, and data-security copy is localized
project text; it is not loaded from `server.yml`. Operator-written additions
belong in `branding.content.privacy`.

## Analytics tracking

`tracking` selects one supported analytics provider. Tracking scripts
are rendered only when analytics is configured, the analytics category is
offered, and the visitor has accepted analytics cookies. Tracking is omitted
for Tor and I2P requests. Accepting in the banner activates external scripts
without reloading; the server still records consent and supplies the tracking
configuration. Configured provider hosts are allowed by CSP when analytics is
enabled, but no provider is requested before consent. The protected
`/server/{admin_path}/tracking` page validates and saves these settings,
checks configured self-hosted URLs, and previews the generated script.

## Site announcements

`web.announcements` controls site-wide notices rendered by the server on public
pages. Each message has a unique `id`, a `type` (`warning`, `info`, `error`, or
`success`), a short `title`, a `message`, optional RFC 3339 `start` and `end`
times, and a `dismissible` flag. Times are interpreted as absolute instants;
messages outside their active interval are not rendered. The `enabled` flag
controls the entire list. An empty list shows no notices.

The protected `/server/{admin_path}/announcements` page manages the setting.
Changes apply immediately and are written to the config file that supplies the
setting. Invalid IDs, types, times, or intervals are rejected without saving.
Visitors dismiss notices through a CSRF-protected form; dismissals are stored
in a first-party HttpOnly cookie by message ID and remain effective while that
ID is unchanged.

```yaml
tracking:
  type: matomo
  id: "1"
  url: https://analytics.example.com
```

Supported types are `google`, `matomo`, `piwik`, `owa`, `fathom`,
`plausible`, `umami`, `simple`, and `cloudflare`. An empty type disables
tracking. Matomo, Piwik, OWA, and Umami require an absolute HTTP or HTTPS URL;
Fathom and Plausible accept one for self-hosted deployments. Google IDs,
Matomo/Piwik IDs, Plausible domains, and Umami UUIDs are validated before
configuration is saved or used. The configured provider is added automatically
to the privacy page's third-party disclosures; operator-entered services are
kept alongside it.

## Environment variables

Only the variables listed here and in command-specific sections are read; the
server has no generic project-prefixed override. Every-start variables
override files and are never written to them. Init-only variables seed config
on the first run only; changing them later has no effect.

### Every start

| Variable | Setting or effect |
|---|---|
| `CONFIG_DIR`, `DATA_DIR`, `DATABASE_DIR`, `BACKUP_DIR`, `CACHE_DIR`, `LOG_DIR` | Application directories; a matching flag takes precedence. |
| `LISTEN`, `PORT`, `PID_FILE` | Listen address, port, and PID file path; matching flags take precedence. |
| `DOMAIN` | Primary and allowed public hostnames. |
| `HOSTNAME` | Hostname fallback after `os.Hostname()`; read from the runtime, never stored. |
| `MODE`, `DEBUG` | Run mode and debug flag. |
| `NO_COLOR`, `TERM`, `TZ` | Terminal output policy and server time zone. |

`DOMAIN` accepts a comma-separated host list. Each entry is lowercased and
normalized by removing an optional `http://` or `https://` scheme, path, query,
fragment, port, and trailing dot; the scheme is never used to choose HTTP or
HTTPS. Duplicate normalized hosts are collapsed. Other schemes, user
information, and invalid hostnames are ignored with a startup warning.

`CLUSTER_API_KEY` and `CLUSTER_API_SERVER` are read on every start until the
node joins a cluster, then ignored. The key grants unlimited global Server
Admin authority and should be used only for automated enrollment.

### Init-only

| Variable | First-run setting |
|---|---|
| `APPLICATION_NAME`, `APPLICATION_TAGLINE` | `branding.title`, `branding.tagline`. |
| `DB_TYPE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_TOKEN` | Separate database settings; password and libSQL token go to `secrets.yml`. Used when `DATABASE_URL` is unset. |
| `DATABASE_URL` | Full database connection URL; embedded credentials are moved to `secrets.yml`. |
| `DATABASE_DRIVER` | Deprecated alias for `DB_TYPE`. |
| `CACHE_URL`, `CACHE_TYPE`, `CACHE_HOST`, `CACHE_PORT`, `CACHE_DB`, `CACHE_USER`, `CACHE_PASSWORD` | Cache connection; credentials move to `secrets.yml`. A Unix socket host ignores the port. |
| `I2P_ENABLED` | `i2p.enabled`; never read after the first run. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_TLS` | `notify.email.smtp.host`, `.port`, `.username`, `.tls`; an unset host leaves SMTP autodetection enabled. |
| `SMTP_PASSWORD` | `notify.email.smtp.password`; stored in `secrets.yml`. |
| `SMTP_FROM_NAME`, `SMTP_FROM_EMAIL` | `notify.email.from.name` and `.from.email`. |

The CLI reads `CASHP_SERVER_PRIMARY`, `CASHP_SERVER_TIMEOUT`, `CASHP_TOKEN`,
`CASHP_OUTPUT_FORMAT`, and `CASHP_DEBUG`. The agent reads `CASHP_AGENT_SERVER_PRIMARY`,
`CASHP_AGENT_TOKEN`, `CASHP_AGENT_HOSTNAME`,
`CASHP_AGENT_COLLECTION_INTERVAL` and `CASHP_DEBUG`. The server, CLI, and
agent each read the command-scoped `CASHP_OUTPUT_COLOR` and
`CASHP_OUTPUT_EMOJI` variables for their own terminal output. If a binary's
project-specific server variable is unset, `DOMAIN`
and optional `PORT` provide its server address; if its project-specific token
variable is unset, `TOKEN` provides the token. Runtime environment addresses
and tokens are never written to client or agent YAML files.

All three binaries require a TTY for color or emoji output. A non-empty
`NO_COLOR` disables both. `TERM=dumb` blocks configured color and all emojis;
only CLI `--color=on` can restore ANSI color under `TERM=dumb` when
`NO_COLOR` is empty, and it never enables emoji output.
`NO_COLOR` always wins over flags and configuration.

### Command-scoped variables

| Variable | Read by | Effect |
|---|---|---|
| `CASHP_BACKUP_PASSWORD` | `--maintenance restore` and `--maintenance backup test` | Archive password for non-interactive use; never logged. |
| `CASHP_BACKUP_PASSWORD_NEW` | `--maintenance restore` | New scheduled-backup password; never logged. |
| `CASHP_OUTPUT_COLOR`, `CASHP_OUTPUT_EMOJI` | Server, CLI, and agent | Set that binary's own terminal output policy. |
| `CASHP_UPDATE_ATTEMPT` | Re-executed update candidate only | Internal one-time updater marker; never an operator setting. |

For a cache Unix socket, set `cache.type: valkey` and
`cache.host: unix:///run/valkey/valkey.sock`; the separate username,
password, and database settings still apply. `cache.url` may instead
use `unix:///run/valkey/valkey.sock?db=0` or
`unix://:{password}@/run/valkey/valkey.sock?db=0`. Unix sockets do not use TLS.

For TCP cache connections, `cache.tls: true` enables TLS. Without a CA file,
`cache.tls_skip_verify` defaults to `true` for compatibility with
self-signed certificates; set it to `false` to verify against the system trust
store. A configured `cache.tls_ca` enables TLS and verifies the server
certificate against that CA when no verification mode is specified. An
explicit `cache.tls_skip_verify: true` continues to disable certificate
verification. Do not combine `cache.tls: false` with `cache.tls_ca`. Optional
client authentication uses `cache.tls_cert` and
`cache.tls_key` together. These certificate and key paths are relative to
`config_dir/ssl/`.

## Cluster Mode

Cluster topology is selected by the primary database configuration. A cluster
uses one shared remote PostgreSQL, MySQL/MariaDB, or MSSQL database and one
shared Valkey/Redis instance. Both are required for every cluster and HA
deployment; neither a remote database nor a cache alone is sufficient. A
Valkey/Redis cache may be configured for a single instance, but it does not
enable clustering. Remote libSQL/Turso remains single-instance only.

In a remote-database cluster, `server.port`, `server.address`, `server.fqdn`,
`server.mode`, `server.api_version`, `server.baseurl`, `server.pid`,
`server.daemonize`, `debug.*`, `db`, `cache`,
`ssl`, and `proxy` are node-local. Every other
configuration key, including project-defined sections and
`cluster.prune_after`, is shared. Credentials are distributed
separately through encrypted secret sync.

Shared settings are stored in the database and each node writes its copy to
the generated `server.d/cluster.yml`, after all other drop-ins. A local edit
of a shared key in `server.yml` or a hand-written drop-in is shadowed and has
no effect. Change shared settings through the admin panel, CLI, or API. The
first node seeds the database from its merged config; afterward the database
is authoritative. If it is unavailable, the last generated file is used in
read-only degraded mode.

Secrets are synchronized separately through the encrypted `srv_secrets`
table. Each node polls the table and its own `secrets.yml` every five seconds;
database changes are decrypted and atomically merged into that node's file,
preserving comments. A hand edit is encrypted and published on the next poll.
Stored rows carry a monotonically increasing version, so the higher version
wins a concurrent edit. The `config.secret_changed` audit event records the
key and node identifiers but never the value. The encryption key itself is
excluded from the table; a joining node receives it through the join payload.

## Upgrading

The first run creates `server.yml`; a legacy `server.yaml` is renamed to
`server.yml`. Older installations used `yaml.d/`: if `server.d/` is absent,
startup renames the directory to `server.d/`; if both exist, `server.d/` is
used and `yaml.d/` is ignored with a warning. On read-only configuration
mounts, the legacy directory remains in place and is read as `server.d/`.

At every start, legacy setting names are rewritten in place in the file where
they occur. The server does not move keys between `server.yml` and drop-ins.
Before changing a file, it saves a byte-for-byte `.bak` beside it (for example,
`server.yml.bak` or `server.d/listener.yml.bak`), then atomically rewrites only
affected keys while preserving the rest of the file and its comments. Backups
are not loaded. When a canonical key and its legacy name are both present, the
canonical value wins and the legacy key is removed, except for the documented
DNS-provider conflict rule. Removed values remain in the backup. If the
configuration directory is read-only, the server reads legacy keys as their
canonical equivalents for that start and logs one warning; it leaves the file
unchanged. Unknown keys in a defined section remain in place and produce one
warning.

The migration covers the previous `server.{section}.*` layout and renamed
sections, including `server.logging.*` to `log.*`, scalar task schedules
(`server.schedule.{id}`) to `scheduler.{id}.schedule`, old database and
metrics layouts, and legacy web, privacy, branding, SEO, security-header, and
CSRF settings. The old single Loki token becomes the push token, and a pull
token is generated when needed. Legacy DNS-provider credentials are decrypted,
validated, and merged into the canonical flat credential map without writing
plaintext to disk. Legacy installation and encryption-key rotation values are
imported into `app_secrets` after the database schema is ready and before a
listener starts; file keys are removed only after the database transaction
commits. The complete mapping and each conflict or removal rule follow the
current configuration migration contract.

## Configuration reference

Most settings hot-reload after saving. The settings that require a server
restart are `server.address`, `server.port`, the TLS listener fields
`ssl.enabled`, `ssl.cert`, `ssl.key`, and
`ssl.min_version`, `server.daemonize`, `server.pid`, and every
`db.*` field. The `ssl.letsencrypt.*` settings do not
require a restart. Changes to `tor.*` restart only the Tor child
process; the server continues serving requests.

The external identity provider settings below are optional. Providers are
identified by a unique name and are disabled unless their family is enabled
and their individual configuration validates. Provider credentials are
stored in `secrets.yml`; other provider settings use the normal config merge.
Changes hot-reload.

PART 34 is active for this project as declared in `SPEC.md`. Its account,
profile, and authentication routes are available; `user.registration.mode`
accepts `open` or `private` and defaults to `open`. `open` allows public
registration; `private` returns `404` for the public registration page and
endpoint while leaving existing-user login and administrator-created accounts
available. Disabling public registration does not disable account access or
administrator user management.

### Health and metrics aliases

| Setting | Type | Default | Restart | Meaning |
|---|---|---:|---|---|
| `healthz.root.enabled` | boolean | `false` | No | Mount the same public health handler at `/healthz`. The canonical `/server/healthz` route always exists. |
| `metrics.enabled` | boolean | `true` | No | Enable the protected metrics endpoints. |
| `metrics.root.enabled` | boolean | `true` | No | Mount the metrics handler at the root `/metrics` alias. |

The project defines no `.well-known` configuration entries. The canonical
public health endpoint is always mounted at `/server/healthz`; only the root
`/healthz` compatibility alias is optional.

### TLS

| Setting | Type | Default | Meaning |
|---|---|---:|---|
| `ssl.enabled` | boolean | `false` | Serve HTTPS directly. Leave disabled when TLS terminates at a reverse proxy. |
| `ssl.cert` | path | empty | Manual PEM certificate path, including the full chain. When loadable, this and the key replace automatic certificate detection; manual certificates are not renewed automatically. |
| `ssl.key` | path | empty | Manual PEM private-key path. Empty uses the key in the certificate file. |
| `ssl.min_version` | string | `TLS1.2` | Minimum TLS version: `TLS1.2` or `TLS1.3`. |
| `ssl.letsencrypt.enabled` | boolean | `false` | Obtain and renew certificates using Let's Encrypt. |
| `ssl.letsencrypt.email` | string | empty | ACME account email; empty uses `contact.admin.email`. |
| `ssl.letsencrypt.challenge` | string | `http-01` | ACME challenge: `http-01`, `tls-alpn-01`, or `dns-01`. |
| `ssl.letsencrypt.staging` | boolean | `false` | Use the ACME staging service. |
| `ssl.letsencrypt.domains` | list of strings | `[]` | Certificate names; empty uses the resolved FQDN and `DOMAIN` values. |
| `ssl.letsencrypt.dns_provider` | string | empty | Provider ID for the `dns-01` challenge. |
| `ssl.letsencrypt.dns_credentials` | map | `{}` | DNS provider credentials, stored in `secrets.yml`. |
| `ssl.letsencrypt.dns_credentials_{NAME}` | string | provider-specific | Individual DNS provider credential, stored in `secrets.yml`. |

Manual certificates take precedence when the configured pair loads
successfully. Otherwise the server uses its documented certificate lookup
order; an invalid manual pair produces one warning and does not prevent
startup. The admin setup wizard only changes the HTTPS and Let's Encrypt
enable flags. Configure certificate paths and DNS credentials in the TLS
settings before enabling HTTPS or the `dns-01` challenge.

### External identity providers

All paths below use `{name}` for a provider's configured name. The `providers`
lists default to empty. A provider's `enabled` flag defaults to `true` once a
provider entry exists, but its family-level `enabled` flag defaults to
`false`. Every listed setting hot-reloads and does not require a server
restart.

Each new auto-registered external account enters a server-rendered username
confirmation page after authentication. The initial name comes from the mapped
username claim; if it is missing, the email localpart is used. A leading `@`
and email suffix are removed before the candidate is normalized. The
`prompt_on_first_login` mode suggests an available numeric suffix when the
candidate is reserved or already used. `reject_if_conflict` leaves the field
empty and asks the user to choose an available name. Setting
`allow_custom_on_first_login` to `false` makes the suggested name read-only;
with `reject_if_conflict`, an unavailable candidate then requires
administrator provisioning.

### Request limits

| Setting | Type | Default | Meaning |
|---|---|---:|---|
| `limit.max_body_size` | size | `10MB` | Caps HTTP request bodies before form submissions are buffered; handlers may enforce smaller limits for specific operations. |
| `limit.max_active_requests` | integer | CPU-scaled | Caps concurrently executing HTTP handlers at `max(32, min(4096, logical CPUs × 64))`; valid overrides are `1` through `65536`. Requests over the limit receive `503` with `Retry-After: 1`. |
| `limit.read_timeout` | duration | `30s` | Maximum time to read a request. |
| `limit.write_timeout` | duration | `30s` | Maximum time to write a response. |
| `limit.idle_timeout` | duration | `120s` | Maximum idle keep-alive connection time. |

#### OpenID Connect

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.oidc.enabled` | boolean | `false` | Enable OIDC sign-in. |
| `auth.oidc.providers` | list | `[]` | Configured OIDC relying parties. Entries merge by `name`. |
| `auth.oidc.providers.{name}.name` | string | empty | Unique provider key (lowercase letter followed by up to 62 lowercase letters, digits, `_` or `-`). |
| `...display_name` | string | empty | Label shown to users. |
| `...enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `...issuer` | URL | empty | HTTPS OIDC issuer URL. |
| `...client_id` | string | empty | OAuth client identifier. |
| `...client_secret` | secret string | empty | OAuth client secret; stored in `secrets.yml`. |
| `...scopes` | list of strings | `[openid, profile, email]` | Scopes requested during sign-in. |
| `...auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `...claims_mapping.username` | string | `preferred_username` | OIDC claim used for the local username. |
| `...claims_mapping.email` | string | `email` | OIDC claim used for email. |
| `...claims_mapping.name` | string | `name` | OIDC claim used for display name. |
| `...claims_mapping.groups` | string | `groups` | OIDC claim used for group membership. |
| `...username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `...admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `...role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `...role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `...role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `...pkce` | boolean | `true` | Require PKCE with S256. |
| `...use_state` | boolean | `true` | Validate the OAuth state value. |
| `...use_nonce` | boolean | `true` | Validate the OIDC nonce. |
| `...discovery_cache_ttl` | duration | `1h` | Cache issuer discovery and JWKS data for this duration. |
| `...clock_skew` | duration | `2m` | Allowed clock difference when validating tokens. |
| `...token_refresh_interval` | duration | `15m` | Refresh interval for provider tokens; `0` disables refresh. |
| `...rp_initiated_logout` | boolean | `true` | Enable relying-party initiated logout when supported. |
| `...backchannel_logout` | boolean | `false` | Enable provider back-channel logout handling. |
| `...revoke_sessions_on_delete` | boolean | `true` | Revoke provider sessions when the local account is deleted. |

#### LDAP

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.ldap.enabled` | boolean | `false` | Enable LDAP sign-in. |
| `auth.ldap.providers` | list | `[]` | Configured LDAP directories. Entries merge by `name`. |
| `auth.ldap.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
| `...display_name` | string | empty | Label shown to users. |
| `...enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `...server` | URL | empty | LDAP or LDAPS server URL. |
| `...bind_dn` | string | empty | Service bind distinguished name. |
| `...bind_password` | secret string | empty | Service bind password; stored in `secrets.yml`. |
| `...base_dn` | string | empty | Search base for user records. |
| `...user_filter` | string | empty | LDAP filter used to locate a user. |
| `...auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `...attributes.username` | string | `uid` | LDAP attribute used for the local username. |
| `...attributes.email` | string | `mail` | LDAP attribute used for email. |
| `...attributes.name` | string | `cn` | LDAP attribute used for display name. |
| `...attributes.groups` | string | `memberOf` | LDAP attribute used for group membership. |
| `...username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `...admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `...role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `...role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `...role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `...tls_mode` | string | `starttls` | LDAP transport security: `ldaps`, `starttls`, or loopback-only `none`. |
| `...tls_verify` | boolean | `true` | Verify the LDAP server certificate. |
| `...connect_timeout` | duration | `5s` | Connection establishment timeout. |
| `...request_timeout` | duration | `10s` | LDAP request timeout. |
| `...pool.max_conns` | integer | `10` | Maximum pooled service-bind connections. |
| `...pool.max_idle` | integer | `5` | Maximum idle pooled connections. |
| `...pool.reconnect` | boolean | `true` | Reconnect pooled connections after a connection failure. |
| `...failover_servers` | list of strings | `[]` | Alternate LDAP server URLs. |
| `...follow_referrals` | boolean | `false` | Follow LDAP referrals. |
| `...page_size` | integer | `500` | Maximum LDAP results per search page. |
| `...nested_groups` | boolean | `false` | Resolve nested group membership. |
| `...bind_failure_backoff` | duration | `30s` | Delay before retrying after a bind failure. |

#### SAML 2.0

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.saml.enabled` | boolean | `false` | Enable SAML service-provider sign-in. |
| `auth.saml.providers` | list | `[]` | Configured SAML identity providers. Entries merge by `name`. |
| `auth.saml.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
| `...display_name` | string | empty | Label shown to users. |
| `...enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `...idp_metadata_url` | URL | empty | HTTPS identity-provider metadata URL; configure this or inline metadata, not both. |
| `...idp_metadata_xml` | XML string | empty | Inline identity-provider metadata; configure this or a metadata URL, not both. |
| `...sp_entity_id` | URL | empty | HTTPS service-provider entity ID; defaults from the fixed public origin and provider name. |
| `...acs_url` | URL | empty | HTTPS assertion consumer service URL; defaults from the fixed public origin and provider name. |
| `...sign_requests` | boolean | `true` | Sign service-provider requests. |
| `...clock_skew` | duration | `2m` | Allowed clock difference when validating assertions. |
| `...auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `...attribute_mapping.username` | string | `urn:oid:0.9.2342.19200300.100.1.1` | SAML attribute used for the local username. |
| `...attribute_mapping.email` | string | `urn:oid:0.9.2342.19200300.100.1.3` | SAML attribute used for email. |
| `...attribute_mapping.name` | string | `urn:oid:2.16.840.1.113730.3.1.241` | SAML attribute used for display name. |
| `...attribute_mapping.groups` | string | `groups` | SAML attribute used for group membership. |
| `...username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `...admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `...role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `...role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `...role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `...nameid_format` | string | `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent` | Requested SAML NameID format. |
| `...auto_generate_cert` | boolean | `true` | Generate a service-provider certificate when needed. |
| `...sp_cert_path` | path | empty | Service-provider certificate path when using a supplied certificate. |
| `...sp_key_path` | path | empty | Service-provider private-key path when using a supplied certificate. |
| `...sp_private_key_pem` | secret string | empty | Current generated service-provider private key; encrypted in `secrets.yml` and included in backups. |
| `...sp_certificate_pem` | PEM string | empty | Current generated public certificate, stored in shared configuration and published in SP metadata. |
| `...sp_private_key_pem_next` | secret string | empty | Staged private key during managed certificate rotation; encrypted in `secrets.yml`. |
| `...sp_certificate_pem_next` | PEM string | empty | Staged public certificate published alongside the current certificate during rotation. |
| `...sp_promote_at` | RFC 3339 timestamp | empty | UTC time when the staged keypair becomes active after the seven-day overlap. |
| `...cert_expiry_days` | integer | `3650` | Lifetime for a generated service-provider certificate. |
| `...slo_enabled` | boolean | `true` | Enable single logout when supported. |
| `...idp_slo_url` | URL | empty | Identity-provider single logout URL. |
| `...allow_idp_initiated` | boolean | `false` | Accept identity-provider initiated sign-in. |

Managed certificates are generated when an enabled provider first starts. The
daily `saml_cert_rotation` task stages a replacement when a certificate is
within 30 days of expiry, or within 10% of its configured lifetime when that
window is shorter. Metadata publishes both certificates for seven days before
the new key is promoted. Relative operator-supplied certificate and key paths
resolve beneath `{config_dir}/ssl/`; private-key files must be regular files
with mode `0600` and are repaired to the service user at startup. Invalid
operator-supplied files disable only their provider and raise an administrator
notice.

## Related

- [Command-line reference](cli.md)
- [Admin panel](admin.md)
- [Integrations](integrations.md)
