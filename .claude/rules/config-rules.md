# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never check in generated runtime configuration or secrets.
- Never hardcode development hostnames, addresses, ports, or machine capabilities.
- Never parse booleans with language-specific shortcuts; use the shared truthy/falsey contract.
- Never let a configuration error silently select a different runtime mode.

## CRITICAL — ALWAYS DO

- Generate configuration from embedded defaults at runtime in `{config_dir}/server.yml`.
- Validate configuration before starting listeners or services and report actionable errors safely.
- Apply precedence from lowest to highest: built-in defaults, `server.yml`, `server.d/` drop-ins in byte-wise name order, generated `server.d/cluster.yml` in Cluster Mode, `secrets.yml`, every-start environment variables, then command-line flags.
- Support the specified production, development, and debug modes without changing product behavior accidentally.
- Normalize every `DOMAIN` entry before validation and use the cleaned list for host resolution, CORS, and certificate names; `server.fqdn` is reference-only.
- Do not read `PUBLIC_ORIGIN`; `server.public_origin` is configured in `server.yml` or its drop-ins and uses the specified no-request scheme order.
- Refresh public IPv4 and IPv6 through the built-in scheduler using the ordered plain-HTTP lookup services; reject non-200 and invalid answers.
- Send `maintenance.notify.on_enter` email only to `contact.admin.email` using the `maintenance_entered` template; require configured email delivery.

## Key rules

- Keep server settings available through the admin panel and the documented configuration schema.
- Discover machine-specific defaults at runtime and validate paths and addresses before use.
- Never expose secrets in config dumps, health output, logs, or user-facing errors.

For complete details, see AI.md PART 5, 6, 12.
