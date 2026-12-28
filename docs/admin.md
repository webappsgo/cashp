# Admin Panel

The server-rendered administration panel lives at
`/server/{admin_path}`. `server.admin_path` selects the path segment; the
default is `administration`. Panel pages use server-side Go templates and remain
usable without JavaScript.

## First run and sign-in

On first start, the server bootstraps the primary administrator if none exists.
The setup token's plaintext is disclosed once only on an interactive operator
TTY; the server stores only its SHA-256 hash. When no secure TTY is available,
the hash remains pending until root rotates the token with
`cashp --maintenance setup-token` from an interactive TTY. Enter the token at
`/server/{admin_path}/setup`. Redeeming it does not consume it: it remains valid
until setup completes, so the wizard can resume after a restart. After setup,
sign in at the shared
`/server/auth/login` page. Unauthenticated requests to the panel redirect to
that form. Admins with TOTP continue through the shared `/server/auth/2fa`
form using a short-lived, single-use partial session before an admin session
is created. Protected panel pages
require an administrator session, and state-changing forms require CSRF
validation. The initial setup-token entry form at
`/server/{admin_path}/setup` is the exception: it carries only the setup token,
which is itself the credential, and no cookie exists yet. Every later setup
form includes both the setup token and a CSRF field. Debug mode does not bypass
authentication.

## Primary administrator recovery

For a forgotten primary-admin password or API profile token, run
`cashp --maintenance setup` as root, select `credentials`, and type the
confirmation shown by the command. Enter the resulting one-time token at
`/server/{admin_path}/setup`. The recovery page replaces the primary admin's
password and profile token, then revokes that account's browser sessions. It
preserves the account ID, username, email, MFA, user accounts, and configuration.
The new profile token is shown once after recovery.

After restoring a backup to a new server, the restore command creates a
`restore` recovery marker and shows its token once on an interactive operator
TTY. The primary administrator enters it at the same setup page. This revokes
existing browser sessions but keeps the account, password, MFA, and API token;
the administrator signs in again with the existing credentials. If root later
selects `credentials` while that restore marker is pending, the replacement
marker retains the restore-verification requirement. Completing recovery then
records both `admin.credentials_recovered` and `admin.restore_verified` with
the same recovery reference before removing the marker.

To clear the primary admin's MFA instead, select `mfa`; this preserves the
password and API tokens and requires the separate typed confirmation. To
rotate a pending first-run or recovery token, use
`cashp --maintenance setup-token` from an interactive TTY.

Setup Step 5, **Optional Services**, lets the operator enable direct HTTPS and
Let's Encrypt. These controls update `ssl.enabled` and
`ssl.letsencrypt.enabled`; they do not collect certificate paths. PART 34
features are active because `SPEC.md` requires them, not through a setup toggle.
With HTTPS and Let's Encrypt enabled, the ACME client can issue or renew a
certificate at runtime. Configure certificate sources on the TLS settings
page before enabling HTTPS. See the
[configuration reference](configuration.md#tls) for the TLS keys and
certificate lookup behavior.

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
security, network services, moderation, invites, cluster nodes, public page
content, and database connection settings. The Pages settings edit the public
Help Markdown and project-specific
MCP guide section in `server.d/pages.yml`, and the Terms editor writes
`branding.content.terms` to `server.d/branding.yml`. The Terms page
can be reset to its built-in United States text. The
running server's route list and settings schema are authoritative for the
configured build.

The Locked Accounts page at `/server/{admin_path}/security/locked-accounts`
lists timed and permanent user or administrator locks. An administrator can
unlock an account with its CSRF-protected form; this clears its lockout counter,
failure history, and permanent-lock row. The authenticated API exposes the same
inventory and unlock action. Accounts locked by repeated failures remain
accessible from an allowlisted IP.

The Tor page at `/server/{admin_path}/network/tor` provides the
`tor.enabled` toggle (enabled by default), hidden-service address, and status.
I2P controls are at `/server/{admin_path}/network/i2p`; see
[Tor and I2P settings](configuration.md#main-settings) for their defaults.
The network page edits listener address and port plus `proxy.trusted` and
`proxy.ip_header`. Trusted entries accept IP addresses and CIDRs only. The
authenticated API mirrors this page at
`/api/{api_version}/server/{admin_path}/network` with `GET` and `PATCH`;
trusted proxy changes apply immediately, while listener address or port
changes require a restart.

### Restore from a server backup

Use the server-rendered Backups page to select a backup and review its
preflight before confirming the restore. The server checks that the archive
exists and is readable, validates its format and manifest, verifies its
SHA-256 checksum, and decrypts encrypted archives with the supplied archive
password. A backup from a newer application version is refused before any
live files are changed. An older backup is allowed; the page shows both
versions and warns that the schema will be updated at startup before asking
for confirmation.

The destructive confirmation is the exact, case-sensitive word `RESTORE`.
Encrypted archives require two distinct password inputs: the archive password
authenticates and decrypts that archive, while `scheduled_backup_password`
sets the password for future scheduled backups. The future-backup password is
entered separately even if it is the same as the archive password, is stored
encrypted at rest, and is never echoed or logged. An unencrypted archive does
not change the scheduled-backup password.

After confirmation, the page renders a JavaScript-free **Restoring** response
with a meta refresh. The server enters maintenance, returns `503` to ordinary
requests while health reports maintenance, stops its scheduler and writers,
restores the verified archive, and restarts itself in place. The page reloads
until the restarted server responds; this restore action returns `202` rather
than the usual admin-form redirect.

The Database page at `/server/{admin_path}/database` edits the next-start
connection configuration. It shows the selected driver, accepts driver-specific
connection fields, and uses write-only password and libSQL token inputs. A
blank secret preserves the stored value. **Test Connection** checks the
submitted settings without saving them; **Save** validates and writes them and
reports that a restart is required. Saving does not migrate data or replace the
database used by the running process. The API mirror is documented in the
[server administration API routes](api.md#server-administration-routes).

The Web settings page at `/server/{admin_path}/web` configures CORS origins,
the optional root `/healthz` alias, and the four Clear-Site-Data switches.
Origins are comma-separated; `*` is the default, and an empty value disables
CORS headers. Values are saved to the effective configuration source and take
effect without a restart. The matching GET/PATCH API is
`/api/{api_version}/server/{admin_path}/web`; it accepts partial updates for
`web.cors`, `healthz.root.enabled`, and `web.headers.clear_site_data_*`.
Browser logout, password-change, session-revocation, and token revoke/rotate
responses follow their configured Clear-Site-Data switches. The
`executionContexts` directive applies only to browser token revoke/rotate
responses when enabled; bearer API token deletion does not send this header.
The read-only `/server/{admin_path}/web/well-known` page lists the required
`security.txt` and `llms.txt` entries plus currently present feature-gated
entries, their active source, and their tier. The source identifies the
data-directory override, generated security configuration, generated mounted
routes, stored public key, or dynamic handler that serves that entry. Its GET
form previews the exact public response without JavaScript; unsupported or
unavailable entries are reported as unavailable. API metadata and
token-specific preview routes are documented in the
[server administration API routes](api.md#server-administration-routes).

The URL Detection page at `/server/{admin_path}/url` controls trusted-proxy
host learning and `server.public_origin`, the fixed origin used for account
activation links. Clearing the origin restores the configured-domain
fallback. Detected hosts and the inferred wildcard are read-only. Changes
take effect immediately and are recorded in the audit log. The page warns when
links without a request would use HTTP and no fixed public origin is set.

The Announcements page at `/server/{admin_path}/announcements` edits the
site-wide notice toggle and complete message list. Each message has a unique
ID, supported severity type, title, body, optional RFC 3339 start/end times,
and a dismissible toggle. Saving replaces the list, writes the setting to its
current config source, takes effect immediately, and records a
`config.updated` audit event. Public pages render active messages server-side;
visitors dismiss an eligible notice with its no-JavaScript, CSRF-protected
form.

Feature-dependent panel sections also cover billing, user and organization
moderation, user invitations, identity providers, metrics and compliance,
blocklists, allowlists, locked accounts, GeoIP, and Tor and I2P controls. A
section appears only when its feature is enabled.

When billing is enabled, `/server/{admin_path}/billing/plans` lists the plan
catalogue and provides a CSRF-protected, no-JavaScript form to create plans,
including their resource quotas. The matching `GET` and `POST` API routes are
under `/api/{api_version}/server/{admin_path}/billing/plans` and require a
Server Admin API token. Plan quotas may set resource limits; they cannot turn
off product features.

### Support administration

The support administration page is `/support/admin`. It requires a Server
Admin account with support mode enabled. The page manages the support settings,
priority-based first-response and resolution targets, departments, the ticket
category tree, support-agent profiles and concurrent-chat limits, and shared
system or department canned responses. Its report selector displays the
selected support report on the same server-rendered page. Changes are submitted
through CSRF-protected forms and stored in the application database; they do
not use environment variables. The support administrator API mirrors these
operations below `/api/{api_version}/support/admin`; see the
[support API routes](api.md#support-routes).

The Security page shows the operator token masked and offers explicit
regeneration. Regeneration reauthenticates with the current session method,
requires the configured second factor, revokes sessions authenticated with the
previous operator token, and displays the replacement once. The
`/server/{admin_path}/security/encryption` page shows the encryption-key
version and last rotation. Its rotation form, and the installation-secret
rotation form on the Security Keypair page, require the administrator password,
the exact word `ROTATE`, a 10–500 character reason, and a second factor when
enabled. Both use the shared rotation service and record the actor and reason
in the audit history.

The User Invites page at `/server/{admin_path}/users/invites` creates a
single-use invite bound to an administrator-selected username and role, and
keeps the invite code visible for one page load. Its matching API supports
listing, creation, details, and revocation. Invitees validate and accept the
code at `/server/auth/invite/user/{token}`; public self-registration remains
controlled separately by `user.registration.mode`.

When billing is enabled, `/server/{admin_path}/billing/plans` lists the plan
catalogue and provides a CSRF-protected form to create a plan with resource
quotas. The matching API is available at
`/api/{api_version}/server/{admin_path}/billing/plans` and requires a Server
Admin API token. Quotas may limit resource quantities but cannot disable
features.

Runtime IP defense is managed at `/server/{admin_path}/security/blocked-ips`
and `/server/{admin_path}/security/allowlist`. The blocked-address page lists
active blocks and retained history, supports manual temporary or permanent
blocks, bulk release, expiry cleanup, and CSV or JSON export. Address details
show related audit events. The allowlist page distinguishes configuration
entries from administrator-managed entries; adding a trusted range releases
covered active blocks. Allowlisted requests still pass authentication. The
matching authenticated API routes are under
`/api/{api_version}/server/{admin_path}/security/blocked-ips` and
`/security/allowlist`.

Regular-user roles are managed at `/server/{admin_path}/users/roles`. The page
lists the built-in `admin`, `moderator`, and `user` roles and any custom roles,
and provides a no-JavaScript form to create custom roles using only `read`,
`write`, `delete`, and `moderate`. Built-in role permissions are fixed. A
custom role can be renamed or edited; deleting it requires typing its name and
selecting a replacement role, and reassigns its users in the same transaction.
Role definitions from `user.roles` seed missing role records once;
database edits are retained across restarts.

The compliance dashboard at `/server/{admin_path}/compliance` shows all eleven
compliance standards and provides CSRF protected, no-JavaScript enable/disable
forms. All standards start disabled. The dashboard also lists active and
retained export and deletion requests using opaque subject references, plus
links to breach records. It does not expose export contents, capability hashes,
or filesystem paths. A standard change updates the configuration file that
supplies that setting and records an audit event; the API exposes the same
states at `/api/{api_version}/server/{admin_path}/compliance/standards`.
Deletion requests remain `processing` until the users.db transaction,
registered server.db cleanup, and queued export or attachment file cleanup
finish. Cleanup retries are bounded; a failed cleanup remains visible as a
failed request with a stable error code.
The Reports section queues an immutable compliance snapshot. It shows the
queued or processing state and provides a download link when generation is
complete; the snapshot contains the evaluated standards, scores, controls,
evidence references, and findings. Reports are downloaded from
`/server/{admin_path}/compliance/report/{report_id}`.

Breach management is available at
`/server/{admin_path}/compliance/breaches`. Server Admins can record a breach,
advance its lifecycle, inspect the append-only timeline and aggregate
notification counts, and download JSON or Markdown authority report drafts.
User identities and email addresses are never shown in breach pages or report
downloads. User notices are sent only after the notification action is
requested; authority report downloads do not send anything.

Server Admins can create a regular user through
`POST /api/{api_version}/server/{admin_path}/users`; its optional `role` is a
configured regular-user role slug and defaults to `user`. The user chooses their
initial password through `/server/auth/activate/{token}`. The API sends the
one-use link when SMTP is active and returns the link only when delivery is
unavailable; the token expires after 24 hours. See the
[API reference](api.md#account-and-organization-routes) and
[origin configuration](configuration.md#main-settings) for details.

## Organization moderation

When multi-user accounts are enabled, Server Admins can review accounts at
`/server/{admin_path}/moderation/users`. The list supports search and status
filters and shows masked email addresses. The detail page shows the user's
role, account state, recent login events, and daily API activity without
credentials or full IP addresses. Administrators can disable or enable an
account, revoke its sessions, change its role, send a password-reset link,
disable its second factor, or schedule deletion after typing the username and
providing a reason. Account deletion is refused while the user owns an
organization. The corresponding API is documented in the
[account and organization API reference](api.md#account-and-organization-routes).

When organizations are enabled, Server Admins can review organizations at
`/server/{admin_path}/moderation/orgs`. The list supports status and name/slug
filters and paginates results; it shows aggregate member counts, never member
emails or private profile fields. The detail page at
`/server/{admin_path}/moderation/orgs/{slug}` shows the organization's status,
visibility, description, owner identifier, timestamps, and aggregate member
count. Server Admins can disable or re-enable an organization, which blocks or
restores member access and writes without deleting its data.

Deleting an organization requires typing its slug and giving a 10–500 character
reason. Deletion immediately blocks access and schedules permanent removal of
the organization and its owned data after 30 days; the audit record retains a
slug snapshot. The Server Admin panel does not manage organization members or
roles. Creation is available at `/server/{admin_path}/moderation/orgs/new`
unless `org.creation.mode` is `disabled`; in `invite` mode, users can also
create organizations with an admin-issued creation code. The creation-code
page is `/server/{admin_path}/moderation/orgs/invites`. Codes are listed without
their secret values, shown once when issued, and stored only as SHA-256 hashes.
These pages and actions require an administrator session, and every mutation
uses a CSRF-protected HTML form. The matching bearer-token API is documented in
the [account and organization API reference](api.md#account-and-organization-routes).

The logs and audit pages use GET filters for category and search text. Filtered
views can be bookmarked and paged while retaining their query. The results use
a horizontally scrollable table; empty searches identify the query and link
back to the unfiltered log view. The same page provides no-JavaScript forms
for the per-kind log formats, access-log custom patterns, and remote syslog
settings. Changes are validated, written to the effective configuration and
applied without restarting the server. The format test renders one fixed
sample line and does not write to a log or contact a remote sink. Each log
kind has a filtered export link; API clients can also specify `format`,
`since`, `until`, `q`, and `limit` on the corresponding export route. Exports
are streamed, capped at 100 MiB, and recorded in the audit log. See the
[API reference](api.md) and [security guide](security.md#log-formats-and-fail2ban)
for the machine-readable contracts and Fail2ban integration. The settings
API is `GET` and `PATCH /api/{api_version}/server/{admin_path}/logs/settings`;
its response contains the nested `log` settings object and `allowed_types`, and
partial updates use the corresponding nested `log` object. `log.compress` is
included. `POST /api/{api_version}/server/{admin_path}/logs/test-format`
accepts `kind`, `type`, and optional `custom`, and returns those values with
the fixed sample without writing to a sink. The Fail2ban page is
`/server/{admin_path}/logs/security/fail2ban`; the page links to its generated
filter and jail downloads. The API generator is
`GET /api/{api_version}/server/{admin_path}/logs/security/fail2ban`; add
`?part=filter` or `?part=jail` to download one generated file.

Each administrator has a private notification center at
`/server/{admin_path}/{admin_username}/notifications` and delivery preferences
at `/server/{admin_path}/{admin_username}/notifications/preferences`. The
center supports marking individual notifications or all notifications read,
and clearing that administrator's center; security events remain in the audit
history. Notification preferences control the in-app and email events for the
signed-in administrator.

The admin header bell shows the signed-in administrator's unread count and up
to five recent notifications. Its no-JavaScript dropdown can mark all read;
selecting an item marks it read and opens its related in-app page. The center
also supports clearing notifications after the administrator confirms `CLEAR`.

Privacy and consent settings have a dedicated page at
`/server/{admin_path}/privacy`. It edits the consent notice, policy link and
version, button labels and position, which cookie categories are offered,
data-sale disclosure, sharing conditions, retention text and choices, the
operator-authored privacy extension, and third-party service disclosures.
Cookie-category descriptions come from translated locale catalogs and are
not editable. Saves are validated server-side, written to the effective
supplying configuration file or the applicable configuration database,
applied to public pages immediately, and recorded in the audit log. A banner
preview uses the current saved settings.

Analytics providers are configured separately at
`/server/{admin_path}/tracking`. The page validates the provider ID and URL,
shows the URL field only when that provider supports a self-hosted endpoint,
tests self-hosted URL reachability, and displays a preview of the generated
script. Changes apply to public pages immediately. Provider scripts run only
after analytics consent and are suppressed for Tor and I2P requests.
The privacy and preferences pages also report when an honored browser signal
is active: Global Privacy Control opts out of sale and sharing, while Do Not
Track is honored only when the operator enables it. Either signal disables
analytics; preference cookies remain subject to the visitor's consent.

The Security section also contains the coordinated-disclosure report queue at
`/server/{admin_path}/security/reports`. Administrators can filter and review
encrypted reports, update status and severity, and record researcher-facing
comments and disclosure dates. Viewing a report decrypts its contents and is
recorded in the audit history. The reporter receives status notifications when
outgoing mail is available.

The panel's administrator list does not expose other administrators'
credentials or private profile details. The primary administrator cannot be
removed through the panel. An administrator's profile is the only place to
issue, regenerate, or adopt its profile token. Regeneration keeps that
token's scope and expiry and leaves other tokens unchanged. Adoption requires
an active, unexpired, non-agent token belonging to the same administrator;
the token value is not displayed by adoption. The Security → API Tokens page
only lists, rotates, and revokes that administrator's tokens. Newly issued
token plaintext is shown once in the no-store `200` response to its creating
or regeneration POST; no delivery record is created. Its SHA-256 hash and
nonrecoverable display metadata are stored.
Token lists show the type prefix, a masked body, and the final four characters;
the prefix and final four characters are display metadata and cannot recover
the token.

The profile password form posts to
`/server/{admin_path}/{admin_username}/profile/password`. It requires the
current password, matching new-password entries, and the configured password
policy; successful changes are audited and revoke the administrator's other
sessions. The matching authenticated API endpoint accepts `current_password`
and `new_password` at
`/api/{api_version}/server/{admin_path}/{admin_username}/profile/password` and
returns `204 No Content` on success.

Each administrator can create anonymous invitations from the page at
`/server/{admin_path}/admins`; its form posts to
`/server/{admin_path}/admins/invite`. It accepts an optional future RFC 3339
expiration time and a maximum-use count from `0` through `100` (default `1`;
`0` means unlimited). It does not collect the invitee's identity. The generated
link is shown once in the no-store `200` POST response, and only its SHA-256
token hash is stored. The POST does not redirect and creates no delivery
record.
The page lists only invitations created by the signed-in administrator;
revoking one uses a CSRF-protected form and retains the invitation record for
audit. The invite action is POST-only; GET answers `405`.
The matching bearer API uses these routes:

- `POST /api/{api_version}/server/{admin_path}/admins/invite` creates an invitation and returns its one-time URL.
- `GET /api/{api_version}/server/{admin_path}/admins/invites` lists only the caller's invitation metadata.
- `DELETE /api/{api_version}/server/{admin_path}/admins/invites/{id}` revokes one of the caller's invitations; another administrator's invite answers `404`.

The list never returns an invite URL or hash.
Invitees choose their own username, email, and password through
`/server/auth/invite/server/{token}`.

An administrator can enroll an authenticator from their profile. The pending
setup shows a QR code and the manual setup key; entering a valid six-digit code
finishes enrollment. Recovery codes are shown only when issued, stored as
hashes, and each code can be used once. The profile also lets the administrator
replace recovery codes or turn off TOTP after confirming the current password.
An administrator can also register a passkey from the profile security page.
Registration requires the current password and a browser WebAuthn ceremony;
the passkey remains pending until the administrator acknowledges saving the
one-time recovery keys. The page lists passkey names and timestamps, and lets
the administrator rename or revoke a passkey after confirming the current
password. WebAuthn requires JavaScript; TOTP enrollment remains available
without it.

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
