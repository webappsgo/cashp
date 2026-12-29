# Security

Security behavior is implemented in the server middleware, authentication,
admin, and `src/security` packages. The server applies request timeouts,
security headers, request-size limits, rate limits, path validation, and
trusted-proxy handling. Forwarded headers are only accepted from configured
trusted proxies; untrusted forwarded headers are removed before handlers
run. HSTS and HTTPS redirects are disabled for Tor and I2P requests.

## Request and file paths

Repeated slashes in request paths are collapsed before redirects and route
lookup. The request-path middleware rejects any `..` substring and encoded
dot traversal, including repeatedly encoded dots, with a localized `400`
before authentication and routing. It then cleans the path and preserves a
trailing slash. This traversal check is separate from identifier and resource
name validation.

Configured identifiers and URL prefixes use lowercase ASCII letters, digits,
hyphens, and underscores. Each segment is limited to 64 bytes and the whole
path to 2,048 bytes; any `..` substring is rejected. The admin path has its
own stricter `[a-z0-9-]` rule and excludes underscores. Resource names preserve case and
allow dots, underscores, and hyphens, but each segment must start with an
ASCII letter or digit and is limited to 255 bytes. Resource paths are limited
to 2,048 bytes; backslashes, `.` and `..` segments, hidden-file names, and
characters outside that set are rejected. Accepted resource paths are joined
beneath their configured base directory. Filesystem directory flags use
separate validation: absolute paths are preserved, relative paths resolve
from the process working directory, and control characters and `..` segments
are rejected.

The Content Security Policy keeps scripts same-origin and adds resolved CORS
origins to `connect-src`. The default `web.cors: "*"` allows every origin
without credentials and does not consult `DOMAIN` or trusted-proxy-learned
hosts. For a restricted policy, configure `fqdn`, `remote`, or explicit
comma-separated origins; without a keyword, the server also adds configured
FQDN, `DOMAIN`, and trusted-proxy-learned hosts. An empty `web.cors` disables
CORS.

## Credentials and sessions

- New account and administrator passwords are stored as Argon2id hashes.
- Random API tokens are shown once at creation or rotation and stored as
  SHA-256 hashes. User and organization token lists expose metadata only;
  rotation replaces the existing token value while preserving its policy,
  and the previous value stops working immediately. User and Server Admin
  profile-token forms show the value in their direct no-store `200` POST
  response without a delivery record. Organization token forms use a
  short-lived, owner-bound, one-use disclosure. Revoke forms are CSRF
  protected and require no confirmation field; a revoked token stops working
  immediately.
- Session cookies are `HttpOnly`; admin cookies use `SameSite=Strict`.
  User sessions default to seven days and administrator sessions to 30 days.
- Frontend state-changing forms use the `csrf_token` double-submit cookie and
  matching `csrf_token` form field or `X-CSRF-Token` header. The token contains
  a random nonce and an HMAC-SHA256 signature; its signing secret is stored in
  `server.db`, rotates after 180 days and after administrator password
  changes, and retains the previous key for one hour.
- The browser CSRF cookie is replaced after successful local, passkey, LDAP,
  OIDC, and SAML sign-in, after logout, and after password changes. TOTP and
  recovery-key completion rotate it when they establish the full session.
- CSRF validation is frontend-only. `/api/**` and compatibility APIs do not
  issue or require CSRF tokens; API authentication and authorization still
  apply according to each route's contract. Bearer credentials are not
  browser cookies and are handled by the API middleware.
- The server applies browser-origin CSRF checks to registered routes under
  `/server`, `/orgs`, `/users`, and `/support`. `web.csrf.exempt_paths`
  applies only to those frontend routes; `web.csrf.enabled: false` is for
  API-only deployments with no browser forms. `Sec-Fetch-Site: cross-site`
  is rejected on frontend state-changing requests unless the route is exempt
  or the request uses Bearer authorization; absent Fetch Metadata is allowed
  to continue to CSRF validation for older browsers.
- A supplied `Origin` or `Referer` must match the application origin on
  frontend mutations. Anonymous public forms still require the matching
  double-submit token on same-origin posts, except the initial setup-token
  entry form at `/server/{admin_path}/setup`; that form carries only the setup
  token as its credential, before a cookie exists. Later setup forms carry
  both the setup token and a CSRF field. Authenticated same-origin requests
  with the `SameSite=Strict` session cookie can skip the redundant token check.
- CSRF failures are written to the separate JSON `security.log` as
  `security.csrf_failure`, with the client IP, endpoint path, and failure
  reason. The file rotates monthly when `log.security.enabled` is on.
- Rate limiting is always on. Anonymous requests use the resolved client IP;
  valid bearer tokens use a token-specific bucket, and authenticated browser
  sessions use one bucket per account across sessions. Reads allow 120/minute,
  writes 10/minute, health checks 120/minute, and the global burst ceiling is
  240/minute. Multipart file uploads allow 10/hour per authenticated principal
  and client IP. Strict token and restore actions allow 10 per 15 minutes per
  owner, or per IP for anonymous restore attempts.
- Login submissions allow 5 per 15 minutes per IP and identifier; password
  reset submissions allow 3/hour per IP, and registration submissions allow
  5/hour per IP. These fixed budgets apply to form/API credential submissions,
  not page views. Failed authentication also counts per IP (5 failures per
  15 minutes); failed comparisons against one existing token prefix are capped
  at 20, and failed authentication server-wide at 1,000 in the same window.
  Exhausted budgets return `429` with `Retry-After`. Authentication failures
  use generic messages and do not disclose whether an account exists. Each
  failed attempt is recorded for brute-force and credential-stuffing detection
  before the failure budget decides the response; attempts rejected with `429`
  still count toward those detector thresholds.
- Counters are kept in memory and flushed to `server.db` every 30 seconds and
  at shutdown. With Valkey or Redis, the external cache is authoritative; when
  it is unavailable, local counters take over and health reports the cache
  fallback as degraded.
- Ten failed credential checks from one address within five minutes trigger an
  escalating temporary IP block. The first duration, maximum duration, and
  escalation behavior come from `security.ip_block`. Expired blocks
  are released by the minute scheduler; released and expired history follows
  the configured retention period. Configured and administrator-managed
  allowlists bypass network enforcement only and never bypass authentication.
- When password age is enabled, an expired password receives a restricted
  session that can only log out, refresh its session, or use the required
  password-change form and API route. Other authenticated requests are blocked
  until the new password passes the current policy and history checks.
- The server creates and persists installation, cookie-signing, and CSRF
  secrets. Encrypted application secrets use AES-256-GCM.

Once a primary Server Admin exists, the shared `/server/auth/login` page shows
a separate password-type field for `server.token`; before then it is hidden.
Submit only that field, by CSRF-protected POST over HTTPS. The operator-token
field cannot be submitted together with account credentials or a TOTP code.
The form clears the field after the response and never stores the raw token in
browser storage. A valid token authenticates as the primary Server Admin and
creates a persistent server-side admin session. If that admin has TOTP
enabled, the login flow requires the second factor before issuing the full
session. The session records `auth_method=server_token`, remains separate from
the operator token, and expires according to the configured admin-session
schedule. Page loads reuse the session and never resubmit or regenerate the
operator token.

## Post-quantum transport and algorithm labels

TLS 1.3 negotiates Go's hybrid `X25519MLKEM768` key exchange when a client
offers it, while clients that offer only classical groups can still connect.
The listener and outbound Go TLS clients use the standard library's group
defaults; the project does not set `CurvePreferences` or disable ML-KEM.
This uses pure-Go `crypto/tls` and keeps `CGO_ENABLED=0` builds intact.

Symmetric keys, password hashes, token hashes, and HMAC outputs remain 256-bit
or longer. Encrypted values carry a version such as `enc:v1:`; signed
instructions carry an algorithm and key ID. Existing algorithm labels keep
their meaning, and a future post-quantum signature must use a new hybrid
algorithm label when the libraries support it.

## Debug endpoints

The `/debug/*` diagnostics tree is mounted only when the server starts with
`--debug` or `DEBUG=true`; otherwise these paths return `404`. Every debug
request, including pprof and expvar, also requires
`Authorization: Bearer <server.token>`. Enabling diagnostics does not bypass
authentication. The endpoints exist only under `/debug/`; there are no
versioned or `/api/debug/` aliases. Avoid exposing them through a public
reverse proxy.

The diagnostics include `/debug/routes`, `/debug/config` (sanitized),
`/debug/cache`, `/debug/db`, `/debug/scheduler`, runtime statistics, and the
pprof profiles under `/debug/pprof`. The command-line and expvar views omit
process arguments; no endpoint provides a heap dump or core file.

Health responses report malformed operator tokens and unreadable `secrets.yml`
through the `degraded_reasons` field. JSON returns reason codes, plain text
returns a comma-separated value, and the HTML health page shows a human-readable
label. If `secrets.yml` cannot be parsed and the process has no last-good copy,
startup preserves the file and does not generate or write replacement
credentials; the affected secrets remain unavailable until the file is fixed.

## Operating the service

Restrict configuration, data, database, backup, and log directories to the
service account. Do not place credentials in source control, public issue
reports, or documentation. Use TLS for clearnet deployments that carry
credentials. When operating behind a reverse proxy, configure its addresses in
`proxy`; do not trust forwarding headers from arbitrary
clients.

The server always serves the public, machine-readable
`/.well-known/security.txt` file. Its required `Contact` lines are ordered by
preference: GitHub private vulnerability reporting, the instance report form
at `/server/contact?security_id=...` when enabled, then the optional security
email address. `Expires` and `Policy` are also required. The rotating
48-hour `security_id` selects the security-report form; it is not a login or
report-status credential. An invalid or expired value falls back to the
ordinary contact form.

For clearnet requests, `Preferred-Languages` lists configured available
languages with the default first; it is omitted when only one language is
available. Tor and I2P responses omit that field to reduce locale
fingerprinting. Tor responses use onion URLs, omit clearnet URLs and show
only `tor.contact_email` when set. I2P responses omit email contacts. The
security page renders the same channels, expiry, policy, and available PGP
encryption key in human-readable form. Contact pages and their JSON form
descriptor follow the same rule: Tor may show `tor.contact_email`, and I2P
shows no operator email. A contact submission may echo the visitor's own email
only in that submission's review page or JSON response. Operator contact
information can be configured under `contact`. For a vulnerability in CasHp, use the [private
vulnerability reporting page](https://github.com/webappsgo/cashp/security/advisories/new)
instead of filing a public issue.

The public security surface also includes `/.well-known/llms.txt` (also served
at `/llms.txt`), `/server/security`, `/server/security/policy`, and
`/server/security/thanks`. Public health endpoints are:

| Endpoint | Behavior |
|----------|----------|
| `/server/healthz` | Canonical public route; serves HTML to browsers and negotiated JSON or text to clients. |
| `/healthz` | Optional direct alias of `/server/healthz`, enabled only by `healthz.root.enabled` (default `false`); it does not redirect. |
| `/api/{api_version}/server/healthz` | Versioned API route; JSON by default, or text with `.txt` / `Accept: text/plain`. |
| `/api/healthz` | Unversioned direct alias for machine health probes. |

Health is public and contains only public-safe status information. Check values
are `ok`, `degraded`, or `error`; they never include paths, URLs, sizes,
record counts, versions, or raw error text. Status and aggregate request counts
are separate from detailed metrics, which use internal, authenticated metrics
endpoints. The Tor and I2P status fields remain visible, while each overlay
address is included only when its corresponding `tor.expose` or `i2p.expose`
setting is enabled. Health can include the reason codes `server_token_invalid`,
`secrets_unreadable`, `config_conflict`, and `config_migration_failed` in
`degraded_reasons`; it does not expose the credential, file, or internal cause.
See the [API reference](api.md) for response schemas and canonical paths.

The supported well-known entries are `/.well-known/security.txt` and
`/.well-known/llms.txt` (always served), `/.well-known/pgp-key.asc` (while a
security-report keypair exists), `/.well-known/change-password` (while auth
routes are available), and `/.well-known/acme-challenge/{token}` (while
Let's Encrypt HTTP-01 is active). `/.well-known/` is not a static-file
directory: only implemented protocol entries are served, and unknown paths
return `404`. These entries are public and require no authentication;
`GET` and `HEAD` are supported. Operator files under
`{data_dir}/web/.well-known/` may replace only the generated bodies for
`security.txt` and `llms.txt` on clearnet requests. Overlay requests always
receive their generated privacy-specific bodies. When an administrator
generates a security-report PGP keypair, `/.well-known/pgp-key.asc` serves its
public key and the security page and `security.txt` publish the encryption
link; it returns `404` until a keypair exists. `/.well-known/change-password`
directs a signed-in Regular User to `/users/security/password`, a signed-in
Server Admin to their own `/server/{admin_path}/{admin_username}/profile`, and
anonymous visitors to `/server/auth/password/forgot`. Redirect responses use
`Cache-Control: no-store`.
Password recovery accepts exactly one email address or username and sends a
reset link only for an eligible account with a verified email address. Its
202 response is identical for matching and nonmatching identifiers.
The login page also links to `/server/auth/username/forgot`; that form sends a
username reminder only to the verified email address on an eligible account
and returns the same response when no account matches.
Unknown well-known paths return 404.

The security page links to the report form and policy. The form is also linked
from `security.txt`; the `security_id` selects security-report mode and is
rotated every 48 hours. Submitted reports are encrypted before being stored.
The submitter receives a separate status link at
`/server/security/report/{tracking_id}?token=...`. Keep that link private: its
token grants access to status updates, works once per day, and expires 30 days
after the report is closed. An authenticated administrator reviews and
decrypts reports in
`/server/{admin_path}/security/reports`, updates their status and severity,
and can add a researcher-facing comment and disclosure date. The reporter is
notified of status changes when outgoing mail is available. If the form is
unavailable, the security page lists the configured alternate reporting
channels.

## Log formats and Fail2ban

`security.log` defaults to the `fail2ban` format. The administrator can select
the format and inspect a deterministic sample from the Logs page. The sample
uses the documentation address `192.0.2.1`; it is never written to a log and
does not contact a configured remote syslog sink.

When `log.security.type` is `fail2ban`, the admin API can generate a filter and
jail containing the configured `{log_dir}` and `security.log` path. Use
`GET /api/{api_version}/server/{admin_path}/logs/security/fail2ban`; the JSON
response contains both files, while `?part=filter` and `?part=jail` return one
file as a download. The generated files match these rules:

```ini
[Definition]
failregex = ^\S+ \[security\] Failed login attempt from <HOST> for user .*$
            ^\S+ \[security\] Rate limit exceeded from <HOST>$
```

```ini
[cashp]
enabled  = true
filter   = cashp
logpath  = /var/log/webappsgo/cashp/security.log
maxretry = 5
```

Copy the generated filter to `/etc/fail2ban/filter.d/cashp.conf` and the jail
to `/etc/fail2ban/jail.d/cashp.local`, adjusting the log path if the server
uses another directory. Review the rules and enable the jail through the
operator's Fail2ban procedure. cashp only generates text: it does not install
or edit Fail2ban files, reload Fail2ban, or change the firewall. The generator
returns `409 CONFLICT` while the security log uses a different format.

The admin API also supports filtered JSON, text, and CEF exports. CEF is
available only for the security log while `log.security.type` is `cef`. Exports
accept UTC RFC 3339 `since` and `until` bounds, a case-sensitive substring
`q` filter over raw lines, and a maximum `limit` of 100,000 entries. Text and
CEF retain each stored line; JSON is newline-delimited and wraps raw JSON
entries under `entry`, or other stored lines under `line`, alongside the
parsed UTC timestamp. Downloads use timestamped filenames, stream with
`Cache-Control: no-store`, stop at 100 MiB, and append a `log.exported` audit
event containing the filters and exported entry count. The admin page
`/server/{admin_path}/logs/security/fail2ban` displays the generated files and
links to their downloads; it never installs or enables them.

## Related

- [Configuration](configuration.md)
- [Admin panel](admin.md)
- [Integrations](integrations.md)
