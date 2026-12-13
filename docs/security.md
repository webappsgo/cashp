# Security

Security behavior is implemented in the server middleware, authentication,
admin, and `src/security` packages. The server applies request timeouts,
security headers, request-size limits, rate limits, path validation, and
trusted-proxy handling. Forwarded headers are only accepted from configured
trusted proxies; untrusted forwarded headers are removed before handlers
run. HSTS and HTTPS redirects are disabled for Tor and I2P requests.

The Content Security Policy keeps scripts same-origin and adds resolved CORS
origins to `connect-src`. The default `web.cors: "*"` allows every origin
without credentials and does not consult `DOMAIN` or trusted-proxy-learned
hosts. For a restricted policy, configure `fqdn`, `remote`, or explicit
comma-separated origins; without a keyword, the server also adds configured
FQDN, `DOMAIN`, and trusted-proxy-learned hosts. An empty `web.cors` disables
CORS.

## Credentials and sessions

- New account and administrator passwords are stored as Argon2id hashes.
- Random API tokens are shown at creation and stored as SHA-256 hashes.
- Session cookies are `HttpOnly`; admin cookies use `SameSite=Strict`.
  User sessions default to seven days and administrator sessions to 30 days.
- Frontend state-changing forms use the `csrf_token` double-submit cookie and
  matching `csrf_token` form field or `X-CSRF-Token` header. The token contains
  a random nonce and an HMAC-SHA256 signature; its signing secret is stored in
  `server.db`, rotates after 180 days and after administrator password
  changes, and retains the previous key for one hour.
- CSRF validation is frontend-only. `/api/**` and compatibility APIs do not
  issue or require CSRF tokens; API authentication and authorization still
  apply according to each route's contract. Bearer credentials are not
  browser cookies and are handled by the API middleware.
- A supplied `Origin` or `Referer` must match the application origin on
  frontend mutations. Anonymous public forms still require the matching
  double-submit token on same-origin posts. Authenticated same-origin requests
  with the `SameSite=Strict` session cookie can skip the redundant token check.
- CSRF failures are written to the separate JSON `security.log` as
  `security.csrf_failure`, with the client IP, endpoint path, and failure
  reason. The file rotates monthly when `server.logs.security.enabled` is on.
- Login attempts are rate-limited. Authentication failures use generic
  messages and do not disclose whether an account exists.
- Ten failed credential checks from one address within five minutes trigger an
  escalating temporary IP block. The first duration, maximum duration, and
  escalation behavior come from `server.security.ip_block`. Expired blocks
  are released by the minute scheduler; released and expired history follows
  the configured retention period. Configured and administrator-managed
  allowlists bypass network enforcement only and never bypass authentication.
- When password age is enabled, an expired password receives a restricted
  session that can only log out, refresh its session, or use the required
  password-change form and API route. Other authenticated requests are blocked
  until the new password passes the current policy and history checks.
- The server creates and persists installation, cookie-signing, and CSRF
  secrets. Encrypted application secrets use AES-256-GCM.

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
`server.trusted_proxies`; do not trust forwarding headers from arbitrary
clients.

The server publishes a machine-readable `/.well-known/security.txt` with
reporting channels in preference order. GitHub private vulnerability
reporting is the primary channel; when the contact form is enabled, the file
also includes a security-report URL at `/server/contact?security_id=...`.
For clearnet requests, `Preferred-Languages` follows the configured available
languages with the default language first. Tor and I2P responses omit that
field to reduce locale fingerprinting. Tor responses use onion URLs, omit the
clearnet reporting URL, and show only `server.tor.contact_email` when set;
I2P responses omit email contacts.
The security page renders the same channels in human-readable form. Operator
contact information can be configured under `server.contact`. For a
vulnerability in CasHp, use the [private vulnerability reporting page](https://github.com/webappsgo/cashp/security/advisories/new)
instead of filing a public issue.

The public security surface also includes `/.well-known/llms.txt` (also served
at `/llms.txt`), `/server/security`, `/server/security/policy`, and
`/server/security/thanks`. The server exposes public health status at
`/server/healthz`, the versioned API health route, and the `/api/healthz`
alias. See the [API reference](api.md) for canonical paths.

`/.well-known/security.txt` and `/.well-known/llms.txt` are always generated;
operator files under `{data_dir}/web/.well-known/` may replace the body of
those same entries on clearnet requests. Overlay requests generate their
privacy-specific body for each request. When an administrator generates a security-report PGP
keypair, `/.well-known/pgp-key.asc` serves its public key and the security
page and `security.txt` publish the encryption link. It returns 404 until a
keypair exists. `/.well-known/change-password` directs signed-in users to
`/users/security/password` and other visitors to `/server/auth/password/forgot`.
Password recovery accepts exactly one email address or username and sends a
reset link only for an eligible account with a verified email address. Its
202 response is identical for matching and nonmatching identifiers.
The login page also links to `/server/auth/username/forgot`; that form sends a
username reminder only to the verified email address on an eligible account
and returns the same response when no account matches.
Unknown well-known paths return 404.

The security page links to the private reporting form. Its security mode is
opened with the `security_id` supplied by `security.txt`; do not share that
URL publicly. Submitted reports are encrypted before being stored, and the
submitter receives a status link at
`/server/security/report/{tracking_id}?token=...`. Keep that link private; it
grants access to status updates for the report. An authenticated administrator
reviews and decrypts reports in
`/server/{admin_path}/security/reports`, updates their status and severity,
and can add a researcher-facing comment and disclosure date. The reporter is
notified of status changes when outgoing mail is available. If the form is
unavailable, the security page lists the configured alternate reporting
channels.

## Related

- [Configuration](configuration.md)
- [Admin panel](admin.md)
- [Integrations](integrations.md)
