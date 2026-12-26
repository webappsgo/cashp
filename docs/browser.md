# Browser Pages

CasHp serves its public, account, organization, tenant, and administration
interfaces as server-rendered HTML. Forms submit directly to the server, so
core flows remain usable without JavaScript. Scripts add progressive
enhancements and browser API flows such as passkey ceremonies. Paths below are
relative to the instance root and honor the configured base path where one is
set.

## Public pages

| Page | Path | Purpose |
|---|---|---|
| Home | `/` | Application name, branding tagline, sign-in action, and About and Help links |
| About | `/server/about` | Instance and operator information |
| Privacy | `/server/privacy` | Privacy practices, cookie controls, and applicable privacy choices |
| Data protection contact | `/server/dpo` | Data protection officer contact information when configured |
| Contact | `/server/contact` | Contact and report submissions |
| Help | `/server/help` | Public help and registered guides |
| MCP connection guide | `/server/help/mcp` | Instructions for connecting to the Streamable HTTP MCP endpoint |
| Terms | `/server/terms` | Terms of service |
| Security | `/server/security` | Security contacts and coordinated disclosure instructions |
| Disclosure policy | `/server/security/policy` | Vulnerability disclosure scope and policy |
| Researcher acknowledgements | `/server/security/thanks` | Published security acknowledgements |
| Health and status | `/server/healthz` | Public health status and overlay state; Tor and I2P addresses appear only when their matching `tor.expose` or `i2p.expose` setting is enabled |
| OpenAPI explorer | `/server/docs/swagger` | Interactive API documentation |
| GraphQL explorer | `/server/docs/graphql` | Query-only API explorer |

Security report status links use
`/server/security/report/{tracking_id}?token=...` and a private status token.
The security-report form opens at `/server/contact?security_id=...` from the
security page or the `Contact` line in `/.well-known/security.txt`. See
[Security](security.md) for the encrypted report and administrator review
process. The security page shows alternate channels when the private form is
unavailable.

The server also serves the privacy-preference pages and actions under
`/server/preferences`, the consent action under `/server/consent`, and the
conditional California privacy choice at `/server/ccpa`. Public static and
discovery resources include `/robots.txt`,
`/sitemap.xml`, `/manifest.json`, `/sw.js`, and the documented well-known
files; see [Integrations](integrations.md). The worker synthesizes its translated
offline fallback, so there is no `/offline.html` route.

The privacy page describes the current instance's data handling, cookie
categories, sharing, retention, third-party services, and contact options.
Essential cookies are always on. Preferences and analytics cookies remain off
until the visitor accepts them; categories disabled by the operator are never
offered or enabled by a submitted form. The consent banner and privacy-page
controls use ordinary POST forms and work without JavaScript. When the operator
sets `privacy.data.sold` to `true`, the page adds the California opt-out
control and the consent and analytics copy reflects that setting. Built-in
privacy and terms text is localized; operator-authored page additions are
configured separately. See the [Privacy API](api.md#server-routes) for the
machine-readable privacy state.

The banner's Manage Preferences link opens a native dialog when JavaScript is
available. Without JavaScript, the same link opens the privacy page's inline
preferences form. The selected analytics provider is automatically listed in
the privacy disclosures alongside manually configured third-party services.

## Offline use and app updates

The Help page contains browser-specific installation instructions. When the
browser supports an install prompt, its Install button appears in that section;
the site does not show install prompts elsewhere. The manifest remains
available for browser installation. The service worker registers only when the
site runs as an installed app. An ordinary browser tab unregisters the site's
root worker and removes its `cashp-` caches, including state left by an earlier
build. Server-rendered, no-JavaScript page flows remain usable without a
service worker.

Offline copies are limited to public pages that do not contain visitor-specific
or signed-in data. The cached copy follows the page's theme, language, and
consent choices. Other pages use a translated fallback. A failed or timed-out
navigation is retried once before that fallback appears. The fallback says the
browser is offline only when it reports no network; otherwise it says the site
did not respond and retries automatically every 10 seconds. Forms are not
saved or submitted while offline; retry them after reconnecting.

An installed app shows an update banner with Update now and Later actions when
a new service worker is ready. A regular browser tab has no service worker and
does not show that banner. Its stamped asset URLs still update through normal
HTTP requests.
When an API response identifies a newer server build, the page completes the
current request before refreshing; an edited form gets a reload control so the
page does not discard those changes.

## Sign-in and account pages

The account sign-in and recovery pages are under `/server/auth/`: login,
registration, password recovery, and invitation acceptance. Email verification
links open `/server/auth/verify/{token}`; GET validates the link and renders a
confirmation page without consuming it, then a CSRF-protected POST consumes
it. Password-reset links open `/server/auth/password/reset/{token}` and submit
a new password through the reset form. Tokens are single-use. A signed-in user
can manage their profile, password, active
sessions, and API tokens at `/users/account`. The account page links to personal
data export and deletion requests. TOTP enrollment
shows a scannable QR code and manual secret; recovery keys and disablement are
managed at `/users/security`. The same page lists and revokes passkeys. Passkey
registration uses a CSRF-protected server form and the browser WebAuthn API;
JavaScript is required only for that authenticator ceremony, and TOTP remains
available when passkeys are unsupported. The `/users`
path opens the account home. Custom-domain management is available at
`/users/domains`.

Personal data export and deletion are available at `/users/data/export` and
`/users/data/delete`. Both use CSRF-protected forms and require a fresh password
check plus a second factor when one is enrolled. TOTP codes and recovery keys
work without JavaScript; passkey verification uses the browser WebAuthn API.
Deletion keeps the account available for a 24-hour cooling period and can be
cancelled while queued. Its one-time status capability is entered on
`/users/data/requests/{request_id}/status`; it is never placed in a URL.

Account settings are available at `/users/settings`. The page edits display
name, biography, location, website, and timezone with a server-rendered
CSRF-protected form that works without JavaScript. Websites must use HTTPS.
Timezones use IANA names; blank selects Auto-detect and stores no account zone.
The API equivalent is `GET` and `PATCH` `/api/{api_version}/users/settings`,
where an unset timezone is returned as `null`. Display formats and appearance
preferences are managed separately at `/users/settings/appearance`.
Profile privacy is managed at `/users/settings/privacy`; it controls profile
visibility, public email display, organization membership display, and basic
profile visibility inside organizations.

Signed-in account and organization pages show a notification bell and avatar
menu in the header, followed by the theme control. The notification menu lists
recent notices, marks a notice read before opening its related page, and offers
a mark-all-read form and the full notification center. The avatar menu links to
the profile, settings, security, API tokens, preferences, help, and sign-out.
Both menus use native disclosure controls and their forms work without
JavaScript; Escape closes an open menu when JavaScript is available.

The organization page displays its avatar. Organization owners and admins can
upload a PNG, JPEG, GIF, BMP, WEBP, or ICO image or reset to Gravatar from the
server-rendered settings form. User avatars are managed through the authenticated
`/api/{api_version}/users/avatar` API; the account header displays the selected
upload or Gravatar. SVG files and external avatar URLs are not accepted.

The sign-in page also offers discoverable passkey login when the browser
supports WebAuthn. Passkey assertions run through a five-minute server-stored
challenge; password and TOTP forms remain available without JavaScript.

Admin and user sign-ins share `/server/auth/login`. Accounts with TOTP receive
a five-minute, HttpOnly partial-session cookie and continue at
`/server/auth/2fa`; the full account session is created only after valid
verification. A recovery key can be submitted from that page and is consumed
once; successful recovery signs the user in and opens `/users/security` to
manage MFA. The login and second-factor forms work without JavaScript.

Organization pages are rooted at `/orgs` and `/orgs/{slug}`. Depending on the
user's organization role, these pages support organization settings, members,
invitations, API tokens, and ownership transfer. Organization custom domains
are managed at `/orgs/{slug}/domains` by organization administrators, who can
switch web use and subdomain coverage independently for each verified domain.
Each domain can also target an owned site or the organization's main namespace;
the corresponding user domain page offers the same target selection.

## Tenant and service pages

Signed-in users and organization members can manage hosting resources through
the pages under `/users/` and `/orgs/{slug}/`. The enabled service sections
include sites, DNS, hosted mail, applications, usage, and managed databases.
Billing pages are under `/orgs/{slug}/billing`; customer support pages are
under `/support/`. The public knowledge base uses a GET search form, server-
rendered results, query-preserving pagination, and an empty state that repeats
the search term. Page availability depends on the feature and backend
configuration. See [API Reference](api.md) for the corresponding route
families and the running server's OpenAPI document for the enabled contract.

## Administration

The protected panel is served below `/server/{admin_path}`; the default path
is `/server/administration`. It includes setup and login, dashboard, server
settings, administrator accounts, logs and audit history, system information,
help, preferences, security reports, and agent management. See the
[Admin Panel](admin.md) guide for access and operational details.

Configured analytics providers load only after the visitor accepts the
analytics cookie category. The server serves provider setup code from
`/server/tracking.js` with `Cache-Control: no-cache`, and does not render
provider scripts or serve that code for Tor or I2P requests. The consent
banner's fetch enhancement activates the same external scripts after the
server confirms consent, without reloading the page. The page CSP allows only
the configured provider sources when analytics is enabled; allowing a source
does not request it before consent.
