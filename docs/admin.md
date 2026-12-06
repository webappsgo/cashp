# Admin Panel

The server-rendered administration panel lives at
`/server/{admin_path}`. `server.admin_path` selects the path segment; the
default is `administration`. Panel pages use server-side Go templates and remain
usable without JavaScript.

## First run and sign-in

On first start, the server bootstraps the primary administrator if none exists.
The one-time setup token is shown in the startup output and can be redeemed at
`/server/{admin_path}/setup`. After setup, sign in at the shared
`/server/auth/login` page. Unauthenticated requests to the panel redirect to
that form. Admins with TOTP continue through the shared `/server/auth/2fa`
form using a short-lived, single-use partial session before an admin session
is created. Setup tokens are single-use. Protected panel pages
require an administrator session, and state-changing forms require CSRF
validation. Debug mode does not bypass authentication.

## Panel pages

The panel provides a dashboard, setup and sign-in flows, server settings,
administrator account management, logs and audit history, server information,
help, administrator profile and preferences, and agent management. The agent
pages list connected hosts and
their health, show system and recent metric details, and provide forms to add,
edit, remove, or rotate an agent credential. A newly generated agent command is
shown once and should be treated as a secret. Set `server.fqdn` (or the
runtime `DOMAIN` value) so the panel can build a safe `--server` URL for that
command. Settings sections include
branding, TLS, email, notifications, scheduler, backups, updates, maintenance,
security, network services, moderation, invites, cluster nodes, and public page
content. The Pages settings edit the public Help Markdown and project-specific
MCP guide section in `server.d/pages.yml`, and the Terms editor writes
`server.branding.content.terms` to `server.d/branding.yml`. The Terms page
can be reset to its built-in United States text. The
running server's route list and settings schema are authoritative for the
configured build.

The Web settings page at `/server/{admin_path}/web` configures CORS origins
with the canonical `web.cors` setting and controls the optional root
`/healthz` alias. Origins are comma-separated; `*` is the default, and an
empty value disables CORS headers.

Feature-dependent panel sections also cover billing, user and organization
moderation, user invitations, identity providers, metrics and compliance,
blocklists, allowlists, locked accounts, GeoIP, and Tor and I2P controls. A
section appears only when its feature is enabled.

The compliance dashboard at `/server/{admin_path}/compliance` lists active and
retained export and deletion requests using their opaque subject references.
It does not expose export contents, capability hashes, or filesystem paths.

Server Admins can create a regular user through
`POST /api/{api_version}/server/administration/users`. The user chooses their
initial password through `/server/auth/activate/{token}`. The API sends the
one-use link when SMTP is active and returns the link only when delivery is
unavailable; the token expires after 24 hours. See the
[API reference](api.md#account-and-organization-routes) and
[origin configuration](configuration.md#main-settings) for details.

The logs and audit pages use GET filters for category and search text. Filtered
views can be bookmarked, exported, and paged while retaining their query. The
results use a horizontally scrollable table; empty searches identify the query
and link back to the unfiltered log view.

Privacy and consent settings have a dedicated page at
`/server/{admin_path}/privacy`. It edits the consent notice, policy link and
version, button labels and position, cookie-category descriptions and offered
state, data-sale disclosure, sharing conditions, retention text and choices,
and third-party service disclosures. Saves are validated server-side, written
to `server.yml`, applied to the running public pages immediately, and recorded
in the audit log. A banner preview uses the current saved settings.

Analytics providers are configured separately at
`/server/{admin_path}/tracking`. The page validates the provider ID and URL,
shows the URL field only when that provider supports a self-hosted endpoint,
tests self-hosted URL reachability, and displays a preview of the generated
script. Changes apply to public pages immediately. Provider scripts run only
after analytics consent and are suppressed for Tor and I2P requests.

The Security section also contains the coordinated-disclosure report queue at
`/server/{admin_path}/security/reports`. Administrators can filter and review
encrypted reports, update status and severity, and record researcher-facing
comments and disclosure dates. Viewing a report decrypts its contents and is
recorded in the audit history. The reporter receives status notifications when
outgoing mail is available.

The panel's administrator list does not expose other administrators'
credentials or private profile details. The primary administrator cannot be
removed through the panel. Token plaintext is shown only when a token is
created; the stored token is hashed.

An administrator can enroll an authenticator from their profile. The pending
setup shows a QR code and the manual setup key; entering a valid six-digit code
finishes enrollment. Recovery codes are shown only when issued, stored as
hashes, and each code can be used once. The profile also lets the administrator
replace recovery codes or turn off TOTP after confirming the current password.

## Settings API

Server Admin bearer tokens can read and update supported settings at
`/api/{api_version}/server/{admin_path}/settings` using `GET` and `PATCH`.
Responses omit password fields. PATCH accepts a JSON object and validates each
field using the same setting definitions as the panel. The endpoint records
successful changes in the audit log. The generated OpenAPI document describes
the current request and response contract.

## Related

- [Configuration](configuration.md)
- [Security](security.md)
- [API reference](api.md)
