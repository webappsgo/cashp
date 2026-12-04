# Configuration

The server reads `server.yml` from the resolved configuration directory. Its
typed schema and defaults are in `src/config`; settings are grouped under the
top-level `server`, `web`, and optional `data` keys. Tor and I2P settings are
under `server.tor` and `server.i2p`. Invalid values are reported during
validation. A missing file is created from defaults; a legacy
`server.yaml` is renamed to `server.yml` on startup.

Shared page content belongs in area files under `{config_dir}/yaml.d`, not in
`server.yml`. Public Help Markdown and the MCP guide's project section are
stored at `server.pages.help.content` and `server.pages.help.mcp` in
`pages.yml`. Operator-authored About, Privacy,
Terms, header, and footer content belongs under `server.branding.content` in
`branding.yml`; page bodies use `{format: md, body: ...}` and header/footer
fragments use `{format: html, body: ...}`. Body may be one string or a map of
language codes to strings with an optional `default`. About and Privacy extend
their built-in pages; Terms replaces its built-in United States text. Header
and footer content is sanitized before rendering. Drop-ins use private
permissions (`0700` directory and `0600` files), and the normal config merge
applies their values.

## Paths

Directory flags take precedence over their matching environment variables,
which take precedence over operating-system defaults. The process chooses the
system or per-user path set from its privileges at startup.

| Path | Flag | Environment | Linux system default | Linux user default |
|---|---|---|---|---|
| Configuration | `--config` | `CONFIG_DIR` | `/etc/webappsgo/cashp` | `~/.config/webappsgo/cashp` |
| Data | `--data` | `DATA_DIR` | `/var/lib/webappsgo/cashp` | `~/.local/share/webappsgo/cashp` |
| Cache | — | `CACHE_DIR` | `/var/cache/webappsgo/cashp` | `~/.cache/webappsgo/cashp` |
| Logs | `--log` | `LOG_DIR` | `/var/log/webappsgo/cashp` | `~/.local/log/webappsgo/cashp` |
| PID file | `--pid` | `PID_FILE` | `/var/run/webappsgo/cashp.pid` | under the data directory |

`DATABASE_DIR` selects the database directory and `BACKUP_DIR` selects the
backup directory. In containers the SQLite directory defaults to
`/data/db/sqlite`. Other operating systems use their platform's application
data and support directories. See `src/common/paths` for the exact resolved
paths.

## Main settings

```yaml
server:
  mode: production
  address: "[::]"
  port: 64580
  admin_path: administration
  api_version: v1
  cluster:
    prune_after: 1h
  output:
    # Boolean overrides; omit either value for automatic behavior.
    color: true
    emoji: true
  database:
    driver: sqlite
  users:
    enabled: true
    auth:
      partial_session_ttl: 5m
  i18n:
    default_language: en
    available_languages: [en, es, fr, de, it, ar, ja, zh]
  update:
    branch: stable
    auto_install: false
    defer_days: 0
  tor:
    binary: ""
    expose: false
    use_network: false
    startup_timeout: 60
    bootstrap_timeout: 180
  i2p:
    enabled: false
    expose: false
  notifications:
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

In a cluster, `server.cluster.prune_after` defaults to `1h`. Use `0` to
disable automatic removal, or a whole number of minutes, hours, or days (for
example `5m` or `2d`). A bare number is hours. Values below `1m` and invalid
values fall back to `1h`; the primary checks for stale nodes once per minute.

The notification settings control toast position and auto-dismiss time. Set
either duration to `0` to require manual dismissal; errors always require
manual dismissal. The schema includes listener and URL detection, TLS, request limits, trusted
proxies, sessions, rate limits, security, privacy, database, logging,
scheduler, backup, compliance, updates, metrics, GeoIP, notifications,
maintenance, feature, user, organization, I2P, web UI, and CORS settings. The
admin panel exposes field-driven server settings; restart-required values take
effect after restart. Scheduler settings are loaded from persisted admin
settings when the scheduler starts.

External IP and domain blocklists are configured under
`server.security.blocklists`. The built-in FireHOL source is active when the
master setting is enabled; operator sources belong in `extra_sources` with a
unique `id`, `type` (`ip` or `domain`), HTTPS `url`, optional `format`, and
`enabled` flag. Lists are stored in `{data_dir}/security/blocklists/`. The
master keys `auto_update`, `action`, `reject_message`, and `log_blocked` apply
to every source.

`server.output.color` and `server.output.emoji` apply only when stdout is a
TTY. A non-empty `NO_COLOR` disables both and nothing overrides it. Omitted
values follow terminal detection. `TERM=dumb` blocks configured color and all
emoji; on a TTY, `--color=on` may restore ANSI color under `TERM=dumb`, but
never under `NO_COLOR` and never enables emoji. The `--color` flag accepts
`auto`, `on`, `off`, and the project's other truthy/falsey boolean values.
`NO_COLOR` does not affect Unicode table borders.

`server.users.auth.partial_session_ttl` controls how long the post-password,
pre-MFA login continuation remains valid. It defaults to `5m`; values outside
`1m` through `15m` are reset to `5m` with a validation warning.

`server.i18n.default_language` selects the fallback for server-rendered pages.
`server.i18n.available_languages` defaults to every embedded locale; operators
may narrow the list while keeping English, Spanish, French, German, Italian,
and Arabic enabled. The available list drives request negotiation and the
language selector. The embedded languages are English, Spanish, French,
German, Italian, Arabic, Japanese, and Chinese; see the
[translation guide](translating.md) for locale details.

`server.update.branch` selects `stable`, `beta`, or `devel`. The scheduled
update check only installs automatically when `auto_install` is enabled and
the server started with the required system privileges; otherwise it notifies
administrators. `defer_days` delays scheduled stable and beta updates until the
release has been public for that many days. Manual update commands bypass this
delay. The `devel` channel ignores the delay because its release is rebuilt
nightly.

Source builds use `server.builds.egress_proxy` for the upstream proxy URL and
`server.builds.egress_proxy_token` for its bearer credential. The token is
stored in `secrets.yml`; configure both values to enable build networking.

## Privacy and consent

Privacy settings are under `server.privacy` and can be edited in the protected
admin page at `/server/{admin_path}/privacy`. The page validates and saves
changes to `server.yml` and applies them to public pages immediately. A
representative configuration is:

```yaml
server:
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
      preferences:
        enabled: true
      analytics:
        enabled: true
```

Non-essential cookie categories remain off until a visitor accepts them.
Disabling a category hides its control and forces its effective consent state
off. The `data.sold` setting selects the consent and analytics wording and
whether the privacy page displays the California opt-out control. The
`consent.policy.version` value is included in consent-update audit events. The
built-in data-collection, data-usage, and data-security copy is localized
project text; it is not loaded from `server.yml`. Operator-written additions
belong in `server.branding.content.privacy`.

## Analytics tracking

`server.tracking` selects one supported analytics provider. Tracking scripts
are rendered only when analytics is configured, the analytics category is
offered, and the visitor has accepted analytics cookies. Tracking is omitted
for Tor and I2P requests. Accepting in the banner activates external scripts
without reloading; the server still records consent and supplies the tracking
configuration. Configured provider hosts are allowed by CSP when analytics is
enabled, but no provider is requested before consent. The protected
`/server/{admin_path}/tracking` page validates and saves these settings,
checks configured self-hosted URLs, and previews the generated script.

```yaml
server:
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

## Environment overrides

The server reads only the variables listed here and in its command-specific
sections. Values marked **First run** seed configuration once and are ignored
after the initial `server.yml` is created. Every-start values override saved
configuration and are never written to a file.

| Variable | When | Setting |
|---|---|---|
| `LISTEN` | Every start | `server.address` |
| `PORT` | Every start | `server.port` |
| `DOMAIN` | Every start | Primary and allowed FQDNs |
| `MODE`, `DEBUG` | Every start | Run mode and debug flag |
| `PID_FILE` | Every start | PID file path |
| `CONFIG_DIR`, `DATA_DIR`, `DATABASE_DIR`, `BACKUP_DIR`, `CACHE_DIR`, `LOG_DIR` | Every start | Application paths |
| `NO_COLOR`, `TERM`, `TZ` | Every start | Terminal output and server time zone |
| `HOSTNAME` | FQDN fallback | Used after `os.Hostname()` when resolving the server's public hostname |
| `APPLICATION_NAME`, `APPLICATION_TAGLINE` | First run | `server.branding.title`, `server.branding.tagline` |
| `DATABASE_DRIVER` | First run | Database driver when `DATABASE_URL` is unset |
| `DATABASE_URL`, `CACHE_URL` | First run | Database and cache connection strings; credentials are stored in `secrets.yml` |
| `CACHE_TYPE`, `CACHE_HOST`, `CACHE_PORT`, `CACHE_DB`, `CACHE_USER`, `CACHE_PASSWORD` | First run | Separate Valkey/Redis settings; a Unix socket host ignores the port |
| `I2P_ENABLED` | First run | `server.i2p.enabled` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_TLS` | First run | Outbound SMTP connection settings |
| `SMTP_PASSWORD` | First run | SMTP password in `secrets.yml` |
| `SMTP_FROM_NAME`, `SMTP_FROM_EMAIL` | First run | SMTP sender identity |
| `CASHP_OUTPUT_COLOR`, `CASHP_OUTPUT_EMOJI` | Command output | Server terminal output; see the binary-specific rules below |
| `CLUSTER_API_KEY` | Until cluster join | Optional global cluster administrator key for automated enrollment; never store or log the value |
| `CLUSTER_API_SERVER` | Until cluster join | Optional primary URL for automated enrollment |

The CLI reads `CASHP_SERVER_PRIMARY`, `CASHP_SERVER_TIMEOUT`, `CASHP_TOKEN`,
`CASHP_OUTPUT_FORMAT`, `CASHP_OUTPUT_COLOR`, and `CASHP_DEBUG`. The token is
read for authentication and is never copied into `cli.yml`. The agent reads
`CASHP_AGENT_SERVER_PRIMARY`, `CASHP_AGENT_TOKEN`, `CASHP_AGENT_HOSTNAME`,
`CASHP_AGENT_COLLECTION_INTERVAL`, and `CASHP_DEBUG`. Shared output variables
are described in the AI.md binary output rules; their inclusion in the
client/agent closed lists is recorded in the SERVER template issue tracker.
`CASHP_BACKUP_PASSWORD` is read only by `--maintenance restore` and
`--maintenance backup test`; `CASHP_BACKUP_PASSWORD_NEW` is read only by
`--maintenance restore`. Both are intended for non-interactive use and are
never logged. `CASHP_UPDATE_ATTEMPT` is an internal one-time update marker set
by the updater, not an operator setting.

For a cache Unix socket, set `server.cache.type: valkey` and
`server.cache.host: unix:///run/valkey/valkey.sock`; the separate username,
password, and database settings still apply. `server.cache.url` may instead
use `unix:///run/valkey/valkey.sock?db=0` or
`unix://:{password}@/run/valkey/valkey.sock?db=0`. Unix sockets do not use TLS.

`CLUSTER_API_KEY` is a non-expiring, unlimited key with Server Admin authority.
Use the token-based join flow when an operator can complete enrollment in the
admin panel. Automated join keeps retrying until the node joins; configure the
key only when automation requires it and remove it when it no longer does.

`NO_COLOR` and `TERM` control terminal color and emoji defaults. Explicit
`server.output.color` and `server.output.emoji` settings override `NO_COLOR`
only on a non-dumb TTY; they cannot enable output for a pipe or file.

## Related

- [Command-line reference](cli.md)
- [Admin panel](admin.md)
- [Integrations](integrations.md)
