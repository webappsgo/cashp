# Configuration

The server merges built-in defaults with configuration files, environment
variables, and command-line flags. `server` contains process identity and
listener settings; other settings use their own top-level sections, such as
`db`, `ssl`, `user`, `web`, and `security`.

## Files

| File | Purpose |
|---|---|
| `{config_dir}/server.yml` | Base configuration; created on first run and may contain any setting. |
| `{config_dir}/server.d/*.yml` and `*.yaml` | Optional drop-ins with any filename, applied in byte-wise filename order. Hidden files, backups (`*.bak`, `*~`, `*.orig`), other extensions, and subdirectories are ignored. |
| `{config_dir}/server.d/cluster.yml` | Generated shared-settings snapshot in Cluster Mode; always applied after every other drop-in. Do not edit it. |
| `{config_dir}/secrets.yml` | The single credentials file. Secret values are never printed by configuration views. |

The server creates `server.yml` on first run when it does not exist. The
`server.d/` directory is optional. The server never creates ordinary drop-ins;
`server.d/cluster.yml` is generated only in Cluster Mode and must not be
edited. Credentials belong in `secrets.yml`, not in ordinary drop-ins. The
platform-specific `{config_dir}` values are listed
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

## Secrets file

Credentials are stored only in `secrets.yml`. This includes
database and cache credentials, external identity provider secrets, SMTP and
webhook credentials, generated operator and service tokens, and the lazy agent
signing key. Values are never logged, displayed by `--maintenance config
show`, or returned by an API. In Cluster Mode, the server synchronizes secret
values through encrypted `srv_secrets` rows; the encryption key itself is
distributed only through the join and key-rotation flows. A credential found
in another configuration file is moved to `secrets.yml` at startup.

## Precedence

The full order from lowest to highest is built-in defaults, `server.yml`,
`server.d/` drop-ins in byte-wise filename order, generated
`server.d/cluster.yml` in Cluster Mode, `secrets.yml`, every-start environment
variables, and command-line flags. Maps merge recursively; a higher layer
replaces a scalar or list as a whole. The `auth.ldap.providers`,
`auth.oidc.providers`, and `auth.saml.providers` lists are the exception:
entries merge by `name`, allowing credentials in `secrets.yml` to supplement
provider entries in another file.

For example, if `server.port` is `64580` in `server.yml`, `8080` in
`server.d/listener.yml`, and `9000` in `PORT`, the server listens on `9000`.
Removing `PORT` exposes the drop-in value; removing that entry exposes the
base-file value.

## Missing, empty and invalid values

Missing and `null` values fall through to the next lower layer. Empty values
(`""`, `[]`, `{}`) do too, except where the setting defines an empty value.
Defined empty values include: `web.cors: ""` disables CORS;
`web.security.keyservers: []` publishes no public key;
`ssl.letsencrypt.domains: []` uses the resolved FQDN and `DOMAIN` values;
empty `update.cli_min_version` and `update.agent_min_version` enforce no
minimum; empty `contact.general.email` leaves no general address configured
(internal recipient resolution falls back to `contact.admin.email`);
`builds.egress_proxy: ""` gives builds no network access;
`geoip.allow_countries: []` allows all countries; `tracking.type: ""`
disables tracking; `server.public_origin: ""` uses the first `DOMAIN` host;
empty `db.url` uses SQLite; empty `db.port` uses the driver's default;
empty `log.level` follows the run mode; empty `log.syslog.address` disables
syslog; empty `log.audit.group` means no group access;
`ssl.letsencrypt.email: ""` uses `contact.admin.email`; empty `ssl.cert` or
`ssl.key` uses automatic certificate detection or the key in the certificate
file, respectively. Other optional strings use their built-in fallback or
remain unset as described in the reference.

Empty `server.token`, `security.encryption_key`, metrics service tokens,
`agents.signing_key` when first needed, and
`contact.{role}.webhooks_{transport}_secret` values whose webhook URL is set
are generated as described in [Secrets](#secrets-file). A malformed
non-empty `server.token` is preserved: operator authentication fails closed
and health becomes degraded. Invalid configuration values are ignored with
one warning naming the file, line, and key, then the next lower layer applies.
A value shadowed by an every-start environment variable or flag is not
validated until that override is removed. An unreadable or malformed file
contributes nothing (a running server retains its last good copy). Invalid
values do not stop startup; an unusable `server.yml` or `secrets.yml` due to
private-path permissions does. A rejected database URL starts in maintenance
mode rather than falling back to another database.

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

The agent reads `{config_dir}/agent.yml` and keeps its local state in
`{data_dir}/db/agent.db`. `collection.batch_size` defaults to 100 samples per
report and cannot exceed the server's fixed 1,000-sample request limit.
`collection.buffer_size` defaults to 1,000 queued samples while offline; when
full, the oldest samples are discarded first. The same database stores pinned
server signing keys. Before an update replaces the agent binary, it attempts
to flush queued samples within `server.timeout`; a failed flush prevents the
replacement. Losing `agent.db` loses pending samples and pinned keys, so the
agent must enroll again.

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
| `CASHP_OUTPUT_COLOR`, `CASHP_OUTPUT_EMOJI` | Per-binary terminal output settings, read on every start and never stored. |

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
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_TLS` | `notify.email.smtp_host`, `.smtp_port`, `.smtp_username`, `.smtp_tls`; an unset host leaves SMTP autodetection enabled. |
| `SMTP_PASSWORD` | `notify.email.smtp_password`; stored in `secrets.yml`. |
| `SMTP_FROM_NAME`, `SMTP_FROM_EMAIL` | `notify.email.from_name` and `.from_email`. |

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

`DB_TYPE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`,
`DB_TOKEN`, and `DATABASE_URL` seed the database connection only on the first
run. After that, the database page at `/server/{admin_path}/database` writes
connection settings to their supplying configuration layer and secrets to
`secrets.yml`; environment values do not overwrite an admin change at the next
start. A saved connection change takes effect only after restart.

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

In a remote-database cluster, these settings are node-local: `server.port`,
`server.address`, `server.fqdn`, `server.mode`, `server.api_version`,
`server.baseurl`, `server.pid`, `server.daemonize`, all `debug.*` settings,
all `db.*`, `cache.*`, and `ssl.*` settings, all `proxy.*` settings, and
`cluster.node_id`, `cluster.display_name`, and `cluster.public_url`. Cluster
topology is selected by the primary database; `cluster.enabled` is derived
status, not a setting. Every other configuration key is shared, including
project-defined sections and `cluster.prune_after`. Credentials are
distributed separately through encrypted secret sync.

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

### Mixed Mode replicas

Each node can configure its own downstream copies of the shared primary. The
primary must be remote and the cluster must use Valkey or Redis. Replicas are
never promoted by cashp. For example:

```yaml
server:
  database:
    driver: postgres
    url: ${DATABASE_URL}
    replicas:
      - name: mariadb-eu
        driver: mysql
        url: ${MARIADB_REPLICA_URL}
        read_only: true
        # Omit to inherit server.database.sync.enabled.
        sync: true
    sync:
      enabled: true
      interval: 5s
  cache:
    type: valkey
```

`read_only: true` prevents application queries from writing to that
connection; the replicator still needs write permission. A replica-level
`sync: false` leaves it as a manually maintained copy. Replication follows
primary commit order and is idempotent. The primary always wins conflicts,
and the application never fails over to a replica when the primary is down.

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
CSRF settings. The former `scheduler.log_rotation.compress` switch becomes
the global `log.compress` default; per-kind compression settings take
precedence. The old single Loki token becomes the push token, and a pull token
is generated when needed. Legacy DNS-provider credentials are decrypted,
validated, and merged into the canonical flat credential map without writing
plaintext to disk. Legacy installation and encryption-key rotation values are
imported into `app_secrets` after the database schema is ready and before a
listener starts; file keys are removed only after the database transaction
commits. The complete mapping and each conflict or removal rule follow the
current configuration migration contract.

## Configuration reference

Every setting hot-reloads unless listed as restart-required below. Restart-
required values apply at the next start, and the admin panel marks them with a
restart notice:

| Setting | Why a restart is required |
|---|---|
| `server.port`, `server.address` | The listening socket is already bound. |
| All `ssl.*` settings except `ssl.letsencrypt.*` | The TLS listener must be recreated. This includes `ssl.enabled`, `ssl.cert`, `ssl.key`, and `ssl.min_version`. ACME settings remain reloadable. |
| `config.dir`, `data.dir`, `cache.dir`, `log.dir`, `backup.dir` | Directories are resolved and repaired at startup; the running process does not move between them. |
| `db.*` | The active database connection pool is not replaced in a running process. |
| `server.daemonize`, `server.pid` | These process and PID-file decisions happen during startup. |
| `log.audit.group`, `log.audit.file` | Audit-log ownership and permissions are prepared before the service drops privileges. |

Changes to `server.admin_path` and HTTP read, write, and idle timeouts use a
graceful reload without downtime. Changes to `tor.*` restart only the Tor
child process while the server continues serving requests.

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
administrator user management. Email verification takes effect only while
SMTP works. When it is in effect, registration requires an absolute public
origin; without one it returns `503` without creating an account. Without
working SMTP, registration auto-verifies the address and returns an active
account. Successful API registration returns only `status:
pending_verification` or `status: active`. Taken usernames and email addresses
return the same generic `422` response when verification is not in effect, and
the normal pending-verification response when it is in effect, without
creating an account or sending a message.

### Complete key catalog

The tables below reproduce the canonical PART 5 key reference. Dotted paths,
defaults, and meanings are authoritative there; these columns make each
setting searchable by YAML value type and reload behavior. Types describe
the configuration value shape. `generated` defaults are assigned on first
run. Every key hot-reloads unless its row says otherwise; a Tor change
restarts only the managed Tor child process. A shared Cluster Mode setting
is written to the cluster database and the generated `server.d/cluster.yml`.

#### `server.*`: Server identity

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `server.port` | port (integer or dual-port string) | `{random}` | Listen port; empty picks a free port in the 64xxx range at first run, then keeps it; `0` is invalid | Restart server |
| `server.address` | string | `"[::]"` | Listen address; quote it, a bare `[::]` is a YAML list (default dual-stack) | Restart server |
| `server.mode` | string | `production` | `production`, `development` or `debug` (explicit opt-in) | Live |
| `server.fqdn` | string | `{hostname}` | Host name detected at first run, informational: `DOMAIN` fixes the public host | Live |
| `server.public_origin` | string | `""` | Fixed origin for links that must not follow the request host; empty uses the first `DOMAIN` host | Live |
| `server.admin_path` | path | `administration` | URL path of the admin panel | Graceful reload |
| `server.api_version` | string | `v1` | API version prefix of `/api/{api_version}/` routes | Live |
| `server.pid` | boolean | `true` | Create and check the PID file at start (false: none outside containers) | Restart server |
| `server.daemonize` | boolean | `false` | Detach from the terminal at start (a service manager is the normal way) | Restart server |
| `server.baseurl` | string | `/` | Path prefix when served below a sub-path; empty or `/` serves from the root | Live |
| `server.token` | secret string | (generated) | Operator token (secret): generated at first run when empty, kept in `secrets.yml` | Live |

`server.port` accepts one port or an explicit HTTP/HTTPS pair. A single port
selects HTTP, except `443`, which selects HTTPS; `ssl.enabled` can select
HTTPS for another single port. Write a pair as `8090,8443` or `8090:8443` to
open both listeners. For HTTPS only, use a falsey HTTP half such as
`0:8443` or `none:8443`; the HTTPS port must be from 1 through 65535, and
`0` on its own is invalid. HTTPS-only mode opens no HTTP listener and still
serves TLS even when `ssl.enabled` is false. The HTTP listener in a dual-port
pair redirects to HTTPS with `308`, except for ACME HTTP-01, loopback health
checks, and Tor/I2P requests. An unset or empty value selects and saves a
random port from `64000–64999` on first run.

#### `config.*`: Directories

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `config.dir` | path | `{config_dir}` | Configuration directory (`--config`, then `CONFIG_DIR`, then the platform default; the file locates itself through these, so the app never writes this key to the file, and a value an operator writes here is accepted but informational and never used to find the file) | Restart server |

#### `data.*`: Directories

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `data.dir` | path | `{data_dir}` | Data directory (`--data`, then `DATA_DIR`, then this key) | Restart server |
| `data.cve.source` | string | `"https://services.nvd.nist.gov/rest/json/cves/2.0"` | NVD (NIST National Vulnerability Database) | Restart |
| `data.cve.api_key` | secret string | `""` | Optional NVD API key (secret) | Restart |
| `data.trivy.enabled` | boolean | `false` | Aqua Trivy vulnerability database (optional, for container scanning) | Restart |
| `data.trivy.source` | string | `"ghcr.io/aquasecurity/trivy-db:2"` | Trivy database source (OCI layer, schema version 2) | Restart |

#### `cache.*`: Cache

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `cache.dir` | path | `{cache_dir}` | Cache directory (`--cache`, then `CACHE_DIR`, then this key) | Restart server |
| `cache.type` | string | `memory` | `none`, `memory`, `valkey` or `redis` (use valkey or redis for cluster mode) | Live |
| `cache.url` | URL | `""` | Connection URL; when set it wins over host, port, password and db | Live |
| `cache.host` | string | `localhost` | Host name, IP address, or supported Unix-socket path (alternative to `url`) | Live |
| `cache.port` | integer | `6379` | Cache port | Live |
| `cache.username` | string | `""` | ACL username (Redis 6+) | Live |
| `cache.password` | secret string | `""` | Cache password (secret) | Live |
| `cache.db` | integer | `0` | Cache database number | Live |
| `cache.tls` | boolean | `false` | TLS settings (for secure connections) | Live |
| `cache.tls_skip_verify` | boolean | `true` | true = accept any certificate (self-signed); a set `cache.tls_ca` with no mode stated verifies the certificate instead ("TLS", `verify-full`) | Live |
| `cache.tls_ca` | string | `""` | Private CA and client certificate | Live |
| `cache.tls_cert` | string | `""` | Client certificate for TLS | Live |
| `cache.tls_key` | string | `""` | Client key for TLS | Live |
| `cache.pool_size` | integer | `10` | Maximum cache connection pool size | Live |
| `cache.min_idle` | integer | `2` | Minimum idle connections | Live |
| `cache.timeout` | duration | `5s` | Operation timeout | Live |
| `cache.prefix` | string | `"{project_name}:"` | Key prefix to avoid collisions (use unique prefix per app) | Live |
| `cache.ttl` | duration | `1h` | Default TTL | Live |
| `cache.cluster` | boolean | `false` | Cluster settings (when using Valkey/Redis Cluster) | Live |
| `cache.cluster_nodes` | list | `[]` | e.g., ["node1:6379", "node2:6379", "node3:6379"] | Live |

#### `db.*`: Database

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `db.driver` | string | `sqlite` | `sqlite`, `libsql`, `postgres`, `mysql` (`mariadb`) or `mssql`; empty keeps the SQLite default (MongoDB is only a project-specific block, never `db.driver`) | Restart server |
| `db.url` | URL | `""` | Full connection URL; empty uses SQLite at `{db_dir}/server.db`; when set it wins over host, port, name, username and password; `${DATABASE_URL}` ties it to the environment | Restart server |
| `db.token` | secret string | `""` | libSQL auth token (secret, kept in `secrets.yml`; "Secrets File") | Restart server |
| `db.host` | string | `localhost` | Database host (remote drivers) | Restart server |
| `db.port` | integer | `""` | Database port; empty uses the driver default (PostgreSQL `5432`, MySQL and MariaDB `3306`, SQL Server `1433`) | Restart server |
| `db.name` | string | `{project_name}` | Database name | Restart server |
| `db.username` | string | `{project_name}` | Database user | Restart server |
| `db.password` | secret string | `""` | Database password (secret); `${DB_PASSWORD}` ties it to the environment | Restart server |
| `db.sslmode` | string | `""` | `disable`, `prefer`, `require`, `verify-ca` or `verify-full`; empty: TLS only when the connection string asks for it ("TLS") | Restart server |
| `db.cache.path` | path | `{data_dir}/db/cache.db` | Local SQLite mirror file kept beside a remote primary database | Restart server |
| `db.cache.sync_interval` | duration | `30s` | How often the mirror pulls changes from the remote | Restart server |
| `db.cache.max_age` | duration | `1h` | Mirror age after which a read goes to the remote while it is reachable | Restart server |
| `db.replicas` | list of objects | `[]` | Optional downstream database definitions; see the replica fields below | Restart server |
| `db.sync.enabled` | boolean | `true` | Enables synchronization for replicas whose per-replica `sync` field is omitted | Restart server |
| `db.sync.interval` | duration | `5s` | Replica synchronization polling interval | Restart server |
| `db.pool.max_open` | integer | `25` | Max open connections | Restart server |
| `db.pool.max_idle` | integer | `5` | Max idle connections | Restart server |
| `db.pool.max_lifetime` | duration | `5m` | Max connection lifetime | Restart server |
| `db.pool.max_idle_time` | duration | `1m` | Max idle time before close | Restart server |
| `db.ssl_ca` | string | `""` | Private CA and client certificate | Restart server |
| `db.ssl_cert` | string | `""` | Client certificate path (mutual TLS) | Restart server |
| `db.ssl_key` | string | `""` | Client key path (mutual TLS) | Restart server |

Each `db.replicas` entry has a unique `name`, a supported remote `driver`, a
connection `url`, and optional `read_only` and `sync` booleans. Replica URLs
must use a scheme supported by that driver. A replica requires a remote
primary and Valkey or Redis for synchronization. `read_only: true` prevents
application queries from writing to that replica; it does not remove the
credentials needed by a replicator. An omitted per-replica `sync` inherits
`db.sync.enabled`; `sync: false` leaves that destination as a manual copy.

```yaml
db:
  driver: postgres
  url: ${DATABASE_URL}
  replicas:
    - name: mariadb-eu
      driver: mysql
      url: ${REPLICA_DATABASE_URL}
      read_only: true
```

#### `log.*`: Logging

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `log.dir` | path | `{log_dir}` | Log directory (`--log`, then `LOG_DIR`, then this key) | Restart server |
| `log.level` | string | `""` | `debug`, `info`, `warn` or `error`; empty follows the mode | Live |
| `log.access.type` | string | `apache` | Access log layout: `apache`, `nginx`, `json` or `custom` | Live |
| `log.access.file` | path | `access.log` | Access log file name inside `log.dir` | Live |
| `log.error.file` | path | `error.log` | Error log file name inside `log.dir` | Live |
| `log.custom` | string | `""` | Format string used when a kind's `type` is `custom` | Live |
| `log.rotate` | string | `weekly,50MB` | Rotation policy for every log: `{daily\|weekly\|monthly}[,{size}]` | Live |
| `log.keep` | string | `none` | Rotated files kept; `none` keeps what the rotation policy leaves | Live |
| `log.compress` | boolean | `false` | Gzip rotated log files that retention keeps; per-kind `compress` overrides this | Live |
| `log.access.rotate` | string | `monthly` | Rotation policy of the access log, overriding `log.rotate` | Live |
| `log.server.type` | string | `text` | Server log format | Live |
| `log.error.type` | string | `text` | Error log format | Live |
| `log.audit.enabled` | boolean | `true` | Write the audit log | Live |
| `log.audit.type` | string | `json` | Audit log format | Live |
| `log.audit.rotate` | string | `daily` | Rotation policy of the audit log | Live |
| `log.audit.compress` | boolean | inherits `log.compress` | Override compression for rotated audit logs | Live |
| `log.security.type` | string | `fail2ban` | Security log format | Live |
| `log.debug.enabled` | boolean | `false` | Debug log has an enabled flag since it's for troubleshooting only | Live |
| `log.debug.type` | string | `text` | Debug log format | Live |
| `log.syslog.enabled` | boolean | `false` | requires a valid address when enabled | Live |
| `log.syslog.forward_debug` | boolean | `false` | true also forwards the debug stream to this sink only | Live |
| `log.syslog.address` | string | `""` | Syslog target `host:port` or Unix socket path; empty = no syslog | Live |
| `log.syslog.transport` | string | `udp` | `udp`, `tcp` or `tls` | Live |
| `log.syslog.app_name` | string | `"{project_name}"` | Syslog APP-NAME | Live |
| `log.syslog.facility` | string | `user` | Syslog facility | Live |
| `log.syslog.tls_verify_peer` | boolean | `true` | Verify the syslog server certificate (TLS only) | Live |
| `log.syslog.tls_ca_file` | string | `""` | CA bundle for the syslog server | Live |
| `log.syslog.tls_client_cert_file` | string | `""` | Client certificate for mutual TLS to syslog | Live |
| `log.syslog.tls_client_key_file` | string | `""` | Client key for mutual TLS to syslog | Live |
| `log.audit.file` | path | `audit.log` | Audit log file name inside `log.dir` | Restart server |
| `log.audit.keep` | string | `none` | none, N, Nd, Nw, Nm | Live |
| `log.audit.group` | string | `""` | System mode: an existing group that may read the audit log; empty = none | Restart server |
| `log.audit.mask_usernames` | boolean | `false` | Mask user names in logs (e-mail addresses are always masked) | Live |
| `log.audit.include_user_agent` | boolean | `true` | Add the User-Agent to audit entries | Live |

When enabled, the syslog sink sends RFC 5424 records from the application,
audit, and security loggers. Access-log entries remain local. Delivery runs on
a worker with a 1,024-entry bounded queue, so network waits do not block
application requests. A full queue drops the newest record; failed delivery is
retried up to three times with bounded backoff. Drops emit a rate-limited
warning to stderr. The dropped-event counter is not currently exposed as a
metric.

Use UDP (default port `514`), TCP with octet-counted framing (default port
`514`), or TLS over TCP (default port `6514`). An explicit port overrides the
default. The address accepts a host, IP address, `host:port`, or absolute Unix
socket path. TLS verifies the peer and hostname by default and requires TLS
1.2 or newer; `tls_verify_peer: false` disables that verification. Optional
CA, client-certificate, and client-key paths resolve inside
`{config_dir}/ssl/`. The client certificate and key must be configured
together, and the private key file must have mode `0600`. Back up referenced
files and restore them at the same paths; provision them on each cluster node.
The sink redacts credentials and configured secret values before enqueueing
records. `forward_debug: true` sends debug records to this sink only while
debug mode is producing them.

#### `output.*`: Terminal output

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `output.color` | string | `auto` | Color of the server's own terminal output: `auto`, or any truthy or falsey value (`--color`, `{PROJECT_NAME}_OUTPUT_COLOR`); a non-empty `NO_COLOR` overrides it (PART 8) | Live |
| `output.emoji` | string | unset | Truthy or falsey forces emojis on or off; unset is automatic (`{PROJECT_NAME}_OUTPUT_EMOJI`); a non-empty `NO_COLOR` overrides it (PART 8) | Live |

#### `metrics.*`: Metrics and Loki

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `metrics.loki.url` | URL | `""` | Loki push URL; empty = no Loki forwarding | Live |
| `metrics.loki.token.push` | secret string | `""` | Bearer token sent to Loki on every push (secret, set by the operator, never generated) | Live |
| `metrics.loki.token.pull` | secret string | `""` | Token that protects `/server/metrics/loki` (secret, generated into `secrets.yml` when unset) | Live |
| `metrics.loki.enabled` | boolean | `false` | Forward logs to Loki; requires a valid `metrics.loki.url` | Live |
| `metrics.loki.debug` | boolean | `false` | true also forwards the debug stream to this sink only | Live |
| `metrics.loki.tenant` | string | `""` | Loki tenant ID (`X-Scope-OrgID`) | Live |
| `metrics.loki.username` | secret string | `""` | secret for Basic authentication | Live |
| `metrics.loki.password` | secret string | `""` | secret for Basic authentication | Live |
| `metrics.loki.environment` | string | `""` | Value of the `environment` label | Live |
| `metrics.enabled` | boolean | `true` | Serve the metrics endpoint | Live |
| `metrics.root.enabled` | boolean | `true` | Also serve metrics at the root path | Live |
| `metrics.allow_unauthenticated` | boolean | `false` | Skip metrics token checks, for firewalled internal networks only | Live |
| `metrics.prometheus.token` | secret string | `""` | Per-service bearer tokens - generated into secrets.yml when unset | Live |
| `metrics.grafana.token` | secret string | `""` | Bearer token for Grafana scrapes (secret) | Live |
| `metrics.include_system` | boolean | `true` | Include system metrics (CPU, memory, disk) | Live |
| `metrics.include_runtime` | boolean | `true` | Include runtime metrics | Live |
| `metrics.duration_buckets` | list of numbers | `[0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10]` | Histogram buckets for request duration (seconds) | Live |
| `metrics.size_buckets` | list of integers | `[100, 1000, 10000, 100000, 1000000, 10000000]` | Histogram buckets for request size (bytes) | Live |

#### `ssl.*`: TLS

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `ssl.enabled` | boolean | `false` | Serve HTTPS directly (false: plain HTTP behind a reverse proxy) | Restart server |
| `ssl.letsencrypt.enabled` | boolean | `false` | Obtain and renew certificates from Let's Encrypt | Live |
| `ssl.cert` | string | `""` | Manual certificate path (PEM, full chain; user managed, no auto-renewal); when set and loadable the pair is used INSTEAD of auto-detection | Restart server |
| `ssl.key` | string | `""` | Manual private-key path (PEM); empty means the key is in the `ssl.cert` file; a key without `ssl.cert` is ignored with ONE warning; a pair that cannot be loaded is ONE warning and auto-detection applies ("Startup Never Fails") | Restart server |
| `ssl.min_version` | string | `"TLS1.2"` | TLS1.2, TLS1.3 | Restart server |
| `ssl.letsencrypt.email` | string | `""` | ACME account e-mail; empty uses `contact.admin.email` | Live |
| `ssl.letsencrypt.challenge` | string | `http-01` | http-01, tls-alpn-01, dns-01 | Live |
| `ssl.letsencrypt.staging` | boolean | `false` | Use staging server for testing | Live |
| `ssl.letsencrypt.domains` | list | `[]` | Certificate domains | Live |
| `ssl.letsencrypt.dns_provider` | string | `""` | DNS provider ID; used by the `dns-01` challenge only | Live |
| `ssl.letsencrypt.dns_credentials` | map of secret strings | `{}` | ONE flat map of the provider's lego environment variable names to string values (secrets, kept in `secrets.yml`), for example `DNSUPDATE_TSIG_KEY: "acme"` | Live |

#### `limit.*`: Limits

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `limit.read.requests` | integer | `120` | per minute per IP (per token when authenticated) | Live |
| `limit.read.window` | integer | `60` | Window in seconds of the `read` class | Live |
| `limit.write.requests` | integer | `10` | per minute per IP (per token when authenticated) | Live |
| `limit.write.window` | integer | `60` | Window in seconds of the `write` class | Live |
| `limit.health.requests` | integer | `120` | per minute per IP (per token when authenticated) (health/status endpoints) | Live |
| `limit.health.window` | integer | `60` | Window in seconds of the `health` class | Live |
| `limit.strict.requests` | integer | `10` | Token issue, reveal, rotate and revoke: requests per window | Live |
| `limit.strict.window` | integer | `900` | Window in seconds of the `strict` class | Live |
| `limit.auth_failures.requests` | integer | `5` | Failed authentications per IP before lockout | Live |
| `limit.auth_failures.window` | integer | `900` | Window in seconds of the `auth_failures` class | Live |
| `limit.auth_failures.prefix_requests` | integer | `20` | Failed comparisons against one token prefix, all IPs together | Live |
| `limit.auth_failures.global_requests` | integer | `1000` | failed attempts server-wide | Live |
| `limit.file_upload.requests` | integer | `10` | per hour per IP (per authenticated principal and client IP) | Live |
| `limit.file_upload.window` | integer | `3600` | Window in seconds of the `file_upload` class | Live |
| `limit.global_burst` | integer | `240` | per minute per IP (per token when authenticated) (absolute ceiling across all endpoint types) | Live |
| `limit.max_body_size` | size | `10MB` | Largest accepted request body | Live |
| `limit.max_active_requests` | integer | `CPU-scaled` | Optional override; omitted, it is `max(32, min(4096, logical CPUs × 64))` | Live |
| `limit.read_timeout` | duration | `30s` | HTTP read timeout | Graceful reload |
| `limit.write_timeout` | duration | `30s` | HTTP write timeout | Graceful reload |
| `limit.idle_timeout` | duration | `120s` | HTTP keep-alive idle timeout | Graceful reload |

#### `compression.*`: Compression

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `compression.enabled` | boolean | `true` | Compress responses (gzip, brotli) when the client accepts it | Live |
| `compression.level` | integer | `5` | Compression level 1-9 | Live |
| `compression.types` | list | `[text/html, text/css, text/javascript, application/json, application/xml]` | MIME types to compress | Live |

#### `web.*`: Web

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `web.cors` | string | `"*"` | `*` (default: origin resolution continues), `fqdn`, `remote`, an origin list or a mix; empty = no CORS | Live |
| `web.hsts.enabled` | boolean | `true` | Send the `Strict-Transport-Security` header | Live |
| `web.hsts.max_age_seconds` | integer | `63072000` | HSTS lifetime in seconds (2 years, preload-list eligible) | Live |
| `web.hsts.include_subdomains` | boolean | `true` | Add `includeSubDomains` to the HSTS header | Live |
| `web.hsts.preload` | boolean | `true` | Add `preload` to the HSTS header | Live |
| `web.reports.rate_limit_per_minute` | integer | `60` | Public reports endpoints: refill rate per IP | Live |
| `web.reports.rate_limit_per_ip_burst` | integer | `10` | Token-bucket capacity per IP | Live |
| `web.headers.coop` | string | `"unsafe-none"` | Modern / privacy / cross-origin headers — see subsections below | Live |
| `web.headers.coep` | string | `"unsafe-none"` | Cross-Origin-Embedder-Policy | Live |
| `web.headers.corp` | string | `"cross-origin"` | Cross-Origin-Resource-Policy | Live |
| `web.headers.origin_agent_cluster` | boolean | `true` | Send the `Origin-Agent-Cluster` header | Live |
| `web.headers.cross_domain_policies` | string | `"none"` | X-Permitted-Cross-Domain-Policies | Live |
| `web.headers.dns_prefetch_control` | string | `""` | "" = omit (browser default) | Live |
| `web.headers.honor_sec_gpc` | boolean | `true` | Treat a `Sec-GPC: 1` request as an opt-out of sale and sharing | Live |
| `web.headers.honor_dnt` | boolean | `false` | DNT is dead in modern browsers — off by default | Live |
| `web.headers.sec_fetch_validation` | boolean | `true` | Reject cross-site state-changing requests on frontend routes only (a CSRF defense layer) | Live |
| `web.headers.server_timing_in_debug_only` | boolean | `true` | Emit aggregate request timing only in debug mode; `false` disables the header, and production never receives it | Live |
| `web.headers.clear_site_data_on_logout` | boolean | `true` | Send `Clear-Site-Data` on logout, password change, and session revocation, including browser token revoke/rotate forms | Live |
| `web.headers.clear_site_data_on_account_delete` | boolean | `true` | Send `Clear-Site-Data` on account deletion responses | Live |
| `web.headers.clear_site_data_on_consent_withdrawal` | boolean | `true` | Send `Clear-Site-Data` when consent is withdrawn | Live |
| `web.headers.clear_site_data_execution_contexts` | boolean | `false` | Add `executionContexts` only to browser token revoke/rotate responses; bearer API token deletion is excluded | Live |
| `web.headers.nel_enabled` | boolean | `true` | Send Network Error Logging headers | Live |
| `web.headers.nel_max_age_seconds` | integer | `2592000` | NEL `max_age` in seconds (30 days) | Live |
| `web.headers.nel_include_subdomains` | boolean | `true` | NEL covers subdomains | Live |
| `web.headers.nel_sample_rate` | number | `1.0` | 0.0..1.0 — sample failures to control volume | Live |
| `web.csp.enabled` | boolean | `true` | Send the `Content-Security-Policy` header | Live |
| `web.csp.mode` | string | `enforce` | enforce \ | Live |
| `web.csp.reports_enabled` | boolean | `true` | Accept and store CSP violation reports | Live |
| `web.csp.reports_sample_rate` | number | `1.0` | Share of CSP violation reports that are stored, `0.0` to `1.0` | Live |
| `web.robots.allow` | list | `- / - /api` | `robots.txt` Allow lines | Live |
| `web.robots.deny` | list | `- /server/{admin_path}` | `robots.txt` Disallow lines | Live |
| `web.security.report_url` | string | `"https://github.com/{project_org}/{project_name}/security/advisories/new"` | Primary contact — GitHub private vulnerability reporting | Live |
| `web.security.keyservers` | list | `- keys.openpgp.org` | PGP keyservers the security key is published to | Live |
| `web.security.expires` | string | `"{1year}"` | Auto-calculated 1 year from generation | Live |
| `web.llms.include_endpoints` | boolean | `true` | Auto-generate endpoint list from routes | Live |
| `web.llms.include_schemas` | boolean | `false` | Include request/response schemas (verbose) | Live |
| `web.llms.custom_sections` | list | `[]` | Sections appended after the generated ones, in this order | Live |
| `web.ui.theme` | string | `dark` | Default theme for visitors without a theme cookie | Live |
| `web.ui.accent` | string | `""` | Brand color `#RRGGBB`; empty = built-in | Live |
| `web.announcements.enabled` | boolean | `true` | Show announcement banners | Live |
| `web.announcements.messages` | list | `[]` | List of announcement messages | Live |
| `web.csrf.enabled` | boolean | `true` | CSRF protection; disable only for an API-only deployment with no browser forms | Live |
| `web.csrf.secure` | string | `auto` | CSRF cookie `Secure` flag: `auto` follows the request scheme, `true` always sets it, `false` omits it | Live |
| `web.csrf.exempt_paths` | list | `[]` | Frontend paths exempt from CSRF (globs); `/api/**` never needs one | Live |

When `web.headers.honor_sec_gpc` is enabled, `Sec-GPC: 1` is honored on each
request as a sale-and-sharing opt-out. The server records
`compliance.gpc_honored`, disables analytics, and shows the received signal on
the public privacy and preferences pages. `DNT: 1` has the same analytics and
notice behavior only when `web.headers.honor_dnt` is enabled; DNT does not
change the visitor's sale-and-sharing choice. Theme, language, and project
preference cookies are ignored while preference consent is absent. Visitors
can explicitly accept preference cookies on the preferences page; either
signal still disables analytics.

#### `session.*`: Sessions

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `session.admin.cookie_name` | string | `admin_session` | Admin session cookie name | Live |
| `session.admin.max_age` | duration | `30d` | Absolute admin session lifetime | Live |
| `session.admin.idle_timeout` | duration | `24h` | Admin session idle expiry | Live |
| `session.user.cookie_name` | string | `user_session` | User session cookie name | Live |
| `session.user.max_age` | duration | `7d` | Absolute user session lifetime | Live |
| `session.user.idle_timeout` | duration | `24h` | User session idle expiry | Live |
| `session.extend_on_activity` | boolean | `true` | Reset the idle timeout on each request | Live |
| `session.secure` | string | `auto` | `Secure` flag: `auto` follows the request scheme | Live |
| `session.http_only` | boolean | `true` | `HttpOnly` flag of the session cookies | Live |
| `session.same_site` | string | `strict` | `strict`, `lax` or `none` | Live |

#### `security.*`: Security

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `security.blocklists.enabled` | boolean | `true` | Master enable/disable for all blocklist enforcement | Live |
| `security.blocklists.extra_sources` | list | `[]` | Blocklist sources the operator adds (the built-in firehol_level1 is always on) | Live |
| `security.encryption_key` | secret string | `""` | Base64 key (32 bytes) for data at rest; empty = generated at first run (secret) | Live |
| `security.encryption_key_version` | integer | `1` | Version of the at-rest key, raised by each rotation; kept in `secrets.yml` next to the key (not a secret itself) | Live |
| `security.account_lockout.soft_lock_attempts` | integer | `5` | Failed attempts that start a soft lock | Live |
| `security.account_lockout.soft_lock_window` | duration | `15m` | Window in which failures count toward a soft lock | Live |
| `security.account_lockout.soft_lock_duration` | duration | `15m` | Soft lock length | Live |
| `security.account_lockout.hard_lock_attempts` | integer | `10` | Failed attempts that start a hard lock | Live |
| `security.account_lockout.hard_lock_window` | duration | `1h` | Window in which failures count toward a hard lock | Live |
| `security.account_lockout.hard_lock_duration` | duration | `1h` | Hard lock length | Live |
| `security.account_lockout.permanent_lock_attempts` | integer | `15` | Failed attempts that lead to a permanent lock | Live |
| `security.account_lockout.permanent_lock_window` | duration | `24h` | Window in which failures lead to a permanent lock | Live |
| `security.password.min_length` | integer | `8` | Minimum 8 chars (auto-upgrades to 12 if HIPAA/SOC2 enabled) | Live |
| `security.password.require_uppercase` | boolean | `false` | Complexity requirements (auto-enabled if compliance standards active) | Live |
| `security.password.require_lowercase` | boolean | `false` | Require a lowercase letter | Live |
| `security.password.require_number` | boolean | `false` | Require a digit | Live |
| `security.password.require_special` | boolean | `false` | Require a symbol | Live |
| `security.password.max_age_days` | integer | `0` | Password expiry (0 = never, auto-sets to 90 if compliance) | Live |
| `security.password.history_count` | integer | `0` | Password history (0 = none, auto-sets to 12 if compliance) | Live |
| `security.tokens.default_expiry` | integer | `0` | Expiry given to a new token; `0` = never expires (allowed, and the default) | Live |
| `security.tokens.max_expiry` | duration | `365d` | Longest expiry a token may be given when it has one; a token with no expiry (`0`) is not capped | Live |
| `security.tokens.rotation_reminder` | duration | `90d` | Remind admin to rotate after 90 days | Live |
| `security.allowlist` | array of objects (`cidr`, optional `description`) | `[{cidr: 10.0.0.0/8, description: Internal network}]` | IPs and CIDR ranges that bypass blocklists and country blocking | Live |
| `security.blocklists.auto_update` | boolean | `true` | Auto-update all enabled blocklists on schedule | Live |
| `security.blocklists.action` | string | `reject` | Action when a blocked IP connects reject = return 403 Forbidden drop = close connection silently (no response) | Live |
| `security.blocklists.log_blocked` | boolean | `true` | Log blocked requests | Live |
| `security.blocklists.reject_message` | string | `""` | Custom 403 text; empty uses the translated `errors.forbidden` | Live |
| `security.ip_block.enabled` | boolean | `true` | Block abusive IPs | Live |
| `security.ip_block.escalation` | boolean | `true` | Lengthen the block of a repeat offender | Live |
| `security.ip_block.first_duration` | duration | `1h` | First block length | Live |
| `security.ip_block.max_duration` | duration | `7d` | Longest block | Live |
| `security.ip_block.history_retention_days` | integer | `90` | Days released and expired blocks stay in the history (1-3650) | Live |
| `security.reports.retention_days` | integer | `365` | Days closed security reports are kept | Live |
| `security.mfa.enabled` | boolean | `false` | Require two-factor authentication for administrators | Live |
| `security.mfa.methods` | string | `totp` | Allowed two-factor methods | Live |

#### `import.*`: Archive import

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `import.max_archive_size` | size | `1G` | Largest archive accepted by a user-facing import (only when IDEA.md declares one) | Live |
| `import.max_expanded_size` | size | `4G` | Largest total expanded size of an import | Live |
| `import.max_files` | integer | `10000` | Most files in an import archive | Live |
| `import.max_file_size` | size | `512M` | Largest single extracted file | Live |
| `import.max_ratio` | integer | `100` | Largest expanded-to-compressed ratio (100 = 100:1) | Live |

#### `restore.*`: Restore

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `restore.max_archive_size` | size | `20GB` | Largest disaster-recovery archive file | Live |
| `restore.max_expanded_size` | size | `50GB` | Largest total size of the expanded base plus incremental | Live |
| `restore.max_files` | integer | `1000000` | Most entries in the expansion | Live |
| `restore.max_path_length` | integer | `4096` | Longest entry path in bytes | Live |

#### `proxy.*`: Proxy

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `proxy.trusted` | list | `[]` | Additional IPs/CIDRs to trust (the always-trusted ranges are never listed here) | Live |
| `proxy.ip_header` | string | `auto` | Header that carries the client IP | Live |

#### `url_detection.*`: URL detection

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `url_detection.learning` | boolean | `true` | Enable smart domain learning | Live |
| `url_detection.min_samples` | integer | `3` | Trusted-proxy requests before a learned host counts | Live |
| `url_detection.sample_window` | duration | `5m` | Time window for pattern analysis (duration) | Live |
| `url_detection.log_changes` | boolean | `true` | Log domain changes to application log | Live |
| `url_detection.live_reload` | boolean | `true` | Allow live reload without restart | Live |

#### `user.*`: Users

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `user.preferences.use_tor_network` | string | `null` | Per-user Tor outbound: empty inherits `tor.use_network` | Live |
| `user.registration.mode` | string | `open` | `open` (self-registration) or `private` (admin adds users) | Live |
| `user.registration.require_email_verification` | boolean | `true` | Require a verified e-mail; automatic when SMTP is unavailable | Live |
| `user.registration.email_verify_ttl` | duration | `48h` | Verification link lifetime, 1h to 7d | Live |
| `user.registration.allowed_domains` | list | `[]` | Email domain restrictions (applies to open mode) Empty = all domains allowed | Live |
| `user.registration.blocked_domains` | list | `[]` | Block specific domains | Live |
| `user.registration.invite_expiration` | duration | `7d` | Invitation link lifetime: 1h, 6h, 24h, 48h or 7d | Live |
| `user.password_reset_ttl` | duration | `1h` | Lifetime of a password reset link | Live |
| `user.roles.available` | list | `- admin - moderator - user` | Roles offered to administrators | Live |
| `user.roles.default` | string | `user` | Role of a new user | Live |
| `user.tokens.enabled` | boolean | `true` | Allow users to generate API tokens | Live |
| `user.tokens.max_per_user` | integer | `5` | Maximum tokens per user | Live |
| `user.tokens.expiration_days` | integer | `0` | Token expiration (0 = never) | Live |
| `user.profile.allow_avatar` | boolean | `true` | Allow users to upload avatars | Live |
| `user.profile.allow_display_name` | boolean | `true` | Allow users to set display name | Live |
| `user.profile.allow_bio` | boolean | `true` | Allow users to set bio | Live |
| `user.auth.require_2fa` | boolean | `false` | Require 2FA for all users | Live |
| `user.auth.allow_2fa` | boolean | `true` | Allow 2FA (user choice) | Live |
| `user.roles.permissions_readonly` | list | `- read` | Permissions of a read-only role | Live |
| `user.username_blocklist_extra` | list | `[]` | Extra reserved user names (list) | Live |
| `user.auth.partial_session_ttl` | duration | `5m` | Lifetime of the mid-login cookie before two-factor completes (1m-15m) | Live |

#### `org.*`: Organizations

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `org.creation.mode` | string | `open` | `open`, `invite`, `admin_only` or `disabled` | Live |
| `org.profile.default_visibility` | string | `public` | Visibility of a new organization profile | Live |
| `org.members.default_role` | string | `member` | Role of a new member | Live |
| `org.members.require_2fa` | boolean | `false` | Members must use two-factor authentication | Live |
| `org.members.allow_invites` | boolean | `true` | Owners may invite members | Live |
| `org.tokens.max_expiry_days` | integer | `365` | Longest organization token lifetime in days (1-3650) | Live |
| `org.tokens.expiration_days` | integer | `90` | Lifetime of an organization token created without `expires_in` (1 to `org.tokens.max_expiry_days`, never above it) | Live |
| `org.invites.expiration_days` | integer | `7` | Organization invitation lifetime in days: 1, 7, 14 or 30 | Live |

#### `auth.*`: External authentication

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `auth.oidc.enabled` | boolean | `false` | OIDC family switch; each provider also has `enabled` | Live |
| `auth.oidc.providers` | list of objects | `[]` | OIDC providers (list) (the providers of the configuration example are illustrative) | Live |
| `auth.ldap.enabled` | boolean | `false` | LDAP family switch; each provider also has `enabled` | Live |
| `auth.ldap.providers` | list of objects | `[]` | LDAP providers (list) (the providers of the configuration example are illustrative) | Live |
| `auth.saml.enabled` | boolean | `false` | SAML family switch; each provider also has `enabled` | Live |
| `auth.saml.providers` | list of objects | `[]` | SAML providers (list) (the providers of the configuration example are illustrative) | Live |

#### `notify.*`: Notifications

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `notify.email.smtp_host` | string | `""` | SMTP host; empty autodetects a local server | Live |
| `notify.email.smtp_port` | integer | `587` | SMTP port | Live |
| `notify.email.smtp_username` | string | `""` | SMTP user | Live |
| `notify.email.smtp_password` | secret string | `""` | SMTP password (secret) | Live |
| `notify.email.smtp_tls` | string | `auto` | `auto`, `starttls`, `tls` or `none` | Live |
| `notify.email.from_name` | string | `""` | Sender name; empty = the application title | Live |
| `notify.email.from_email` | string | `""` | Sender address; empty = `no-reply@{fqdn}` | Live |
| `notify.database_error.enabled` | boolean | `true` | Notify on repeated database errors | Live |
| `notify.database_error.failures` | integer | `3` | Failures before notifying | Live |
| `notify.database_error.repeat` | duration | `24h` | Minimum time between repeats | Live |
| `notify.disk_low.enabled` | boolean | `true` | Notify when free disk space is low | Live |
| `notify.disk_low.threshold_percent` | integer | `85` | Used-space percent that triggers it | Live |
| `notify.disk_low.repeat` | duration | `24h` | Minimum time between repeats | Live |
| `notify.webui.position` | string | `top-right` | Toast position | Live |
| `notify.webui.duration` | integer | `3` | Success and info toast seconds (0 = manual) | Live |
| `notify.webui.warning_duration` | integer | `5` | Warning toast seconds (0 = manual) | Live |
| `notify.email.events_startup` | boolean | `false` | E-mail on startup | Live |
| `notify.email.events_shutdown` | boolean | `false` | E-mail on shutdown | Live |
| `notify.email.events_backup_complete` | boolean | `false` | E-mail on backup complete | Live |
| `notify.email.events_backup_failed` | boolean | `true` | E-mail on backup failed | Live |
| `notify.email.events_ssl_expiring` | boolean | `true` | E-mail on ssl expiring | Live |
| `notify.email.events_ssl_renewed` | boolean | `false` | E-mail on ssl renewed | Live |
| `notify.email.events_ssl_renewal_failed` | boolean | `true` | E-mail on ssl renewal failed | Live |
| `notify.email.events_login_alert` | boolean | `true` | E-mail on login alert | Live |
| `notify.email.events_security_alert` | boolean | `true` | E-mail on security alert | Live |
| `notify.email.events_scheduler_error` | boolean | `true` | E-mail on scheduler error | Live |
| `notify.email.events_password_changed` | boolean | `true` | E-mail on password changed | Live |
| `notify.email.events_token_regenerated` | boolean | `true` | E-mail on token regenerated | Live |
| `notify.email.events_update_available` | boolean | `false` | E-mail on update available | Live |
| `notify.email.events_update_installed` | boolean | `true` | E-mail on update installed | Live |
| `notify.email.events_update_failed` | boolean | `true` | E-mail on update failed | Live |
| `notify.email.events_update_staged` | boolean | `true` | E-mail on update staged | Live |
| `notify.email.events_welcome` | boolean | `true` | E-mail on welcome | Live |
| `notify.retention_days` | integer | `30` | Days a notification stays in the center (1-3650) | Live |
| `notify.email.ssl_expiring_days` | integer | `7` | Largest urgent rung that is e-mailed: 7, 3 or 1 | Live |

#### `contact.*`: Contacts

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `contact.admin.email` | string | `"webmaster@{fqdn}"` | Server-internal recipient (RFC 2142 role mailbox, never public); empty is the same as unset. The first Server Admin's e-mail replaces it on first install. | Live |
| `contact.admin.webhooks_telegram` | URL | `""` | Telegram webhook URL for admin contact messages | Live |
| `contact.admin.webhooks_discord` | URL | `""` | Discord webhook URL for admin contact messages | Live |
| `contact.admin.webhooks_slack` | URL | `""` | Slack webhook URL for admin contact messages | Live |
| `contact.admin.webhooks_generic` | URL | `""` | Generic webhook URL for admin contact messages | Live |
| `contact.security.email` | string | `"security@{fqdn}"` | RFC 2142 standard role mailbox | Live |
| `contact.security.webhooks_telegram` | URL | `""` | Telegram webhook URL for security contact messages | Live |
| `contact.security.webhooks_discord` | URL | `""` | Discord webhook URL for security contact messages | Live |
| `contact.security.webhooks_slack` | URL | `""` | Slack webhook URL for security contact messages | Live |
| `contact.security.webhooks_generic` | URL | `""` | Generic webhook URL for security contact messages | Live |
| `contact.abuse.email` | string | `""` | RFC 2142 standard role mailbox is abuse@{fqdn} — opt in explicitly | Live |
| `contact.abuse.webhooks_telegram` | URL | `""` | Telegram webhook URL for abuse contact messages | Live |
| `contact.abuse.webhooks_discord` | URL | `""` | Discord webhook URL for abuse contact messages | Live |
| `contact.abuse.webhooks_slack` | URL | `""` | Slack webhook URL for abuse contact messages | Live |
| `contact.abuse.webhooks_generic` | URL | `""` | Generic webhook URL for abuse contact messages | Live |
| `contact.dpo.name` | string | `""` | Data protection officer name | Live |
| `contact.dpo.email` | string | `""` | Data protection officer e-mail | Live |
| `contact.general.email` | string | `""` | General contact e-mail; empty = none | Live |
| `contact.general.webhooks_telegram` | URL | `""` | Telegram webhook URL for general contact messages | Live |
| `contact.general.webhooks_discord` | URL | `""` | Discord webhook URL for general contact messages | Live |
| `contact.general.webhooks_slack` | URL | `""` | Slack webhook URL for general contact messages | Live |
| `contact.general.webhooks_generic` | URL | `""` | Generic webhook URL for general contact messages | Live |

#### `scheduler.*`: Scheduler

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `scheduler.geoip_update.enabled` | boolean | `true` | Run the geoip update task | Live |
| `scheduler.geoip_update.schedule` | string | `"0 3 * * 0"` | Cron expression or `@every {duration}` | Live |
| `scheduler.geoip_update.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.geoip_update.retry_on_fail` | boolean | `true` | Retry the geoip update task after a failure | Restart |
| `scheduler.geoip_update.retry_delay` | duration | `1h` | Wait before the retry | Restart |
| `scheduler.blocklist_update.enabled` | boolean | `true` | Run the blocklist update task | Live |
| `scheduler.blocklist_update.schedule` | string | `"0 4 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.blocklist_update.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.blocklist_update.retry_on_fail` | boolean | `true` | Retry the blocklist update task after a failure | Restart |
| `scheduler.blocklist_update.retry_delay` | duration | `1h` | Wait before the retry | Restart |
| `scheduler.cve_update.enabled` | boolean | `true` | Run the cve update task | Live |
| `scheduler.cve_update.schedule` | string | `"0 5 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.cve_update.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.cve_update.retry_on_fail` | boolean | `true` | Retry the cve update task after a failure | Restart |
| `scheduler.cve_update.retry_delay` | duration | `5m` | Wait before the retry | Restart |
| `scheduler.log_rotation.enabled` | boolean | `true` | Run the log rotation task | Live |
| `scheduler.log_rotation.schedule` | string | `"0 0 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.log_rotation.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.session_cleanup.enabled` | boolean | `true` | Run the session cleanup task | Live |
| `scheduler.session_cleanup.schedule` | string | `"@every 15m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.session_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.token_cleanup.enabled` | boolean | `true` | Run the token cleanup task | Live |
| `scheduler.token_cleanup.schedule` | string | `"@every 15m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.token_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.backup_daily.enabled` | boolean | `true` | Run the backup daily task | Live |
| `scheduler.backup_daily.schedule` | string | `"0 2 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.backup_daily.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.ssl_renewal.enabled` | boolean | `true` | Run the ssl renewal task | Live |
| `scheduler.ssl_renewal.schedule` | string | `"0 3 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.ssl_renewal.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.healthcheck_self.enabled` | boolean | `true` | Run the healthcheck self task | Live |
| `scheduler.healthcheck_self.schedule` | string | `"@every 5m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.healthcheck_self.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.tor_health.enabled` | boolean | `true` | Run the tor health task | Live |
| `scheduler.tor_health.schedule` | string | `"@every 10m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.tor_health.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.timezone` | string | `America/New_York` | Timezone of scheduled tasks | Restart |
| `scheduler.catch_up_window` | duration | `1h` | Catch-up window | Restart |
| `scheduler.update_check.schedule` | string | `"0 6 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.update_check.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.update_check.enabled` | boolean | `true` | Run the update check task | Live |
| `scheduler.public_ip_refresh.schedule` | string | `"@every 12h"` | Cron expression or `@every {duration}` | Live |
| `scheduler.public_ip_refresh.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.public_ip_refresh.enabled` | boolean | `true` | Run the public ip refresh task | Live |
| `scheduler.keyserver_retry.schedule` | string | `"@every 15m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.keyserver_retry.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.keyserver_retry.enabled` | boolean | `true` | Run the keyserver retry task | Live |
| `scheduler.backup_hourly.schedule` | string | `"@hourly"` | Cron expression or `@every {duration}` | Live |
| `scheduler.backup_hourly.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.backup_hourly.enabled` | boolean | `false` | Run the backup hourly task | Live |
| `scheduler.custom_domain_verification.enabled` | boolean | `true` | Run the custom domain verification task | Live |
| `scheduler.custom_domain_verification.schedule` | string | `"*/15 * * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.custom_domain_verification.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.custom_domain_ssl_renewal.enabled` | boolean | `true` | Run the custom domain ssl renewal task | Live |
| `scheduler.custom_domain_ssl_renewal.schedule` | string | `"0 4 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.custom_domain_ssl_renewal.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.custom_domain_cleanup.enabled` | boolean | `true` | Run the custom domain cleanup task | Live |
| `scheduler.custom_domain_cleanup.schedule` | string | `"0 5 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.custom_domain_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.database_check.enabled` | boolean | `true` | Run the database check task | Live |
| `scheduler.database_check.schedule` | string | `"@every 1m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.database_check.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.disk_check.enabled` | boolean | `true` | Run the disk check task | Live |
| `scheduler.disk_check.schedule` | string | `"@every 5m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.disk_check.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.security_cleanup.enabled` | boolean | `true` | Run the security cleanup task | Live |
| `scheduler.security_cleanup.schedule` | string | `"30 3 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.security_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.ip_block_cleanup.enabled` | boolean | `true` | Run the ip block cleanup task | Live |
| `scheduler.ip_block_cleanup.schedule` | string | `"@every 1m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.ip_block_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.health_probe.enabled` | boolean | `true` | Run the health probe task | Live |
| `scheduler.health_probe.schedule` | string | `"@every 30s"` | Cron expression or `@every {duration}` | Live |
| `scheduler.health_probe.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.i2p_health.enabled` | boolean | `true` | Run the i2p health task | Live |
| `scheduler.i2p_health.schedule` | string | `"@every 10m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.i2p_health.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.privacy_request_worker.enabled` | boolean | `true` | Run the privacy request worker task | Live |
| `scheduler.privacy_request_worker.schedule` | string | `"@every 1m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.privacy_request_worker.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.privacy_request_cleanup.enabled` | boolean | `true` | Run the privacy request cleanup task | Live |
| `scheduler.privacy_request_cleanup.schedule` | string | `"45 3 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.privacy_request_cleanup.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.cluster_heartbeat.enabled` | boolean | `true` | Run the cluster heartbeat task (cluster mode only) | Live |
| `scheduler.cluster_heartbeat.schedule` | string | `"@every 30s"` | Cron expression or `@every {duration}` | Live |
| `scheduler.cluster_heartbeat.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.cluster_prune.enabled` | boolean | `true` | Run the cluster prune task (cluster mode only) | Live |
| `scheduler.cluster_prune.schedule` | string | `"@every 1m"` | Cron expression or `@every {duration}` | Live |
| `scheduler.cluster_prune.timeout` | duration | `1h` | Maximum duration of one task run | Restart |
| `scheduler.saml_cert_rotation.enabled` | boolean | `true` | Run the saml cert rotation task (only with a SAML provider) | Live |
| `scheduler.saml_cert_rotation.schedule` | string | `"30 3 * * *"` | Cron expression or `@every {duration}` | Live |
| `scheduler.saml_cert_rotation.timeout` | duration | `1h` | Maximum duration of one task run | Restart |

#### `maintenance.*`: Maintenance

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `maintenance.self_healing.retry_interval` | duration | `30s` | Time between recovery attempts | Live |
| `maintenance.self_healing.max_attempts` | integer | `0` | Attempts before giving up; 0 = unlimited | Live |
| `maintenance.cleanup.disk_threshold` | integer | `90` | Start cleanup above this used-disk percent | Live |
| `maintenance.cleanup.log_retention_days` | integer | `7` | Days of logs kept by cleanup | Live |
| `maintenance.notify.on_enter` | boolean | `true` | Notify when maintenance mode starts | Live |
| `maintenance.notify.on_exit` | boolean | `true` | Notify when maintenance mode ends | Live |

#### `backup.*`: Backup

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `backup.dir` | path | `{backup_dir}` | Backup directory (`--backup`, then `BACKUP_DIR`, then this key) | Restart server |
| `backup.encryption.enabled` | boolean | `false` | Derived and read-only: `true` exactly when a backup password is set; backup encryption is off until an optional password is configured | Live |
| `backup.retention.max_backups` | integer | `1` | Most backups kept (1-365) | Live |
| `backup.retention.keep_weekly` | integer | `0` | Weekly backups kept (0-52) | Live |
| `backup.retention.keep_monthly` | integer | `0` | Monthly backups kept (0-12) | Live |
| `backup.retention.keep_yearly` | integer | `0` | Yearly backups kept (0-10) | Live |
| `backup.retention.max_total_size` | size | `"10%"` | Hard cap on the total size of all backups | Live |
| `backup.encryption.password` | secret string | `""` | Backup encryption password (secret); setting it turns encryption on | Live |

#### `cli.*`: CLI distribution

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `cli.binary_download.dir` | path | `{data_dir}/cli` | Directory holding the release files the server distributes; changing this path needs a restart, while changes to files inside it are detected live | Restart server |
| `cli.binary_download.require_auth` | boolean | `false` | `true`: the CLI binary download needs an `Authorization: Bearer` token; `false`: it is public | Live |

#### `update.*`: Updates

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `update.branch` | string | `stable` | Release channel | Live |
| `update.auto_install` | boolean | `false` | Install updates the update check finds (false: notify only) | Live |
| `update.defer_days` | integer | `0` | Adopt a release only after it is this many days old (0-365) | Live |
| `update.cli_min_version` | string | `""` | Lowest CLI version the server accepts; empty = no minimum | Live |
| `update.agent_min_version` | string | `""` | Lowest agent version the server accepts; empty = no minimum | Live |

#### `tor.*`: Tor

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `tor.enabled` | boolean | `true` | Truthy or falsy: start the hidden service when the `tor` binary exists; false never starts Tor | Live; restarts Tor child |
| `tor.contact_email` | string | `""` | E-mail shown on Tor responses; empty = none | Live; restarts Tor child |
| `tor.binary` | string | `""` | Path to Tor binary (auto-detected if empty) Leave empty for auto-detection (recommended) | Live; restarts Tor child |
| `tor.expose` | boolean | `false` | Publish the `.onion` address on public discovery, health, and help/footer surfaces | Live; restarts Tor child |
| `tor.use_network` | boolean | `false` | Send outbound requests through Tor | Live; restarts Tor child |
| `tor.allow_user_preference` | boolean | `true` | Allow users to set their own Tor network preference | Live; restarts Tor child |

#### `i2p.*`: I2P

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `i2p.enabled` | boolean | `false` | Truthy or falsy; the default is true in an application container and false elsewhere | Live |
| `i2p.expose` | boolean | `false` | Publish the `.b32.i2p` address on public discovery, health, and help/footer surfaces | Live |
| `i2p.binary` | string | `""` | Path of `i2pd`; empty = detect | Live |
| `i2p.sam_address` | string | `""` | External SAM bridge `host:port`, used only when no `i2pd` binary exists | Live |

#### `geoip.*`: GeoIP

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `geoip.deny_countries` | list | `[]` | Block these ISO country codes | Live |
| `geoip.allow_countries` | list | `[]` | Allow only these ISO country codes (wins over deny) | Live |
| `geoip.unknown_behavior` | string | `allow` | Keep these unrestricted even when an allowlist is set unless overridden | Live |
| `geoip.tor_behavior` | string | `allow` | `allow` or `block` Tor exit nodes | Live |
| `geoip.content_restrictions` | map | `{}` | Map of ISO country code to restricted content IDs | Live |
| `geoip.presets` | map | `{}` | Named country lists reused in allow and deny | Live |

#### `privacy.*`: Privacy

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `privacy.data.sold` | boolean | `false` | Declare that user data is sold (true selects the sale notice) | Live |
| `privacy.data.stored_on_server` | boolean | `true` | Where is user data stored? All data on this server (not third-party cloud) | Live |
| `privacy.data.sharing` | list | `[{condition: analytics, when: "Tracking configured (tracking.type set) AND user consents", data: "Page views, browser type, country; the provider also receives the visitor's IP address, because the visitor's browser contacts it"}, {condition: email, when: "SMTP configured for sending emails", data: "Email address, message content"}, {condition: user_initiated, when: "User explicitly shares content (social buttons, exports)", data: "Whatever user chooses to share"}]` | When data MAY be shared with third parties | Live |
| `privacy.retention.period` | string | `"Account data is retained while your account is active. Upon account deletion, all personal data is permanently deleted within 30 days. Anonymized analytics data may be retained for up to 12 months."` | How long user data is kept (shown on privacy page) | Live |
| `privacy.retention.export_available` | boolean | `true` | Can users export their data? | Live |
| `privacy.retention.deletion_available` | boolean | `true` | Can users delete their account? | Live |
| `privacy.consent.show_until_acknowledged` | boolean | `true` | Show the banner until the visitor acts | Live |
| `privacy.consent.message` | string | `"In accordance with the EU GDPR law this message is being displayed. We use cookies for essential site functionality and, with your consent, for preferences and analytics. Your data is stored on our servers and is never sold."` | Non-essential cookies and tracking are OPT-IN | Live |
| `privacy.consent.message_if_sold` | string | `"In accordance with the EU GDPR law this message is being displayed. We use cookies for essential site functionality and, with your consent, for preferences and analytics. Your data may be shared with or sold to third parties as described in our Privacy Policy."` | Banner message when `privacy.data.sold` is `true` (dynamic) | Live |
| `privacy.consent.policy_text` | string | `"Privacy Policy"` | Privacy policy link | Live |
| `privacy.consent.policy_url` | URL | `"/server/privacy"` | Privacy policy URL | Live |
| `privacy.consent.policy_version` | string | `"1"` | Policy version recorded with every consent event | Live |
| `privacy.consent.buttons_decline` | string | `"Decline"` | Decline button text | Live |
| `privacy.consent.buttons_accept` | string | `"I Agree"` | Accept button text | Live |
| `privacy.consent.show_preferences` | boolean | `true` | Show "Manage Preferences" link for granular control | Live |
| `privacy.consent.preferences_text` | string | `"Manage Preferences"` | Preferences link text | Live |
| `privacy.cookies.preferences_enabled` | boolean | `true` | Offer the preferences cookie category | Live |
| `privacy.cookies.analytics_enabled` | boolean | `true` | Offer the analytics cookie category | Live |
| `privacy.third_party.services` | list | `[]` | Third-party services declared to visitors (list) | Live |

#### `compliance.*`: Compliance

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `compliance.gdpr` | boolean | `false` | All disabled by default - enable individually | Live |
| `compliance.ccpa` | boolean | `false` | Declare CCPA compliance | Live |
| `compliance.hipaa` | boolean | `false` | Declare HIPAA compliance | Live |
| `compliance.soc2` | boolean | `false` | Declare SOC2 compliance | Live |
| `compliance.pci_dss` | boolean | `false` | Declare PCI_DSS compliance | Live |
| `compliance.iso27001` | boolean | `false` | Declare ISO27001 compliance | Live |
| `compliance.fedramp` | boolean | `false` | Declare FEDRAMP compliance | Live |
| `compliance.lgpd` | boolean | `false` | Declare LGPD compliance | Live |
| `compliance.pipeda` | boolean | `false` | Declare PIPEDA compliance | Live |
| `compliance.appi` | boolean | `false` | Declare APPI compliance | Live |
| `compliance.pdpa` | boolean | `false` | Declare PDPA compliance | Live |

#### `tracking.*`: Tracking

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `tracking.type` | string | `""` | `google`, `matomo`, `piwik`, `owa`, `fathom`, `plausible`, `umami`, `simple`, `cloudflare` or `none` | Live |
| `tracking.id` | string | `""` | Tracking/Site ID (format depends on type) | Live |
| `tracking.url` | URL | `""` | Self-hosted analytics URL (required for matomo, piwik, owa, umami) | Live |

#### `third_party.*`: Third-party services

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `third_party.maps.enabled` | boolean | `false` | The project's source sets the default | Live |
| `third_party.maps.provider` | string | `openstreetmap` | openstreetmap or custom | Live |
| `third_party.maps.tile_url` | string | `"https://tile.openstreetmap.org/{z}/{x}/{y}.png"` | Map tile URL template | Live |
| `third_party.maps.attribution` | string | `"© OpenStreetMap contributors"` | Map attribution text | Live |
| `third_party.maps.proxy` | boolean | `false` | `true`: the server fetches the tiles and no browser contacts the provider (required for Tor and I2P visitors) | Live |
| `third_party.maps.geocoder_url` | URL | `"https://nominatim.openstreetmap.org"` | Geocoder URL | Live |

#### `branding.*`: Branding

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `branding.title` | string | `"{app_name}"` (`CasHp`) | Display name from IDEA.md's `app_name` project variable | Live |
| `branding.tagline` | string or map | `""` | Short slogan: one string, or a map of language tag to string | Live |
| `branding.description` | string | `""` | Longer description for SEO/about | Live |
| `branding.favicon` | URL | `""` | https URL, data | Live |
| `branding.logo` | URL | `""` | https URL, data | Live |
| `branding.content.{name}.format` | string | `md` | `md` (default), `html` or `txt`; `header` and `footer` are `html` only. `{name}` is `header`, `about`, `privacy`, `terms` or `footer` ("Page Content") | Live |
| `branding.content.{name}.body` | string or map | (empty) | One string for every language, or a map from language code to string with an optional `default` key (`{ default: ..., fr: ... }`); empty or absent means no entry: the built-in content alone | Live |

#### `seo.*`: SEO

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `seo.keywords` | list | `[]` | Meta keywords (list) | Live |
| `seo.author` | string | `""` | Author/organization name | Live |
| `seo.og_image` | URL | `""` | OpenGraph image URL for social sharing | Live |
| `seo.twitter_handle` | string | `""` | Twitter @handle for cards | Live |
| `seo.title_separator` | string | `" - "` | Separator between the title and the tagline in <title> | Live |
| `seo.meta_tags` | map | `{}` | Extra <meta name="..." content="..."> tags | Live |
| `seo.canonical` | URL | `""` | Absolute https URL that replaces the request origin in canonical and og:url links | Live |
| `seo.noindex` | boolean | `false` | true = every page is marked noindex,nofollow (a private instance) | Live |
| `seo.opengraph.enabled` | boolean | `true` | false = no og:* tags | Live |
| `seo.opengraph.type` | string | `website` | og:type | Live |
| `seo.opengraph.site_name` | string | `""` | og:site_name | Live |
| `seo.twitter.enabled` | boolean | `true` | false = no twitter:* tags | Live |
| `seo.twitter.card` | string | `summary_large_image` | summary or summary_large_image | Live |
| `seo.twitter.creator` | string | `""` | @handle of the content creator | Live |
| `seo.verification.google` | string | `""` | Google Search Console verification code | Live |
| `seo.verification.bing` | string | `""` | Bing Webmaster Tools | Live |
| `seo.verification.yandex` | string | `""` | Yandex Webmaster | Live |
| `seo.verification.baidu` | string | `""` | Baidu Webmaster | Live |
| `seo.verification.pinterest` | string | `""` | Pinterest verification | Live |
| `seo.verification.facebook` | string | `""` | Facebook domain verification | Live |
| `seo.verification.custom` | list | `[]` | Custom meta tags (see below) | Live |
| `seo.sitemap.max_urls` | integer | `50000` | Sitemap protocol limit | Live |
| `seo.sitemap.include_images` | boolean | `false` | Add <image:image> entries for each page's images (see "Sitemap images") | Live |
| `seo.feed.max_items` | integer | `50` | Entries per feed | Live |
| `seo.feed.title` | string | `""` | Channel/feed title | Live |

#### `page.*`: Pages

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `page.contact.enabled` | boolean | `true` | Enable the report form (security, abuse, DMCA, privacy) | Live |
| `page.contact.captcha` | string | `simple` | Captcha type: `simple`, `recaptcha` or `hcaptcha` | Live |
| `page.contact.captcha_site_key` | string | `""` | Provider keys, required only for recaptcha and hcaptcha (ignored for simple) | Live |
| `page.contact.captcha_secret_key` | secret string | `""` | Captcha secret (secret) | Live |
| `page.contact.success_message` | string | `"Thank you for your message. We'll respond soon."` | Success message after form submission | Live |
| `page.help.content` | string | `""` | Help page content (markdown supported) Project-specific - must be defined per application | Live |
| `page.help.mcp` | string | `""` | MCP help section (#project), appended after the base MCP help sections | Live |

#### `i18n.*`: Languages

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `i18n.default_language` | string | `en` | Language used when the visitor has no preference | Live |
| `i18n.available_languages` | list of strings | `[en, es, fr, de, it, ar]` | Languages offered in the language picker (enabled languages); the shown default is the required minimum, and every extra locale the project embeds and registers is added to it | Live |

#### `features.*`: Feature settings

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `features.custom_domains.max_domains_per_user` | integer | `5` | Domains per user (0 = unlimited) | Live |
| `features.custom_domains.max_domains_per_org` | integer | `20` | Domains per organization (0 = unlimited) | Live |
| `features.custom_domains.require_ssl` | boolean | `true` | Require TLS on every custom domain | Live |
| `features.custom_domains.allow_apex` | boolean | `true` | Allow apex domains | Live |
| `features.custom_domains.allow_subdomain` | boolean | `true` | Allow subdomains | Live |
| `features.custom_domains.allow_wildcard` | boolean | `false` | Allow wildcard domains | Live |
| `features.custom_domains.verification_ttl` | duration | `24h` | Verification token lifetime | Live |
| `features.custom_domains.reserved` | list | `["localhost", "*.local", "*.test", "*.example", "*.invalid"]` | Domains that cannot be used (list) | Live |
| `features.custom_domains.blocked_patterns` | list | `- ".*\\.(gov\|mil\|edu)$"` | Domain regexes that cannot be used (list) | Live |

#### `debug.*`: Debug

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `debug.pprof` | boolean | `true` | Serve pprof under `/debug/pprof/` in debug mode | Live |
| `debug.log_queries` | boolean | `true` | Log SQL queries in debug mode | Live |
| `debug.log_cache` | boolean | `true` | Log cache operations in debug mode | Live |
| `debug.log_bodies` | boolean | `false` | Log request and response bodies in debug mode | Live |
| `debug.max_body_log_size` | size | `10KB` | Largest body logged | Live |
| `debug.block_profile_rate` | integer | `1` | Block profile rate (0 = off) | Live |
| `debug.mutex_profile_fraction` | integer | `1` | Mutex profile fraction (0 = off) | Live |
| `debug.runtime_endpoints` | boolean | `true` | Serve runtime endpoints in debug mode | Live |

#### `healthz.*`: Health

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `healthz.root.enabled` | boolean | `false` | Also mount `/healthz` on the same handler as `/server/healthz` | Live |

#### `cluster.*`: Cluster

| Key | Type | Default | Meaning | Reload |
|---|---|---|---|---|
| `cluster.prune_after` | duration | `1h` | Remove a node with no heartbeat for this long; 0 = never | Live |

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

| Setting | Type | Default | Restart | Meaning |
|---|---|---:|---|---|
| `limit.max_body_size` | size | `10MB` | No | Caps HTTP request bodies before form submissions are buffered; handlers may enforce smaller limits for specific operations. |
| `limit.max_active_requests` | integer | CPU-scaled | No | Caps concurrently executing HTTP handlers at `max(32, min(4096, logical CPUs × 64))`; valid overrides are `1` through `65536`. Requests over the limit receive `503` with `Retry-After: 1`. |
| `limit.read_timeout` | duration | `30s` | Graceful reload | Maximum time to read a request. |
| `limit.write_timeout` | duration | `30s` | Graceful reload | Maximum time to write a response. |
| `limit.idle_timeout` | duration | `120s` | Graceful reload | Maximum idle keep-alive connection time. |

#### OpenID Connect

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.oidc.enabled` | boolean | `false` | Enable OIDC sign-in. |
| `auth.oidc.providers` | list | `[]` | Configured OIDC relying parties. Entries merge by `name`. |
| `auth.oidc.providers.{name}.name` | string | empty | Unique provider key (lowercase letter followed by up to 62 lowercase letters, digits, `_` or `-`). |
| `auth.oidc.providers.{name}.display_name` | string | empty | Label shown to users. |
| `auth.oidc.providers.{name}.enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `auth.oidc.providers.{name}.issuer` | URL | empty | HTTPS OIDC issuer URL. |
| `auth.oidc.providers.{name}.client_id` | string | empty | OAuth client identifier. |
| `auth.oidc.providers.{name}.client_secret` | secret string | empty | OAuth client secret; stored in `secrets.yml`. |
| `auth.oidc.providers.{name}.scopes` | list of strings | `[openid, profile, email]` | Scopes requested during sign-in. |
| `auth.oidc.providers.{name}.auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `auth.oidc.providers.{name}.claims_mapping.username` | string | `preferred_username` | OIDC claim used for the local username. |
| `auth.oidc.providers.{name}.claims_mapping.email` | string | `email` | OIDC claim used for email. |
| `auth.oidc.providers.{name}.claims_mapping.name` | string | `name` | OIDC claim used for display name. |
| `auth.oidc.providers.{name}.claims_mapping.groups` | string | `groups` | OIDC claim used for group membership. |
| `auth.oidc.providers.{name}.username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `auth.oidc.providers.{name}.username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `auth.oidc.providers.{name}.admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `auth.oidc.providers.{name}.role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `auth.oidc.providers.{name}.role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `auth.oidc.providers.{name}.role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `auth.oidc.providers.{name}.pkce` | boolean | `true` | Require PKCE with S256. |
| `auth.oidc.providers.{name}.use_state` | boolean | `true` | Validate the OAuth state value. |
| `auth.oidc.providers.{name}.use_nonce` | boolean | `true` | Validate the OIDC nonce. |
| `auth.oidc.providers.{name}.discovery_cache_ttl` | duration | `1h` | Cache issuer discovery and JWKS data for this duration. |
| `auth.oidc.providers.{name}.clock_skew` | duration | `2m` | Allowed clock difference when validating tokens. |
| `auth.oidc.providers.{name}.token_refresh_interval` | duration | `15m` | Refresh interval for provider tokens; `0` disables refresh. |
| `auth.oidc.providers.{name}.rp_initiated_logout` | boolean | `true` | Enable relying-party initiated logout when supported. |
| `auth.oidc.providers.{name}.backchannel_logout` | boolean | `false` | Enable provider back-channel logout handling. |
| `auth.oidc.providers.{name}.revoke_sessions_on_delete` | boolean | `true` | Revoke provider sessions when the local account is deleted. |

#### LDAP

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.ldap.enabled` | boolean | `false` | Enable LDAP sign-in. |
| `auth.ldap.providers` | list | `[]` | Configured LDAP directories. Entries merge by `name`. |
| `auth.ldap.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
| `auth.ldap.providers.{name}.display_name` | string | empty | Label shown to users. |
| `auth.ldap.providers.{name}.enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `auth.ldap.providers.{name}.server` | URL | empty | LDAP or LDAPS server URL. |
| `auth.ldap.providers.{name}.bind_dn` | string | empty | Service bind distinguished name. |
| `auth.ldap.providers.{name}.bind_password` | secret string | empty | Service bind password; stored in `secrets.yml`. |
| `auth.ldap.providers.{name}.base_dn` | string | empty | Search base for user records. |
| `auth.ldap.providers.{name}.user_filter` | string | empty | LDAP filter used to locate a user. |
| `auth.ldap.providers.{name}.auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `auth.ldap.providers.{name}.attributes.username` | string | `uid` | LDAP attribute used for the local username. |
| `auth.ldap.providers.{name}.attributes.email` | string | `mail` | LDAP attribute used for email. |
| `auth.ldap.providers.{name}.attributes.name` | string | `cn` | LDAP attribute used for display name. |
| `auth.ldap.providers.{name}.attributes.groups` | string | `memberOf` | LDAP attribute used for group membership. |
| `auth.ldap.providers.{name}.username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `auth.ldap.providers.{name}.username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `auth.ldap.providers.{name}.admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `auth.ldap.providers.{name}.role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `auth.ldap.providers.{name}.role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `auth.ldap.providers.{name}.role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `auth.ldap.providers.{name}.tls_mode` | string | `starttls` | LDAP transport security: `ldaps`, `starttls`, or loopback-only `none`. |
| `auth.ldap.providers.{name}.tls_verify` | boolean | `true` | Verify the LDAP server certificate. |
| `auth.ldap.providers.{name}.connect_timeout` | duration | `5s` | Connection establishment timeout. |
| `auth.ldap.providers.{name}.request_timeout` | duration | `10s` | LDAP request timeout. |
| `auth.ldap.providers.{name}.pool.max_conns` | integer | `10` | Maximum pooled service-bind connections. |
| `auth.ldap.providers.{name}.pool.max_idle` | integer | `5` | Maximum idle pooled connections. |
| `auth.ldap.providers.{name}.pool.reconnect` | boolean | `true` | Reconnect pooled connections after a connection failure. |
| `auth.ldap.providers.{name}.failover_servers` | list of strings | `[]` | Alternate LDAP server URLs. |
| `auth.ldap.providers.{name}.follow_referrals` | boolean | `false` | Follow LDAP referrals. |
| `auth.ldap.providers.{name}.page_size` | integer | `500` | Maximum LDAP results per search page. |
| `auth.ldap.providers.{name}.nested_groups` | boolean | `false` | Resolve nested group membership. |
| `auth.ldap.providers.{name}.bind_failure_backoff` | duration | `30s` | Delay before retrying after a bind failure. |

#### SAML 2.0

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `auth.saml.enabled` | boolean | `false` | Enable SAML service-provider sign-in. |
| `auth.saml.providers` | list | `[]` | Configured SAML identity providers. Entries merge by `name`. |
| `auth.saml.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
| `auth.saml.providers.{name}.display_name` | string | empty | Label shown to users. |
| `auth.saml.providers.{name}.enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `auth.saml.providers.{name}.idp_metadata_url` | URL | empty | HTTPS identity-provider metadata URL; configure this or inline metadata, not both. |
| `auth.saml.providers.{name}.idp_metadata_xml` | XML string | empty | Inline identity-provider metadata; configure this or a metadata URL, not both. |
| `auth.saml.providers.{name}.sp_entity_id` | URL | empty | HTTPS service-provider entity ID; defaults from the fixed public origin and provider name. |
| `auth.saml.providers.{name}.acs_url` | URL | empty | HTTPS assertion consumer service URL; defaults from the fixed public origin and provider name. |
| `auth.saml.providers.{name}.sign_requests` | boolean | `true` | Sign service-provider requests. |
| `auth.saml.providers.{name}.clock_skew` | duration | `2m` | Allowed clock difference when validating assertions. |
| `auth.saml.providers.{name}.auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `auth.saml.providers.{name}.attribute_mapping.username` | string | `urn:oid:0.9.2342.19200300.100.1.1` | SAML attribute used for the local username. |
| `auth.saml.providers.{name}.attribute_mapping.email` | string | `urn:oid:0.9.2342.19200300.100.1.3` | SAML attribute used for email. |
| `auth.saml.providers.{name}.attribute_mapping.name` | string | `urn:oid:2.16.840.1.113730.3.1.241` | SAML attribute used for display name. |
| `auth.saml.providers.{name}.attribute_mapping.groups` | string | `groups` | SAML attribute used for group membership. |
| `auth.saml.providers.{name}.username_resolution.mode` | string | `prompt_on_first_login` | For unavailable candidates, suggest a free numeric suffix (`prompt_on_first_login`) or leave the field empty (`reject_if_conflict`). Confirmation is required for every new account in both modes. |
| `auth.saml.providers.{name}.username_resolution.allow_custom_on_first_login` | boolean | `true` | Let the user edit the candidate or suggestion; `false` makes it read-only. |
| `auth.saml.providers.{name}.admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `auth.saml.providers.{name}.role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `auth.saml.providers.{name}.role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `auth.saml.providers.{name}.role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `auth.saml.providers.{name}.nameid_format` | string | `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent` | Requested SAML NameID format. |
| `auth.saml.providers.{name}.auto_generate_cert` | boolean | `true` | Generate a service-provider certificate when needed. |
| `auth.saml.providers.{name}.sp_cert_path` | path | empty | Service-provider certificate path when using a supplied certificate. |
| `auth.saml.providers.{name}.sp_key_path` | path | empty | Service-provider private-key path when using a supplied certificate. |
| `auth.saml.providers.{name}.sp_private_key_pem` | secret string | empty | Current generated service-provider private key; encrypted in `secrets.yml` and included in backups. |
| `auth.saml.providers.{name}.sp_certificate_pem` | PEM string | empty | Current generated public certificate, stored in shared configuration and published in SP metadata. |
| `auth.saml.providers.{name}.sp_private_key_pem_next` | secret string | empty | Staged private key during managed certificate rotation; encrypted in `secrets.yml`. |
| `auth.saml.providers.{name}.sp_certificate_pem_next` | PEM string | empty | Staged public certificate published alongside the current certificate during rotation. |
| `auth.saml.providers.{name}.sp_promote_at` | RFC 3339 timestamp | empty | UTC time when the staged keypair becomes active after the seven-day overlap. |
| `auth.saml.providers.{name}.cert_expiry_days` | integer | `3650` | Lifetime for a generated service-provider certificate. |
| `auth.saml.providers.{name}.slo_enabled` | boolean | `true` | Enable single logout when supported. |
| `auth.saml.providers.{name}.idp_slo_url` | URL | empty | Identity-provider single logout URL. |
| `auth.saml.providers.{name}.allow_idp_initiated` | boolean | `false` | Accept identity-provider initiated sign-in. |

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
| Server PID file | `/var/run/webappsgo/cashp/cashp.pid` | under the data directory | `/var/run/webappsgo/cashp/cashp.pid` | under the data directory | SCM-managed | SCM-managed | Not used |
| Service-manager PID file | `/var/run/webappsgo-cashp.pid` (OpenRC, SysVinit, FreeBSD rc.d) | not used | not used | not used | SCM-managed | SCM-managed | Not used |

`DATABASE_DIR` selects the SQLite directory and defaults to `{data_dir}/db`
on every platform. The application container sets it to `/data/db/sqlite`.
`BACKUP_DIR` defaults to `/mnt/Backups/webappsgo/cashp` when writable, then
falls back to `{data_dir}/backup`. Flags and environment variables can override
these locations.

The `--config`, `--data`, `--cache`, `--log`, and `--backup` overrides are
filesystem paths: absolute paths stay absolute, relative paths resolve from
the process working directory, and validation rejects control characters and
any `..` path segment. URL-path normalization rules do not apply to these
directory overrides.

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
  enabled: true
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

Tor is enabled by default and starts its hidden service when a Tor binary is
detected; set `tor.enabled: false` to disable it. I2P is opt-in on bare metal
and virtual machines and defaults on in a container. The example above
explicitly disables I2P.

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

The `debug.*` values configure diagnostics but do not enable the debug flag.
Diagnostics require `--debug`, a truthy `DEBUG`, or `--mode debug`/`MODE=debug`.
Selecting debug mode defaults the flag to on; an explicit `--debug` flag or a
non-empty `DEBUG` value wins, including `DEBUG=false`. A set-but-empty `DEBUG`
is treated as unset. Debug mode changes diagnostics and verbosity only; it
never bypasses authentication or other security checks. Request and response
body logging is off by default and remains subject to the configured size
limit and log-value sanitization.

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
