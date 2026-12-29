# Configuration Rules (PART 5, 6, 12)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never check in generated runtime configuration or secrets, or replace an unreadable secrets file with defaults.
- Never hardcode development hostnames, addresses, ports, machine capabilities, or paths.
- Never use `strconv.ParseBool`; use `config.ParseBoolOrDefault` for configuration and `config.ParseBool` for request input.
- Never invent environment overrides or silently change configuration precedence, mode, or a valid lower-priority value after an invalid layer.
- Never expose secret values through configuration dumps, health, logs, errors, or readback fields.

## CRITICAL — ALWAYS DO

- Generate `server.yml` from embedded defaults at first run; use `server.d/` drop-ins and `secrets.yml` with the exact precedence and byte-wise ordering in PART 5.
- Separate every-start variables from init-only variables and use only the closed variable lists in PART 5 and PART 8.
- Validate/normalize paths, domains, URLs, and settings before use; invalid config values warn once and fall through to the next layer without stopping startup.
- Make every configuration setting editable in the admin UI, show its source, write to the supplying file or Cluster database, and keep secret fields write-only.
- Hot-reload settings except the exact restart-required keys; show a clear restart warning for those keys.
- Keep application mode and the per-run debug flag distinct; debug is never enabled from a persisted config key.

## Key rules

- Boolean input accepts the full PART 5 truthy/falsy contract; empty config values use the default, invalid request values return validation errors except the explicitly specified preferences forms.
- Use `DOMAIN` only after normalization for host resolution, CORS, and certificate names; `server.fqdn` is reference-only. Do not read `PUBLIC_ORIGIN`.
- Keep Cluster Mode's shared database authoritative; `server.d/cluster.yml` is its generated local cache/backup.
- Public IP refresh uses the built-in scheduler and the ordered plain-HTTP lookup services, with non-200 or invalid responses rejected.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which file is the baseline config? | Runtime-generated `server.yml`; never commit it. | PART 5, Config Files |
| Which source wins? | Apply the exact PART 5 source precedence; invalid values warn and fall through, valid lower layers remain usable. | PART 5, Precedence |
| How are booleans parsed? | Use `config.ParseBoolOrDefault` for configuration and `config.ParseBool` for request input. | PART 5, Boolean Parsing |
| Which FQDN value creates public URLs? | Normalized `DOMAIN` participates; `server.fqdn` is reference-only and `PUBLIC_ORIGIN` is not read. | PART 5, Host Resolution |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Init-only variable | Read during first-run initialization; not an every-start override. |
| Drop-in | A sorted file under `server.d/` merged under PART 5 precedence. |
| Secret field | Write-only configuration value; never returned in readback or dumps. |
| Cluster config cache | Generated local cache/backup; shared Cluster database remains authoritative. |

## QUICK REFERENCE

| Config behavior | Rule |
|---|---|
| Defaults | Generate from embedded defaults on first run; preserve unreadable secrets files. |
| Validation | Normalize and validate path, URL, domain, and setting values before use. |
| Admin changes | Every setting has UI, source display, correct persistence target, and restart state. |
| Modes | Production/development/debug remain distinct; debug is per-run, never persisted. |
| Scheduler | Public-IP lookup refresh is scheduled internally; reject bad status or address results. |

---

For complete details, see AI.md PART 5, 6, 12.
