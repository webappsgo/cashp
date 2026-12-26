# Integrations

This page describes services initialized by the server composition in
`src/app` and integrations that can be configured at runtime.

## Database

SQLite is the default. The server opens `server.db` and `users.db` in separate
SQLite mode; remote SQL drivers use one shared database connection. Supported
driver identifiers are defined by `src/database` and include SQLite,
PostgreSQL (`pgx`), MySQL/MariaDB, SQL Server, and libSQL. A database URL's
scheme selects the remote driver, so `db.driver` is optional when
`db.url` is set. `DATABASE_URL` and `DATABASE_DRIVER` seed a new
configuration on first run only; subsequent changes come from the saved
configuration, admin panel, CLI, or cluster join. The URL takes precedence over
separate connection fields. The server creates the schema during startup and
exposes both database connections to its health checks.

libSQL is supported for a single server instance and cannot back a cluster.
Keep its URL credential-free and set `db.token` in `secrets.yml`;
when a legacy URL contains `authToken`, `auth_token`, or `jwt`, startup moves
the value to that secret and removes it from the saved URL. The driver rejects
credential and TLS query parameters. `libsql://` always uses TLS; an `http://`
sqld URL is accepted only for loopback or private-network hosts. A private CA
must be installed in the system trust store because the driver does not support
per-connection CA configuration.

Every remote primary also keeps a local SQLite mirror at
`db.cache.path` (default `{data_dir}/db/cache.db`). The mirror is
secured as a private file and directory, refreshed on
`db.cache.sync_interval` (default `30s`), and tables older than
`db.cache.max_age` (default `1h`) are read from the remote while
it is reachable. If the remote connection fails, the server switches to a
completed mirror and journals local writes. On recovery it replays journal
entries with conflict checks, then performs a full table sync before writes
return to the remote. A first start with the remote unavailable serves a
maintenance response and retries until the remote can initialize the schema
and mirror. Mirrored `app_secrets` values are encrypted with
`security.encryption_key`; secret rotation is refused while degraded.
The mirror is not a backup. After journal replay, recovery performs a full
sync from the remote; the mirror is never deleted while its journal is
non-empty.

For multiple server nodes, configure a shared remote PostgreSQL,
MySQL/MariaDB, or MSSQL primary and a shared Valkey/Redis instance. Both are
required for cluster and HA deployments. A cache by itself does not enable
cluster mode, and remote libSQL/Turso is limited to one server instance.

## Tor and I2P overlays

Tor is enabled by default and starts its hidden service when the Tor binary is
available. Set `tor.enabled: false` to disable it. The Docker image includes
Tor; native installations start the server-managed Tor process when the binary
is detected.
`tor.use_network` controls whether application-originated requests may use Tor
for destinations configured by the application. It does not route all server
traffic through Tor.

I2P is enabled by default in application containers and disabled by default on
bare metal, virtual machines, and system containers. The server prefers its
managed i2pd process and can connect to an external SAM bridge with
`i2p.sam_address`. Its I2P identity persists across restarts. If an overlay
provider is unavailable, the server skips that provider without disabling the
other services.

Overlay services use HTTP and do not enable HTTPS, HSTS, or HTTPS redirects.
Set `tor.expose` or `i2p.expose` to publish the corresponding address on public
surfaces, including discovery, health, and the help/footer links. The address
stays hidden on those surfaces by default even when the local overlay is
enabled. The local `cashp --status` command can still show the I2P address to
the operator from its data file.

## TLS and certificates

The server can open HTTP and HTTPS listeners. It loads a configured
certificate/key pair and initializes the TLS manager for configured
Let's Encrypt certificate lifecycle operations. HTTP-01 challenges are
handled by the HTTP listener. See `ssl` in
[Configuration](configuration.md) before enabling TLS.

## Public discovery and protocol endpoints

- `/api/autodiscover` provides client bootstrap data before a client selects an
  API version. Its response includes the project name and version, current API
  version, public origins, exposed Tor and I2P addresses, and client and agent
  update versions. Overlay addresses are listed separately from public
  origins. It is unversioned by design and has no versioned form.
- `/api/{api_version}/server/swagger` and `/api/swagger` serve generated
  OpenAPI JSON. `/server/docs/swagger` is the browser explorer.
- `/api/{api_version}/server/reports/{name}` accepts anonymous, rate-limited
  browser reports for CSP, NEL, deprecation, intervention, crash, default, and
  frontend errors. Supported media types receive an empty `204` response;
  reports are sanitized into operational logs and are not stored in the
  application database.
- `/api/{api_version}/server/graphql` and `/api/graphql` expose the GraphQL
  query endpoint; `/server/docs/graphql` is the browser explorer.
- `/api/{api_version}/server/healthz` and `/api/healthz` expose health data.
  The only unversioned API aliases are `/api/swagger`, `/api/graphql`,
  `/api/healthz`, `/api/metrics[/{service}]`, and `/api/mcp`; `/mcp` is the
  root alias for MCP. Readiness, liveness, and build metadata are available on
  their versioned API routes without unversioned aliases.
- `/server/help/mcp` explains how to connect an assistant to the Streamable
  HTTP MCP endpoint. `/api/{api_version}/server/mcp` is the canonical endpoint;
  `/api/mcp` and `/mcp` are aliases. Requests require a Bearer API token, and
  available tools follow that token's permissions. The matching JSON help
  response is `/api/{api_version}/server/help/mcp`.
- `/.well-known/security.txt` provides vulnerability reporting details and
  `/.well-known/llms.txt` describes the public site for language-model
  clients; the latter is also available at `/llms.txt`. Operators can replace
  either generated body for clearnet requests with a file under
  `{data_dir}/web/.well-known/`; overlay requests retain their per-request
  privacy-specific content.
- `/.well-known/pgp-key.asc` serves the security-report public key after an
  administrator generates a keypair; it returns 404 until then. The
  `Encryption` field in `security.txt` is present only while that key exists.
- `/.well-known/change-password` redirects a signed-in Regular User to
  `/users/security/password`, a signed-in Server Admin to their own
  `/server/{admin_path}/{admin_username}/profile`, and anonymous visitors to
  `/server/auth/password/forgot`. Redirect responses use `Cache-Control:
  no-store`.
- Other unimplemented well-known paths return 404. This namespace is reserved
  for protocol endpoints and is not a static-file directory.
- Health and readiness endpoints are listed in the [API reference](api.md).

## Agent binary updates

When `cashp-agent` is enabled, the operator provisions release files under
`{data_dir}/agent/`: one platform binary per supported OS and architecture,
`version.txt`, and a `sha256.txt` manifest in `sha256sum` format. Discovery
publishes only binaries whose manifest checksums match their current contents.
An enrolled agent downloads its platform binary from the versioned,
owner-scoped route ending in `/agents/agent/binaries/{filename}` with its
agent bearer token. Admin, user, and organization agents use their respective
agent API bases documented in the [API reference](api.md). The agent checks
the checksum before replacing its installed binary. `update.auto` in
`agent.yml` defaults to `false`; `check_interval` defaults to `6h`. An update
is staged under the project-scoped run directory, replaces the installed
binary atomically only after the offline report queue is flushed within
`server.timeout`, and exits with `75` so the service manager restarts it. The
queue and pinned server signing keys live in `{data_dir}/db/agent.db`.
When the server minimum version is newer than the running agent, collection
pauses while health heartbeats continue.

The generated OpenAPI document is the complete route inventory for the
running configuration. The documentation host is separate from a CasHp
instance; use a configured instance URL when following these runtime paths.

## Notifications and scheduling

The notification service loads channel configuration from `server.yml` and
detects an available SMTP relay at startup when no host is configured. The
`notify.webui` settings control toast position and the success,
info, and warning auto-dismiss durations; `0` disables auto-dismiss. Errors
always require manual dismissal. The
built-in scheduler persists job state in the server database. Registered jobs
include TLS renewal, GeoIP updates, update checks, session and token cleanup,
log rotation, database health checks, public IP refresh, privacy request
processing, and the notification, billing, and support services' scheduled
work. Public IP refresh runs at startup and every 12 hours. It tries
`ifcfg.us`, `ifconfig.co`, `ifconfig.me`, `api.ipify.org`, `icanhazip.com`,
and `checkip.amazonaws.com` in that order over IPv4 and IPv6 independently.
Only HTTP 200 responses containing one bare public address are accepted; a
non-200 response falls through to the next service. A local global-unicast
IPv6 address is used only when external IPv6 lookup has no answer. Task
schedules and timezone can be managed in the admin panel.

## Authentication, billing, and support

The server initializes account and administrator authentication with the
configured user, organization, and custom-domain feature settings. Billing
and customer-support services are composed with the shared identity service;
their APIs and server-rendered routes are listed in the [API reference](api.md)
and generated OpenAPI document.

Payment providers deliver asynchronous events to
`POST /webhooks/billing/{provider}`. The provider must be enabled and have its
webhook secret configured; the provider adapter verifies the signature before
the event can change billing state. Deliveries are limited to 1 MiB and
deduplicated by provider and event ID. Configure the callback URL in the
provider dashboard using the server's public origin and the exact provider
name configured in cashp.

External identity families are disabled by default. Configure a family and
one or more providers under `auth.oidc`, `auth.ldap`, or `auth.saml`; provider
credentials belong in `secrets.yml`. The administrator can manage providers,
test connections, and inspect generated SAML metadata from the
[identity provider pages](admin.md). Every provider has a stable configured
name used in its callback paths. Names contain 1–64 lowercase ASCII letters,
digits, hyphens, or underscores.

The shared sign-in page shows a plain link for every enabled OIDC provider and
chooser links for enabled LDAP and SAML families. It reevaluates provider
availability for each request, so disabled providers and empty families have no
sign-in link. Password recovery is linked from the generic failed-login
message rather than shown as a standing link on the sign-in page.

- OIDC browser sign-in starts at `/server/auth/oidc/{name}` and returns to
  `/server/auth/oidc/{name}/callback`. The API begins at
  `/api/{api_version}/server/auth/oidc/{name}` and exchanges the provider
  response with `POST` to its `/callback` path.
- LDAP sign-in is performed by CasHp against the configured directory. The
  browser form is `/server/auth/ldap/{name}`; the API accepts credentials at
  `/api/{api_version}/server/auth/ldap/{name}`.
- SAML service-provider sign-in uses `/server/auth/saml/{name}`. The service
  provider metadata is published at
  `/server/auth/saml/{name}/metadata`, assertions return to `/acs`, and
  single logout uses `/slo` and `/slo/callback` when enabled. The API begins
  at `/api/{api_version}/server/auth/saml/{name}`, reads metadata at
  `/metadata`, exchanges assertions at `/exchange`, and starts logout at
  `/slo`.

When a provider auto-registers an identity, the first local account is
confirmed through `/server/auth/external/username`; auto-registration and
username conflict behavior are configured per provider. The detailed provider
settings and certificate requirements are in the
[configuration reference](configuration.md#external-identity-providers).
These providers authenticate regular users and, when the configured group
mapping grants it, Server Admins. CasHp does not act as an OIDC provider or
general authorization server.

## Outbound notification webhooks

Notifications can deliver to Telegram, Discord, Slack, Mattermost, Pushover,
Gotify, and generic HTTPS endpoints. Configure a URL for a contact role under
`contact.{role}.webhooks_{transport}`; each URL has a corresponding
`_secret` used to sign deliveries. Webhook URLs and signing secrets are
credentials and must be kept in `secrets.yml`.

Every delivery includes `X-Webhook-Signature` (`sha256=` followed by the
hexadecimal HMAC-SHA256 of the exact request body), `X-Webhook-Timestamp`,
`X-Webhook-ID`, and `X-Webhook-Event`. Receivers should compare signatures in
constant time, reject timestamps outside a five-minute window, and deduplicate
retries using `X-Webhook-ID`. Generic endpoints receive a JSON summary; it
does not include the full content of security reports. Transient failures are
retried with bounded exponential delays, while permanent responses such as
other `4xx` and `3xx` statuses are recorded without retry. See
[security](security.md) for the notification and disclosure context and
[configuration](configuration.md) for contact and secret settings.

## Other protocol integrations

This build does not publish Android App Links (`assetlinks.json`), Apple
Universal Links (`apple-app-site-association`), WebFinger, OpenID Provider
metadata, or MTA-STS policy files. It does not implement general activity
federation. Unknown `/.well-known/*` paths return `404`; the supported entries
are listed above. Provider-specific SAML service-provider metadata is
available only for enabled SAML providers.

## Metrics, GeoIP, and updates

Metrics handlers are mounted when `metrics.enabled` is true. Their
paths, authentication, and metric families follow `metrics` settings. The
Prometheus service exports `cashp_db_busy_total` and
`cashp_db_write_wait_seconds` for SQLite write contention; the wait histogram
uses seconds and has no labels. The busy counter increments only when a
SQLite busy or locked failure is retried. Writes waiting longer than one
second also emit a `db.busy` warning with the wait duration and caller, never
SQL text or parameters.
GeoIP is always active and opens any available databases from
`{data_dir}/security/geoip`. The built-in scheduler downloads and validates
the ASN, country, and IPv4/IPv6 city databases from the ip-location-db GitHub
release assets. A missing or stale database degrades GeoIP only; stale data
continues to be used while the scheduler retries. Country rules default to
allow all, deny none, and can be configured with `geoip`.

The update service checks the configured channel and can install updates when
automatic installation is enabled.

## IP and domain blocklists

When `security.blocklists.enabled` is true, the built-in FireHOL
`firehol_level1` source and enabled operator sources are loaded from
`{data_dir}/security/blocklists/`. Sources use HTTPS and one IP, CIDR, or
hostname per line; gzip downloads are decompressed automatically. Invalid
entries are skipped, while an empty or invalid download leaves the last good
copy active. Files are replaced atomically after validation. Refresh runs
daily through the built-in `blocklist_update` task, and missing first-run data
is fetched asynchronously. `auto_update: false` disables scheduled refreshes
but still permits startup initialization and manual refreshes.

The `action` setting chooses a forbidden response or a silent connection drop.
Allowlisted clients bypass blocklists, rate limits, and GeoIP restrictions,
but still authenticate normally. Each source has a `blocklist_{id}` health
check; missing or older than 72 hours data degrades that check while allowing
requests through when data is unavailable. Configure operator-owned sources
under `security.blocklists.extra_sources` and manage them through the
administrator network blocklists page and API.

## Vulnerability databases

The server keeps the NVD CVE dataset in `{data_dir}/security/cve/nvd.json`.
It downloads the full feed on first use, then requests changes in windows no
longer than 120 days. `data.cve.api_key` is optional and is stored as a server
secret. The local `cve_update` task refreshes the NVD data daily; in a cluster,
each node maintains its own copy and shares NVD request pacing through the
database. Missing datasets are fetched asynchronously at startup.

Trivy database downloads are optional. Set `data.trivy.enabled: true` to pull
the configured OCI image layer into `{data_dir}/security/trivy/`; the updater
skips a pull while the stored `metadata.json` says `NextUpdate` is in the
future. Both datasets are validated and replaced atomically. Their `cve_nvd`
and `trivy_db` health checks turn `degraded` after 72 hours without a
successful update; missing or invalid data reports `error` without preventing
startup. In a cluster, dataset refreshes run on every node with a stable
node-specific schedule offset.

## Machine services and external providers

The product requirements include web servers and PHP, application runtimes,
container and VM backends, mail and DNS services, security scanners, and
registrar integrations. The main HTTP composition exposes tenant-scoped
hosting APIs for domain claims, sites, DNS zones and records, transfer
accounts, hosted mail and mailboxes, application deployments, and usage. The
matching server-rendered pages are available below `/users/` and
`/orgs/{slug}/` for signed-in tenants. Hosting domain claims use the separate
`/users/hosting/domains` and `/orgs/{slug}/hosting/domains` paths, apart from
account custom-domain management, while sharing its owner-scoped TXT proof.
Web, mail, and DNS uses keep independent activation and settings. These APIs
and pages manage tenant resources through the configured service backends;
package mappings alone do not mean that every machine service is configured
or available. The generated
OpenAPI document shows the routes mounted by a running build; see the [API
reference](api.md#tenant-hosting-routes) for the route families.

## Related

- [Configuration](configuration.md)
- [Admin panel](admin.md)
- [Security](security.md)
- [API reference](api.md)
