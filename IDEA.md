## Project description

CasHp is a self-hostable, all-in-one hosting control panel — a single static
binary (plus embedded web UI) that replaces cPanel, Plesk, CyberPanel,
Proxmox, Portainer, Dockge, Virtualizor, aaPanel, ISPConfig, WHMCS (minus
domain registration), Heroku, Vercel, Railway, and Coolify for individuals,
small teams, and hosting providers. It unifies web hosting, PaaS deployment,
container orchestration, VM management, email, DNS, databases, security, and
clustering under one admin surface, so an operator can run anything from a
single Raspberry Pi to a multi-node cluster without stitching together a
dozen separate tools.

Product philosophy: enterprise-grade security with a consumer-friendly
interface. Security is invisible — always on, never surfaced as a setting a
tenant can weaken, and identical for every tenant regardless of billing tier.
The product works securely zero-config out of the box, fails safe by default,
and never exposes technical jargon in end-user-facing errors.

Target users:

- Solo developers and small teams self-hosting their own sites/apps
- Hosting providers and resellers who need multi-tenant billing and RBAC
- Homelab / cluster operators (including Raspberry Pi clusters) wanting HA
  without a Kubernetes-scale learning curve
- Agencies managing many client sites/apps from one control panel

## Project variables

```
project_name:     cashp
project_org:      webappsgo
internal_name:    cashp
internal_org:     webappsgo
app_name:         CasHp
maintainer_name:  CasjaysDev
maintainer_email: git-admin@casjaysdev.pro
binary_name:      cashp
cli_binary_name:  cashp-cli
```

`internal_name` and `internal_org` are FROZEN — set once at first-time setup
and never edited. A project rename only changes `project_name`/`project_org`;
`internal_name`/`internal_org` stay so `{config_dir}` / `{data_dir}` /
`{log_dir}` / `{cache_dir}` / systemd unit / `{plist_name}` remain stable on
every host. `internal_org` defaults to `project_org` at first-time setup.

## Interface

### UI components

| Component | Block and elements | Variants and states | Gallery entry |
|-----------|--------------------|---------------------|---------------|
| Component gallery | `.component-gallery` | `data-gallery-theme="light"` or `"dark"`; `dir="ltr"` or `"rtl"` | `/debug/components` renders all four theme and direction combinations |
| Log output | `.log-block`, `.log-head`, `.log-title`, `.log-source`, `.log-output`, `.log-empty` | Empty or populated; live output uses the `log` role | `/debug/components` |
| Usage meter | `.meter`, `.meter-head`, `.meter-value`, `.meter-bar`, `.meter-note`, `.meter-warning` | `.meter-warning`, `.meter-critical` | `/debug/components` |
| Shared search and results | `.search-form`, `.search-form-row`, `.filter-bar`, `.filter-bar-field`, `.result-list`, `.result-item`, `.result-title`, `.result-meta`, `.result-desc`, `.result-actions` | Default, invalid query, populated results, empty state, long title and URL | `/debug/components` |
| Pagination | `.pagination`, `.pagination-link`, `.pagination-info` | First, middle and last page; disabled edges; current page; one page hidden | `/debug/components` |
| Shared summary patterns | `.stats-grid`, `.stat`, `.stat-label`, `.stat-value`, `.tag-list`, `.tag`, `.tag-meta`, `.tag-remove`, `.progress` | Short and long stat values, removable tag, determinate and indeterminate progress | `/debug/components` |
| Admin shell | `.panel-shell`, `.topbar`, `.sidebar`, `.nav-overlay`, `.nav-checkbox`, `.nav-toggle`, `.nav-link` with `[aria-current="page"]` | Mobile drawer open/closed; active sidebar group; desktop sidebar | Admin page templates |
| TOTP enrollment QR | `.totp-qr` | Pending enrollment QR image, responsive within its card | Admin profile and setup pages |
| Support workspace | `.support-nav`, `.support-nav-link`, `.support-mode-banner`, `.support-mode-line`, `.support-mode-form`, `.support-thread`, `.support-msg`, `.support-msg-agent`, `.support-msg-bot`, `.support-msg-internal`, `.support-msg-head`, `.support-msg-author`, `.support-msg-body`, `.support-chat-log`, `.support-meta`, `.support-list`, `.support-list-item`, `.support-inline-form` | Public ticket and knowledge-base navigation; agent mode; ticket, bot and chat messages; support lists and inline actions | `/debug/components` and support pages |

| Billing plan card | `.plan-card`, `.plan-card-price`, `.plan-card-quotas`, `.plan-card--current` | Available and selected plan; prices and quota list | `/debug/components` |
| Payment method card | `.method-card` | Saved payment method with default and removal actions | `/debug/components` |

### JavaScript features

| Feature | User action | Why HTML and CSS cannot do it | Fallback |
|---------|-------------|--------------------------------|----------|
| Header disclosure keyboard controls | Press Escape while a notification or profile disclosure is open | A disclosure needs script to close on Escape and return focus to its summary | Native details summaries remain keyboard-operable and can close by activating the summary |
| Admin and user notification center live updates | Receive notifications and unread counts while an admin or user notification center is open | A WebSocket carries live events without reloading | The page shows server-rendered history on each load and stays usable without the connection |
| Support ticket draft autosave and chat refresh | While editing a ticket, the page periodically saves a draft; while viewing a chat, it refreshes the message log | Timed background requests update the current page without navigation | The ticket form has a normal Save draft submit button; chat has a manual refresh link and all actions remain server-rendered |
| Admin and user WebAuthn passkey registration, login and reauthentication | Register, sign in with or use a passkey to prove identity for a sensitive action | WebAuthn credential ceremonies require browser JavaScript APIs | Password, TOTP and recovery-key forms remain available where the server offers them; without JavaScript or WebAuthn support, passkey-only accounts must enroll TOTP |

## Business logic

### Product scope & non-goals

In scope:

Component: agent

- **Web hosting**: multi-domain virtual hosts, multiple concurrent PHP
  versions (5.6 through latest), automatic Let's Encrypt SSL, git-based
  deploys, FTP/SFTP access.
- **PaaS deployment**: auto-detect and run Node.js, Python, Ruby, PHP, Go,
  Java, .NET, and Rust apps; blue-green deploys with rollback.
- **Container orchestration**: run Docker, Incus, and Podman workloads
  simultaneously; per-user isolated networks; support for a custom/private
  OCI registry.
- **VM management**: libvirt/KVM-based VMs, multiple CPU architectures,
  VNC/SPICE console access, live migration, GPU/USB/PCI passthrough with autodetection of capabilities(IE: if host does not support virtualization it will be disabled).
- **Email stack**: full mail server (send/receive/webmail), anti-spam/AV
  scanning, always on.
- **DNS management**: authoritative DNS hosting, DNSSEC, dynamic DNS updates.
- **Database management**: provision and manage relational, document, and
  key-value databases, with replication/failover for supported engines.
- **Security**: continuous malware scanning, intrusion prevention, and
  web-application firewalling — always on, not opt-in.
- **Clustering / HA**: multi-node clustering with automatic failover and
  floating IPs; distributed storage across nodes; must run acceptably on
  low-power clusters (e.g. Raspberry Pi).
- **Deployment modes**: operator chooses a mode at install time —
  hosting-only, VPS-style (tenant gets a full isolated environment), or full
  (everything enabled).
- **User management / RBAC**: role-based access with at least a global
  administrator role, a per-account administrator role, and an end-user role.
- **Billing / subscriptions**: tiered plans (at minimum a free tier plus paid
  tiers) that gate resource limits, not core functionality; self-service
  upgrade/downgrade.
- **Backup & disaster recovery**: scheduled backups of hosted sites, apps,
  databases, and configuration; restorable without vendor lock-in.
- **Monitoring & alerting**: resource and service health visibility, with
  operator-configurable alerts.
- **Support system**: a way for tenants to raise and track issues with the
  operator.
- **API / automation**: every control-panel action must also be reachable
  through an API, so the panel is not the only way to operate the platform.
- **Username system**: cluster-wide-unique usernames; a deleted username is
  never reused (tombstoned); reserved/blacklisted names (system, service,
  brand, offensive) are rejected with a specific message, while an
  already-taken (non-blacklisted) name gets a generic "unavailable" message so
  account existence can't be enumerated by username probing.
- **Billing / subscriptions**: at least one payment provider must be
  supported, with the architecture able to support more than one
  simultaneously; trial periods with automatic conversion; prepaid/credit
  account balances with optional auto-recharge; usage-based overage billing;
  invoices issued for every billing event; compliance-framework toggles
  (data-privacy, security, financial, healthcare, accessibility, etc.) that an
  operator can enable per their regulatory environment.
- **Backup & disaster recovery**: space-efficient by design (deduplication +
  compression so backups consume a small fraction of primary storage);
  grandfather-father-son-style retention (recent dailies, several weeklies, a
  few monthlies) rather than keeping every snapshot forever; full
  system/bare-metal restore, not just per-service restore.
- **Support system**: ticketing with a defined lifecycle (open → in progress
  → awaiting tenant → resolved → closed, reopenable), priority levels, and a
  self-service knowledge base a tenant can search before filing a ticket.

Non-goals:

- No "phone home" licensing or feature gating tied to payment — 100% of
  features available under the project's open-source license; billing tiers
  govern resource quotas, not feature availability.
- No requirement to depend on any single container/virtualization backend —
  Docker, Incus, Podman, and libvirt/KVM must all remain first-class,
  simultaneously usable options.
- No abandonment of low-power hardware support — the product must remain
  usable on small clusters, not just large multi-core servers.
- **Not a domain registrar** — cashp integrates with external registrars for
  nameserver/DNS-record management; it never sells or registers domains
  itself.
- No AI/ML-based moderation or decision-making in the product.

### Homepage

- title: app_name
- description: the branding tagline
- actions:
  - id: sign-in
    label: Sign in
    url: /server/auth/login
- sections:
  - id: learn-more
    title: Learn more
    items:
      - id: about
        label: About CasHp
        description: Learn about CasHp and its hosting control panel.
        url: /server/about
      - id: help
        label: Help
        description: Read setup, configuration, and operator guidance.
        url: /server/help

### Roles & permissions

| Role | Scope | Powers |
|---|---|---|
| Global admin | Whole installation / cluster | Full control: all tenants, all nodes, billing plans, security policy, platform-wide settings |
| Account admin | Their own hosting account / tenant | Manage their own sites, apps, containers, VMs, databases, email domains, DNS zones, users under their account |
| End user | Whatever an account admin grants them | Use the specific services granted (e.g. a single site's file manager, a single mailbox, a single database) |

### Project-specific admin sections

| Section | Purpose |
|---|---|
| `billing` | Global administrators manage plans, payment providers, invoices, and platform billing operations. |

Global admin setup is token-based, not registration-order-based: on first run
the server generates a one-time setup token (shown once, in console); whoever
redeems it creates the primary global admin account. There is no "first
registered user automatically becomes admin" behavior — anonymous/self-service
registration never grants global-admin or account-admin privileges. The
primary global admin is tamper-proof: that flag can never be changed or
revoked through the UI or API by anyone, including other global admins;
recovery (lost credentials) re-runs the setup-token flow rather than
promoting another account.

Global admins cannot view another global admin's credentials or account
details (password, API token, 2FA secret) — only total admin count and
online-status/username are visible to peers. A locked-out non-primary global
admin can only be recovered by delete-and-re-invite; even the primary admin
cannot reset another admin's password, view their credentials, or disable
their 2FA directly.

### Compatibility / parity requirements

- Must be a credible self-hosted replacement for cPanel/Plesk/CyberPanel-class
  panels for the web-hosting feature set (vhosts, multi-PHP, SSL, FTP/SFTP,
  git deploy) — an operator migrating from one of those tools should find
  equivalent functionality.
- PaaS auto-detection must recognize and correctly run standard idiomatic
  project layouts for each supported language (Node.js, Python, Ruby, PHP,
  Go, Java, .NET, Rust) without hand-written buildpacks.
- Must support running Docker, Incus, and Podman workloads side by side on
  the same node — not a choice made once at install time
- The frontend and backend reflect what is actually available and enabled.

### Supported operating systems

Linux only — no macOS/Windows/BSD host targets for the server (cashp's
build matrix in AI.md PART 7 covers client binaries, not where the server
manages host services).

| Family | Floor | Package manager | Notes |
|---|---|---|---|
| Debian (+ derivatives) | 11 (bullseye)+ | apt | 8 (jessie) and 10 (buster) are unreachable from default `deb.debian.org` sources (archived) — not supported, even though older releases were originally targeted; 11 is the real floor |
| Ubuntu (+ derivatives) | 22.04+ | apt | |
| Alpine | 3.20+ | apk | `community` repo must be enabled — most non-core managed services live there, not `main` |
| RHEL family (+ derivatives) | 8+ | dnf/yum | Rocky Linux, AlmaLinux, Oracle Linux, CentOS Stream all treated identically; EPEL required for several services |
| Fedora | 40+ | dnf | Modularity is gone (`dnf module list php` returns nothing) — one PHP version natively, same multi-version problem as RHEL |
| Arch Linux (+ derivatives) | rolling | pacman | Manjaro, EndeavourOS, etc. treated identically; rolling release, no version floor to track |

### Managed services & OS package mapping

Package names verified against live containers per distro family, not
assumed. `-` means no separate package is needed beyond what's already
listed.

| Service | Debian / Ubuntu (apt) | Alpine (apk) | RHEL family (dnf) | Fedora (dnf) | Arch (pacman) |
|---|---|---|---|---|---|
| Web server | `nginx` | `nginx` | `nginx` | `nginx` | `nginx` |
| PHP-FPM (per version) | `phpX.Y-fpm` | `phpNN-fpm` | `phpNN-php-fpm` | `phpXY-php-fpm` | `php` (current only, native) |
| Mail transport | `postfix` | `postfix` | `postfix` | `postfix` | `postfix` |
| IMAP/POP3/LMTP | `dovecot-imapd`, `dovecot-pop3d`, `dovecot-lmtpd` | `dovecot`, `dovecot-pop3d`, `dovecot-lmtpd` | `dovecot` (single package) | `dovecot` (single package) | `dovecot` (single package) |
| Mail filtering | `amavisd-new` | `amavis` | `amavis` | `amavis` | `amavisd-new` |
| Anti-spam | `spamassassin` | `spamassassin` | `spamassassin` | `spamassassin` | `spamassassin` |
| Anti-virus daemon | `clamav-daemon` | `clamav-daemon` | `clamd` (`clamav` is CLI/lib only) | `clamd` (`clamav` is CLI/lib only) | `clamav` (includes daemon) |
| DKIM signing | `opendkim` | `opendkim` | `opendkim` | `opendkim` | `opendkim` |
| DMARC | `opendmarc` | `opendmarc` | `opendmarc` | `opendmarc` | `opendmarc` |
| DNS server | `bind9` | `bind` | `bind` | `bind` + `bind-utils` | `bind` |
| Intrusion prevention | `fail2ban` | `fail2ban` | `fail2ban` | `fail2ban` | `fail2ban` |
| Firewall | `nftables` | `nftables` | `nftables` | `nftables` | `nftables` |
| Container engine | `docker-ce` + `docker-ce-cli` + `containerd.io` (Docker's official apt repo, not distro `docker.io`) | `docker` + `docker-cli` (Alpine's own package — Docker publishes no official Alpine repo) | `docker-ce` + `docker-ce-cli` + `containerd.io` (Docker's official dnf repo — not in RHEL/EPEL) | `docker-ce` + `docker-ce-cli` + `containerd.io` (Docker's official dnf repo) | `docker` (Arch's own `extra` package — no third-party repo needed) |
| Container engine (Incus) | `incus` | `incus` | not packaged — third-party repo required | `incus` (native, no third-party repo needed) | `incus` |
| Container engine (Podman) | `podman` | `podman` | `podman` | `podman` | `podman` |
| VM hypervisor | `libvirt-daemon-system` | `libvirt` + `libvirt-daemon` + `libvirt-qemu` + `libvirt-client` | `libvirt-daemon-config-network` + `libvirt-daemon-kvm` | `libvirt-daemon-config-network` + `libvirt-daemon-kvm` | `libvirt` |
| VM emulator | `qemu-system-x86` + `qemu-system-arm` (`qemu-kvm` no longer exists as a package) | `qemu-system-x86_64` + `qemu-system-aarch64` | `qemu-kvm` (name still valid on RHEL) | `qemu-kvm` | `qemu-full` (or lighter `qemu-desktop`) |
| VM install helper | `virtinst` | `virt-install` | `virt-install` | `virt-install` | `virt-install` (native, not AUR) |
| VM UEFI firmware | `ovmf` | `ovmf` | `edk2-ovmf` | `edk2-ovmf` | `edk2-ovmf` |

**Third-party repos cashp adds automatically** (GPG-key-pinned, not
arbitrary): Docker's official apt/dnf repo on every apt/dnf family (Debian,
Ubuntu, RHEL family, Fedora) for `docker-ce`; Sury (Debian) / ondrej-php PPA
(Ubuntu) for concurrent multi-version PHP-FPM 5.6–8.4 — no distro ships
more than one PHP version in its default repos; Remi in "safe" (non-module)
mode for the same reason on RHEL family and on Fedora (Fedora dropped PHP
modularity entirely — it has the identical single-version problem as
RHEL), installing versions side-by-side under `/opt/remi/phpNN/`; Zabbly
for Incus on Debian 11/12 and Ubuntu 22.04 (native from Debian 13 / Ubuntu
24.04 onward); a COPR-equivalent Incus repo on RHEL family (no official
RHEL/EPEL package exists — Fedora, unlike RHEL, packages Incus natively
and needs no third-party repo for it).

**How cashp adds a third-party repo (implementation contract, not just
intent):**

- **Never runs a vendor install script** (e.g. `get.docker.com`,
  `curl | bash`, or any vendor-provided shell installer) — running an
  arbitrary downloaded script as root is exactly the "phone home" /
  unverified-execution pattern this product refuses to depend on. This
  applies uniformly to Docker, Sury/ondrej-php, Remi, Zabbly, and any COPR
  equivalent.
- **cashp writes the repo definition file itself**: an apt source entry
  under `/etc/apt/sources.list.d/{name}.sources` (or `.list`, matching
  current Debian/Ubuntu conventions) or a dnf `.repo` file under
  `/etc/yum.repos.d/{name}.repo`, generated from a value cashp owns (URL,
  distro codename, component), not copy-pasted from a vendor script's
  output.
- **GPG key handling is explicit and verified, not implicit**: cashp
  fetches each repo's public signing key, verifies it against a pinned
  fingerprint compiled into cashp (never trust-on-first-use of whatever the
  network returns), and installs it into the correct per-distro keyring —
  `/etc/apt/keyrings/{name}.gpg` referenced by `signed-by=` in the apt
  source entry (apt), or an imported RPM GPG key referenced by `gpgkey=` in
  the `.repo` file (dnf). Signature verification is never disabled to make
  an install succeed.
- Arch is excluded from this mechanism entirely — Docker, Incus, and every
  other service needed are already native `extra` packages there (see the
  Arch Linux row below); no third-party repo is added on Arch for anything
  this table covers except the AUR path for legacy multi-version PHP, which
  is documented separately as a degraded-support path, not an automated
  repo add.

**Known platform gaps:**

- Alpine cannot provide PHP 5.6 or any 7.x version at all (never packaged
  upstream) — those versions are unavailable on Alpine hosts, full stop.
  PHP 8.2–8.3 are available from Alpine 3.20; 8.4 needs 3.21+; 8.5 needs
  3.24+/latest.
- RHEL family has no PHP 5.6/7.0–7.3 support once a major version's Remi
  repo drops EOL streams — verify availability against the specific major
  version at install time rather than assuming it.
- Fedora's Remi coverage is version-gated and narrower than RHEL's: Remi
  currently maintains builds only for Fedora 43/44. Fedora 40/41 Remi
  builds are archived and effectively unsupported, so multi-version PHP-FPM
  is a degraded-support path on Fedora 40/41 — verify the running Fedora
  version has an active Remi build before relying on it, same as the RHEL
  EOL-stream check above.
- Arch has no official multi-version PHP path at all: anything beyond the
  single current `php`/`php-fpm` package is AUR-only, requires a build
  helper (`yay`/`paru`), and is compiled from source rather than installed
  from a binary repo. The AUR packages for PHP 5.6/7.0–7.3 are effectively
  abandoned/unmaintained — treat legacy multi-version PHP on Arch as
  unsupported for production use, not merely degraded.

### Service hosting model

On Unix, the server service retains root because its core host-management
functions install and manage native web, mail, DNS and security services,
configure host networking and firewall rules, and control container engines
and hypervisors. Running that control plane as an unprivileged account would
prevent those product features from working. This is the product-specific
reason for the PART 24 permanent-root exception; tenant workloads remain
isolated and do not inherit the server's privileges. Windows uses its
Virtual Service Account as required by AI.md.

- **Native host services** (real distro packages, managed via
  systemd/OpenRC): web server, PHP-FPM, mail stack (Postfix, Dovecot,
  Amavis/amavisd-new, SpamAssassin, ClamAV, OpenDKIM, OpenDMARC), DNS server
  (BIND), fail2ban, nftables, and the container/VM engines themselves
  (Docker, Incus, Podman, libvirt/QEMU).
- **App-managed containers** (cashp-orchestrated, never tenant-defined):
  PostgreSQL, MariaDB, MongoDB, Valkey/Redis run as containers managed
  entirely by cashp (via whichever container backend is configured) so
  every node in a cluster runs an identical, cashp-controlled version —
  this is an application-level deployment choice, not a feature exposed to
  tenants. Container volumes map to standard OS data directories (AI.md
  PART 4 path conventions), never to project-local paths.
- **Tenant-defined workloads** (containers/VMs a tenant creates through
  PaaS/container/VM features) are a separate category from both of the
  above and are already covered by this document's existing container
  orchestration and VM management scope.

### Data model & sensitivity

Core entities:

- **Tenant (Account)**: id, owner user, deployment mode assignment, billing
  plan, resource quotas, created_at
- **User**: id, username (cluster-unique, tombstoned on delete), email,
  password hash, role (global_admin / account_admin / end_user), 2FA state,
  status
- **Site**: id, tenant_id, domain(s), PHP version, SSL cert ref, git deploy
  source
- **App (PaaS)**: id, tenant_id, language/runtime, deploy source, current
  release, rollback history
- **Container workload**: id, tenant_id, backend (Docker/Incus/Podman),
  network namespace ref
- **VM**: id, tenant_id, hypervisor config, architecture, passthrough
  devices, console access ref
- **Database instance**: id, tenant_id, engine, replication config,
  credentials ref
- **Mailbox**: id, tenant_id, domain, quota, AV/spam scan status
- **DNS Zone**: id, tenant_id, records, DNSSEC key material
- **Billing Account**: id, tenant_id, plan, payment provider ref, balance,
  auto-recharge setting
- **Invoice**: id, billing_account_id, line items, status
- **Backup Job**: id, tenant_id, schedule, retention policy, encryption key
  ref
- **Support Ticket**: id, tenant_id, state, priority, messages

Sensitivity classification:

- **Highest** (encrypted at rest, never logged): password hashes, 2FA
  secrets, API/session tokens, database credentials, backup encryption keys,
  DNSSEC private keys, VM/container root credentials, payment provider
  tokens
- **High** (tenant-isolated, access-controlled): site/app source code and
  env vars, mailbox contents, database contents, VM disk images, DNS zone
  records
- **Moderate**: billing/invoice data (financial PII), support ticket
  contents
- **Low**: usernames (still governed by tombstone/anti-enumeration rules
  below), public site content, resource usage metrics

### Trust boundaries & external services

- **Third-party OS package repos** (Sury/ondrej-php PPA, Remi, Zabbly,
  COPR-equivalent — see "Managed services & OS package mapping" above):
  trusted only as a package delivery channel for features no distro
  packages natively (concurrent multi-version PHP-FPM, Incus on
  Debian/Ubuntu/RHEL where absent from default repos); every such repo is
  added with its GPG signing key pinned, never with signature checking
  disabled. Failure mode: if a required third-party repo is unreachable,
  the specific feature's setup step fails with a clear message — it never
  silently disables signature verification to make the install succeed,
  and it never blocks unrelated core install steps.
- **Let's Encrypt (ACME)**: trusted for domain-validated certificate
  issuance only. Failure mode: SSL provisioning fails gracefully — the site
  keeps serving on its existing cert or falls back to HTTP with a warning,
  and issuance is retried on schedule (see PART 15/19 of AI.md).
- **External DNS registrars**: trusted only for nameserver/DNS-record
  read-write via their API; cashp never stores registrar account
  credentials beyond that API scope. Failure mode: DNS changes queue and
  retry, operator is alerted, no fallback to unauthenticated registrar
  access.
- **Payment provider(s)** (pluggable, operator-selected): trusted for
  payment processing and webhook-driven billing events only; cashp never
  stores raw card/bank data (PCI scope stays with the provider). Failure
  mode: on provider outage, billing events queue for retry — service is not
  suspended solely due to a transient billing-check failure.
- **External/custom OCI registry** (tenant-configured): untrusted by
  default. Images pulled from a custom registry run inside the same
  per-tenant isolation as any other container workload; cashp does not vet
  third-party image contents.
- **Tenant-submitted PaaS source / container / VM images**: untrusted;
  treated as arbitrary code execution by design and contained via
  per-tenant isolation (network, filesystem, resource limits), not by
  static review of the content.
- **GeoIP database feed**: trusted only as an IP-to-location data source.
  Failure mode: a stale or missing database degrades gracefully and never
  blocks core hosting functionality.

### Threat model & abuse cases

**Primary assets**: tenant site/app source and data, tenant databases and
mailboxes, tenant VM/container workloads, DNS zones, billing/payment data,
credentials and tokens, the host/cluster nodes themselves.

**Trusted inputs/integrations**: Let's Encrypt ACME responses, the
operator's own admin actions, cashp's own scheduler/internal services.

**Untrusted inputs/integrations**: all tenant-submitted content (site
files, PaaS source, container/VM images, DNS record values, email content),
all external API responses from registrars/payment providers (validated,
never blindly trusted), all inbound network traffic.

**Attacker/abuser goals**: cross-tenant data access or takeover;
container/VM escape to host or other tenants; privilege escalation from
end-user to account-admin/global-admin; billing fraud (quota bypass,
chargeback abuse); DNS/mail hijack of another tenant's domain; resource
exhaustion/DoS against shared nodes; credential theft (session/API tokens);
username enumeration for targeted attacks.

**Abuse cases and required defenses:**

- A tenant must not be able to access, enumerate, or affect another
  tenant's sites, containers, VMs, databases, email, or DNS zones through
  any surface (UI, API, container escape, shared-network leakage) —
  defended by per-tenant network isolation and mandatory tenant-scoped
  authorization checks on every resource access (AI.md PART 11).
- A tenant on the free/lowest billing tier must not be able to bypass quota
  enforcement to consume resources reserved for paid tiers — defended by
  server-enforced quota checks at every resource-creation path, never
  client-trusted.
- An end user granted access to one narrow service (e.g. a single mailbox)
  must not be able to escalate to account-admin or global-admin
  capabilities — defended by strict RBAC boundary enforcement with no
  implicit trust elevation.
- The always-on security stack (AV/IPS/WAF) must not be disableable by a
  tenant for their own account in a way that endangers other tenants
  sharing the same node/cluster — defended by keeping the security stack
  platform-controlled, not tenant-configurable, at any billing tier.
- Username squatting/enumeration: a prospective tenant must not be able to
  determine whether a specific username or email is already registered by
  probing signup/username-availability endpoints — defended by a generic
  "unavailable" response for taken-but-not-blacklisted names, with a
  distinct "reserved" message only for blacklisted names.
- A deleted tenant's username must never become available for reuse,
  preventing a new registrant from impersonating a former tenant's identity
  (e.g. inheriting old inbound email/DNS references) — defended by
  permanent tombstoning.
- Malicious PaaS/container/VM payloads attacking the host — isolation is
  the primary defense, not content inspection; malware scanning covers
  stored files, not a guarantee against zero-day container/VM escapes.
- Payment/billing fraud (fake webhooks, replay) — defended by mandatory
  payment-provider webhook signature verification; billing state changes
  only from verified provider events.

### Security decisions & exceptions

- **Root/elevated host privileges**: the cashp server process requires
  elevated privileges to manage VMs (libvirt/KVM), containers
  (Docker/Incus/Podman), and system services (mail, DNS, firewall). This is
  an intentional, non-negotiable exception to least-privilege-by-default —
  mitigated by strict internal RBAC and per-tenant isolation, not by
  running the whole server unprivileged.
- **Tenant code execution is intentional**: PaaS/container/VM features mean
  cashp intentionally runs untrusted tenant-submitted code by design (not a
  vulnerability) — isolation (network, filesystem, resource limits) is the
  control, not code review or content inspection.
- **External registrar API access is minimally scoped**: cashp is granted
  only the registrar API scope needed for DNS record management; it is
  explicitly not a domain registrar and never handles domain
  purchase/transfer/registration credentials beyond DNS scope.
- **Custom/private OCI registries are a tenant-side trust extension**:
  allowing a tenant to configure their own registry extends trust from that
  tenant to their own workloads, not from cashp to the registry — cashp
  does not scan or vet pulled image contents beyond its existing AV
  integration.
- **Third-party OS package repos are added automatically, not on request**:
  to keep the product's "zero-config, secure by default" promise, cashp
  adds and pins (by GPG key) the third-party repos listed in "Managed
  services & OS package mapping" during setup, without requiring per-repo
  operator approval. This is an intentional exception to
  add-nothing-without-consent — mitigated by cashp writing the repo file
  itself and pinning exact signing-key fingerprints (never a vendor
  `curl | bash` install script, never disabled signature verification) and
  by only ever adding repos needed for features already documented in this
  file, never arbitrary ones.
- **SAML service-provider implementation**: use the maintained
  `github.com/supatype/saml` fork at a pinned release, currently v0.7.0. It
  derives from crewjam/saml and carries the namespace and assertion-validation
  fixes for GO-2026-6909 plus additional SAML hardening. Verify the selected
  release with the mandatory `govulncheck` gate before shipping.

### Constraints

- Deployment modes are mutually exclusive per install (hosting / vps / full)
  and must be selectable without reinstalling from scratch when an operator
  grows from one mode into another.
- Multi-tenant isolation is required at every layer the product touches:
  per-tenant containers get isolated networks; per-tenant VMs are fully
  separate guests; per-tenant databases and mailboxes must not be readable by
  other tenants.
- Security features (malware scanning, intrusion prevention, WAF) are
  always-on baseline protection, not an optional add-on a tenant can disable
  for the whole platform.
- Clustering/HA behavior (floating IPs, distributed storage, node failover)
  must degrade gracefully on constrained hardware (e.g. a Raspberry Pi
  cluster) rather than requiring datacenter-class nodes.
- Billing tiers may restrict resource quotas (storage, bandwidth, number of
  sites/VMs/containers, etc.) but must never restrict which features exist —
  a free-tier tenant runs the same code path as a paid tenant, just with
  lower limits.

### Page routes

This inventory lists project-defined server-rendered pages and HTML actions.
csrf_token is included in form field lists whenever the form submits a write.
Composite forms list their action-specific API routes; N/A means there is no
single API route paired with that page or action.

| Method | Path | Page or action | Authentication | Purpose | Form fields | Paired API route |
|---|---|---|---|---|---|---|
| GET | /server | Redirect: Open the public information landing page | Public | Redirect to the server information page. | — | N/A |
| GET | /server/auth/ldap | Page: Choose an LDAP provider | Public | List enabled LDAP providers and let the visitor select one for browser sign-in. | — | GET /api/{api_version}/server/auth/ldap |
| GET | /server/auth/ldap/{provider} | Page: Sign in through an LDAP provider | Public | Show the configured provider's username and password form. | — | N/A |
| POST | /server/auth/ldap/{provider} | Form action: Sign in through an LDAP provider | Public | Authenticate the directory credentials and continue to second-factor or first-login confirmation when required. | csrf_token, password, username | POST /api/{api_version}/server/auth/ldap/{provider} |
| GET | /server/auth/oidc/{provider} | Action: Begin OIDC browser sign-in | Public | Start sign-in with an enabled provider and redirect the browser to its identity provider. | — | GET /api/{api_version}/server/auth/oidc/{provider} |
| GET | /server/auth/oidc/{provider}/handoff/{request_id} | Action: Continue native OIDC browser sign-in | Public one-time handoff | Validate the short-lived API transaction and redirect the browser to the provider authorization URL. | — | GET /api/{api_version}/server/auth/oidc/{provider} |
| GET | /server/auth/oidc/{provider}/callback | Action: Complete OIDC browser sign-in | Public provider callback | Validate the provider response and complete account mapping or show the browser confirmation step. | — | POST /api/{api_version}/server/auth/oidc/{provider}/callback |
| GET | /server/auth/external/username | Page: Confirm an external account username | External pre-authentication session | Let a newly authenticated OIDC, LDAP, or SAML identity choose a unique local username; a new server administrator also sets a local fallback password. | — | N/A |
| POST | /server/auth/external/username | Form action: Confirm an external account username | External pre-authentication session | Create the local account after validating the selected username and, for a new server administrator, the fallback password. | csrf_token, confirm_password, password, username | N/A |
| GET | /server/auth/saml | Page: Choose a SAML provider | Public | List enabled SAML providers and let the visitor select one for browser sign-in. | — | GET /api/{api_version}/server/auth/saml |
| GET | /server/auth/password/forgot | Page: Request a password reset | Public | Request a one-time reset link using an email address or username. | — | N/A |
| POST | /server/auth/password/forgot | Form action: Request a password reset | Public | Send the same confirmation for eligible and unknown identifiers. | csrf_token, identifier | POST /api/{api_version}/server/auth/password/forgot |
| GET | /server/auth/username/forgot | Page: Request a username reminder | Public | Request a reminder sent only to a verified email address on an eligible account. | — | N/A |
| POST | /server/auth/username/forgot | Form action: Request a username reminder | Public | Send the same confirmation for eligible and unknown email addresses. | csrf_token, email | POST /api/{api_version}/server/auth/username/forgot |
| GET | /server/auth/2fa | Page: Complete second-factor sign-in | Public partial session | Complete the pending second-factor check created by password sign-in. | — | N/A |
| GET | /orgs/invite/accept/{token} | Page: Review an organization invitation | Signed-in invited account | Confirm the invited organization and role before accepting; invalid or expired tokens show a generic not-found page. | — | N/A |
| POST | /orgs/invite/accept/{token} | Form action: Accept an organization invitation | Signed-in invited account | Consume the invitation and create membership after verifying the account email matches the invitation. | csrf_token | POST /api/{api_version}/orgs/invite/accept/{token} |
| GET | /orgs/{slug}/email | Page: Manage organization notification email | Organization owner or admin | View the verified and pending notification address and notification preferences. | — | GET /api/{api_version}/orgs/{slug}/email |
| POST | /orgs/{slug}/email | Form action: Set or remove organization notification email | Organization owner or admin | Request address verification or remove the organization address; keep the old verified address until confirmation. | csrf_token, email, remove | PUT /api/{api_version}/orgs/{slug}/email |
| POST | /orgs/{slug}/email/preferences | Form action: Save organization notification preferences | Organization owner or admin | Replace notification preferences; security alerts remain locked on. | csrf_token, notify_activity_summary, notify_billing, notify_member_leave, notify_new_member, notify_role_change, notify_token_activity, use_owner_email | PUT /api/{api_version}/orgs/{slug}/email/preferences |
| GET | /orgs/{slug}/email/verify/{token} | Page: Confirm organization notification email | Public verification link | Show a confirmation form for the one-time organization email token without changing state on GET. | — | N/A |
| POST | /orgs/{slug}/email/verify/{token} | Form action: Confirm organization notification email | Public verification link | Consume the one-time token and activate the pending notification address. | csrf_token | N/A |
| POST | /server/auth/2fa | Form action: Verify the sign-in code | Public partial session | Complete TOTP sign-in and issue the appropriate account session. | code, csrf_token | POST /api/{api_version}/server/auth/2fa |
| POST | /server/auth/recovery/use | Form action: Use a recovery key during sign-in | Public partial session | Consume one recovery key and complete sign-in. | csrf_token, recovery_key | POST /api/{api_version}/server/auth/recovery/use |
| POST | /server/auth/passkey/challenge | Passkey sign-in action | Public or public partial session | Start a passkey sign-in or second-factor challenge; the WebAuthn browser capability requires JavaScript. | — (X-CSRF-Token header) | POST /api/{api_version}/server/auth/passkey/challenge |
| POST | /server/auth/passkey/verify | Passkey sign-in action | Public or public partial session | Verify a WebAuthn assertion and complete sign-in or second-factor authentication. | challenge_id, credential (X-CSRF-Token header) | POST /api/{api_version}/server/auth/passkey/verify |
| GET | /server/preferences | Page: Manage guest preferences | Public | Manage theme, language, consent, CCPA, and application preferences for this browser. | — | N/A |
| POST | /server/preferences | Form action: Save or reset guest preferences | Public | Apply the submitted browser preferences and consent choices, or reset local preferences. | action, ccpa_opt_out, consent_analytics, consent_form, consent_preferences, csrf_token, lang, theme, {project_name}_pref_* | POST /api/{api_version}/server/preferences |
| GET | /server/{admin_path}/moderation/users | Page: List and filter users for moderation | Server Admin session | Search and filter users using privacy-safe masked email addresses and status summaries. | — | GET /api/{api_version}/server/{admin_path}/moderation/users |
| GET | /server/{admin_path}/moderation/users/{id} | Page: Review a user moderation record | Server Admin session | Show role, account state, recent login events and daily API activity without credentials or full IP addresses. | — | GET /api/{api_version}/server/{admin_path}/moderation/users/{id} |
| POST | /server/{admin_path}/moderation/users/{id}/disable | Form action: Disable a user | Server Admin session | Disable login and revoke active sessions. | csrf_token | POST /api/{api_version}/server/{admin_path}/moderation/users/{id}/disable |
| POST | /server/{admin_path}/moderation/users/{id}/enable | Form action: Enable a user | Server Admin session | Enable an account unless email verification remains pending. | csrf_token | POST /api/{api_version}/server/{admin_path}/moderation/users/{id}/enable |
| POST | /server/{admin_path}/moderation/users/{id}/sessions/revoke | Form action: Revoke user sessions | Server Admin session | Revoke every active session for the selected user. | csrf_token | POST /api/{api_version}/server/{admin_path}/moderation/users/{id}/sessions/revoke |
| POST | /server/{admin_path}/moderation/users/{id}/role | Form action: Change a user's role | Server Admin session | Assign an existing role to the selected user. | csrf_token, role | PUT /api/{api_version}/server/{admin_path}/moderation/users/{id}/role |
| POST | /server/{admin_path}/moderation/users/{id}/password-reset | Form action: Send a password reset link | Server Admin session | Email a reset link without revealing the link or password to the administrator. | csrf_token, reason | POST /api/{api_version}/server/{admin_path}/moderation/users/{id}/password-reset |
| POST | /server/{admin_path}/moderation/users/{id}/delete | Form action: Soft-delete a user | Server Admin session | Disable login, revoke sessions and schedule the account for deletion after 30 days; refuse while the user owns an organization. | confirm, csrf_token, reason | DELETE /api/{api_version}/server/{admin_path}/moderation/users/{id} |
| GET | /server/preferences/sync | Page: Export or import guest preferences | Public | Show the export link and code and provide a no-JavaScript import form. | — | N/A |
| POST | /server/preferences/sync | Form action: Import guest preferences | Public | Import a preference code on this browser. | code, csrf_token | GET /api/{api_version}/server/preferences/sync/import |
| GET | /server/preferences/sync/import | Form action: Import preferences from a shared link | Public | Apply validated preference values from the query and return to the referring page. | code, lang, theme, {project_name}_pref_* | GET /api/{api_version}/server/preferences/sync/import |
| GET | /users/sites | Page: List and manage tenant sites; API counterpart follows the same resource path | Signed-in user | List and manage tenant sites; API counterpart follows the same resource path. | — | N/A |
| POST | /users/sites | Form action: Create or update tenant sites; API counterpart follows the same resource path | Signed-in user | Create or update tenant sites; API counterpart follows the same resource path. | action, aliases, bandwidth_quota_mb, confirm, csrf_token, disk_quota_mb, git_branch, git_remote, name, php_version, primary_domain, site_id, tls_enabled | POST /api/{api_version}/users/sites |
| GET | /users/dns | Page: List and manage tenant dns; API counterpart follows the same resource path | Signed-in user | List and manage tenant dns; API counterpart follows the same resource path. | — | N/A |
| POST | /users/dns | Form action: Create or update tenant dns; API counterpart follows the same resource path | Signed-in user | Create or update tenant dns; API counterpart follows the same resource path. | action, confirm, csrf_token, dnssec, domain, port, priority, record_id, record_name, record_type, record_value, ttl, weight, zone_enabled, zone_id | DELETE /api/{api_version}/users/dns/records/{id}; DELETE /api/{api_version}/users/dns/zones/{id}; PATCH /api/{api_version}/users/dns/records/{id}; PATCH /api/{api_version}/users/dns/zones/{id}; POST /api/{api_version}/users/dns/zones; POST /api/{api_version}/users/dns/zones/{id}/records |
| GET | /users/mail | Page: List and manage tenant mail; API counterpart follows the same resource path | Signed-in user | List and manage tenant mail; API counterpart follows the same resource path. | — | N/A |
| POST | /users/mail | Form action: Create or update tenant mail; API counterpart follows the same resource path | Signed-in user | Create or update tenant mail; API counterpart follows the same resource path. | action, alias_id, confirm, csrf_token, destination, domain, local_part, mail_domain_id, mailbox_enabled, mailbox_id, password, quota_mb, source | DELETE /api/{api_version}/users/mail/aliases/{id}; DELETE /api/{api_version}/users/mail/domains/{id}; DELETE /api/{api_version}/users/mail/mailboxes/{id}; DELETE /api/{api_version}/users/mail/mailboxes/{mailboxID}/messages/{id}; PATCH /api/{api_version}/users/mail/mailboxes/{id}; POST /api/{api_version}/users/mail/domains; POST /api/{api_version}/users/mail/domains/{id}/aliases; POST /api/{api_version}/users/mail/domains/{id}/mailboxes; POST /api/{api_version}/users/mail/mailboxes/{id}/password; POST /api/{api_version}/users/mail/mailboxes/{mailboxID}/messages |
| GET | /users/apps | Page: List and manage tenant apps; API counterpart follows the same resource path | Signed-in user | List and manage tenant apps; API counterpart follows the same resource path. | — | N/A |
| POST | /users/apps | Form action: Create or update tenant apps; API counterpart follows the same resource path | Signed-in user | Create or update tenant apps; API counterpart follows the same resource path. | action, app_id, command, confirm, cpu_shares, csrf_token, domain, git_branch, git_remote, image, key, memory_mb, port, release_id, replicas, runtime, secret, value | POST /api/{api_version}/users/apps |
| GET | /users/settings | Page: Edit the signed-in user's account details | Signed-in user | Edit the signed-in user's account details. | — | N/A |
| POST | /users/settings | Form action: Save the signed-in user's account details | Signed-in user | Save the signed-in user's account details. | bio, csrf_token, display_name, location, timezone, website | PATCH /api/{api_version}/users/settings |
| GET | /users/settings/appearance | Page: Edit the signed-in user's theme, font size, date format, and time format | Signed-in user | Edit the signed-in user's theme, font size, date format, and time format. | — | N/A |
| POST | /users/settings/appearance | Form action: Save the signed-in user's appearance preferences | Signed-in user | Save the signed-in user's appearance preferences. | csrf_token, date_format, font_size, reduce_motion, theme, time_format | PATCH /api/{api_version}/users/settings/appearance |
| GET | /users/settings/privacy | Page: Review the signed-in user's profile and organization visibility settings | Signed-in user | Review the signed-in user's profile and organization visibility settings. | — | N/A |
| POST | /users/settings/privacy | Form action: Save the signed-in user's privacy settings | Signed-in user | Save the signed-in user's privacy settings. | csrf_token, org_visibility, show_email, show_orgs, visibility | PATCH /api/{api_version}/users/settings/privacy |
| GET | /users/data/export | Page: Request and track the signed-in user's personal data export | Signed-in user | Request and track the signed-in user's personal data export. | — | N/A |
| POST | /users/data/export | Form action: Request the signed-in user's personal data export after fresh identity verification | Signed-in user | Request the signed-in user's personal data export after fresh identity verification. | csrf_token, current_password, recovery_key, totp_code | POST /api/{api_version}/users/data/export |
| GET | /users/data/export/{export_id} | Page: Download the signed-in user's completed personal data export | Signed-in user | Download the signed-in user's completed personal data export. | — | GET /api/{api_version}/users/data/export/{export_id} |
| GET | /users/data/delete | Page: Review account deletion consequences, cooling period, and pending request state | Signed-in user | Review account deletion consequences, cooling period, and pending request state. | — | N/A |
| POST | /users/data/delete | Form action: Request account deletion after fresh identity verification and explicit confirmation | Signed-in user | Request account deletion after fresh identity verification and explicit confirmation. | confirm, csrf_token, current_password, recovery_key, totp_code | POST /api/{api_version}/users/data/delete |
| POST | /users/data/delete/{request_id}/cancel | Form action: Cancel a queued deletion after fresh identity verification | Signed-in user | Cancel a queued deletion after fresh identity verification. | csrf_token, current_password, recovery_key, totp_code | POST /api/{api_version}/users/data/delete/{request_id}/cancel |
| GET | /users/data/requests/{request_id}/status | Page: Enter the one-time deletion status capability without exposing it in a URL | One-time status capability | Enter the one-time deletion status capability without exposing it in a URL. | — | N/A |
| POST | /users/data/requests/{request_id}/status | Form action: Consume the capability and display terminal deletion status once | One-time status capability | Consume the capability and display terminal deletion status once. | status_capability | N/A |
| GET | /users/usage | Page: Show tenant resource usage | Signed-in user | Show tenant resource usage. | — | N/A |
| GET | /users/hosting/domains | Page: List tenant hosting domains | Signed-in user | List tenant hosting domains. | — | N/A |
| POST | /users/hosting/domains | Form action: Add a tenant hosting domain | Signed-in user | Add a tenant hosting domain and prove control by publishing the shared issued token as a TXT record at `_verify.{domain}`. Existing custom-domain ownership is reused; no second proof is issued. | action, confirm, csrf_token, domain | POST /api/{api_version}/users/hosting/domains |
| GET | /users/sites/{id}/releases | Page: List releases for a site | Signed-in user | List releases for a site. | — | N/A |
| POST | /users/sites/{id}/deploy | Form action: Deploy a site release | Signed-in user | Deploy a site release. | branch, csrf_token | POST /api/{api_version}/users/sites/{id}/deploy |
| POST | /users/sites/{id}/rollback | Form action: Roll back a site release | Signed-in user | Roll back a site release. | csrf_token, release_id | POST /api/{api_version}/users/sites/{id}/rollback |
| GET | /users/sites/{id}/access | Page: Show site access credentials and connection details | Signed-in user | Show site access credentials and connection details. | — | N/A |
| POST | /users/sites/{id}/access | Form action: Rotate or update site access credentials | Signed-in user | Rotate or update site access credentials. | account_id, action, confirm, csrf_token, password, protocol, public_key, username | PATCH /api/{api_version}/users/sites/{id}; POST /api/{api_version}/users/sites/{id}/deploy; POST /api/{api_version}/users/sites/{id}/disable; POST /api/{api_version}/users/sites/{id}/enable; POST /api/{api_version}/users/sites/{id}/rollback; POST /api/{api_version}/users/sites/{id}/transfer-accounts |
| GET | /users/mail/{mailboxID}/messages | Page: List messages in a mailbox | Signed-in user | List messages in a mailbox. | — | N/A |
| POST | /users/mail/{mailboxID}/messages | Form action: Send a mailbox message | Signed-in user | Send a mailbox message. | action, confirm, csrf_token, message_id, subject, text_body, to | N/A |
| GET | /users/mail/{mailboxID}/messages/{messageID} | Page: Read one mailbox message | Signed-in user | Read one mailbox message. | — | N/A |
| GET | /orgs/{slug}/sites | Page: List and manage tenant sites; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | List and manage tenant sites; API counterpart follows the same resource path. | — | N/A |
| POST | /orgs/{slug}/sites | Form action: Create or update tenant sites; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | Create or update tenant sites; API counterpart follows the same resource path. | action, aliases, bandwidth_quota_mb, confirm, csrf_token, disk_quota_mb, git_branch, git_remote, name, php_version, primary_domain, site_id, tls_enabled | POST /api/{api_version}/orgs/{slug}/sites |
| GET | /orgs/{slug}/dns | Page: List and manage tenant dns; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | List and manage tenant dns; API counterpart follows the same resource path. | — | N/A |
| POST | /orgs/{slug}/dns | Form action: Create or update tenant dns; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | Create or update tenant dns; API counterpart follows the same resource path. | action, confirm, csrf_token, dnssec, domain, port, priority, record_id, record_name, record_type, record_value, ttl, weight, zone_enabled, zone_id | DELETE /api/{api_version}/orgs/{slug}/dns/records/{id}; DELETE /api/{api_version}/orgs/{slug}/dns/zones/{id}; PATCH /api/{api_version}/orgs/{slug}/dns/records/{id}; PATCH /api/{api_version}/orgs/{slug}/dns/zones/{id}; POST /api/{api_version}/orgs/{slug}/dns/zones; POST /api/{api_version}/orgs/{slug}/dns/zones/{id}/records |
| GET | /orgs/{slug}/mail | Page: List and manage tenant mail; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | List and manage tenant mail; API counterpart follows the same resource path. | — | N/A |
| POST | /orgs/{slug}/mail | Form action: Create or update tenant mail; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | Create or update tenant mail; API counterpart follows the same resource path. | action, alias_id, confirm, csrf_token, destination, domain, local_part, mail_domain_id, mailbox_enabled, mailbox_id, password, quota_mb, source | DELETE /api/{api_version}/orgs/{slug}/mail/aliases/{id}; DELETE /api/{api_version}/orgs/{slug}/mail/domains/{id}; DELETE /api/{api_version}/orgs/{slug}/mail/mailboxes/{id}; DELETE /api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages/{id}; PATCH /api/{api_version}/orgs/{slug}/mail/mailboxes/{id}; POST /api/{api_version}/orgs/{slug}/mail/domains; POST /api/{api_version}/orgs/{slug}/mail/domains/{id}/aliases; POST /api/{api_version}/orgs/{slug}/mail/domains/{id}/mailboxes; POST /api/{api_version}/orgs/{slug}/mail/mailboxes/{id}/password; POST /api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages |
| GET | /orgs/{slug}/apps | Page: List and manage tenant apps; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | List and manage tenant apps; API counterpart follows the same resource path. | — | N/A |
| POST | /orgs/{slug}/apps | Form action: Create or update tenant apps; API counterpart follows the same resource path | Organization member; each write enforces its required organization role | Create or update tenant apps; API counterpart follows the same resource path. | action, app_id, command, confirm, cpu_shares, csrf_token, domain, git_branch, git_remote, image, key, memory_mb, port, release_id, replicas, runtime, secret, value | POST /api/{api_version}/orgs/{slug}/apps |
| GET | /orgs/{slug}/usage | Page: Show tenant resource usage | Organization member; each write enforces its required organization role | Show tenant resource usage. | — | N/A |
| GET | /orgs/{slug}/hosting/domains | Page: List tenant hosting domains | Organization member; each write enforces its required organization role | List tenant hosting domains. | — | N/A |
| POST | /orgs/{slug}/hosting/domains | Form action: Add a tenant hosting domain | Organization member; each write enforces its required organization role | Add a tenant hosting domain and prove control by publishing the shared issued token as a TXT record at `_verify.{domain}`. Existing custom-domain ownership is reused; no second proof is issued. | action, confirm, csrf_token, domain | POST /api/{api_version}/orgs/{slug}/hosting/domains |
| GET | /orgs/{slug}/sites/{id}/releases | Page: List releases for a site | Organization member; each write enforces its required organization role | List releases for a site. | — | N/A |
| POST | /orgs/{slug}/sites/{id}/deploy | Form action: Deploy a site release | Organization member; each write enforces its required organization role | Deploy a site release. | branch, csrf_token | POST /api/{api_version}/orgs/{slug}/sites/{id}/deploy |
| POST | /orgs/{slug}/sites/{id}/rollback | Form action: Roll back a site release | Organization member; each write enforces its required organization role | Roll back a site release. | csrf_token, release_id | POST /api/{api_version}/orgs/{slug}/sites/{id}/rollback |
| GET | /orgs/{slug}/sites/{id}/access | Page: Show site access credentials and connection details | Organization member; each write enforces its required organization role | Show site access credentials and connection details. | — | N/A |
| POST | /orgs/{slug}/sites/{id}/access | Form action: Rotate or update site access credentials | Organization member; each write enforces its required organization role | Rotate or update site access credentials. | account_id, action, confirm, csrf_token, password, protocol, public_key, username | PATCH /api/{api_version}/orgs/{slug}/sites/{id}; POST /api/{api_version}/orgs/{slug}/sites/{id}/deploy; POST /api/{api_version}/orgs/{slug}/sites/{id}/disable; POST /api/{api_version}/orgs/{slug}/sites/{id}/enable; POST /api/{api_version}/orgs/{slug}/sites/{id}/rollback; POST /api/{api_version}/orgs/{slug}/sites/{id}/transfer-accounts |
| GET | /orgs/{slug}/mail/{mailboxID}/messages | Page: List messages in a mailbox | Organization member; each write enforces its required organization role | List messages in a mailbox. | — | N/A |
| POST | /orgs/{slug}/mail/{mailboxID}/messages | Form action: Send a mailbox message | Organization member; each write enforces its required organization role | Send a mailbox message. | action, confirm, csrf_token, message_id, subject, text_body, to | N/A |
| GET | /orgs/{slug}/mail/{mailboxID}/messages/{messageID} | Page: Read one mailbox message | Organization member; each write enforces its required organization role | Read one mailbox message. | — | N/A |
| GET | /users/database-instances | Page: List user database instances | Signed-in user | List user database instances. | — | N/A |
| POST | /users/database-instances | Form action: Create a user database instance | Signed-in user | Create a user database instance. | csrf_token, engine, name, version | POST /api/{api_version}/users/database-instances |
| GET | /users/database-instances/{id} | Page: Show a database instance | Signed-in user | Show a database instance. | — | N/A |
| POST | /users/database-instances/{id}/{action} | Form action: Perform an allowed lifecycle action on a database instance | Signed-in user | Perform an allowed lifecycle action on a database instance. | backup_id, confirm, cpu_cores, csrf_token, database, disk_bytes, grant, memory_bytes, name, pids_limit, replica_id, target_version, username | DELETE /api/{api_version}/users/database-instances/{id}/backups/{backup}; DELETE /api/{api_version}/users/database-instances/{id}/databases/{name}; DELETE /api/{api_version}/users/database-instances/{id}/replicas/{replica}; DELETE /api/{api_version}/users/database-instances/{id}/users/{username}; DELETE /api/{api_version}/users/database-instances/{id}/users/{username}/grants/{database}; PATCH /api/{api_version}/users/database-instances/{id}/limits; POST /api/{api_version}/users/database-instances/{id}/backups; POST /api/{api_version}/users/database-instances/{id}/backups/{backup}/restore; POST /api/{api_version}/users/database-instances/{id}/databases; POST /api/{api_version}/users/database-instances/{id}/replicas; POST /api/{api_version}/users/database-instances/{id}/restart; POST /api/{api_version}/users/database-instances/{id}/start; POST /api/{api_version}/users/database-instances/{id}/stop; POST /api/{api_version}/users/database-instances/{id}/upgrade; POST /api/{api_version}/users/database-instances/{id}/users; POST /api/{api_version}/users/database-instances/{id}/users/{username}/reveal; POST /api/{api_version}/users/database-instances/{id}/users/{username}/rotate; PUT /api/{api_version}/users/database-instances/{id}/users/{username}/grants |
| GET | /orgs/{slug}/database-instances | Page: List organization database instances | Organization member; each write enforces its required organization role | List organization database instances. | — | N/A |
| POST | /orgs/{slug}/database-instances | Form action: Create a organization database instance | Organization member; each write enforces its required organization role | Create a organization database instance. | csrf_token, engine, name, version | POST /api/{api_version}/orgs/{slug}/database-instances |
| GET | /orgs/{slug}/database-instances/{id} | Page: Show a database instance | Organization member; each write enforces its required organization role | Show a database instance. | — | N/A |
| POST | /orgs/{slug}/database-instances/{id}/{action} | Form action: Perform an allowed lifecycle action on a database instance | Organization member; each write enforces its required organization role | Perform an allowed lifecycle action on a database instance. | backup_id, confirm, cpu_cores, csrf_token, database, disk_bytes, grant, memory_bytes, name, pids_limit, replica_id, target_version, username | DELETE /api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}; DELETE /api/{api_version}/orgs/{slug}/database-instances/{id}/databases/{name}; DELETE /api/{api_version}/orgs/{slug}/database-instances/{id}/replicas/{replica}; DELETE /api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}; DELETE /api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants/{database}; PATCH /api/{api_version}/orgs/{slug}/database-instances/{id}/limits; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/backups; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}/restore; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/databases; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/replicas; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/restart; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/start; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/stop; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/upgrade; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/users; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/reveal; POST /api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/rotate; PUT /api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants |
| GET | /users/workloads | Page: List user workloads | Signed-in user | List user workloads. | — | N/A |
| POST | /users/workloads | Form action: Create a user workload | Signed-in user | Create a user workload. | backend, csrf_token, env, image, kind, name | POST /api/{api_version}/users/workloads |
| GET | /users/workloads/{name} | Page: Show a workload | Signed-in user | Show a workload. | — | N/A |
| POST | /users/workloads/{name}/{action} | Form action: Perform an allowed lifecycle action on a workload | Signed-in user | Perform an allowed lifecycle action on a workload. | argv, confirmed, csrf_token, remove_volumes, snapshot, user, working_dir | POST /api/{api_version}/users/workloads/{name}/exec; POST /api/{api_version}/users/workloads/{name}/restart; POST /api/{api_version}/users/workloads/{name}/snapshots; POST /api/{api_version}/users/workloads/{name}/snapshots/{snapshot}/restore; POST /api/{api_version}/users/workloads/{name}/start; POST /api/{api_version}/users/workloads/{name}/stop |
| GET | /orgs/{slug}/workloads | Page: List organization workloads | Organization member; each write enforces its required organization role | List organization workloads. | — | N/A |
| POST | /orgs/{slug}/workloads | Form action: Create a organization workload | Organization member; each write enforces its required organization role | Create a organization workload. | backend, csrf_token, env, image, kind, name | POST /api/{api_version}/orgs/{slug}/workloads |
| GET | /orgs/{slug}/workloads/{name} | Page: Show a workload | Organization member; each write enforces its required organization role | Show a workload. | — | N/A |
| POST | /orgs/{slug}/workloads/{name}/{action} | Form action: Perform an allowed lifecycle action on a workload | Organization member; each write enforces its required organization role | Perform an allowed lifecycle action on a workload. | argv, confirmed, csrf_token, remove_volumes, snapshot, user, working_dir | POST /api/{api_version}/orgs/{slug}/workloads/{name}/exec; POST /api/{api_version}/orgs/{slug}/workloads/{name}/restart; POST /api/{api_version}/orgs/{slug}/workloads/{name}/snapshots; POST /api/{api_version}/orgs/{slug}/workloads/{name}/snapshots/{snapshot}/restore; POST /api/{api_version}/orgs/{slug}/workloads/{name}/start; POST /api/{api_version}/orgs/{slug}/workloads/{name}/stop |
| GET | /orgs/{slug}/billing | Page: View organization billing information | Organization member; each write enforces its required organization role | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/plans | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/invoices | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/invoices/{id} | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/usage | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/payment-methods | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /orgs/{slug}/billing/export | Page: View organization billing information | Organization member; billing writes require owner, administrator, or manager | View organization billing information. | — | N/A |
| GET | /server/{admin_path}/billing/plans | Page: Manage billing plans | Server Admin session | List all billing plans and show the plan creation form. | — | GET /api/{api_version}/server/{admin_path}/billing/plans |
| POST | /server/{admin_path}/billing/plans | Form action: Create a billing plan | Server Admin session | Create a plan with resource quotas; plan limits never disable product features. | active, code, currency, cycle, description, grace_days, name, overage_policy, price_minor, quotas, sort_order, trial_days, visibility, csrf_token | POST /api/{api_version}/server/{admin_path}/billing/plans |
| POST | /orgs/{slug}/billing/subscribe | Form action: Subscribe the organization to a plan | Organization member; billing writes require owner, administrator, or manager | Subscribe the organization to a plan. | csrf_token, plan_id | POST /api/{api_version}/orgs/{slug}/billing/subscribe |
| POST | /orgs/{slug}/billing/cancel | Form action: Cancel the organization subscription | Organization member; billing writes require owner, administrator, or manager | Cancel the organization subscription. | confirm, csrf_token | POST /api/{api_version}/orgs/{slug}/billing/cancel |
| POST | /orgs/{slug}/billing/resume | Form action: Resume the organization subscription | Organization member; billing writes require owner, administrator, or manager | Resume the organization subscription. | csrf_token | POST /api/{api_version}/orgs/{slug}/billing/resume |
| POST | /orgs/{slug}/billing/account | Form action: Update the organization billing account | Organization member; billing writes require owner, administrator, or manager | Update the organization billing account. | address_line1, address_line2, billing_email, city, country, csrf_token, currency, is_business, legal_name, postal_code, region, tax_id | POST /api/{api_version}/orgs/{slug}/billing/account |
| POST | /orgs/{slug}/billing/invoices/{id}/pay | Form action: Pay an organization invoice | Organization member; billing writes require owner, administrator, or manager | Pay an organization invoice. | csrf_token | POST /api/{api_version}/orgs/{slug}/billing/invoices/{id}/pay |
| POST | /orgs/{slug}/billing/payment-methods | Form action: Add an organization payment method | Organization member; billing writes require owner, administrator, or manager | Add an organization payment method. | csrf_token, holder_name, provider, token | POST /api/{api_version}/orgs/{slug}/billing/payment-methods |
| POST | /orgs/{slug}/billing/payment-methods/{id}/remove | Form action: Remove an organization payment method | Organization member; billing writes require owner, administrator, or manager | Remove an organization payment method. | confirm, csrf_token | POST /api/{api_version}/orgs/{slug}/billing/payment-methods/{id}/remove |
| POST | /orgs/{slug}/billing/payment-methods/{id}/default | Form action: Set the default organization payment method | Organization member; billing writes require owner, administrator, or manager | Set the default organization payment method. | csrf_token | POST /api/{api_version}/orgs/{slug}/billing/payment-methods/{id}/default |
| GET | /support | Page: Render the support, agent, or operator view for this resource | See route-specific authentication in its handler | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/tickets | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/tickets/{id} | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/tickets/{id}/edit | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/attachments/{id} | Page: Render the support, agent, or operator view for this resource | Ticket owner or authorized support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/chats | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/chats/{id} | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/kb | Page: Render the support, agent, or operator view for this resource | Public visitor | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/kb/{slug} | Page: Render the support, agent, or operator view for this resource | Public visitor | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/queue | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/metrics | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/support-mode | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/tickets/{id} | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/chats | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/chats/{id} | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/articles | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/articles/{id}/edit | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/agents/canned-responses | Page: Render the support, agent, or operator view for this resource | Support agent | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/admin | Page: Render the support, agent, or operator view for this resource | Support visitor or customer; handler enforces ticket/session ownership | Render the support, agent, or operator view for this resource. | — | N/A |
| GET | /support/admin/reports/{name} | Page: Render the support, agent, or operator view for this resource | Support administrator | Render the support, agent, or operator view for this resource. | — | N/A |
| POST | /support/bot-sessions | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token, message, session | POST /api/{api_version}/support/bot-sessions |
| POST | /support/bot-sessions/{id}/feedback | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token, helpful | POST /api/{api_version}/support/bot-sessions/{id}/feedback |
| POST | /support/bot-sessions/{id}/escalations | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/bot-sessions/{id}/escalations |
| POST | /support/tickets/{id}/draft | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | category_id, csrf_token, description, priority, title | POST /api/{api_version}/support/tickets/{id}/draft |
| POST | /support/tickets/{id} | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | category_id, csrf_token, description, priority, title | POST /api/{api_version}/support/tickets/{id} |
| POST | /support/tickets/{id}/messages | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | body, csrf_token | POST /api/{api_version}/support/tickets/{id}/messages |
| POST | /support/tickets/{id}/close | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/tickets/{id}/close |
| POST | /support/tickets/{id}/reopen | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/tickets/{id}/reopen |
| POST | /support/tickets/{id}/attachments | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token, file | POST /api/{api_version}/support/tickets/{id}/attachments |
| POST | /support/chats | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token, subject | POST /api/{api_version}/support/chats |
| POST | /support/chats/{id}/messages | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | body, csrf_token | POST /api/{api_version}/support/chats/{id}/messages |
| POST | /support/chats/{id}/close | Form action: Submit the corresponding support, agent, or operator form | Support visitor or customer; handler enforces ticket/session ownership | Submit the corresponding support, agent, or operator form. | csrf_token, rating | POST /api/{api_version}/support/chats/{id}/close |
| POST | /support/kb/{slug}/feedback | Form action: Submit the corresponding support, agent, or operator form | Public visitor | Submit the corresponding support, agent, or operator form. | csrf_token, helpful | POST /api/{api_version}/support/kb/{slug}/feedback |
| POST | /support/agents/support-mode/enter | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token, reason | POST /api/{api_version}/support/agents/support-mode/enter |
| POST | /support/agents/support-mode/exit | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/agents/support-mode/exit |
| POST | /support/agents/tickets/{id}/claim | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/agents/tickets/{id}/claim |
| POST | /support/agents/tickets/{id}/assign | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token, reason, to_user_id | POST /api/{api_version}/support/agents/tickets/{id}/assign |
| POST | /support/agents/tickets/{id}/messages | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | body, canned_id, csrf_token, internal | POST /api/{api_version}/support/agents/tickets/{id}/messages |
| POST | /support/agents/tickets/{id}/status | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token, reason, status | POST /api/{api_version}/support/agents/tickets/{id}/status |
| POST | /support/agents/chats/{id}/accept | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/agents/chats/{id}/accept |
| POST | /support/agents/chats/{id}/messages | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | body, csrf_token | POST /api/{api_version}/support/agents/chats/{id}/messages |
| POST | /support/agents/chats/{id}/close | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token | POST /api/{api_version}/support/agents/chats/{id}/close |
| POST | /support/agents/chats/{id}/escalate | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token, priority, title | POST /api/{api_version}/support/agents/chats/{id}/escalate |
| POST | /support/agents/articles | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | body, csrf_token, slug, tags, title | POST /api/{api_version}/support/agents/articles |
| POST | /support/agents/articles/{id} | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | body, csrf_token, slug, tags, title | POST /api/{api_version}/support/agents/articles/{id} |
| POST | /support/agents/articles/{id}/status | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | csrf_token, status | POST /api/{api_version}/support/agents/articles/{id}/status |
| POST | /support/agents/canned-responses | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | body, csrf_token, tags, title | POST /api/{api_version}/support/agents/canned-responses |
| POST | /support/agents/canned-responses/{id}/delete | Form action: Submit the corresponding support, agent, or operator form | Support agent | Submit the corresponding support, agent, or operator form. | confirm, csrf_token | POST /api/{api_version}/support/agents/canned-responses/{id}/delete |
| POST | /support/admin/settings | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | csrf_token, key, value | POST /api/{api_version}/support/admin/settings |
| POST | /support/admin/sla-policies | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | csrf_token, escalate_percent, first_response_mins, priority, resolution_mins | POST /api/{api_version}/support/admin/sla-policies |
| POST | /support/admin/departments | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | csrf_token, name | POST /api/{api_version}/support/admin/departments |
| POST | /support/admin/categories | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | csrf_token, name, parent_id | POST /api/{api_version}/support/admin/categories |
| POST | /support/admin/agents | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | csrf_token, department_id, display_name, enabled, max_concurrent_chats, user_id | POST /api/{api_version}/support/admin/agents |
| POST | /support/admin/canned-responses | Form action: Submit the corresponding support, agent, or operator form | Support administrator | Submit the corresponding support, agent, or operator form. | body, csrf_token, department_id, scope, tags, title | POST /api/{api_version}/support/admin/canned-responses |
| GET | /users | Account overview | User session | Render the signed-in user's account overview. | — | N/A |
| GET | /users/account | Account overview | User session | Render the signed-in user's account overview and profile, password, sessions, and tokens. | — | GET /api/{api_version}/users |
| POST | /users/account/profile | Update account profile | User session | Update the signed-in user's profile fields. | bio, csrf_token, display_name, location, visibility, website | PATCH /api/{api_version}/users |
| POST | /users/account/password | Change account password | User session | Change the signed-in user's password. | csrf_token, current_password, new_password | POST /api/{api_version}/users/password |
| POST | /users/account/email/resend | Resend verification email | User session | Resend the signed-in user's email verification message. | csrf_token | N/A |
| POST | /users/account/sessions/{id}/revoke | Revoke session | User session | Revoke one session belonging to the signed-in user. | confirm, csrf_token | DELETE /api/{api_version}/users/sessions/{id} |
| POST | /users/account/sessions/revoke-all | Revoke other sessions | User session | Revoke the signed-in user's other sessions. | confirm, csrf_token | DELETE /api/{api_version}/users/sessions |
| POST | /users/tokens | Create API token | User session | Create a personal API token and show its secret once. | csrf_token, expires_in_days, name, scopes | POST /api/{api_version}/users/tokens |
| POST | /users/tokens/{token_id}/delete | Revoke API token | User session | Revoke one personal API token. | csrf_token | DELETE /api/{api_version}/users/tokens/{id} |
| POST | /users/tokens/{token_id}/rotate | Rotate API token | User session | Replace a personal token secret and show it once. | csrf_token | POST /api/{api_version}/users/tokens/{id}/rotate |
| GET | /users/security | Security settings | User session | Render two-factor authentication and passkey settings. | — | N/A |
| POST | /users/security/2fa/start | Start two-factor setup | User session | Begin authenticator enrollment after password confirmation. | csrf_token, current_password | POST /api/{api_version}/users/security/2fa/start |
| POST | /users/security/2fa/verify | Verify two-factor setup | User session | Complete authenticator enrollment. | code, csrf_token | POST /api/{api_version}/users/security/2fa/verify |
| POST | /users/security/recovery-keys/ack | Acknowledge recovery keys | User session | Confirm recovery keys were saved. | acknowledged, acknowledgement_id, csrf_token | POST /api/{api_version}/users/security/recovery-keys/ack |
| POST | /users/security/2fa/disable | Disable two-factor authentication | User session | Disable authenticator verification after fresh credentials. | csrf_token, current_password, totp_code | POST /api/{api_version}/users/security/2fa/disable |
| POST | /users/security/recovery/regenerate | Regenerate recovery keys | User session | Regenerate the account's recovery keys after reauthentication. | csrf_token, current_password, totp_code | POST /api/{api_version}/users/security/recovery/regenerate |
| POST | /users/security/passkeys/registration/start | Start passkey registration | User session | Begin passkey registration after password confirmation. | csrf_token, current_password | POST /api/{api_version}/users/security/passkeys/registration/start |
| POST | /users/security/passkeys/registration/complete | Complete passkey registration | User session | Complete passkey registration using the browser credential response. | challenge_id, credential, csrf_token, name | POST /api/{api_version}/users/security/passkeys/registration/complete |
| POST | /users/security/passkeys/{passkey_id}/revoke | Revoke passkey | User session | Revoke a passkey after confirmation. | confirm, csrf_token, current_password | DELETE /api/{api_version}/users/security/passkeys/{passkey_id} |
| GET | /orgs | Organization list | User session | List the signed-in user's organizations and show the organization creation form. | — | GET /api/{api_version}/orgs |
| POST | /orgs/new | Create organization | User session | Create an organization. | csrf_token, description, invite, name, slug, visibility | POST /api/{api_version}/orgs |
| POST | /orgs/{slug}/avatar | Upload organization avatar | Organization administrator | Upload a validated raster avatar. | csrf_token, file, type | POST /api/{api_version}/orgs/{slug}/avatar |
| POST | /orgs/{slug}/avatar/reset | Reset organization avatar | Organization administrator | Reset the avatar to Gravatar. | csrf_token | DELETE /api/{api_version}/orgs/{slug}/avatar |
| GET | /orgs/{slug} | Organization overview | Organization member | Render organization profile, membership, invitations, tokens, and settings. | — | GET /api/{api_version}/orgs/{slug} |
| POST | /orgs/{slug}/settings | Update organization settings | Organization administrator | Update organization profile and visibility settings. | csrf_token, description, location, name, visibility, website | PATCH /api/{api_version}/orgs/{slug} |
| POST | /orgs/{slug}/delete | Delete organization | Organization owner | Delete the organization after entering its slug for confirmation. | confirm, csrf_token | DELETE /api/{api_version}/orgs/{slug} |
| POST | /orgs/{slug}/transfer | Transfer organization ownership | Organization owner | Transfer organization ownership to a member. | csrf_token, user_id | POST /api/{api_version}/orgs/{slug}/transfer |
| POST | /orgs/{slug}/members | Add organization member | Organization administrator | Add an existing user to the organization. | csrf_token, role, username | POST /api/{api_version}/orgs/{slug}/members |
| POST | /orgs/{slug}/members/{id}/role | Change member role | Organization administrator | Change an organization's member role. | csrf_token, role | PATCH /api/{api_version}/orgs/{slug}/members/{id} |
| POST | /orgs/{slug}/members/{id}/remove | Remove organization member | Organization administrator | Remove a member from the organization. | confirm, csrf_token | DELETE /api/{api_version}/orgs/{slug}/members/{id} |
| POST | /orgs/{slug}/invites | Create organization invitation | Organization administrator | Invite a person to join the organization by email. | csrf_token, email, role | POST /api/{api_version}/orgs/{slug}/invites |
| POST | /orgs/{slug}/invites/{id}/revoke | Revoke organization invitation | Organization administrator | Revoke a pending organization invitation. | confirm, csrf_token | DELETE /api/{api_version}/orgs/{slug}/invites/{id} |
| POST | /orgs/{slug}/tokens | Create organization API token | Organization administrator | Create an organization API token. | csrf_token, expires_in_days, name, scopes | POST /api/{api_version}/orgs/{slug}/tokens |
| POST | /orgs/{slug}/tokens/{id}/revoke | Revoke organization API token | Organization administrator | Revoke an organization API token. | confirm, csrf_token | DELETE /api/{api_version}/orgs/{slug}/tokens/{id} |
| POST | /orgs/{slug}/security/sessions/{session_id}/revoke | Revoke an organization member session | Organization owner or administrator | End an active member session; administrators cannot end an owner's session. | csrf_token | DELETE /api/{api_version}/orgs/{slug}/security/sessions/{session_id} |
| GET | /users/domains | User custom domains | User session | List and manage custom domains owned by the signed-in user. | — | GET /api/{api_version}/users/domains |
| GET | /users/domains/{domain}/dns | Domain DNS details | User session | Show DNS ownership and configuration details for a custom domain. | — | GET /api/{api_version}/users/domains/{domain}/dns |
| GET | /users/domains/{domain}/ssl | Domain TLS settings | User session | Show TLS settings for a custom domain. | — | GET /api/{api_version}/users/domains/{domain}/ssl |
| POST | /users/domains/{domain}/ssl | Configure domain TLS | User session | Configure certificate issuance for a custom domain. | challenge, credentials, csrf_token, provider | POST /api/{api_version}/users/domains/{domain}/ssl |
| POST | /users/domains/{domain}/ssl/renew | Renew domain certificate | User session | Request certificate renewal for a custom domain. | csrf_token | POST /api/{api_version}/users/domains/{domain}/ssl/renew |
| POST | /users/domains | Add custom domain | User session | Add a custom domain to the signed-in user's account. | csrf_token, domain | POST /api/{api_version}/users/domains |
| POST | /users/domains/{domain}/verify | Verify custom domain | User session | Check DNS ownership verification for a custom domain. | csrf_token | POST /api/{api_version}/users/domains/{domain}/verify |
| POST | /users/domains/{domain}/web | Switch web use | User session | Switch only this verified domain's web use; email and DNS settings are unchanged. | csrf_token, web_enabled | POST /api/{api_version}/users/domains/{domain}/web |
| POST | /users/domains/{domain}/subdomains | Switch subdomain coverage | User session | Switch this verified domain's subdomain coverage; existing covered-name targets are retained. | cover_subdomains, csrf_token | POST /api/{api_version}/users/domains/{domain}/subdomains |
| POST | /users/domains/{domain}/target | Choose what the domain serves | User session | Assign an owned site to the domain or restore the user's main namespace. | csrf_token, target_id, target_type | POST /api/{api_version}/users/domains/{domain}/target |
| POST | /users/domains/{domain}/delete | Delete custom domain | User session | Remove a custom domain after confirmation. | confirm, csrf_token | DELETE /api/{api_version}/users/domains/{domain} |
| GET | /orgs/{slug}/domains | Organization custom domains | Organization administrator | List and manage organization custom domains. | — | GET /api/{api_version}/orgs/{slug}/domains |
| GET | /orgs/{slug}/domains/{domain}/dns | Organization domain DNS details | Organization administrator | Show DNS ownership and configuration details for an organization domain. | — | GET /api/{api_version}/orgs/{slug}/domains/{domain}/dns |
| GET | /orgs/{slug}/domains/{domain}/ssl | Organization domain TLS settings | Organization administrator | Show TLS settings for an organization domain. | — | GET /api/{api_version}/orgs/{slug}/domains/{domain}/ssl |
| POST | /orgs/{slug}/domains/{domain}/ssl | Configure organization domain TLS | Organization administrator | Configure certificate issuance for an organization domain. | challenge, credentials, csrf_token, provider | POST /api/{api_version}/orgs/{slug}/domains/{domain}/ssl |
| POST | /orgs/{slug}/domains/{domain}/ssl/renew | Renew organization domain certificate | Organization administrator | Request certificate renewal for an organization domain. | csrf_token | POST /api/{api_version}/orgs/{slug}/domains/{domain}/ssl/renew |
| POST | /orgs/{slug}/domains | Add organization custom domain | Organization administrator | Add a custom domain to the organization. | csrf_token, domain | POST /api/{api_version}/orgs/{slug}/domains |
| POST | /orgs/{slug}/domains/{domain}/verify | Verify organization custom domain | Organization administrator | Check DNS ownership verification for an organization domain. | csrf_token | POST /api/{api_version}/orgs/{slug}/domains/{domain}/verify |
| POST | /orgs/{slug}/domains/{domain}/web | Switch organization web use | Organization owner or administrator | Switch only this verified domain's web use; email and DNS settings are unchanged. | csrf_token, web_enabled | POST /api/{api_version}/orgs/{slug}/domains/{domain}/web |
| POST | /orgs/{slug}/domains/{domain}/subdomains | Switch organization subdomain coverage | Organization owner or administrator | Switch this verified domain's subdomain coverage; existing covered-name targets are retained. | cover_subdomains, csrf_token | POST /api/{api_version}/orgs/{slug}/domains/{domain}/subdomains |
| POST | /orgs/{slug}/domains/{domain}/target | Choose what the organization domain serves | Organization owner or administrator | Assign an owned site to the domain or restore the organization's main namespace. | csrf_token, target_id, target_type | POST /api/{api_version}/orgs/{slug}/domains/{domain}/target |
| POST | /orgs/{slug}/domains/{domain}/delete | Delete organization custom domain | Organization administrator | Remove an organization domain after confirmation. | confirm, csrf_token | DELETE /api/{api_version}/orgs/{slug}/domains/{domain} |
| GET | /users/agents | User agent dashboard | User session | List the signed-in user's agents. | — | GET /api/{api_version}/users/agents |
| GET | /users/agents/add | Add agent form | User session | Render the user agent creation form. | — | N/A |
| POST | /users/agents/add | Create agent | User session | Create a user-scoped agent and disclose its token once. | csrf_token, name, tags, expires_at | POST /api/{api_version}/users/agents |
| GET | /users/agents/{name} | Agent details | User session | Show agent status, reported metrics, and management actions. | — | GET /api/{api_version}/users/agents/{name} |
| GET | /users/agents/{name}/remove | Remove confirmation | User session | Render confirmation before removing an agent. | — | N/A |
| POST | /users/agents/{name}/remove | Remove agent | User session | Remove the named user-scoped agent after confirmation. | csrf_token, confirm | DELETE /api/{api_version}/users/agents/{name} |
| POST | /users/agents/{name}/edit | Edit agent tags | User session | Update the named user-scoped agent's tags. | csrf_token, tags | PATCH /api/{api_version}/users/agents/{name} |
| POST | /users/agents/{name}/token | Rotate agent token | User session | Rotate the named user-scoped agent token and disclose it once. | csrf_token | POST /api/{api_version}/users/agents/{name}/token |
| GET | /orgs/{slug}/agents | Organization agent dashboard | Organization member | List the selected organization's agents. | — | GET /api/{api_version}/orgs/{slug}/agents |
| GET | /orgs/{slug}/agents/add | Add agent form | Organization member | Render the organization agent creation form; write authorization is enforced on submission. | — | N/A |
| POST | /orgs/{slug}/agents/add | Create agent | Organization owner or administrator | Create an organization-scoped agent and disclose its token once. | csrf_token, name, tags, expires_at | POST /api/{api_version}/orgs/{slug}/agents |
| GET | /orgs/{slug}/agents/{name} | Agent details | Organization member | Show agent status, reported metrics, and management actions. | — | GET /api/{api_version}/orgs/{slug}/agents/{name} |
| GET | /orgs/{slug}/agents/{name}/remove | Remove confirmation | Organization member | Render confirmation before removal; write authorization is enforced on submission. | — | N/A |
| POST | /orgs/{slug}/agents/{name}/remove | Remove agent | Organization owner or administrator | Remove the named organization-scoped agent after confirmation. | csrf_token, confirm | DELETE /api/{api_version}/orgs/{slug}/agents/{name} |
| POST | /orgs/{slug}/agents/{name}/edit | Edit agent tags | Organization owner or administrator | Update the named organization-scoped agent's tags. | csrf_token, tags | PATCH /api/{api_version}/orgs/{slug}/agents/{name} |
| POST | /orgs/{slug}/agents/{name}/token | Rotate agent token | Organization owner or administrator | Rotate the named organization-scoped agent token and disclose it once. | csrf_token | POST /api/{api_version}/orgs/{slug}/agents/{name}/token |
| GET | /server/{admin_path}/agents | Server agent dashboard | Server Admin session | List server-scoped agents. | — | GET /api/{api_version}/server/{admin_path}/agents |
| GET | /server/{admin_path}/agents/add | Add agent form | Server Admin session | Render the server agent creation form. | — | N/A |
| POST | /server/{admin_path}/agents/add | Create agent | Server Admin session | Create a server-scoped agent and disclose its token once. | csrf_token, name, tags, expires_at | POST /api/{api_version}/server/{admin_path}/agents |
| GET | /server/{admin_path}/agents/{name} | Agent details | Server Admin session | Show agent status, reported metrics, and management actions. | — | GET /api/{api_version}/server/{admin_path}/agents/{name} |
| GET | /server/{admin_path}/agents/{name}/remove | Remove confirmation | Server Admin session | Render confirmation before removing an agent. | — | N/A |
| POST | /server/{admin_path}/agents/{name}/remove | Remove agent | Server Admin session | Remove the named server-scoped agent after confirmation. | csrf_token, confirm | DELETE /api/{api_version}/server/{admin_path}/agents/{name} |
| POST | /server/{admin_path}/agents/{name}/edit | Edit agent tags | Server Admin session | Update the named server-scoped agent's tags. | csrf_token, tags | PATCH /api/{api_version}/server/{admin_path}/agents/{name} |
| POST | /server/{admin_path}/agents/{name}/token | Rotate agent token | Server Admin session | Rotate the named server-scoped agent token and disclose it once. | csrf_token | POST /api/{api_version}/server/{admin_path}/agents/{name}/token |

### API routes

These project-defined routes extend the template routes in `AI.md`. `{api_version}`
is the configured version segment. Browser pages and admin panel routes are not
listed here; this inventory covers the native machine API. Authentication and
organization-role checks are enforced by the route handler. JSON requests use
resource-shaped request bodies and JSON success/error responses unless the route
returns a file export.

For protected regular-user project routes, `Permission` is `-` when the canonical
method mapping applies (`GET`/`HEAD` = `read`, `POST`/`PUT`/`PATCH` = `write`,
`DELETE` = `delete`). `moderate` adds the `moderate` permission to that method
permission for cross-account support-agent and support-administrator actions.
Account self-service routes under `/users/**` use the account baseline, and
organization routes under `/orgs/**` use organization roles; both use `-` here.

| Path | Method | Authentication | Permission | Purpose | Request → response summary | GraphQL field |
|---|---|---|---|---|---|
| `/api/{api_version}/server/auth/register` | POST | Public | - | Register a user | Registration fields → created public user and session | — |
| `/api/{api_version}/server/auth/check-name` | GET | Public | - | Check username availability | `name` query → availability result | serverAuthCheckName |
| `/api/{api_version}/server/auth/login` | POST | Public | - | Authenticate a user | Login credentials → session token and public user, or a short-lived partial token when a second factor is required | — |
| `/api/{api_version}/server/auth/2fa` | POST | Public partial session | - | Complete second-factor authentication | Partial token and TOTP code → session token and public account | — |
| `/api/{api_version}/server/auth/recovery/use` | POST | Public partial session | - | Complete second-factor authentication with a recovery key | Partial token and one-time recovery key → session token and remaining recovery keys | — |
| `/api/{api_version}/server/auth/passkey/challenge` | POST | Public or public partial session | - | Start passkey sign-in or second-factor verification | Optional partial token → WebAuthn assertion options and challenge ID | — |
| `/api/{api_version}/server/auth/passkey/verify` | POST | Public or public partial session | - | Complete passkey sign-in or second-factor verification | Challenge ID and WebAuthn assertion → session token and public user | — |
| `/api/{api_version}/server/auth/logout` | POST | Authenticated | - | End the current session | Empty body → success | — |
| `/api/{api_version}/server/auth/password/forgot` | POST | Public | - | Request password recovery | Exactly one email or username → privacy-preserving 202 success | — |
| `/api/{api_version}/server/auth/username/forgot` | POST | Public | - | Request a username reminder | Email → privacy-preserving 202 success; mail only for an eligible account with a verified address | — |
| `/api/{api_version}/server/auth/password/reset` | POST | Public recovery token | - | Reset a password | Recovery token and new password → success | — |
| `/api/{api_version}/server/auth/verify` | POST | Public verification token | - | Verify an email address | Verification token → public user | — |
| `/api/{api_version}/server/auth/activate/{token}` | GET | Public activation token | - | Validate a direct-user activation link without consuming it | Token → validity result | — |
| `/api/{api_version}/server/auth/activate/{token}` | POST | Public activation token | - | Set the initial password and activate a direct-created account | Token and password → activation result | — |
| `/api/{api_version}/orgs/invite/accept/{token}` | POST | Authenticated invited account | - | Accept an organization invitation | Invitation token in path → membership for the signed-in user whose verified email matches | — |
| `/api/{api_version}/server/administration/users` | POST | Server Admin | - | Create a pending user and issue a one-use activation link | Username, email, optional role → pending account and delivery result | — |
| `/api/{api_version}/users` | GET | Authenticated | - | Read current account | Empty body → public user | - (Authenticated) |
| `/api/{api_version}/users` | PATCH | Authenticated | - | Update current account | Profile fields → updated public user | — |
| `/api/{api_version}/users/avatar` | GET | Authenticated | - | Read current avatar settings | Empty body → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/users/avatar` | POST | Authenticated | - | Upload a validated raster avatar | Multipart image → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/users/avatar` | PATCH | Authenticated | - | Select Gravatar or an existing upload | `type` → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/users/avatar` | DELETE | Authenticated | - | Reset avatar to Gravatar | Empty body → avatar type and generated URLs | — (Authenticated) |
| `/uploads/avatars/{file}` | GET | Public only for public owners; otherwise authenticated owner or organization member | - | Serve one generated raster avatar variant with ownership privacy checks | Filename → image bytes | — (Binary) |
| `/api/{api_version}/users/password` | POST | Authenticated | - | Change password | Current and new passwords → success and rotated session | — |
| `/api/{api_version}/users/sessions` | GET | Authenticated | - | List user sessions | Empty body → session list | - (Authenticated) |
| `/api/{api_version}/users/sessions/{id}` | DELETE | Authenticated | - | Revoke one session | Empty body → success | — |
| `/api/{api_version}/users/sessions` | DELETE | Authenticated | - | Revoke all sessions | Empty body → success | — |
| `/api/{api_version}/users/tokens` | GET | Authenticated | - | List personal API tokens | Empty body → token metadata list | - (Authenticated) |
| `/api/{api_version}/users/tokens` | POST | Authenticated | - | Create personal API token | Token name and scopes → token metadata and one-time secret | — |
| `/api/{api_version}/users/tokens/{id}` | DELETE | Authenticated | - | Revoke personal API token | Empty body → success | — |
| `/api/{api_version}/users/settings` | GET | Authenticated | - | Read account details | Empty body → account settings | - (Authenticated) |
| `/api/{api_version}/users/settings` | PATCH | Authenticated | - | Update account details | Account fields → updated account settings | — |
| `/api/{api_version}/users/settings/appearance` | GET | Authenticated | - | Read appearance preferences | Empty body → appearance settings | - (Authenticated) |
| `/api/{api_version}/users/settings/appearance` | PATCH | Authenticated | - | Update appearance preferences | Theme, font size, date format, and time format → updated settings | — |
| `/api/{api_version}/users/settings/privacy` | GET | Authenticated | - | Read privacy preferences | Empty body → privacy settings | - (Authenticated) |
| `/api/{api_version}/users/settings/privacy` | PATCH | Authenticated | - | Update privacy preferences | Visibility and disclosure preferences → updated privacy settings | — |
| `/api/{api_version}/users/reauthenticate` | POST | Authenticated | - | Establish a fresh session-bound identity proof | Password and enrolled second factor → verification expiry | — |
| `/api/{api_version}/users/reauthenticate/passkey/challenge` | POST | Authenticated | - | Issue a one-use WebAuthn challenge bound to this account and session | Empty body → challenge ID and public key options | — |
| `/api/{api_version}/users/data/export` | POST | Authenticated | - | Request the caller's personal data export | Fresh identity proof → queued request ID and status URL | — |
| `/api/{api_version}/users/data/export/{export_id}` | GET | Authenticated | - | Download the caller's completed personal data export | Export ID → encrypted format 1 JSON download | - (Authenticated) |
| `/api/{api_version}/users/data/requests/{request_id}` | GET | Authenticated | - | Read the caller's privacy request state | Empty body → request status | - (Authenticated) |
| `/api/{api_version}/users/data/delete` | POST | Authenticated | - | Request account deletion after its cooling-off period | Fresh identity proof and `confirm: true` → request ID, status URL, and one-time status capability | — |
| `/api/{api_version}/users/data/delete/{request_id}/cancel` | POST | Authenticated | - | Cancel a queued deletion using a fresh identity proof | Empty body → success | — |
| `/api/{api_version}/users/security/2fa/start` | POST | Authenticated | - | Begin TOTP enrollment | Current password → secret, provisioning URI, and QR payload | — |
| `/api/{api_version}/users/security/2fa/verify` | POST | Authenticated | - | Verify pending TOTP enrollment | TOTP code → one-time recovery keys and acknowledgement ID | — |
| `/api/{api_version}/users/security/recovery-keys/ack` | POST | Authenticated | - | Acknowledge recovery keys | Acknowledgement ID and saved confirmation → activate pending TOTP | — |
| `/api/{api_version}/users/security/2fa/disable` | POST | Authenticated | - | Disable TOTP | Current password and TOTP or recovery code → success | — |
| `/api/{api_version}/users/security/recovery/regenerate` | POST | Authenticated | - | Replace recovery keys | Current password and TOTP or recovery code → one-time recovery keys | — |
| `/api/{api_version}/users/security/passkeys` | GET | Authenticated | - | List registered passkeys | Empty body → passkey metadata list | — |
| `/api/{api_version}/users/security/passkeys/registration/start` | POST | Authenticated | - | Begin passkey registration | Current password → WebAuthn creation options and challenge ID | — |
| `/api/{api_version}/users/security/passkeys/registration/complete` | POST | Authenticated | - | Complete passkey registration | Challenge ID and WebAuthn attestation → registered passkey and recovery keys | — |
| `/api/{api_version}/users/security/passkeys/{passkey_id}` | DELETE | Authenticated | - | Revoke one passkey | Empty body → success | — |
| `/api/{api_version}/orgs` | GET | Authenticated | - | List memberships | Empty body → organization list | - (Authenticated) |
| `/api/{api_version}/orgs` | POST | Authenticated | - | Create organization | Organization fields → created organization | — |
| `/api/{api_version}/orgs/{slug}` | GET | Organization visibility policy | - | Read organization | Empty body → visible organization | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}` | PATCH | Organization admin | - | Update organization | Organization fields → updated organization | — |
| `/api/{api_version}/orgs/{slug}` | DELETE | Organization owner | - | Delete organization | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/avatar` | GET | Organization member | - | Read organization avatar settings | Empty body → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/orgs/{slug}/avatar` | POST | Organization admin | - | Upload a validated raster avatar | Multipart image → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/orgs/{slug}/avatar` | PATCH | Organization admin | - | Select Gravatar or an existing upload | `type` → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/orgs/{slug}/avatar` | DELETE | Organization admin | - | Reset avatar to Gravatar | Empty body → avatar type and generated URLs | — (Authenticated) |
| `/api/{api_version}/orgs/{slug}/members` | GET | Organization member | - | List members | Empty body → member list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/members` | POST | Organization admin | - | Add member | Username and role → membership | — |
| `/api/{api_version}/orgs/{slug}/members/{id}` | PATCH | Organization admin | - | Change member role | Role → updated membership | — |
| `/api/{api_version}/orgs/{slug}/members/{id}` | DELETE | Organization admin | - | Remove member | Empty body → success | — |
| `/api/{api_version}/orgs/{slug}/transfer` | POST | Organization owner | - | Transfer ownership | New owner → updated organization | — |
| `/api/{api_version}/orgs/{slug}/invites` | GET | Organization admin | - | List invitations | Empty body → invitation list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/invites` | POST | Organization admin | - | Create invitation | Email and role → invitation and one-time code | — |
| `/api/{api_version}/orgs/{slug}/invites/{id}` | DELETE | Organization admin | - | Revoke invitation | Empty body → success | — |
| `/api/{api_version}/orgs/{slug}/tokens` | GET | Organization admin | - | List organization tokens | Empty body → token metadata list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/tokens` | POST | Organization admin | - | Create organization token | Name and scopes → metadata and one-time secret | — |
| `/api/{api_version}/orgs/{slug}/tokens/{id}` | DELETE | Organization admin | - | Revoke organization token | Empty body → success | — |
| `/api/{api_version}/users/domains` | GET | Authenticated | - | List user domains | Empty body → domain list | - (Authenticated) |
| `/api/{api_version}/users/domains` | POST | Authenticated | - | Add user domain | Hostname → domain and verification instructions | — |
| `/api/{api_version}/users/domains/{domain}` | GET | Authenticated owner | - | Read domain | Empty body → domain status | - (Authenticated) |
| `/api/{api_version}/users/domains/{domain}` | DELETE | Authenticated owner | - | Delete domain | Empty body → success | — |
| `/api/{api_version}/users/domains/{domain}/verify` | POST | Authenticated owner | - | Verify user domain | Empty body → verification result | — |
| `/api/{api_version}/users/domains/dns-providers` | GET | Authenticated | - | List DNS providers available for custom-domain certificates | Empty body → provider identifiers | - (Authenticated) |
| `/api/{api_version}/users/domains/{domain}/dns` | GET | Authenticated owner | - | Read DNS configuration instructions | Empty body → required DNS records | - (Authenticated) |
| `/api/{api_version}/users/domains/{domain}/ssl` | GET | Authenticated owner | - | Read custom-domain certificate status | Empty body → certificate status | - (Authenticated) |
| `/api/{api_version}/users/domains/{domain}/ssl` | POST | Authenticated owner | - | Configure custom-domain SSL | Provider and credentials → certificate request result | — |
| `/api/{api_version}/users/domains/{domain}/ssl/renew` | POST | Authenticated owner | - | Request custom-domain certificate renewal | Empty body → renewal result | — |
| `/api/{api_version}/orgs/{slug}/domains` | GET | Organization admin | - | List organization domains | Empty body → domain list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/domains` | POST | Organization admin | - | Add organization domain | Hostname → domain and verification instructions | — |
| `/api/{api_version}/orgs/{slug}/domains/{domain}` | GET | Organization admin | - | Read domain | Empty body → domain status | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/domains/{domain}` | DELETE | Organization admin | - | Delete domain | Empty body → success | — |
| `/api/{api_version}/orgs/{slug}/domains/{domain}/verify` | POST | Organization admin | - | Verify organization domain | Empty body → verification result | — |
| `/api/{api_version}/orgs/{slug}/domains/dns-providers` | GET | Organization admin | - | List DNS providers available for custom-domain certificates | Empty body → provider identifiers | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/domains/{domain}/dns` | GET | Organization admin | - | Read DNS configuration instructions | Empty body → required DNS records | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/domains/{domain}/ssl` | GET | Organization admin | - | Read custom-domain certificate status | Empty body → certificate status | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/domains/{domain}/ssl` | POST | Organization admin | - | Configure custom-domain SSL | Provider and credentials → certificate request result | — |
| `/api/{api_version}/orgs/{slug}/domains/{domain}/ssl/renew` | POST | Organization admin | - | Request custom-domain certificate renewal | Empty body → renewal result | — |
| `/api/{api_version}/orgs/{slug}/billing` | GET | Organization billing access | - | Read billing overview | Empty body → subscription and balance | - (Authenticated) |
| `/api/{api_version}/server/{admin_path}/billing/plans` | GET | Server Admin API token | - | List all billing plans | Empty body → paginated plan catalogue | — |
| `/api/{api_version}/server/{admin_path}/billing/plans` | POST | Server Admin API token | - | Create a billing plan | Plan fields and resource quotas → created plan | — |
| `/api/{api_version}/orgs/{slug}/billing/plans` | GET | Organization billing access | - | List plans | Empty body → available plans | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/billing/subscribe` | POST | Organization billing admin | - | Subscribe to plan | Plan and payment details → subscription | — |
| `/api/{api_version}/orgs/{slug}/billing/cancel` | POST | Organization billing admin | - | Cancel subscription | Cancellation choice → subscription | — |
| `/api/{api_version}/orgs/{slug}/billing/resume` | POST | Organization billing admin | - | Resume subscription | Empty body → subscription | — |
| `/api/{api_version}/orgs/{slug}/billing/account` | POST | Organization billing admin | - | Update billing account | Billing contact/tax fields → updated account | — |
| `/api/{api_version}/orgs/{slug}/billing/invoices` | GET | Organization billing access | - | List invoices | Pagination → invoice list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/billing/invoices/{id}` | GET | Organization billing access | - | Read invoice | Empty body → invoice | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/billing/invoices/{id}/pay` | POST | Organization billing admin | - | Pay invoice | Payment method → updated invoice | — |
| `/api/{api_version}/orgs/{slug}/billing/usage` | GET | Organization billing access | - | Read usage | Period query → usage records | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/billing/payment-methods` | GET | Organization billing access | - | List payment methods | Empty body → payment method metadata | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/billing/payment-methods` | POST | Organization billing admin | - | Add payment method | Provider token → payment method metadata | — |
| `/api/{api_version}/orgs/{slug}/billing/payment-methods/{id}/remove` | POST | Organization billing admin | - | Remove payment method | Empty body → success | — |
| `/api/{api_version}/orgs/{slug}/billing/payment-methods/{id}/default` | POST | Organization billing admin | - | Set default payment method | Empty body → updated payment method | — |
| `/webhooks/billing/{provider}` | POST | Public; provider signature required | - | Receive and verify a payment-provider event; only verified events may update billing state | Provider-specific signed request headers and body → acknowledged webhook result | — |
| `/api/{api_version}/orgs/{slug}/billing/export` | GET | Organization billing admin | - | Export billing records | Format/period query → downloadable export | - (Authenticated) |
| `/api/{api_version}/support` | GET | Public or authenticated | - | Read support landing content | Empty body → rendered/negotiated support content | support |
| `/api/{api_version}/support/bot-sessions` | POST | Public or authenticated | - | Send support bot message | Message and session context → response and choices | — |
| `/api/{api_version}/support/bot-sessions/{id}/feedback` | POST | Session owner | - | Rate bot response | Rating → feedback result | — |
| `/api/{api_version}/support/bot-sessions/{id}/escalations` | POST | Session owner | - | Escalate to support | Issue details → ticket reference | — |
| `/api/{api_version}/support/tickets` | GET | Ticket owner or support agent | - | List tickets | Filters/page → ticket list | - (Authenticated) |
| `/api/{api_version}/support/tickets/{id}` | GET | Ticket owner or support agent | - | Read ticket | Empty body → ticket and messages | - (Authenticated) |
| `/api/{api_version}/support/tickets/{id}/edit` | GET | Ticket owner | - | Read ticket edit form data | Empty body → ticket draft | - (Authenticated) |
| `/api/{api_version}/support/tickets/{id}/draft` | POST | Ticket owner | - | Save ticket draft | Draft fields → saved draft | — |
| `/api/{api_version}/support/tickets/{id}` | POST | Ticket owner | - | Submit ticket | Subject/category/body → ticket | — |
| `/api/{api_version}/support/tickets/{id}/messages` | POST | Ticket owner | - | Reply to ticket | Message → appended message | — |
| `/api/{api_version}/support/tickets/{id}/close` | POST | Ticket owner | - | Close ticket | Empty body → updated ticket | — |
| `/api/{api_version}/support/tickets/{id}/reopen` | POST | Ticket owner | - | Reopen ticket | Empty body → updated ticket | — |
| `/api/{api_version}/support/tickets/{id}/attachments` | POST | Ticket owner or support agent | - | Upload attachment | Multipart file → attachment metadata | — |
| `/api/{api_version}/support/attachments/{id}` | GET | Attachment owner or support agent | - | Download attachment | Empty body → file | - (Authenticated) |
| `/api/{api_version}/support/chats` | GET | Public or authenticated | - | Read live chat availability | Empty body → availability details | supportChats |
| `/api/{api_version}/support/chats` | POST | Public or authenticated | - | Start chat | Initial message → chat | — |
| `/api/{api_version}/support/chats/{id}` | GET | Chat participant or support agent | - | Read chat | Empty body → chat and messages | - (Authenticated) |
| `/api/{api_version}/support/chats/{id}/messages` | POST | Chat participant or support agent | - | Send chat message | Message → appended message | — |
| `/api/{api_version}/support/chats/{id}/close` | POST | Chat participant or support agent | - | Close chat | Empty body → updated chat | — |
| `/api/{api_version}/support/kb` | GET | Public | - | List knowledge-base articles | Search/page → article list | supportKb |
| `/api/{api_version}/support/kb/{slug}` | GET | Public | - | Read knowledge-base article | Empty body → article | supportKbSlug |
| `/api/{api_version}/support/kb/{slug}/feedback` | POST | Public or authenticated | - | Rate article | Rating → feedback result | — |
| `/api/{api_version}/support/agents/queue` | GET | Support agent | moderate | Read ticket queue | Filters/page → queue | - (Authenticated) |
| `/api/{api_version}/support/agents/metrics` | GET | Support agent | moderate | Read support metrics | Period → aggregate metrics | - (Authenticated) |
| `/api/{api_version}/support/agents/support-mode` | GET | Support agent | moderate | Read support mode | Empty body → mode state | - (Authenticated) |
| `/api/{api_version}/support/agents/support-mode/enter` | POST | Support agent | moderate | Enter support mode | Reason → mode state | — |
| `/api/{api_version}/support/agents/support-mode/exit` | POST | Support agent | moderate | Exit support mode | Empty body → mode state | — |
| `/api/{api_version}/support/agents/tickets/{id}` | GET | Support agent | moderate | Read assigned ticket | Empty body → ticket | - (Authenticated) |
| `/api/{api_version}/support/agents/tickets/{id}/claim` | POST | Support agent | moderate | Claim ticket | Empty body → ticket | — |
| `/api/{api_version}/support/agents/tickets/{id}/assign` | POST | Support agent | moderate | Assign ticket | Agent ID → ticket | — |
| `/api/{api_version}/support/agents/tickets/{id}/messages` | POST | Support agent | moderate | Reply to ticket | Message → appended message | — |
| `/api/{api_version}/support/agents/tickets/{id}/status` | POST | Support agent | moderate | Change ticket status | Status → ticket | — |
| `/api/{api_version}/support/agents/chats` | GET | Support agent | moderate | List agent chats | Filters/page → chat list | - (Authenticated) |
| `/api/{api_version}/support/agents/chats/{id}` | GET | Support agent | moderate | Read agent chat | Empty body → chat | - (Authenticated) |
| `/api/{api_version}/support/agents/chats/{id}/accept` | POST | Support agent | moderate | Accept chat | Empty body → chat | — |
| `/api/{api_version}/support/agents/chats/{id}/messages` | POST | Support agent | moderate | Reply in chat | Message → appended message | — |
| `/api/{api_version}/support/agents/chats/{id}/close` | POST | Support agent | moderate | Close agent chat | Empty body → chat | — |
| `/api/{api_version}/support/agents/chats/{id}/escalate` | POST | Support agent | moderate | Escalate chat | Escalation details → ticket reference | — |
| `/api/{api_version}/support/agents/articles` | GET | Support agent | moderate | List knowledge-base articles | Filters/page → article list | - (Authenticated) |
| `/api/{api_version}/support/agents/articles` | POST | Support agent | moderate | Create knowledge-base article | Article fields → article | — |
| `/api/{api_version}/support/agents/articles/{id}/edit` | GET | Support agent | moderate | Read article edit data | Empty body → article | - (Authenticated) |
| `/api/{api_version}/support/agents/articles/{id}` | POST | Support agent | moderate | Update article | Article fields → updated article | — |
| `/api/{api_version}/support/agents/articles/{id}/status` | POST | Support agent | moderate | Change article status | Status → article | — |
| `/api/{api_version}/support/agents/canned-responses` | GET | Support agent | moderate | List canned responses | Empty body → response list | - (Authenticated) |
| `/api/{api_version}/support/agents/canned-responses` | POST | Support agent | moderate | Create canned response | Response fields → response | — |
| `/api/{api_version}/support/agents/canned-responses/{id}` | PUT | Support agent | moderate | Update canned response | Response fields → updated response | — |
| `/api/{api_version}/support/agents/canned-responses/{id}/delete` | POST | Support agent | moderate | Delete canned response | Empty body → success | — |
| `/api/{api_version}/support/admin` | GET | Support administrator | moderate | Read support administration page data | Empty body → settings summary | - (Authenticated) |
| `/api/{api_version}/support/admin/settings` | POST | Support administrator | moderate | Update support settings | Settings fields → updated settings | — |
| `/api/{api_version}/support/admin/sla-policies` | POST | Support administrator | moderate | Manage SLA policies | Policy fields → policy | — |
| `/api/{api_version}/support/admin/departments` | POST | Support administrator | moderate | Manage departments | Department fields → department | — |
| `/api/{api_version}/support/admin/categories` | POST | Support administrator | moderate | Manage ticket categories | Category fields → category | — |
| `/api/{api_version}/support/admin/agents` | POST | Support administrator | moderate | Manage support agents | Agent fields → agent | — |
| `/api/{api_version}/support/admin/canned-responses` | POST | Support administrator | moderate | Manage canned responses | Response fields → response | — |
| `/api/{api_version}/support/admin/reports/{name}` | GET | Support administrator | moderate | Read report | Period/filter query → report data | - (Authenticated) |

#### Hosting and workload endpoints

| `/api/{api_version}/orgs/{slug}/apps` | GET | Organization member or above | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/apps` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}` | DELETE | Organization member or above | - | Delete apps resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}` | GET | Organization member or above | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/apps/{id}` | PATCH | Organization member or above | - | Update apps resource | Changed fields → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/deploy` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/env` | GET | Organization member or above | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/apps/{id}/env/{key}` | DELETE | Organization member or above | - | Delete apps resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/env/{key}` | PUT | Organization member or above | - | Set apps configuration | Configuration value → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/logs` | GET | Organization member or above | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/apps/{id}/releases` | GET | Organization member or above | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/apps/{id}/rollback` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/scale` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/start` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/apps/{id}/stop` | POST | Organization member or above | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/dns/records/{id}` | DELETE | Organization member or above | - | Delete dns resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/dns/records/{id}` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/dns/records/{id}` | PATCH | Organization member or above | - | Update dns resource | Changed fields → updated resource | — |
| `/api/{api_version}/orgs/{slug}/dns/zones` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/dns/zones` | POST | Organization member or above | - | Create or operate on dns resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}` | DELETE | Organization member or above | - | Delete dns resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}` | PATCH | Organization member or above | - | Update dns resource | Changed fields → updated resource | — |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}/file` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}/records` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/dns/zones/{id}/records` | POST | Organization member or above | - | Create or operate on dns resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/aliases/{id}` | DELETE | Organization member or above | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/mail/domains` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/domains` | POST | Organization member or above | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}` | DELETE | Organization member or above | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}/aliases` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}/aliases` | POST | Organization member or above | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}/dns` | GET | Organization member or above | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}/mailboxes` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/domains/{id}/mailboxes` | POST | Organization member or above | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{id}` | DELETE | Organization member or above | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{id}` | PATCH | Organization member or above | - | Update mail resource | Changed fields → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{id}/password` | POST | Organization member or above | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages` | POST | Organization member or above | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages/{id}` | DELETE | Organization member or above | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/messages/{id}` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/mail/mailboxes/{mailboxID}/security` | GET | Organization member or above | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}` | DELETE | Organization member or above | - | Delete sites resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites/{id}` | PATCH | Organization member or above | - | Update sites resource | Changed fields → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/deploy` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/disable` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/enable` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/releases` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites/{id}/rollback` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/transfer-accounts` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites/{id}/transfer-accounts` | POST | Organization member or above | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/transfer-accounts/{accountID}` | DELETE | Organization member or above | - | Delete sites resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/sites/{id}/transfer-accounts/{accountID}` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/sites/{id}/usage` | GET | Organization member or above | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/usage` | GET | Organization member or above | - | Read usage resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads` | GET | Organization member or above | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/events` | GET | Organization member or above | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads/images` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}` | DELETE | Organization member or above | - | Delete workloads resource | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}` | GET | Organization member or above | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/exec` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/logs` | GET | Organization member or above | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/restart` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/snapshots` | GET | Organization member or above | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/snapshots` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/snapshots/{snapshot}/restore` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/start` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/workloads/{name}/stop` | POST | Organization member or above | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps` | GET | Authenticated tenant | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/apps` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps/{id}` | DELETE | Authenticated tenant | - | Delete apps resource | Confirmation → success | — |
| `/api/{api_version}/users/apps/{id}` | GET | Authenticated tenant | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/apps/{id}` | PATCH | Authenticated tenant | - | Update apps resource | Changed fields → updated resource | — |
| `/api/{api_version}/users/apps/{id}/deploy` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps/{id}/env` | GET | Authenticated tenant | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/apps/{id}/env/{key}` | DELETE | Authenticated tenant | - | Delete apps resource | Confirmation → success | — |
| `/api/{api_version}/users/apps/{id}/env/{key}` | PUT | Authenticated tenant | - | Set apps configuration | Configuration value → updated resource | — |
| `/api/{api_version}/users/apps/{id}/logs` | GET | Authenticated tenant | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/apps/{id}/releases` | GET | Authenticated tenant | - | Read apps resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/apps/{id}/rollback` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps/{id}/scale` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps/{id}/start` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/apps/{id}/stop` | POST | Authenticated tenant | - | Create or operate on apps resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/dns/records/{id}` | DELETE | Authenticated tenant | - | Delete dns resource | Confirmation → success | — |
| `/api/{api_version}/users/dns/records/{id}` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/dns/records/{id}` | PATCH | Authenticated tenant | - | Update dns resource | Changed fields → updated resource | — |
| `/api/{api_version}/users/dns/zones` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/dns/zones` | POST | Authenticated tenant | - | Create or operate on dns resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/dns/zones/{id}` | DELETE | Authenticated tenant | - | Delete dns resource | Confirmation → success | — |
| `/api/{api_version}/users/dns/zones/{id}` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/dns/zones/{id}` | PATCH | Authenticated tenant | - | Update dns resource | Changed fields → updated resource | — |
| `/api/{api_version}/users/dns/zones/{id}/file` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/dns/zones/{id}/records` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/dns/zones/{id}/records` | POST | Authenticated tenant | - | Create or operate on dns resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/aliases/{id}` | DELETE | Authenticated tenant | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/users/mail/domains` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/domains` | POST | Authenticated tenant | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/domains/{id}` | DELETE | Authenticated tenant | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/users/mail/domains/{id}` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/domains/{id}/aliases` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/domains/{id}/aliases` | POST | Authenticated tenant | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/domains/{id}/dns` | GET | Authenticated tenant | - | Read dns resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/domains/{id}/mailboxes` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/domains/{id}/mailboxes` | POST | Authenticated tenant | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/mailboxes/{id}` | DELETE | Authenticated tenant | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/users/mail/mailboxes/{id}` | PATCH | Authenticated tenant | - | Update mail resource | Changed fields → updated resource | — |
| `/api/{api_version}/users/mail/mailboxes/{id}/password` | POST | Authenticated tenant | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/mailboxes/{mailboxID}/messages` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/mailboxes/{mailboxID}/messages` | POST | Authenticated tenant | - | Create or operate on mail resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/mail/mailboxes/{mailboxID}/messages/{id}` | DELETE | Authenticated tenant | - | Delete mail resource | Confirmation → success | — |
| `/api/{api_version}/users/mail/mailboxes/{mailboxID}/messages/{id}` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/mail/mailboxes/{mailboxID}/security` | GET | Authenticated tenant | - | Read mail resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}` | DELETE | Authenticated tenant | - | Delete sites resource | Confirmation → success | — |
| `/api/{api_version}/users/sites/{id}` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites/{id}` | PATCH | Authenticated tenant | - | Update sites resource | Changed fields → updated resource | — |
| `/api/{api_version}/users/sites/{id}/deploy` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}/disable` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}/enable` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}/releases` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites/{id}/rollback` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}/transfer-accounts` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites/{id}/transfer-accounts` | POST | Authenticated tenant | - | Create or operate on sites resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/sites/{id}/transfer-accounts/{accountID}` | DELETE | Authenticated tenant | - | Delete sites resource | Confirmation → success | — |
| `/api/{api_version}/users/sites/{id}/transfer-accounts/{accountID}` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/sites/{id}/usage` | GET | Authenticated tenant | - | Read sites resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/usage` | GET | Authenticated tenant | - | Read usage resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads` | GET | Authenticated tenant | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/events` | GET | Authenticated tenant | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads/images` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}` | DELETE | Authenticated tenant | - | Delete workloads resource | Confirmation → success | — |
| `/api/{api_version}/users/workloads/{name}` | GET | Authenticated tenant | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads/{name}/exec` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}/logs` | GET | Authenticated tenant | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads/{name}/restart` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}/snapshots` | GET | Authenticated tenant | - | Read workloads resource | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/workloads/{name}/snapshots` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}/snapshots/{snapshot}/restore` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}/start` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/users/workloads/{name}/stop` | POST | Authenticated tenant | - | Create or operate on workloads resource | Resource fields or action parameters → updated resource | — |
| `/api/{api_version}/orgs/{slug}/agents/{name}` | DELETE | Organization member; writes require organization admin | - | Remove a scoped agent | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}` | DELETE | Organization member; writes require organization admin | - | Read or delete a managed database instance | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}` | DELETE | Organization member; writes require organization admin | - | List, create, restore, or delete database backups | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases/{name}` | DELETE | Organization member; writes require organization admin | - | List, create, or drop databases | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas/{replica}` | DELETE | Organization member; writes require organization admin | - | List, create, or remove database replicas | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}` | DELETE | Organization member; writes require organization admin | - | List, create, or delete database users | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants/{database}` | DELETE | Organization member; writes require organization admin | - | Grant or revoke database access | Confirmation → success | — |
| `/api/{api_version}/users/agents/{name}` | DELETE | Authenticated tenant | - | Remove a scoped agent | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}` | DELETE | Authenticated tenant | - | List, create, or delete database users | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}/backups/{backup}` | DELETE | Authenticated tenant | - | List, create, restore, or delete database backups | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}/databases/{name}` | DELETE | Authenticated tenant | - | List, create, or drop databases | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}/replicas/{replica}` | DELETE | Authenticated tenant | - | List, create, or remove database replicas | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}/users/{username}` | DELETE | Authenticated tenant | - | List, create, or delete database users | Confirmation → success | — |
| `/api/{api_version}/users/database-instances/{id}/users/{username}/grants/{database}` | DELETE | Authenticated tenant | - | Grant or revoke database access | Confirmation → success | — |
| `/api/{api_version}/orgs/{slug}/agents` | GET | Organization member; writes require organization admin | - | Read scoped agents | Filters → agent list or details | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/agents/{name}` | GET | Organization member; writes require organization admin | - | Read scoped agents | Filters → agent list or details | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/agents/{name}/metrics` | GET | Organization member; writes require organization admin | - | Read agent metrics | Period and limit → metric history | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/agents/agent/binaries/{filename}` | GET | Owner-scoped agent token | - | Download a verified agent release binary | Published filename → binary stream | — |
| `/api/{api_version}/orgs/{slug}/database-engines` | GET | Organization member; writes require organization admin | - | List managed database engines or versions | Engine → supported versions and capabilities | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-engines/{engine}/versions` | GET | Organization member; writes require organization admin | - | List managed database engines or versions | Engine → supported versions and capabilities | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances` | GET | Organization member; writes require organization admin | - | List or create managed database instances | Filters → instance list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}` | GET | Organization member; writes require organization admin | - | Read or delete a managed database instance | Empty body → instance or operation result | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups` | GET | Organization member; writes require organization admin | - | List, create, restore, or delete database backups | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases` | GET | Organization member; writes require organization admin | - | List, create, or drop databases | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/health` | GET | Organization member; writes require organization admin | - | Probe database instance health | Empty body → health result | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas` | GET | Organization member; writes require organization admin | - | List, create, or remove database replicas | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/upgrade-path` | GET | Organization member; writes require organization admin | - | List available database upgrades | Empty body → compatible versions | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/usage` | GET | Organization member; writes require organization admin | - | Read database instance usage | Empty body → usage and limits | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users` | GET | Organization member; writes require organization admin | - | List or create database users | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/connection` | GET | Organization member; writes require organization admin | - | Read a masked database connection descriptor | Empty body → masked descriptor | - (Authenticated) |
| `/api/{api_version}/users/agents` | GET | Authenticated tenant | - | Read scoped agents | Filters → agent list or details | - (Authenticated) |
| `/api/{api_version}/users/agents/{name}` | GET | Authenticated tenant | - | Read scoped agents | Filters → agent list or details | - (Authenticated) |
| `/api/{api_version}/users/agents/{name}/metrics` | GET | Authenticated tenant | - | Read agent metrics | Period and limit → metric history | - (Authenticated) |
| `/api/{api_version}/users/agents/agent/binaries/{filename}` | GET | Owner-scoped agent token | - | Download a verified agent release binary | Published filename → binary stream | — |
| `/api/{api_version}/users/database-engines` | GET | Authenticated tenant | - | List managed database engines or versions | Engine → supported versions and capabilities | - (Authenticated) |
| `/api/{api_version}/users/database-engines/{engine}/versions` | GET | Authenticated tenant | - | List managed database engines or versions | Engine → supported versions and capabilities | - (Authenticated) |
| `/api/{api_version}/users/database-instances` | GET | Authenticated tenant | - | List or create managed database instances | Filters → instance list | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}` | GET | Authenticated tenant | - | List, create, or delete database users | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/backups` | GET | Authenticated tenant | - | List, create, restore, or delete database backups | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/databases` | GET | Authenticated tenant | - | List, create, or drop databases | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/health` | GET | Authenticated tenant | - | Probe database instance health | Empty body → health result | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/replicas` | GET | Authenticated tenant | - | List, create, or remove database replicas | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/upgrade-path` | GET | Authenticated tenant | - | List available database upgrades | Empty body → compatible versions | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/usage` | GET | Authenticated tenant | - | Read database instance usage | Empty body → usage and limits | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/users` | GET | Authenticated tenant | - | List, create, or delete database users | Query parameters → requested resource | - (Authenticated) |
| `/api/{api_version}/users/database-instances/{id}/users/{username}/connection` | GET | Authenticated tenant | - | Read a masked database connection descriptor | Empty body → masked descriptor | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/agents/{name}` | PATCH | Organization member; writes require organization admin | - | Update a scoped agent | Changed name or tags → updated agent | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/limits` | PATCH | Organization member; writes require organization admin | - | Update database instance resource limits | Limits → updated instance | — |
| `/api/{api_version}/users/agents/{name}` | PATCH | Authenticated tenant | - | Update a scoped agent | Changed name or tags → updated agent | — |
| `/api/{api_version}/users/database-instances/{id}/limits` | PATCH | Authenticated tenant | - | Update database instance resource limits | Limits → updated instance | — |
| `/api/{api_version}/orgs/{slug}/agents` | POST | Organization member; writes require organization admin | - | Create a scoped agent | Agent name, tags, and expiry → agent and one-time token | — |
| `/api/{api_version}/orgs/{slug}/agents/heartbeat` | POST | Owner-scoped agent token | - | Report agent liveness | Heartbeat → updated status | — |
| `/api/{api_version}/orgs/{slug}/agents/policy` | GET | Owner-scoped agent token | - | Poll signed agent instructions | Sequence cursor → ordered instruction list (empty when no instruction types are defined) | — |
| `/api/{api_version}/orgs/{slug}/agents/register` | POST | Owner-scoped agent token | - | Register an agent | Agent identity → registered agent | — |
| `/api/{api_version}/orgs/{slug}/agents/report` | POST | Owner-scoped agent token | - | Report agent metrics | Metrics → stored report | — |
| `/api/{api_version}/orgs/{slug}/agents/{name}/token` | POST | Organization member; writes require organization admin | - | Rotate agent credential | Expiry → one-time token | — |
| `/api/{api_version}/orgs/{slug}/database-instances` | POST | Organization member; writes require organization admin | - | List or create managed database instances | Engine, name, version, and limits → created instance | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups` | POST | Organization member; writes require organization admin | - | List, create, restore, or delete database backups | Database or confirmation → backup metadata or operation result | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/backups/{backup}/restore` | POST | Organization member; writes require organization admin | - | List, create, restore, or delete database backups | Database or confirmation → backup metadata or operation result | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/databases` | POST | Organization member; writes require organization admin | - | List, create, or drop databases | Database name → database or operation result | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/replicas` | POST | Organization member; writes require organization admin | - | List, create, or remove database replicas | Replica name → replica or operation result | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/restart` | POST | Organization member; writes require organization admin | - | Start, stop, or restart a database instance | Action parameters → updated instance | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/start` | POST | Organization member; writes require organization admin | - | Start, stop, or restart a database instance | Action parameters → updated instance | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/stop` | POST | Organization member; writes require organization admin | - | Start, stop, or restart a database instance | Action parameters → updated instance | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/upgrade` | POST | Organization member; writes require organization admin | - | Upgrade a database instance | Target version → updated instance | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users` | POST | Organization member; writes require organization admin | - | List or create database users | User fields → user or user list | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/reveal` | POST | Organization member; writes require organization admin | - | Reveal a database credential once | Empty body → one-time credential | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/rotate` | POST | Organization member; writes require organization admin | - | Rotate a database user password | Empty body → one-time credential | — |
| `/api/{api_version}/users/agents` | POST | Authenticated tenant | - | Create a scoped agent | Agent name, tags, and expiry → agent and one-time token | — |
| `/api/{api_version}/users/agents/heartbeat` | POST | Owner-scoped agent token | - | Report agent liveness | Heartbeat → updated status | — |
| `/api/{api_version}/users/agents/policy` | GET | Owner-scoped agent token | - | Poll signed agent instructions | Sequence cursor → ordered instruction list (empty when no instruction types are defined) | — |
| `/api/{api_version}/users/agents/register` | POST | Owner-scoped agent token | - | Register an agent | Agent identity → registered agent | — |
| `/api/{api_version}/users/agents/report` | POST | Owner-scoped agent token | - | Report agent metrics | Metrics → stored report | — |
| `/api/{api_version}/users/agents/{name}/token` | POST | Authenticated tenant | - | Rotate agent credential | Expiry → one-time token | — |
| `/api/{api_version}/users/database-instances` | POST | Authenticated tenant | - | List or create managed database instances | Engine, name, version, and limits → created instance | — |
| `/api/{api_version}/users/database-instances/{id}/backups` | POST | Authenticated tenant | - | List, create, restore, or delete database backups | Database or confirmation → backup metadata or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/backups/{backup}/restore` | POST | Authenticated tenant | - | List, create, restore, or delete database backups | Database or confirmation → backup metadata or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/databases` | POST | Authenticated tenant | - | List, create, or drop databases | Database name → database or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/replicas` | POST | Authenticated tenant | - | List, create, or remove database replicas | Replica name → replica or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/restart` | POST | Authenticated tenant | - | List, create, or delete database users | User fields → user or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/start` | POST | Authenticated tenant | - | List, create, or delete database users | User fields → user or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/stop` | POST | Authenticated tenant | - | List, create, or delete database users | User fields → user or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/upgrade` | POST | Authenticated tenant | - | Upgrade a database instance | Target version → updated instance | — |
| `/api/{api_version}/users/database-instances/{id}/users` | POST | Authenticated tenant | - | List, create, or delete database users | User fields → user or operation result | — |
| `/api/{api_version}/users/database-instances/{id}/users/{username}/reveal` | POST | Authenticated tenant | - | Reveal a database credential once | Empty body → one-time credential | — |
| `/api/{api_version}/users/database-instances/{id}/users/{username}/rotate` | POST | Authenticated tenant | - | Rotate a database user password | Empty body → one-time credential | — |
| `/api/{api_version}/orgs/{slug}/database-instances/{id}/users/{username}/grants` | PUT | Organization member; writes require organization admin | - | Grant or revoke database access | Database and grant → updated grants | — |
| `/api/{api_version}/users/database-instances/{id}/users/{username}/grants` | PUT | Authenticated tenant | - | Grant or revoke database access | Database and grant → updated grants | — |
| `/api/{api_version}/users/hosting/domains` | GET | Authenticated tenant | - | List hosting-domain claims | Empty body → claimed domain list | - (Authenticated) |
| `/api/{api_version}/users/hosting/domains` | POST | Authenticated tenant | - | Claim a domain for hosting | Domain → claim and TXT proof token for `_verify.{domain}` | — |
| `/api/{api_version}/users/hosting/domains/{domain}/verify` | POST | Authenticated tenant | - | Verify hosting-domain ownership | Empty body → verified claim | — |
| `/api/{api_version}/users/hosting/domains/{domain}` | DELETE | Authenticated tenant | - | Release a hosting-domain claim | `confirm=true` → success; dependent resources prevent release | — |
| `/api/{api_version}/orgs/{slug}/hosting/domains` | GET | Organization member | - | List organization hosting-domain claims | Empty body → claimed domain list | - (Authenticated) |
| `/api/{api_version}/orgs/{slug}/hosting/domains` | POST | Organization admin or owner | - | Claim a domain for organization hosting | Domain → claim and TXT proof token for `_verify.{domain}` | — |
| `/api/{api_version}/orgs/{slug}/hosting/domains/{domain}/verify` | POST | Organization admin or owner | - | Verify organization hosting-domain ownership | Empty body → verified claim | — |
| `/api/{api_version}/orgs/{slug}/hosting/domains/{domain}` | DELETE | Organization admin or owner | - | Release an organization hosting-domain claim | `confirm=true` → success; dependent resources prevent release | — |
