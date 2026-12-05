# Configuration

The server loads one merged configuration from `server.yml`, optional
`server.d/` drop-ins, and `secrets.yml`. The schema and defaults are defined by
the server; settings are grouped under `server`, `web`, and optional `data`
keys. A missing `server.yml` is created on first run. A legacy `server.yaml`
is renamed to `server.yml` at startup.

## Configuration files and precedence

| File | Purpose |
|---|---|
| `{config_dir}/server.yml` | Base configuration; any setting may be stored here. |
| `{config_dir}/server.d/*.yml` or `*.yaml` | Optional drop-ins; files are applied in byte-wise filename order. Hidden files, backups, other extensions, and subdirectories are ignored. |
| `{config_dir}/server.d/cluster.yml` | Generated shared-settings snapshot in Cluster Mode; it is applied after all other drop-ins. Do not edit it. |
| `{config_dir}/secrets.yml` | Credentials only. |

The precedence from lowest to highest is built-in defaults, `server.yml`,
`server.d/` drop-ins, generated `server.d/cluster.yml` in Cluster Mode,
`secrets.yml`, every-start environment variables, and command-line flags.
Maps merge recursively; a higher layer replaces a scalar or list as a whole.
Missing or `null` values fall through to the next lower layer. Empty values
also fall through unless that setting explicitly defines empty as meaningful.
An invalid value is ignored with a warning and the lower-layer value applies.

Changes made through setup, the admin panel, the CLI, or the API are written
to the file that currently supplies the setting. A setting using only its
built-in default is written to `server.yml`; credentials go to `secrets.yml`.
In Cluster Mode, shared settings are written to the database and replicated
through `server.d/cluster.yml`. Values supplied by an environment variable or
flag are read-only from the admin panel. The server refuses a change if its
source file is read-only; it does not save the value in another file.

Earlier versions used `{config_dir}/yaml.d/`. If `server.d/` is absent and
`yaml.d/` exists, startup renames the directory to `server.d/`; its files are
then ordinary drop-ins. If both directories exist, `server.d/` is used and
`yaml.d/` is ignored with a warning. A read-only config directory keeps the
legacy directory in place and reads it as `server.d/`.

Shared page content belongs in drop-ins under `{config_dir}/server.d/`, not
in a separate `yaml.d/` directory. Public Help Markdown and the MCP guide's
project section are stored at `server.pages.help.content` and
`server.pages.help.mcp` in `pages.yml`. Operator-authored About, Privacy,
Terms, header, and footer content belongs under `server.branding.content` in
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

## Configuration reference

Most settings hot-reload after saving. The settings that require a server
restart are `server.address`, `server.port`, the TLS listener fields
`server.ssl.enabled`, `server.ssl.cert`, `server.ssl.key`, and
`server.ssl.min_version`, `server.daemonize`, `server.pidfile`, and every
`server.database.*` field. The `server.ssl.letsencrypt.*` settings do not
require a restart. Changes to `server.tor.*` restart only the Tor child
process; the server continues serving requests.

The external identity provider settings below are optional. Providers are
identified by a unique name and are disabled unless their family is enabled
and their individual configuration validates. Provider credentials are
stored in `secrets.yml`; other provider settings use the normal config merge.
Changes hot-reload.

### Health and metrics aliases

| Setting | Type | Default | Restart | Meaning |
|---|---|---:|---|---|
| `server.healthz.root.enabled` | boolean | `false` | No | Mount the same public health handler at `/healthz`. The canonical `/server/healthz` route always exists. |
| `server.metrics.enabled` | boolean | `true` | No | Enable the protected metrics endpoints. |
| `server.metrics.root.enabled` | boolean | `true` | No | Mount the metrics handler at the root `/metrics` alias. |

### External identity providers

All paths below use `{name}` for a provider's configured name. The `providers`
lists default to empty. A provider's `enabled` flag defaults to `true` once a
provider entry exists, but its family-level `enabled` flag defaults to
`false`. Every listed setting hot-reloads and does not require a server
restart.

#### OpenID Connect

| Setting | Type | Default | Meaning |
|---|---|---|---|
| `server.auth.oidc.enabled` | boolean | `false` | Enable OIDC sign-in. |
| `server.auth.oidc.providers` | list | `[]` | Configured OIDC relying parties. Entries merge by `name`. |
| `server.auth.oidc.providers.{name}.name` | string | empty | Unique provider key (lowercase letter followed by up to 62 lowercase letters, digits, `_` or `-`). |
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
| `...username_resolution.mode` | string | `prompt_on_first_login` | Ask for a username when creating the first local account. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Allow a user-selected username during first sign-in. |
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
| `server.auth.ldap.enabled` | boolean | `false` | Enable LDAP sign-in. |
| `server.auth.ldap.providers` | list | `[]` | Configured LDAP directories. Entries merge by `name`. |
| `server.auth.ldap.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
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
| `...username_resolution.mode` | string | `prompt_on_first_login` | Ask for a username when creating the first local account. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Allow a user-selected username during first sign-in. |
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
| `server.auth.saml.enabled` | boolean | `false` | Enable SAML service-provider sign-in. |
| `server.auth.saml.providers` | list | `[]` | Configured SAML identity providers. Entries merge by `name`. |
| `server.auth.saml.providers.{name}.name` | string | empty | Unique provider key, using the same name format as OIDC. |
| `...display_name` | string | empty | Label shown to users. |
| `...enabled` | boolean | `true` | Enable this provider after its required values validate. |
| `...idp_metadata_url` | URL | empty | HTTPS identity-provider metadata URL; configure this or inline metadata, not both. |
| `...idp_metadata_xml` | XML string | empty | Inline identity-provider metadata; configure this or a metadata URL, not both. |
| `...sp_entity_id` | URL | empty | Optional HTTPS service-provider entity ID. |
| `...acs_url` | URL | empty | Optional HTTPS assertion consumer service URL. |
| `...sign_requests` | boolean | `true` | Sign service-provider requests. |
| `...clock_skew` | duration | `2m` | Allowed clock difference when validating assertions. |
| `...auto_register` | boolean | `false` | Create a local account for a first-time identity. |
| `...attribute_mapping.username` | string | `urn:oid:0.9.2342.19200300.100.1.1` | SAML attribute used for the local username. |
| `...attribute_mapping.email` | string | `urn:oid:0.9.2342.19200300.100.1.3` | SAML attribute used for email. |
| `...attribute_mapping.name` | string | `urn:oid:2.16.840.1.113730.3.1.241` | SAML attribute used for display name. |
| `...attribute_mapping.groups` | string | `groups` | SAML attribute used for group membership. |
| `...username_resolution.mode` | string | `prompt_on_first_login` | Ask for a username when creating the first local account. |
| `...username_resolution.allow_custom_on_first_login` | boolean | `true` | Allow a user-selected username during first sign-in. |
| `...admin_groups` | list of strings | `[]` | External groups allowed to map to administrator access. |
| `...role_mapping.admin` | list of strings | `[]` | External groups mapped to the admin role. |
| `...role_mapping.moderator` | list of strings | `[]` | External groups mapped to the moderator role. |
| `...role_mapping.user` | list of strings | `[]` | External groups mapped to the user role. |
| `...nameid_format` | string | `urn:oasis:names:tc:SAML:2.0:nameid-format:persistent` | Requested SAML NameID format. |
| `...auto_generate_cert` | boolean | `true` | Generate a service-provider certificate when needed. |
| `...sp_cert_path` | path | empty | Service-provider certificate path when using a supplied certificate. |
| `...sp_key_path` | path | empty | Service-provider private-key path when using a supplied certificate. |
| `...sp_private_key_pem` | secret string | empty | Service-provider private key material; encrypted and stored in `secrets.yml`. |
| `...cert_expiry_days` | integer | `3650` | Lifetime for a generated service-provider certificate. |
| `...slo_enabled` | boolean | `true` | Enable single logout when supported. |
| `...idp_slo_url` | URL | empty | Identity-provider single logout URL. |
| `...allow_idp_initiated` | boolean | `false` | Accept identity-provider initiated sign-in. |

## Related

- [Command-line reference](cli.md)
- [Admin panel](admin.md)
- [Integrations](integrations.md)
