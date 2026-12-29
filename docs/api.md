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

Public contact, security, DPO, and privacy responses apply overlay address
privacy: Tor shows only `tor.contact_email`, and I2P omits operator email
addresses. A contact review may show the visitor's submitted address only in
that submission's review page or JSON response.

## Server routes

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/server/healthz` | Public | Health status and dependency checks |
| `GET` | `/server/tracking.js` | Public, analytics consent required | Same-origin provider bootstrap for providers that need it; returns 404 without consent, when disabled, when the provider uses a direct external tag, or for Tor/I2P requests |
| `POST` | `/server/announcements/dismiss` | Public, CSRF protected | Dismiss one active dismissible announcement by `id`; sets the dismissal cookie and redirects to a safe same-origin page |
| `GET` | `/api/{api_version}/server/about` | Public | About content source, title, and format |
| `GET` | `/api/{api_version}/server/privacy` | Public | Privacy settings, cookies, data sharing, retention, tracking, and conditional CCPA status |
| `GET` | `/api/{api_version}/server/dpo` | Public | Data protection contact name, overlay-safe email, and request-resolved privacy URL |
| `GET`, `POST` | `/api/{api_version}/server/contact` | Public | Read the report form definition, including an overlay-safe abuse address, and submit a validated report |
| `GET` | `/api/{api_version}/server/terms` | Public | Localized Terms source, title, and format |
| `GET` | `/api/{api_version}/server/help` | Public | Public Help Markdown source and registered help pages |
| `GET` | `/api/{api_version}/server/help/mcp` | Public | JSON MCP connection help |
| `GET` | `/api/{api_version}/server/security` | Public | Public security contacts and reporting information with overlay-safe email addresses |
| `GET` | `/api/{api_version}/server/security/policy` | Public | Vulnerability disclosure policy |
| `GET` | `/api/{api_version}/server/security/thanks` | Public | Published researcher acknowledgements |
| `POST` | `/api/{api_version}/server/reports/{name}` | Public, rate-limited per IP | Anonymous CSP, NEL, deprecation, intervention, crash, default, or browser error report; responses are status-only: `204` accepted, `404` unknown name, `405` unsupported method (with `Allow: POST`), `415` unsupported media type, or `429` rate limited (with `Retry-After`) |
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

Server Admin invitation routes are mounted when the Server Admin panel is
available and require an administrator bearer token. The configured
`server.admin_path` supplies `{admin_path}`:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/{api_version}/server/{admin_path}/admins/invite` | Create an anonymous invite. Optional JSON fields are `expires_at` (future RFC 3339 UTC timestamp or `null`) and `max_uses` (default `1`, range `0`–`100`; `0` means unlimited). Returns `201` with the one-time `url`, `id`, `expires_at`, and `max_uses`. |
| `GET` | `/api/{api_version}/server/{admin_path}/admins/invites` | Paginated list of the caller's invitations with status and usage metadata. `page` defaults to `1`; `limit` defaults to `250` and is capped at `250`. Invite URLs and hashes are never returned. |
| `DELETE` | `/api/{api_version}/server/{admin_path}/admins/invites/{id}` | Revoke the caller's invitation. Another administrator's invitation returns `404`; the row is retained for history. |

Creation requires a public origin to build the invite URL. Invalid JSON or
expiry values return `400`; a missing public origin returns `503`.

Public reports accept only the registered report names and their matching
media types. Malformed report bodies using a supported media type still return
`204`; unsupported media types return status-only `415`, unknown names return
status-only `404`, unsupported methods return status-only `405`, and
rate-limited requests return status-only `429` with `Retry-After`. Reports are
sanitized and appended to the security or server log without database writes
or response-body reflection.

The autodiscovery success envelope contains `name`, `version`,
`api.current_version`, `urls`, the exposed `onion` and `i2p` addresses,
`cli_versions`, and `cli_min_version`. When the IDEA.md agent component is
enabled, it also contains `agent_versions` and `agent_min_version`. Each
published binary entry contains only `version` and `sha256`; the client
constructs the download path from the selected API version and platform.
`urls` lists public origins and never carries cluster membership or the
configured admin path.

`GET /api/{api_version}/cli/binaries/{filename}` streams an operator-provisioned
CLI binary. The server reads `version.txt` and `sha256.txt` from
`cli.binary_download.dir`, publishes only platform files whose current bytes
match the checksum, and returns `404` for missing, invalid, or mismatched files.
Downloads are public by default; setting `cli.binary_download.require_auth`
requires a bearer token. The server never builds or fetches these releases.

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

Avatar settings use the authenticated user or organization routes below. Uploads
accept multipart raster image data up to 2 MB; PNG, JPEG, GIF, BMP, WEBP, and ICO
are decoded and normalized to square PNG variants. External avatar URLs and SVG
uploads are rejected. The response returns `original`, `256`, `128`, `64`, and
`32` URLs. Uploaded files are served only after checking owner visibility and
membership; private files return 404 to unauthorized visitors. On Tor requests,
Gravatar URLs resolve to the built-in local default image.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/{api_version}/server/auth/register` | Public | Register an account; returns only `status: active` or `status: pending_verification` |
| `GET` | `/api/{api_version}/server/auth/check-name` | Public | Check username availability |
| `POST` | `/api/{api_version}/server/auth/login` | Public | Authenticate an admin or user; each successful login issues an independent 24-hour bearer token marked as a login token, or a five-minute partial token when MFA is required |
| `GET`, `POST` | `/api/{api_version}/server/auth/oidc/{provider}` and `/callback` | Public; enabled OIDC provider | Begin browser login with a short same-origin one-time handoff URL, then poll with only `request_id` for `202 pending` or a session token / MFA challenge; the server redirects the browser to the provider and keeps the one-time code server-side |
| `GET` | `/api/{api_version}/server/auth/ldap` | Public | List enabled LDAP providers |
| `POST` | `/api/{api_version}/server/auth/ldap/{provider}` | Public; enabled LDAP provider | Authenticate or begin browser username confirmation for a new identity |
| `POST` | `/api/{api_version}/server/auth/ldap/{provider}/exchange` | Public; enabled LDAP provider | Poll with only `request_id` for `202 pending` or a session token / MFA challenge; the one-time code stays server-side |
| `GET` | `/api/{api_version}/server/auth/saml` | Public | List enabled SAML providers |
| `GET`, `POST` | `/api/{api_version}/server/auth/saml/{provider}` and `/exchange` | Public; enabled SAML provider | Begin browser SAML login, then poll with only `request_id` for `202 pending` or a session token / MFA challenge; an expired request returns `410` |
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
| `POST` | `/api/{api_version}/server/{admin_path}/users` | Server Admin | Create a pending user and send or return a one-use activation link |
| `POST` | `/api/{api_version}/server/{admin_path}/{admin_username}/profile/password` | Own Server Admin bearer token | Change the caller's password with `current_password` and `new_password`; returns `204` and revokes the caller's browser sessions |
| `GET` | `/api/{api_version}/server/{admin_path}/security/locked-accounts` | Server Admin | List timed and permanent user/admin locks; each item has `kind`, `id`, `permanent`, and nullable `locked_until` |
| `DELETE` | `/api/{api_version}/server/{admin_path}/security/locked-accounts/{kind}/{id}` | Server Admin | Unlock a timed or permanently locked account and clear its failed-login history |
| `GET` | `/api/{api_version}/server/auth/activate/{token}` | Public activation token | Validate an activation link without consuming it |
| `POST` | `/api/{api_version}/server/auth/activate/{token}` | Public activation token | Set the initial password and activate the account |
| `GET`, `PATCH` | `/api/{api_version}/users` | Authenticated | Read or update the current account |
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/{api_version}/users/avatar` | Authenticated | Read avatar settings, upload a multipart raster image, select Gravatar or an existing upload, or reset to Gravatar |
| `GET` | `/uploads/avatars/{file}` | Public for public owners; otherwise authenticated owner or organization member | Serve one generated image variant after visibility and membership checks |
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
| `POST` | `/api/{api_version}/users/data/delete` | Authenticated | Queue account deletion after reauthentication with `confirm: true`, a 24-hour cooling period, and a one-time status capability; the `202` response revokes the current session and expires the owner cookie, and includes `Clear-Site-Data` when `web.headers.clear_site_data_on_account_delete` is enabled |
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
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/{api_version}/orgs/{slug}/avatar` | Organization member or administrator | Read avatar settings, upload a multipart raster image, select Gravatar or an existing upload, or reset to Gravatar |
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
| `POST` | `/api/{api_version}/users/domains/{domain}/web` | Authenticated | Switch only the web use on or off |
| `POST` | `/api/{api_version}/users/domains/{domain}/subdomains` | Authenticated | Switch subdomain coverage on or off |
| `POST` | `/api/{api_version}/users/domains/{domain}/target` | Authenticated | Assign an owned site or restore the user's main namespace |
| `GET`, `POST`, `DELETE` | `/api/{api_version}/orgs/{slug}/domains[/{domain}]` | Organization admin | Manage organization custom domains |
| `POST` | `/api/{api_version}/orgs/{slug}/domains/{domain}/verify` | Organization admin | Verify an organization custom domain |
| `POST` | `/api/{api_version}/orgs/{slug}/domains/{domain}/web` | Organization owner or admin | Switch only the web use on or off |
| `POST` | `/api/{api_version}/orgs/{slug}/domains/{domain}/subdomains` | Organization owner or admin | Switch subdomain coverage on or off |
| `POST` | `/api/{api_version}/orgs/{slug}/domains/{domain}/target` | Organization owner or admin | Assign an owned site or restore the organization's main namespace |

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
password-setting POST activates the account. Activation does not change the
account email verification state because a link may be disclosed to the
administrator when delivery is unavailable.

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
| `POST` | `/api/{api_version}/server/{admin_path}/backup/restore` | Start a verified backup restore; requires typed confirmation |

### Server backup restore

`POST /api/{api_version}/server/{admin_path}/backup/restore` requires the same
Server Admin authority as other admin mutations and a JSON request body with
`confirm: "RESTORE"` (case-sensitive). The request selects the backup with
`backup_file`. Before changing live files, the server verifies that the file
exists and is readable, checks the archive format and manifest, validates the
SHA-256 checksum, decrypts encrypted archives, and compares
`manifest.app_version` with the running version. A missing or incorrect
confirmation returns `400 VALIDATION_FAILED`; missing archive-password and
scheduled-backup-password fields return `400 VALIDATION_FAILED` and
`400 SCHEDULED_BACKUP_PASSWORD_REQUIRED`, respectively.

For a `.tar.gz.enc` archive, `password` is used only to decrypt and authenticate
that archive. `scheduled_backup_password` is a separate value for future
scheduled backups. Enter it explicitly even when it matches the archive
password; it is encrypted at rest and neither password is echoed or logged.
Restoring an unencrypted `.tar.gz` archive does not set a scheduled-backup
password. The server validates both passwords before touching live files.

A backup from a newer version is refused without changing files. A backup
from the same or an older version is eligible; for an older backup the
`202 Accepted` success envelope includes a warning with both versions and the
upcoming schema update. The restore runs asynchronously: the server enters
maintenance, returns `503` to ordinary requests while health reports
maintenance, stops its scheduler and writers, restores the archive, and
restarts itself in place. The initiating request returns `202` with the
standard success envelope. After restart, normal startup applies schema
migrations. A failed migration leaves the server in maintenance for its
self-healing retry path; it does not roll back the completed restore.

If the request omits an encrypted archive password, the response uses the
standard error envelope with `VALIDATION_FAILED`; if it omits the required
new scheduled-backup password, the code is
`SCHEDULED_BACKUP_PASSWORD_REQUIRED`. The confirmation must be supplied for
both encrypted and unencrypted archives.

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
| `GET`, `PATCH` | `/api/{api_version}/server/{admin_path}/web` | Server Admin token | Read or partially update `web.cors`, `healthz.root.enabled`, and the four `web.headers.clear_site_data_*` switches; GET also returns read-only well-known namespace entry metadata; saves use the effective configuration source and apply live |
| `GET` | `/api/{api_version}/server/{admin_path}/web/well-known` | Server Admin token | Read supported well-known entries with their source and status; this endpoint has no settings writer |
| `GET` | `/api/{api_version}/server/{admin_path}/web/well-known/preview/{name}` | Server Admin token | Preview a currently served well-known response; unsupported or absent entries return `404` |

The web settings PATCH accepts nested partial values, for example
`{ "web": { "cors": "fqdn", "headers": {
"clear_site_data_on_logout": false } }, "healthz": { "root": {
"enabled": true } } }`. Unknown fields and invalid values are rejected;
successful updates return the stored settings and emit one `config.updated`
audit event listing changed keys.

Well-known metadata lists the required `security.txt` and `llms.txt` entries and
only currently present feature-gated entries. Preview responses return the
entry name, public response status, content type, and exact response body; a
redirect preview also includes its `location`. To preview an active ACME
HTTP-01 challenge, use `name=acme-challenge` and supply its current token in
the `token` query parameter. The preview route removes authentication and
session headers before invoking the public handler.

The settings mirror exposes public Help content and the project MCP help
section. It also exposes `branding.content.terms`; edits are persisted to the
appropriate private area file and are used immediately by the corresponding
server-rendered page.

## Billing routes

Tenant billing endpoints are available below `/api/{api_version}/orgs/{slug}/billing`.
They use organization membership and billing policy checks. The matching
server-rendered pages are below `/orgs/{slug}/billing`.

Server Admin billing-plan endpoints are available below
`/api/{api_version}/server/{admin_path}/billing/plans` and require a Server
Admin API token. `GET` returns the plan catalogue; `POST` accepts the complete
plan object, including resource quotas, and returns `201 Created` with the
created plan. The
matching no-JavaScript form is `/server/{admin_path}/billing/plans`.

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

Support API routes are mounted below `/api/{api_version}/support`. The table
lists each method, path, access rule, purpose, and request-to-response summary.
Handlers enforce the listed role and ownership rules. Support pages use the
shared server-rendered shell and static assets under `/static/`; those assets
are not API routes. `GET
/api/{api_version}/support/chats` returns live-chat availability; starting or
reading a conversation uses separate chat routes.

| Method | Path | Access | Purpose | Request → response |
|---|---|---|---|---|
| `GET` | `/api/{api_version}/support` | Public or authenticated | Read support landing content | Empty body → rendered/negotiated support content |
| `POST` | `/api/{api_version}/support/bot-sessions` | Public or authenticated | Send support bot message | Message and session context → response and choices |
| `POST` | `/api/{api_version}/support/bot-sessions/{id}/feedback` | Session owner | Rate bot response | Rating → feedback result |
| `POST` | `/api/{api_version}/support/bot-sessions/{id}/escalations` | Session owner | Escalate to support | Issue details → ticket reference |
| `GET` | `/api/{api_version}/support/tickets` | Ticket owner or support agent | List tickets | Filters/page → ticket list |
| `GET` | `/api/{api_version}/support/tickets/{id}` | Ticket owner or support agent | Read ticket | Empty body → ticket and messages |
| `GET` | `/api/{api_version}/support/tickets/{id}/edit` | Ticket owner | Read ticket edit form data | Empty body → ticket draft |
| `POST` | `/api/{api_version}/support/tickets/{id}/draft` | Ticket owner | Save ticket draft | Draft fields → saved draft |
| `POST` | `/api/{api_version}/support/tickets/{id}` | Ticket owner | Submit ticket | Subject/category/body → ticket |
| `POST` | `/api/{api_version}/support/tickets/{id}/messages` | Ticket owner | Reply to ticket | Message → appended message |
| `POST` | `/api/{api_version}/support/tickets/{id}/close` | Ticket owner | Close ticket | Empty body → updated ticket |
| `POST` | `/api/{api_version}/support/tickets/{id}/reopen` | Ticket owner | Reopen ticket | Empty body → updated ticket |
| `POST` | `/api/{api_version}/support/tickets/{id}/attachments` | Ticket owner or support agent | Upload attachment | Multipart file → attachment metadata |
| `GET` | `/api/{api_version}/support/attachments/{id}` | Attachment owner or support agent | Download attachment | Empty body → file |
| `GET` | `/api/{api_version}/support/chats` | Public or authenticated | Read live chat availability | Empty body → availability details |
| `POST` | `/api/{api_version}/support/chats` | Public or authenticated | Start chat | Initial message → chat |
| `GET` | `/api/{api_version}/support/chats/{id}` | Chat participant or support agent | Read chat | Empty body → chat and messages |
| `POST` | `/api/{api_version}/support/chats/{id}/messages` | Chat participant or support agent | Send chat message | Message → appended message |
| `POST` | `/api/{api_version}/support/chats/{id}/close` | Chat participant or support agent | Close chat | Empty body → updated chat |
| `GET` | `/api/{api_version}/support/kb` | Public | List knowledge-base articles | Search/page → article list |
| `GET` | `/api/{api_version}/support/kb/{slug}` | Public | Read knowledge-base article | Empty body → article |
| `POST` | `/api/{api_version}/support/kb/{slug}/feedback` | Public or authenticated | Rate article | Rating → feedback result |
| `GET` | `/api/{api_version}/support/agents/queue` | Support agent; moderate | Read ticket queue | Filters/page → queue |
| `GET` | `/api/{api_version}/support/agents/metrics` | Support agent; moderate | Read support metrics | Period → aggregate metrics |
| `GET` | `/api/{api_version}/support/agents/support-mode` | Support agent; moderate | Read support mode | Empty body → mode state |
| `POST` | `/api/{api_version}/support/agents/support-mode/enter` | Support agent; moderate | Enter support mode | Reason → mode state |
| `POST` | `/api/{api_version}/support/agents/support-mode/exit` | Support agent; moderate | Exit support mode | Empty body → mode state |
| `GET` | `/api/{api_version}/support/agents/tickets/{id}` | Support agent; moderate | Read assigned ticket | Empty body → ticket |
| `POST` | `/api/{api_version}/support/agents/tickets/{id}/claim` | Support agent; moderate | Claim ticket | Empty body → ticket |
| `POST` | `/api/{api_version}/support/agents/tickets/{id}/assign` | Support agent; moderate | Assign ticket | Agent ID → ticket |
| `POST` | `/api/{api_version}/support/agents/tickets/{id}/messages` | Support agent; moderate | Reply to ticket | Message → appended message |
| `POST` | `/api/{api_version}/support/agents/tickets/{id}/status` | Support agent; moderate | Change ticket status | Status → ticket |
| `GET` | `/api/{api_version}/support/agents/chats` | Support agent; moderate | List agent chats | Filters/page → chat list |
| `GET` | `/api/{api_version}/support/agents/chats/{id}` | Support agent; moderate | Read agent chat | Empty body → chat |
| `POST` | `/api/{api_version}/support/agents/chats/{id}/accept` | Support agent; moderate | Accept chat | Empty body → chat |
| `POST` | `/api/{api_version}/support/agents/chats/{id}/messages` | Support agent; moderate | Reply in chat | Message → appended message |
| `POST` | `/api/{api_version}/support/agents/chats/{id}/close` | Support agent; moderate | Close agent chat | Empty body → chat |
| `POST` | `/api/{api_version}/support/agents/chats/{id}/escalate` | Support agent; moderate | Escalate chat | Escalation details → ticket reference |
| `GET` | `/api/{api_version}/support/agents/articles` | Support agent; moderate | List knowledge-base articles | Filters/page → article list |
| `POST` | `/api/{api_version}/support/agents/articles` | Support agent; moderate | Create knowledge-base article | Article fields → article |
| `GET` | `/api/{api_version}/support/agents/articles/{id}/edit` | Support agent; moderate | Read article edit data | Empty body → article |
| `POST` | `/api/{api_version}/support/agents/articles/{id}` | Support agent; moderate | Update article | Article fields → updated article |
| `POST` | `/api/{api_version}/support/agents/articles/{id}/status` | Support agent; moderate | Change article status | Status → article |
| `GET` | `/api/{api_version}/support/agents/canned-responses` | Support agent; moderate | List canned responses | Empty body → response list |
| `POST` | `/api/{api_version}/support/agents/canned-responses` | Support agent; moderate | Create canned response | Response fields → response |
| `PUT` | `/api/{api_version}/support/agents/canned-responses/{id}` | Support agent; moderate | Update canned response | Response fields → updated response |
| `POST` | `/api/{api_version}/support/agents/canned-responses/{id}/delete` | Support agent; moderate | Delete canned response | Empty body → success |
| `GET` | `/api/{api_version}/support/admin` | Support administrator; moderate | Read support administration page data | Empty body → settings summary |
| `POST` | `/api/{api_version}/support/admin/settings` | Support administrator; moderate | Update support settings | Settings fields → updated settings |
| `POST` | `/api/{api_version}/support/admin/sla-policies` | Support administrator; moderate | Manage SLA policies | Policy fields → policy |
| `POST` | `/api/{api_version}/support/admin/departments` | Support administrator; moderate | Manage departments | Department fields → department |
| `POST` | `/api/{api_version}/support/admin/categories` | Support administrator; moderate | Manage ticket categories | Category fields → category |
| `POST` | `/api/{api_version}/support/admin/agents` | Support administrator; moderate | Manage support agents | Agent fields → agent |
| `POST` | `/api/{api_version}/support/admin/canned-responses` | Support administrator; moderate | Manage canned responses | Response fields → response |
| `GET` | `/api/{api_version}/support/admin/reports/{name}` | Support administrator; moderate | Read report | Period/filter query → report data |

## Managed database routes

Managed database endpoints are available to signed-in users and organization
members. The table includes engine catalogues and version lists as well as
instance operations. The server resolves tenant ownership from the authenticated
account and organization path; callers cannot select a tenant in the request
body. The request-to-response column summarizes each operation; the generated
OpenAPI document provides the concrete JSON field schemas and error responses.

| Method | Path | Access | Purpose | Request → response |
|---|---|---|---|---|
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}` | Organization member; writes require organization admin | Destroy a managed database instance | `{ "confirm": true }` → success |
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}` | Organization member; writes require organization admin | Delete a database backup | Empty body → success |
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases/{name}` | Organization member; writes require organization admin | Drop a database | `{ "confirm": true }` → success |
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas/{replica}` | Organization member; writes require organization admin | Remove a database replica | Empty body → success |
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}` | Organization member; writes require organization admin | Drop a database user | Empty body → success |
| `DELETE` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants/{database}` | Organization member; writes require organization admin | Revoke database access | Empty body → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}` | Authenticated tenant | Destroy a managed database instance | `{ "confirm": true }` → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}/backups/{backup}` | Authenticated tenant | Delete a database backup | Empty body → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}/databases/{name}` | Authenticated tenant | Drop a database | `{ "confirm": true }` → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}/replicas/{replica}` | Authenticated tenant | Remove a database replica | Empty body → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}/users/{username}` | Authenticated tenant | Drop a database user | Empty body → success |
| `DELETE` | `/api/{api_version}/users/database-instances/{id}/users/{username}/grants/{database}` | Authenticated tenant | Revoke database access | Empty body → success |
| `GET` | `/api/{api_version}/orgs/{slug}/database-engines` | Organization member; writes require organization admin | List managed database engines or versions | Engine → supported versions and capabilities |
| `GET` | `/api/{api_version}/orgs/{slug}/database-engines/{engine}/versions` | Organization member; writes require organization admin | List managed database engines or versions | Engine → supported versions and capabilities |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances` | Organization member; writes require organization admin | List or create managed database instances | Filters → instance list |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}` | Organization member; writes require organization admin | Read or delete a managed database instance | Empty body → instance or operation result |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups` | Organization member; writes require organization admin | List database backups | Empty body → backup list |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases` | Organization member; writes require organization admin | List databases in an instance | Empty body → database list |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/health` | Organization member; writes require organization admin | Probe database instance health | Empty body → health result |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas` | Organization member; writes require organization admin | List database replicas | Empty body → replica list |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/upgrade-path` | Organization member; writes require organization admin | List available database upgrades | Empty body → compatible versions |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/usage` | Organization member; writes require organization admin | Read database instance usage | Empty body → usage and limits |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users` | Organization member; writes require organization admin | List database users | Empty body → user list |
| `GET` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/connection` | Organization member; writes require organization admin | Read a masked database connection descriptor | Empty body → masked descriptor |
| `GET` | `/api/{api_version}/users/database-engines` | Authenticated tenant | List managed database engines or versions | Engine → supported versions and capabilities |
| `GET` | `/api/{api_version}/users/database-engines/{engine}/versions` | Authenticated tenant | List managed database engines or versions | Engine → supported versions and capabilities |
| `GET` | `/api/{api_version}/users/database-instances` | Authenticated tenant | List or create managed database instances | Filters → instance list |
| `GET` | `/api/{api_version}/users/database-instances/{id}` | Authenticated tenant | Read a managed database instance | Empty body → instance |
| `GET` | `/api/{api_version}/users/database-instances/{id}/backups` | Authenticated tenant | List database backups | Empty body → backup list |
| `GET` | `/api/{api_version}/users/database-instances/{id}/databases` | Authenticated tenant | List databases in an instance | Empty body → database list |
| `GET` | `/api/{api_version}/users/database-instances/{id}/health` | Authenticated tenant | Probe database instance health | Empty body → health result |
| `GET` | `/api/{api_version}/users/database-instances/{id}/replicas` | Authenticated tenant | List database replicas | Empty body → replica list |
| `GET` | `/api/{api_version}/users/database-instances/{id}/upgrade-path` | Authenticated tenant | List available database upgrades | Empty body → compatible versions |
| `GET` | `/api/{api_version}/users/database-instances/{id}/usage` | Authenticated tenant | Read database instance usage | Empty body → usage and limits |
| `GET` | `/api/{api_version}/users/database-instances/{id}/users` | Authenticated tenant | List database users | Empty body → user list |
| `GET` | `/api/{api_version}/users/database-instances/{id}/users/{username}/connection` | Authenticated tenant | Read a masked database connection descriptor | Empty body → masked descriptor |
| `PATCH` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/limits` | Organization member; writes require organization admin | Update database instance resource limits | Limits → updated instance |
| `PATCH` | `/api/{api_version}/users/database-instances/{id}/limits` | Authenticated tenant | Update database instance resource limits | Limits → updated instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances` | Organization member; writes require organization admin | List or create managed database instances | Engine, name, version, and limits → created instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups` | Organization member; writes require organization admin | Create a database backup | Optional database name → backup metadata |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}/restore` | Organization member; writes require organization admin | Restore a database backup | `{ "confirm": true }` → success |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases` | Organization member; writes require organization admin | Create a database | Name and optional owner → database |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas` | Organization member; writes require organization admin | Create a database replica | Replica name → replica |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/restart` | Organization member; writes require organization admin | Start, stop, or restart a database instance | Action parameters → updated instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/start` | Organization member; writes require organization admin | Start, stop, or restart a database instance | Action parameters → updated instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/stop` | Organization member; writes require organization admin | Start, stop, or restart a database instance | Action parameters → updated instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/upgrade` | Organization member; writes require organization admin | Upgrade a database instance | Target version → updated instance |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users` | Organization member; writes require organization admin | Create a database user | Username, database, and grant → user |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/reveal` | Organization member; writes require organization admin | Reveal a database credential once | Empty body → one-time credential |
| `POST` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/rotate` | Organization member; writes require organization admin | Rotate a database user password | Empty body → one-time credential |
| `POST` | `/api/{api_version}/users/database-instances` | Authenticated tenant | List or create managed database instances | Engine, name, version, and limits → created instance |
| `POST` | `/api/{api_version}/users/database-instances/{id}/backups` | Authenticated tenant | Create a database backup | Optional database name → backup metadata |
| `POST` | `/api/{api_version}/users/database-instances/{id}/backups/{backup}/restore` | Authenticated tenant | Restore a database backup | `{ "confirm": true }` → success |
| `POST` | `/api/{api_version}/users/database-instances/{id}/databases` | Authenticated tenant | Create a database | Name and optional owner → database |
| `POST` | `/api/{api_version}/users/database-instances/{id}/replicas` | Authenticated tenant | Create a database replica | Replica name → replica |
| `POST` | `/api/{api_version}/users/database-instances/{id}/restart` | Authenticated tenant | Restart a database instance | Empty body → updated instance |
| `POST` | `/api/{api_version}/users/database-instances/{id}/start` | Authenticated tenant | Start a database instance | Empty body → updated instance |
| `POST` | `/api/{api_version}/users/database-instances/{id}/stop` | Authenticated tenant | Stop a database instance | Empty body → updated instance |
| `POST` | `/api/{api_version}/users/database-instances/{id}/upgrade` | Authenticated tenant | Upgrade a database instance | Target version → updated instance |
| `POST` | `/api/{api_version}/users/database-instances/{id}/users` | Authenticated tenant | Create a database user | Username, database, and grant → user |
| `POST` | `/api/{api_version}/users/database-instances/{id}/users/{username}/reveal` | Authenticated tenant | Reveal a database credential once | Empty body → one-time credential |
| `POST` | `/api/{api_version}/users/database-instances/{id}/users/{username}/rotate` | Authenticated tenant | Rotate a database user password | Empty body → one-time credential |
| `PUT` | `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants` | Organization member; writes require organization admin | Grant or revoke database access | Database and grant → updated grants |
| `PUT` | `/api/{api_version}/users/database-instances/{id}/users/{username}/grants` | Authenticated tenant | Grant or revoke database access | Database and grant → updated grants |

## Tenant hosting routes

Hosting routes are mounted for each signed-in user and organization member at
`/api/{api_version}/users/...` and
`/api/{api_version}/orgs/{slug}/...`. Organization writes require an
administrator or owner; members may read tenant hosting data. The server
resolves tenant identity from the session and organization membership rather
than accepting a tenant ID from the request.

| Methods | Path suffix | Purpose |
|---|---|---|
| `GET`, `POST` | `/hosting/domains` | List claimed domains or start TXT-record ownership verification at `_verify.{domain}` |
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
scope; they can only register, poll their own policy, download a verified
agent release, and send data for their own agent. The binary route is
`GET {owner_base}/agent/binaries/{filename}` and requires an agent bearer token.
The server validates operator-provisioned files in `{data_dir}/agent/` against
the shared version and SHA-256 manifest and returns `404` for missing or
mismatched assets. Registration returns the server's Ed25519 public key and key ID;
the private key is generated on first use, stored encrypted in `secrets.yml`,
and shared through cluster secret synchronization. The generated OpenAPI
document lists the exact methods, schemas, and response envelopes for the
configured server.

Registration and heartbeat bodies include `interval_seconds`. Heartbeats also
include `update_available`, `update_required`, and `policy_state`; the server
persists them for the owner-scoped agent detail page. Policy state and metric
recency also contribute to the agent health state. An agent below the
advertised minimum pauses collection while continuing heartbeats.
On a transition to a required version, the server creates an admin Notification
Center warning linked to that agent's detail page.

`POST {owner_base}/report` accepts `{"samples": [...]}` with 1–1,000
collection-cycle samples, ordered oldest first. Each sample includes an RFC 3339
UTC `recorded_at` value and the metric fields; `custom_metrics` is optional.
The server stores one metric row per sample and rejects an oversized or invalid
batch without storing any of it. The agent persists samples in
`{data_dir}/db/agent.db` while offline, drops the oldest samples when
`collection.buffer_size` is exceeded, and sends batches no larger than
`collection.batch_size` after reconnection. Before replacing its executable, it
flushes the queue within `server.timeout`; a failed flush prevents replacement.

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
