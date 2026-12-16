# API Reference

The server exposes health and status information, optional metrics,
client autodiscovery, account and organization APIs, tenant billing APIs,
support APIs, administration settings, generated OpenAPI, and GraphQL
documentation routes. The OpenAPI document is built from the routes mounted by
the running server and is the authoritative API contract for that build.

Public page-content endpoints return localized source content in the standard
`{ "ok": true, "data": ... }` envelope. They honor `?lang=`, a consented
language cookie, and `Accept-Language` negotiation. The privacy response
includes the effective data-sale flag, cookie categories, sharing and
retention disclosures, tracking configuration, third-party services, and
built-in localized data-collection, data-usage, and data-security text. Its
`ccpa` object is present only when data sale is enabled. The Terms endpoint
returns the localized Markdown or the operator's configured localized
override, together with its title and format.

## Server routes

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/server/healthz` | Public | Health status and dependency checks |
| `GET` | `/server/tracking.js` | Public, analytics consent required | Same-origin provider bootstrap for providers that need it; returns 404 without consent, when disabled, when the provider uses a direct external tag, or for Tor/I2P requests |
| `POST` | `/server/announcements/dismiss` | Public, CSRF protected | Dismiss one active dismissible announcement by `id`; sets the dismissal cookie and redirects to a safe same-origin page |
| `GET` | `/api/{api_version}/server/about` | Public | About content source, title, and format |
| `GET` | `/api/{api_version}/server/privacy` | Public | Privacy settings, cookies, data sharing, retention, tracking, and conditional CCPA status |
| `GET` | `/api/{api_version}/server/dpo` | Public | Data protection contact name, email, and request-resolved privacy URL |
| `GET`, `POST` | `/api/{api_version}/server/contact` | Public | Read the report form definition and submit a validated report |
| `GET` | `/api/{api_version}/server/terms` | Public | Localized Terms source, title, and format |
| `GET` | `/api/{api_version}/server/help` | Public | Public Help Markdown source and registered help pages |
| `GET` | `/api/{api_version}/server/help/mcp` | Public | JSON MCP connection help |
| `GET` | `/api/{api_version}/server/security` | Public | Public security contacts and reporting information |
| `GET` | `/api/{api_version}/server/security/policy` | Public | Vulnerability disclosure policy |
| `GET` | `/api/{api_version}/server/security/thanks` | Public | Published researcher acknowledgements |
| `POST` | `/api/{api_version}/server/reports/{name}` | Public, rate-limited per IP | Anonymous CSP, NEL, deprecation, intervention, crash, default, or browser error report; supported media types return `204` with no body |
| `GET` | `/api/{api_version}` | Public | Versioned API discovery document |
| `GET` | `/api/autodiscover` | Public | Unversioned autodiscovery document; clients use it before selecting an API version |
| `GET` | `/api/{api_version}/server/healthz` | Public | Versioned health alias |
| `GET` | `/api/healthz` | Public | Unversioned health alias |
| `GET` | `/api/{api_version}/server/metrics[/{service}]` | Configured | Versioned metrics endpoint when metrics are enabled |
| `GET` | `/api/metrics[/{service}]` | Configured | Unversioned alias of the current version's metrics endpoint |
| `GET` | `/api/{api_version}/server/swagger` | Public | OpenAPI JSON |
| `GET` | `/api/swagger` | Public | Unversioned OpenAPI alias |
| `GET`, `POST` | `/api/{api_version}/server/graphql` | Public | Query-only GraphQL endpoint |
| `GET`, `POST` | `/api/graphql` | Public | Unversioned GraphQL alias for the current API version |
| `POST` | `/api/{api_version}/server/mcp` | Bearer token | Versioned Streamable HTTP MCP endpoint |
| `POST` | `/api/mcp` | Bearer token | Unversioned MCP alias for the current API version |
| `POST` | `/mcp` | Bearer token | Root alias of the current version's MCP endpoint |
| `GET` | `/server/docs/swagger` | Public | OpenAPI explorer |
| `GET` | `/server/docs/graphql` | Public | GraphQL explorer |

The API version comes from `server.yml`. Versioned alias routes are mounted
directly to the same handlers as their canonical routes; they do not redirect.
`/api/autodiscover` is unversioned by design and has no versioned form. Optional
root `/healthz` is a frontend alias of `/server/healthz`,
not an API route. Metrics are only mounted when enabled and require the
configured per-service bearer token unless unauthenticated metrics are
explicitly enabled.

Public reports accept only the registered report names and their matching
media types. Malformed report bodies using a supported media type still return
`204`; unsupported media types return `415`, unknown names return `404`, and
rate-limited requests return `429`. Reports are sanitized and appended to the
security or server log without database writes or response-body reflection.

The autodiscovery success envelope contains `name`, `version`,
`api.current_version`, `urls`, the exposed `onion` and `i2p` addresses,
`cli_versions`, and `cli_min_version`. When the IDEA.md agent component is
enabled, it also contains `agent_versions` and `agent_min_version`. Each
published binary entry contains only `version` and `sha256`; the client
constructs the download path from the selected API version and platform.
`urls` lists public origins and never carries cluster membership or the
configured admin path.

Each successful API login issues a new, independent 24-hour bearer token. Its
token-list entry is marked with `login_token: true`; earlier login tokens stay
valid until expiry or revocation. Login tokens are not named tokens and do not
count toward named-token limits. They can be revoked from the account's token
list and expired rows are removed by `token_cleanup`.

Public announcement dismissals use a server-rendered form, so no JavaScript is
required. The form submits the announcement `id` and CSRF token; the server
accepts only an active message configured as dismissible, stores its ID in a
first-party HttpOnly cookie, then redirects to a safe same-origin referrer.
Invalid IDs and stale or non-dismissible messages are rejected.

## API conventions

Canonical resource routes use `/api/{api_version}/...`, plural lowercase
resource names, hyphens for compound names, and no trailing slash. The
versioned API root has no trailing slash; its slash form redirects to the
canonical root. The unversioned alias routes listed above return the same
status, headers, and response body as their canonical handlers. The separate
`/api/autodiscover` endpoint is unversioned by design, not an alias.

Native API requests authenticate with `Authorization: Bearer {token}`. Query
parameters are not accepted as credentials. Browser cross-origin requests
follow the configured CORS policy; see the server's CORS settings in the
[configuration guide](configuration.md).

The shipped `web.cors: "*"` value allows all origins and does not consult
`DOMAIN` or trusted-proxy-learned hosts. Use `fqdn`, `remote`, or explicit
comma-separated origins to build a restricted list; keywords can be combined
with explicit origins. Without keywords, the server also adds configured
FQDN, `DOMAIN`, and trusted-proxy-learned hosts. An empty `web.cors` disables
CORS. Credentialed CORS is available only for matching origins in the
resulting list and is never combined with a wildcard origin.

Successful native API responses use the `{ "ok": true, "data": ... }`
envelope. Errors use `{ "ok": false, "error": "CODE", "message": "..." }`
and an optional `details` object; the HTTP status is not repeated in the body.
Health responses are bare health objects, GraphQL uses its standard response
shape and supports queries only, MCP uses JSON-RPC 2.0, and file routes return
their documented bytes and content type. Paginated responses include the
`pagination` object; the default page size is 250.

API responses include the public `X-Build` header with the running build stamp.
Browser clients use it to detect a deployment and refresh after the current
action completes. The header contains version and commit metadata, not a
credential.

For API routes, responses default to JSON. `.txt` suffixes and
`Accept: text/plain` request plain text; an explicit
`Accept: application/json` takes priority over client detection. HTTP tools
without an explicit format preference receive plain text. Binary routes always
return their binary success body and content type. See the live OpenAPI
document for exact methods, parameters, schemas, and response codes.

`POST /server/consent` is the server-rendered consent form endpoint. Ordinary
form submissions set the `cookie_consent` cookie and redirect back. The
browser enhancement sends `X-Requested-With: fetch`; the server still sets the
cookie, then returns JSON containing provider script markup only when the
accepted choice enables configured analytics. The browser inserts only those
external scripts, without reloading the page.

## Account and organization routes

The following versioned routes use the configured API version. Authentication
uses a bearer token or session cookie where required; organization operations
also enforce the role shown by the organization membership policy.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/{api_version}/server/auth/register` | Public | Register an account; returns only `status: active` or `status: pending_verification` |
| `GET` | `/api/{api_version}/server/auth/check-name` | Public | Check username availability |
| `POST` | `/api/{api_version}/server/auth/login` | Public | Authenticate an admin or user; each successful login issues an independent 24-hour bearer token marked as a login token, or a five-minute partial token when MFA is required |
| `POST` | `/api/{api_version}/server/auth/2fa` | Public partial session | Complete TOTP verification and exchange the single-use partial token for an account-scoped bearer token |
| `POST` | `/api/{api_version}/server/auth/recovery/use` | Public partial session | Consume a user recovery key and exchange the partial token for a bearer token; returns remaining keys |
| `POST` | `/api/{api_version}/server/auth/passkey/challenge` | Public | Start a discoverable WebAuthn assertion challenge |
| `POST` | `/api/{api_version}/server/auth/passkey/verify` | Public challenge | Verify the assertion and issue a 24-hour user bearer token |
| `POST` | `/api/{api_version}/server/auth/logout` | Authenticated | End the current session |
| `POST` | `/api/{api_version}/server/auth/refresh` | Authenticated cookie session | Rotate the session identifier and extend its configured lifetime; bearer tokens use token expiry instead |

| `POST` | `/api/{api_version}/server/auth/password/change-required` | Restricted password-change token | Set a compliant password with `{ "new_password": "…" }`; returns `{ "changed": true }` and clears the restriction |
| `POST` | `/api/{api_version}/server/auth/password/forgot` | Public | Request password recovery with exactly one email or username; returns the same 202 response for every identifier |
| `POST` | `/api/{api_version}/server/auth/username/forgot` | Public | Request a username reminder; only verified accounts receive email and the response never confirms account existence |
| `POST` | `/api/{api_version}/server/auth/password/reset` | Public | Complete password recovery using the one-time token and new password |
| `POST` | `/api/{api_version}/server/auth/verify` | Public | Consume an email verification token supplied in the JSON request body |
| `POST` | `/api/{api_version}/server/administration/users` | Server Admin | Create a pending user and send or return a one-use activation link |
| `POST` | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/password` | Own Server Admin bearer token | Change the caller's password with `current_password` and `new_password`; returns `204` and revokes the caller's browser sessions |
| `GET` | `/api/{api_version}/server/auth/activate/{token}` | Public activation token | Validate an activation link without consuming it |
| `POST` | `/api/{api_version}/server/auth/activate/{token}` | Public activation token | Set the initial password and activate the account |
| `GET`, `PATCH` | `/api/{api_version}/users` | Authenticated | Read or update the current account |
| `GET`, `PATCH` | `/api/{api_version}/users/settings` | Authenticated | Read or partially update display name, bio, location, HTTPS website, and nullable IANA timezone; omitted PATCH fields stay unchanged and `timezone: null` selects Auto-detect |
| `GET`, `PATCH` | `/api/{api_version}/users/settings/appearance` | Authenticated | Read or partially update theme, font size, date format, time format, and reduced-motion preference |
| `GET`, `PATCH` | `/api/{api_version}/users/settings/privacy` | Authenticated | Read or partially update profile visibility, public email display, organization display, and organization member visibility |
| `GET`, `DELETE` | `/api/{api_version}/users/notifications` | Authenticated | Read the current user's notification history or clear that user's notification center |
| `POST` | `/api/{api_version}/users/notifications/{notification_id}/read` | Authenticated | Mark one of the current user's notifications read |
| `POST` | `/api/{api_version}/users/notifications/read-all` | Authenticated | Mark all of the current user's notifications read |
| `GET` | `/api/{api_version}/users/notifications/preferences` | Authenticated | Read the current user's notification channel preferences |
| `GET` | `/api/{api_version}/users/notifications/ws` | Authenticated | Open the user-scoped live notification WebSocket; clients send `read`, `read_all`, and `pong` JSON frames |
| `GET`, `PATCH` | `/api/{api_version}/users/consents` | Authenticated | Read latest optional consent values with append-only history, or append updates using the server's current policy version |
| `POST` | `/api/{api_version}/users/consents/import` | Authenticated | Import the exact percent-encoded browser consent cookie as the signed-in user's assertion |
| `POST` | `/api/{api_version}/users/reauthenticate` | Authenticated | Verify the current password and enrolled second factor, creating a one-use 15-minute proof bound to this session or token |
| `POST` | `/api/{api_version}/users/reauthenticate/passkey/challenge` | Authenticated | Issue five-minute WebAuthn request options bound to this account, session or token, origin, and RP ID |
| `POST` | `/api/{api_version}/users/data/export` | Authenticated | Queue a format 1 personal data export after reauthentication |
| `GET` | `/api/{api_version}/users/data/export/{export_id}` | Authenticated | Download the caller's ready export while it remains available |
| `GET` | `/api/{api_version}/users/data/requests/{request_id}` | Authenticated | Read the caller's privacy request state |
| `POST` | `/api/{api_version}/users/data/delete` | Authenticated | Queue account deletion with `confirm: true`, a 24-hour cooling period, and a one-time status capability |
| `POST` | `/api/{api_version}/users/data/delete/{request_id}/cancel` | Authenticated | Cancel the caller's queued deletion after fresh reauthentication |
| `POST` | `/api/{api_version}/users/password` | Authenticated | Change the current password |
| `GET`, `DELETE` | `/api/{api_version}/users/sessions[/{id}]` | Authenticated | List and revoke sessions |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/users/tokens[/{id}]` | Authenticated | List, create, or revoke personal API tokens |
| `POST` | `/api/{api_version}/users/tokens/{token_id}/rotate` | Authenticated owner | Replace a token in place, preserving its ID, name, scope, and expiry; the new plaintext is returned once |
| `POST` | `/api/{api_version}/users/security/2fa/start` | Authenticated | Confirm the current password and start TOTP enrollment; returns the manual secret, provisioning URI, and base64 PNG `qr_code` |
| `POST` | `/api/{api_version}/users/security/2fa/verify` | Authenticated | Verify the pending TOTP secret and return one-time recovery keys |
| `POST` | `/api/{api_version}/users/security/recovery-keys/ack` | Authenticated | Acknowledge saved recovery keys and activate the pending TOTP or passkey |
| `POST` | `/api/{api_version}/users/security/2fa/disable` | Authenticated | Disable TOTP after password and second-factor verification |
| `POST` | `/api/{api_version}/users/security/recovery/regenerate` | Authenticated | Replace recovery keys after reauthentication |
| `GET` | `/api/{api_version}/users/security/passkeys` | Authenticated | List the current user's passkeys |
| `POST` | `/api/{api_version}/users/security/passkeys/registration/start` | Authenticated | Confirm `current_password`; return WebAuthn creation options and an opaque five-minute `challenge_id` |
| `POST` | `/api/{api_version}/users/security/passkeys/registration/complete` | Authenticated | Submit `challenge_id`, the browser's `credential` JSON, and a `name`; returns one-time recovery keys pending acknowledgement |
| `DELETE` | `/api/{api_version}/users/security/passkeys/{passkey_id}` | Authenticated | Revoke an owned passkey after `current_password`; unknown or unowned IDs return `404` |
| `GET`, `POST` | `/api/{api_version}/orgs` | Authenticated | List or create organizations |
| `GET`, `PATCH`, `DELETE` | `/api/{api_version}/orgs/{slug}` | Membership / role checked | Read, update, or delete an organization |
| `GET`, `PATCH` | `/api/{api_version}/orgs/{slug}/settings` | Organization owner or admin | Read or update organization profile and member defaults |
| `GET`, `PUT` | `/api/{api_version}/orgs/{slug}/email` | Organization owner or admin | Read organization email state, request verification, or remove the address |
| `GET`, `PUT` | `/api/{api_version}/orgs/{slug}/email/preferences` | Organization owner or admin | Read or replace organization notification preferences |
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/{api_version}/orgs/{slug}/members[/{id}]` | Membership / admin role | Manage organization members |
| `DELETE` | `/api/{api_version}/orgs/{slug}/members/me` | Authenticated organization member | Leave the organization; the last owner receives `409 LAST_OWNER` |
| `POST` | `/api/{api_version}/orgs/{slug}/transfer` | Owner | Transfer organization ownership |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/orgs/{slug}/invites[/{id}]` | Organization admin | Manage organization invitations |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/orgs/{slug}/tokens[/{id}]` | Organization admin | List, create, or revoke organization API tokens |
| `POST` | `/api/{api_version}/orgs/{slug}/tokens/{token_id}/rotate` | Organization owner or admin | Replace one token; preserve its name, scopes, and expiry policy, and return the new plaintext once |
| `GET` | `/api/{api_version}/orgs/{slug}/security/sessions` | Organization owner or admin | List active member sessions with `page` and `per_page` pagination |
| `DELETE` | `/api/{api_version}/orgs/{slug}/security/sessions/{session_id}` | Organization owner or admin | Revoke an opaque session ID; an admin cannot revoke an owner's session |
| `GET` | `/api/{api_version}/orgs/{slug}/security/audit` | Organization owner or admin | List filtered, paginated organization audit events |
| `POST` | `/api/{api_version}/orgs/{slug}/security/audit/export` | Organization owner or admin | Queue a JSON, CSV, or PDF audit export; one active export per organization |
| `GET` | `/api/{api_version}/orgs/{slug}/security/audit/export/{id}` | Requester or organization owner | Download a ready audit export during its seven-day retention |
| `GET`, `PATCH` | `/api/{api_version}/orgs/{slug}/security/audit/retention` | Organization owner or admin; owner for updates | Read or update audit retention settings |
| `GET`, `POST` | `/api/{api_version}/server/auth/invite/user/{token}` | Public | Validate and accept a single-use user invitation |
| `POST` | `/api/{api_version}/orgs/invite/accept/{token}` | Authenticated | Accept an organization invitation |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/server/{admin_path}/users/invites[/{id}]` | Server Admin | Manage single-use user invitations |
| `GET`, `POST` | `/api/{api_version}/server/{admin_path}/moderation/orgs` | Server Admin, when organizations are enabled | List organizations or create an organization for an existing active regular user |
| `GET`, `DELETE` | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}` | Server Admin, when organizations are enabled | Read details or schedule organization deletion with typed slug confirmation and a reason |
| `POST` | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}/disable` | Server Admin, when organizations are enabled | Disable organization access and writes |
| `POST` | `/api/{api_version}/server/{admin_path}/moderation/orgs/{slug}/enable` | Server Admin, when organizations are enabled | Re-enable an organization |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/server/{admin_path}/moderation/orgs/invites[/{invite_id}]` | Server Admin, invite creation mode | List, issue, or revoke organization creation codes |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/users/domains[/{domain}]` | Authenticated | Manage user custom domains |
| `POST` | `/api/{api_version}/users/domains/{domain}/verify` | Authenticated | Verify a user custom domain |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/orgs/{slug}/domains[/{domain}]` | Organization admin | Manage organization custom domains |
| `POST` | `/api/{api_version}/orgs/{slug}/domains/{domain}/verify` | Organization admin | Verify an organization custom domain |

Registration returns `201` with only `status: pending_verification` when email
verification is enabled, SMTP works, and an absolute public origin resolves;
otherwise SMTP downtime makes the address auto-verified and the account active.
If verification would be sent but no absolute origin resolves, registration
returns `503` without creating an account. Taken usernames and email addresses
never return `409`: while verification is in effect they receive the same
pending response and timing as a new registration, with no account created or
message sent; otherwise they receive `422` with `Unable to complete
registration.`

Token creation returns the plaintext once. Token-list responses omit it and
include `token_prefix`, `token_last4`, and `masked`; the masked value contains
the token type, bullets for the hidden characters, and the final four
characters. The server stores the SHA-256 hash and nonrecoverable display
metadata.

The server-rendered domain pages are available at `/users/domains` and
`/orgs/{slug}/domains` for listings, `/domains/add` for the add form,
`/domains/{domain}` for details, and `/domains/{domain}/delete` for typed
confirmation. Their POST forms require the session CSRF token and redirect
back to the domain listing. The organization routes require an organization
administrator or owner.

Server Admin domain moderation uses `/server/{admin_path}/domains` for the
cross-tenant list and `/server/{admin_path}/domains/{domain}` for details.
Suspend, restore, and force-delete actions are CSRF-protected forms; permanent
deletion requires the exact domain name. User consent history and preferences
are available at `/users/consents`; its no-JavaScript form appends both optional
category choices, while the API accepts partial updates. Essential cookies are
always enabled and cannot be changed through the account consent API.

When PART 35 is enabled, Server Admin organization moderation is available at
`/server/{admin_path}/moderation/orgs`; its API mirror is
`/api/{api_version}/server/{admin_path}/moderation/orgs`. The list accepts an
opaque `cursor`, `limit` (default 50, maximum 100), `status` (`active`,
`disabled`, or `deleted`), and case-insensitive slug/name prefix `q`. It returns
organization summaries and `next_cursor`, never member emails or private
profile fields. Detail adds description, owner ID, and update time without a
member listing. Server Admins can create an organization for an active regular
user, disable or enable an organization, and schedule deletion with
`{ "confirm": true, "slug": "{slug}", "reason": "…" }`; deletion blocks
access immediately and schedules permanent removal after 30 days. Admins
cannot manage organization members or roles.

Organization creation codes are available only in `invite` creation mode.
Creating one returns its `ocr_` code once; only its SHA-256 hash is stored.
Listing codes never returns the code, and revocation keeps the record while
making it unusable. A user redeems a code with `creation_code` when creating
an organization. Invalid, expired, used, and revoked codes all return the same
forbidden response.

Organization settings return `general`, `members`, and `your_permissions`.
`PATCH /api/{api_version}/orgs/{slug}/settings` accepts partial profile
fields (`name`, `description`, `website`, `location`, and `visibility`) and
member settings (`default_member_role`, `require_2fa`, and `allow_invites`).
Enabling the
two-factor requirement needs the owner to have a verified TOTP factor or an
active passkey. Organization email updates accept `{ "email": "…" }` and
return `202` while verification is pending; `{ "email": null }` removes the
address and returns `200`. Verification links are one-time and expire after
the configured email-verification lifetime. Notification-preference `PUT`
requires every preference boolean, rejects unknown fields, and returns the
saved object. Security alerts are always enabled and cannot be submitted as a
preference. An organization admin with invitations disabled receives
`403 INVITES_DISABLED`; invitation creation requires working SMTP and does not
return the token.

Organization security list APIs return the list in top-level `data` and
pagination alongside it: `{ "page", "per_page", "total", "total_pages" }`.
Session and audit lists default to page 1 and 25 rows, with a maximum of 100.
Audit exports accept JSON, CSV, or PDF and run asynchronously; only the
requester or an organization owner can download the ready file, which is
retained for seven days. Organization audit retention updates are owner-only.

Passkey challenges are bound server-side to the authenticated user, configured
public origin, and RP ID. They are single-use and expire after five minutes.
A new credential remains inactive until the user saves the returned recovery
keys and acknowledges them; the pending credential expires after 15 minutes.
The web security page submits the same ceremony through CSRF-protected forms
and uses JavaScript only for the browser WebAuthn call.

The notification WebSocket authenticates once during the handshake and is
scoped to that user. It sends recent notifications and the unread count on
connect, polls for new records while connected, sends an application `ping`
every 25 seconds, and closes after 60 seconds without a client `pong`. Frames
are limited to 64 KiB and malformed client messages close with policy code
1008. The browser handshake requires a same-origin `Origin`; API bearer
connections may omit it. The HTTP notification history route remains available
for polling and reconnects.

Server Admin user creation accepts `username`, `email`, and an optional
`role` (a configured regular-user role slug, default `user`). The new account has no password and
remains pending until activation. A random token is stored only as a SHA-256
hash and expires after 24 hours. When SMTP is available, the activation link
is sent directly; otherwise the response includes it once. Configure
`server.public_origin` or set `DOMAIN`. Without an explicit origin, the link
uses HTTPS when the server serves HTTPS, then a scheme learned from a trusted
proxy, and otherwise HTTP. The request `Host` is never used to build the link.
The activation GET validates without consuming the token; only the
password-setting POST activates the account.

Browser email-verification links use
`/server/auth/verify/{token}`. GET validates the token and renders the
confirmation page without consuming it; its CSRF-protected POST consumes the
token atomically. The JSON API remains at
`POST /api/{api_version}/server/auth/verify` and accepts
`{ "token": "…" }`; success returns `{ "verified": true }` in the standard
envelope. Invalid or replayed values return `400 INVALID_VERIFICATION_TOKEN`.
Signed-in users manage account and optional notification addresses at
`/users/settings/email`. Address changes require the current password; account
address changes also require the current TOTP code when two-factor
authentication is enabled. When email verification is active and SMTP is
available, the new address remains pending until its one-shot link is confirmed;
otherwise the address is applied immediately. Verification links expire after
48 hours by default. Removing the notification address makes notifications use
the verified account address again.
Password-reset links use `/server/auth/password/reset/{token}`; the JSON
password-reset endpoint remains the versioned POST route in the table above.

API login returns `202` with `requires_2fa`, `partial_token`, and `expires_in`
when a second factor is needed. Submit the token and TOTP `code` to `/2fa`, or
the token and `recovery_key` to `/recovery/use`. Successful completion returns
an `adm_` or `usr_` bearer token with a 24-hour lifetime; the partial token is
single-use and is never a full API credential.

Passkey login is discoverable and does not require a username in the challenge
request. POST `{}` to `/passkey/challenge`, then submit `challenge_id` and the
browser assertion as `credential` to `/passkey/verify`. To use a passkey as the
second factor after password login, include `partial_token` in the challenge
request instead. The challenge is single-use and expires after five minutes.

Sensitive privacy requests first consume the proof from `/users/reauthenticate`.
For a passkey second factor, call `/users/reauthenticate/passkey/challenge` and
submit its `challenge_id` with the WebAuthn assertion object as
`second_factor.proof`; a passkey challenge is also single-use and expires after
five minutes. Export and deletion requests return `202`. A format 1 export
contains the caller's profile, consent history, account and display
preferences, domains, organization memberships, usage summaries, notifications,
and registered support records. It omits credentials, token material, internal
support notes, and the internal stored names of attachment files; attachment
contents are base64-encoded. Deletion includes a status capability once; keep
it private because it is required to retrieve the terminal result after the
account is removed. The capability is never accepted in a URL. A deletion
request reaches `completed` only after registered
users.db, server.db, export-file, and support-attachment cleanup has drained;
bounded cleanup failure produces a terminal `failed` state.

The organization dashboard shows recent audit activity with localized event
labels and omits event details. Organization notification emails require
working SMTP and a verified organization address or the owner's account
address. If SMTP is unavailable, the activity remains visible on the dashboard
without sending email. The optional weekly digest is off by default; when
enabled, the Monday `security_cleanup` run sends the previous seven days of
activity as counts only. Organization billing emails follow the `notify_billing`
preference when IDEA.md defines organization billing.

## Server administration routes

Compliance standards and breach management require a server-admin Bearer token.
The standards endpoint returns every supported standard and enabled state;
`PATCH` accepts exactly one `{ "standard": "gdpr", "enabled": true }` change.
An idempotent change succeeds without adding an audit event. Breach creation,
updates, lifecycle actions, affected-data summaries, timelines, and JSON or
Markdown authority report downloads are available under the compliance breach
route family below. Affected-user endpoints return aggregates only. Compliance
reports are queued as immutable snapshots; generation returns `202`, and the
report resource returns `202` with `Retry-After` while queued or processing,
then `200` with the completed snapshot.

| Method | Path | Purpose |
|---|---|---|
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/compliance/standards` | Read all standard states or change one standard |
| `GET` | `/api/{api_version}/server/{admin_path}/compliance` | Read live control status, scores, and findings |
| `POST` | `/api/{api_version}/server/{admin_path}/compliance/report` | Queue an immutable report; optional JSON body `{ "standard": "gdpr" }`; returns `202` with `report_id` |
| `GET` | `/api/{api_version}/server/{admin_path}/compliance/report/{report_id}` | Read report status or the completed immutable snapshot |
| `GET`, `POST` | `/api/{api_version}/server/{admin_path}/compliance/breaches` | List or report a breach |
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}` | Read or update a breach |
| `POST` | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/{investigate\|contain\|notify\|resolve}` | Advance the breach lifecycle |
| `GET` | `/api/{api_version}/server/{admin_path}/compliance/breaches/{breach_id}/{affected\|timeline\|report}` | Read aggregates, timeline, or download a report |

The server settings API is restricted to Server Admin bearer tokens. Password
and secret values are omitted from GET responses; PATCH validates each field
against the same schema as the server-rendered settings pages.

Database connection settings are write-only and apply at the next start. The
replacement request accepts `driver`, `url`, `token`, `host`, `port`, `name`,
`username`, `password`, and `ssl_mode`. Omitted or empty `password` and `token`
values preserve the stored secret; `null` clears that secret. No response
contains a password, token, or credential-bearing URL. A valid save returns
`{ "saved": true, "restart_required": true, "driver": "…" }`. Testing the
submitted connection does not save it; invalid settings or a failed connection
return `422` with a generic message that does not reveal credentials.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `PUT` | `/api/{api_version}/server/{admin_path}/settings/database` | Server Admin token | Replace database connection settings; secrets are write-only and the change applies at next start |
| `POST` | `/api/{api_version}/server/{admin_path}/settings/database/test` | Server Admin token | Test submitted connection settings without saving |

Regular-user roles use the role catalog below. Role names are normalized
lowercase slugs, and permissions may contain only `read`, `write`, `delete`,
and `moderate`. The built-in roles cannot be renamed, edited, or deleted.
Deleting a custom role requires a different existing `replacement_role_id`;
users are reassigned and the role is deleted atomically.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET`, `POST` | `/api/{api_version}/server/{admin_path}/roles` | Server Admin token | List roles or create a custom role with `{ "name": "readonly", "permissions": ["read"] }` |
| `GET`, `PATCH`, `DELETE` | `/api/{api_version}/server/{admin_path}/roles/{id}` | Server Admin token | Read, update, or delete a role; DELETE body is `{ "replacement_role_id": "…" }` |

The URL Detection settings endpoint supports partial updates to
`url_detection.learning`, `url_detection.min_samples`,
`url_detection.sample_window`, `url_detection.log_changes`,
`url_detection.live_reload`, and `public_origin`. GET also returns the
read-only `detected_domains` and `inferred_wildcard` values. Invalid values
return `422`; unknown or read-only keys return `400`.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/settings` | Server Admin token | Read or update supported server settings |
| `GET` | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/token` | Server Admin token | Read the caller's profile-token metadata; the username must match the authenticated administrator |
| `POST` | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/token` | Server Admin token | Create or regenerate the caller's profile token; the plaintext is returned once |
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/announcements` | Server Admin token | Read or replace `web.announcements`; PATCH requires the full `{ "web": { "announcements": { "enabled", "messages" } } }` object and returns the stored value; invalid messages return `422` |
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/url/settings` | Server Admin token | Read or partially update URL detection and public-origin settings |

The settings mirror exposes public Help content and the project MCP help
section. It also exposes `branding.content.terms`; edits are persisted to the
appropriate private area file and are used immediately by the corresponding
server-rendered page.

## Billing routes

Tenant billing endpoints are available below `/api/{api_version}/orgs/{slug}/billing`.
They use organization membership and billing policy checks. The matching
server-rendered pages are below `/orgs/{slug}/billing`.

| Method | Path suffix | Purpose |
|---|---|---|
| `GET` | `` (base) | Billing overview |
| `GET` | `/plans` | Available plans |
| `POST` | `/subscribe`, `/cancel`, `/resume` | Manage a subscription |
| `POST` | `/account` | Update billing account details |
| `GET` | `/invoices`, `/invoices/{id}` | List or read invoices |
| `POST` | `/invoices/{id}/pay` | Pay an invoice |
| `GET` | `/usage` | Read metered usage |
| `GET`, `POST` | `/payment-methods` | List or add payment methods |
| `POST` | `/payment-methods/{id}/remove`, `/payment-methods/{id}/default` | Remove or select a payment method |
| `GET` | `/export` | Export billing records |

## Support routes

Support API routes are mounted below `/api/{api_version}/support`. They mirror
the support feature set for guest, authenticated user, support-agent, and
administrator access; each handler enforces its own role and ownership rules.
Public support assets are served under `/support/assets/` and are not API
routes. The API route families cover bot sessions and escalation;
tickets, drafts, messages, status, and attachments; chats; knowledge-base
articles and feedback; agent queues, ticket/chat handling, canned responses,
and support mode; plus administration of settings, service levels, departments,
categories, agents, canned responses, and reports. The complete live method and
path inventory is available from the generated OpenAPI document. The public
`GET /support/chats` API returns live-chat availability; starting or reading a
conversation uses separate chat routes.

## Managed database routes

Managed database API routes are available to signed-in users and organization
members at `/api/{api_version}/users/database-instances` and
`/api/{api_version}/orgs/{slug}/database-instances`. The route families cover
instance lifecycle, limits, health and usage, databases, users and grants,
backups, replicas, and upgrades. Engine catalogues and offered versions are
listed under the corresponding `database-engines` paths. The server resolves
the tenant from the authenticated account and organization membership; callers
cannot select a tenant in the request body. The generated OpenAPI document
provides exact methods and schemas.

## Tenant hosting routes

Hosting routes are mounted for each signed-in user and organization member at
`/api/{api_version}/users/...` and
`/api/{api_version}/orgs/{slug}/...`. Organization writes require an
administrator or owner; members may read tenant hosting data. The server
resolves tenant identity from the session and organization membership rather
than accepting a tenant ID from the request.

| Methods | Path suffix | Purpose |
|---|---|---|
| `GET`, `POST` | `/hosting/domains` | List claimed domains or start DNS/HTTP ownership verification |
| `POST` | `/hosting/domains/{domain}/verify` | Verify a claimed domain |
| `DELETE` | `/hosting/domains/{domain}` | Release a claim; requires `?confirm=true` and no dependent resources |
| `GET`, `POST` | `/sites` | List or create sites |
| `GET`, `PATCH`, `DELETE` | `/sites/{id}` | Read, update, or delete a site; deletion requires `?confirm=true` |
| `GET` | `/sites/{id}/usage` | Read site disk and bandwidth usage |
| `GET` | `/sites/{id}/releases` | List site deployment history |
| `POST` | `/sites/{id}/deploy`, `/sites/{id}/rollback` | Deploy or roll back a site release |
| `POST` | `/sites/{id}/enable`, `/sites/{id}/disable` | Enable or disable a site |
| `GET`, `POST` | `/sites/{id}/transfer-accounts` | List or create FTP/SFTP access accounts |
| `GET`, `DELETE` | `/sites/{id}/transfer-accounts/{accountID}` | Read or remove an access account |
| `GET`, `POST` | `/dns/zones` | List or create DNS zones |
| `GET`, `PATCH`, `DELETE` | `/dns/zones/{id}` | Read, update, or delete a zone |
| `GET`, `POST` | `/dns/zones/{id}/records` | List or create DNS records |
| `GET`, `PATCH`, `DELETE` | `/dns/records/{id}` | Read, update, or delete a DNS record |
| `GET` | `/dns/zones/{id}/file` | Download a zone file |
| `GET`, `POST` | `/mail/domains` | List or enable hosted mail domains |
| `GET`, `DELETE` | `/mail/domains/{id}` | Read or remove a hosted mail domain |
| `GET` | `/mail/domains/{id}/dns` | Read mail DNS records |
| `GET`, `POST` | `/mail/domains/{id}/mailboxes` | List or create mailboxes |
| `PATCH`, `DELETE` | `/mail/mailboxes/{id}` | Update or delete a mailbox |
| `POST` | `/mail/mailboxes/{id}/password` | Change a mailbox password |
| `GET`, `POST` | `/mail/domains/{id}/aliases` | List or create mail aliases |
| `DELETE` | `/mail/aliases/{id}` | Delete a mail alias |
| `GET`, `POST` | `/mail/mailboxes/{mailboxID}/messages` | List messages or send mail |
| `GET` | `/mail/mailboxes/{mailboxID}/security` | Read scanner status |
| `GET`, `DELETE` | `/mail/mailboxes/{mailboxID}/messages/{id}` | Read or delete a message |
| `GET`, `POST` | `/apps` | List or create applications |
| `GET`, `PATCH`, `DELETE` | `/apps/{id}` | Read, update, or delete an application |
| `POST` | `/apps/{id}/deploy`, `/apps/{id}/rollback`, `/apps/{id}/start`, `/apps/{id}/stop`, `/apps/{id}/scale` | Deploy, roll back, start, stop, or scale an application |
| `GET` | `/apps/{id}/releases`, `/apps/{id}/logs`, `/apps/{id}/env` | Read releases, logs, or environment variables |
| `PUT`, `DELETE` | `/apps/{id}/env/{key}` | Set or remove an environment variable |
| `GET` | `/usage` | Read aggregate tenant hosting usage |

Matching no-JavaScript pages are under `/users/{sites,dns,mail,apps,usage}`
and `/orgs/{slug}/{sites,dns,mail,apps,usage}`, with domain claims at
`/users/hosting/domains` and `/orgs/{slug}/hosting/domains`. Site deployment and
transfer-account pages are nested below each site; mailbox pages are nested
below the mail section. Exact schemas and response envelopes are available in
the running server's generated OpenAPI document.

## Agent routes

When the agent component is enabled, agents are managed under the owner scope:

| Owner | API base |
|---|---|
| Server Admin | `/api/{api_version}/server/{admin_path}/agents` |
| User | `/api/{api_version}/users/agents` |
| Organization | `/api/{api_version}/orgs/{slug}/agents` |

Each base supports listing and creating agents. A named agent supports reading,
updating its name or tags, removing it, rotating its token, and reading its
metrics. Registration, heartbeat, and metric reports use the corresponding
`/register`, `/heartbeat`, and `/report` routes. `GET /policy?after_seq={n}`
is available to an enrolled agent and returns its signed instructions in
sequence order. This project's agent is send-only, so the response is an empty
`data` array. Agent credentials are owner-scoped bearer tokens with the `agent`
scope; they can only register, poll their own policy, and send data for their
own agent. Registration returns the server's Ed25519 public key and key ID;
the private key is generated on first use, stored encrypted in `secrets.yml`,
and shared through cluster secret synchronization. The generated OpenAPI
document lists the exact methods, schemas, and response envelopes for the
configured server.

## Inspect the live route contract

The OpenAPI document is generated from routes mounted by the server. Fetch it
from the versioned or unversioned path:

```sh
curl -fsS http://127.0.0.1:64580/api/v1/server/swagger
curl -fsS http://127.0.0.1:64580/api/swagger
```

Use the configured API version instead of `v1` when it differs from the
default. The documentation explorers are available at `/server/docs/swagger`
and `/server/docs/graphql` on a running development instance.

The route list above groups the public API by feature. The generated OpenAPI
document includes the complete method and path inventory registered by the
running server.

GraphQL is query-only. Its public read fields are derived from the mounted API
routes and their response schemas; object and list results are typed, while
dynamic maps are returned as sorted key/value entries. The `{ok,data}` REST
envelope is omitted from a GraphQL field result.

GraphQL accepts POST requests and GET queries with a required `query` parameter
and optional JSON `variables` and `operationName` parameters. Parse and execution
errors use the GraphQL response shape with HTTP 200. Transport failures such as
malformed JSON keep the canonical API error envelope and their HTTP status.
