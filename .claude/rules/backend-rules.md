# Backend Rules (PART 9, 10, 11, 32)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never return raw causes, stack traces, database details, internal addresses, filesystem paths, or secret values to callers.
- Never store plaintext credentials; use Argon2id for passwords and SHA-256 hashes for tokens.
- Never fail open for authentication, authorization, rate limits, tenant boundaries, privacy, or security controls.
- Never add migration files, a migration table, destructive schema changes, unparameterized queries, or `SELECT *` in application code.
- Never let Tor or I2P failure take down ordinary server service.

## CRITICAL — ALWAYS DO

- Use the canonical error code, HTTP status, translated safe message, and only permitted redacted details.
- Create schema at startup with `CREATE TABLE IF NOT EXISTS`; apply additive, idempotent updates and preserve old data.
- Enforce ownership and authorization at data boundaries; use transactions, explicit columns, bounded timeouts, and the canonical retry rules.
- Sanitize all public output through the PART 11 pipeline; redact sensitive values from logs and audit sensitive actions.
- Keep rate limiting, authentication timing, security headers, CSP, CSRF, CORS, lockouts, and file/archive validation fail-closed.
- Auto-enable Tor when detected and implement required I2P support with the exact PART 32 runtime defaults and provider behavior.

## Key rules

- Cache failure preserves security controls; it never silently lifts limits. Keep cache keys bounded and apply the prescribed TTL/invalidation rules.
- Keep Single Instance and Cluster database ownership distinct; the shared remote database is authoritative in Cluster Mode, and Mixed Mode events contain complete rows rather than SQL.
- Keep audit logs structured, tamper-evident, redacted, and subject to the specified retention rules.
- Treat public health and well-known responses as public-safe; debug-only output is removed outside debug mode.
- Keep Tor/I2P addresses and keys under their distinct public/private handling rules; never regenerate a corrupt I2P identity silently.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| How are passwords and tokens stored? | Argon2id password hashes; SHA-256 token hashes; never plaintext. | PART 11, Credentials |
| How does schema evolve? | Startup-created schema and additive, idempotent changes; no destructive migration files or migration table. | PART 10, Schema |
| What happens when cache is unavailable? | Preserve security limits and use the specified safe fallback; never fail open. | PART 9, Cache |
| What happens when Tor/I2P is unavailable? | Ordinary server service remains available; overlay requests fail according to their contract. | PART 32, Runtime |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Single Instance Mode | Local database owns the server's authoritative state. |
| Cluster Mode | Shared remote database owns authoritative state; local files are cache/backup. |
| Mixed Mode event | Complete typed row data, never SQL text, replicated between nodes. |
| Output pipeline | The ordered sanitizing, allow-listing, redaction, and debug stripping applied before public output. |

## QUICK REFERENCE

| Area | Rule |
|---|---|
| Errors | Stable code and status; translated safe message; internal causes stay in protected logs. |
| Data | Parameterized explicit-column queries, bounded operations, transaction and ownership checks. |
| Logging | Structured, redacted, request-correlated; audit sensitive changes. |
| Controls | Auth, authorization, CSRF, CORS, CSP, rate limits, lockouts, and validation fail closed. |
| Overlays | Tor auto-detects; I2P is built in and follows PART 32 configuration and identity rules. |

---

For complete details, see AI.md PART 9, 10, 11, 32.
