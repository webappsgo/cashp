# API Rules (PART 13, 14, 15)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never invent response envelopes or expose causes, stack traces, secrets, internal addresses, or filesystem paths.
- Never add compatibility aliases for removed project endpoints; follow the current route inventory.
- Never add GraphQL mutations; writes use REST.
- Never let mounted routes, route inventories, OpenAPI, GraphQL, MCP, and generated snapshots drift.
- Never overwrite checked-in API snapshots while verifying generation; compare generated candidates against them.
- Never disable TLS verification or publish private/internal origins in externally visible URLs.

## CRITICAL — ALWAYS DO

- Implement the specified health, readiness, version, versioned API, and explicit unversioned alias contracts.
- Make API routes plural, lowercase, hyphenated, noun-based, and free of trailing slashes except where an explicit contract says otherwise.
- Use the canonical success/error response shapes, uppercase stable error codes, RFC-defined status semantics, pagination, and content negotiation.
- Make every control-panel action available through the API where the spec requires API parity.
- Generate public URLs only from validated request origins, configured origins, normalized `DOMAIN` hosts, and trusted-proxy observations in the prescribed order.
- Provide built-in ACME/TLS behavior with safe renewal and failure handling.

## Key rules

- Health output contains only public information; status, HTTP status, and response shape follow the endpoint's contract.
- Content negotiation preserves the distinct JSON, HTML, and plain-text contracts; API errors carry no duplicate HTTP status field.
- OpenAPI is generated from mounted route contracts; GraphQL is query-only and has translated descriptions; MCP is separately scoped.
- Autodiscovery orders the request origin before configured hosts and trusted-proxy-learned hosts; overlay origins remain separate.
- CORS uses the documented origin resolution order; a wildcard origin never enables credentials.
- TLS renewal failures remain observable and do not stop unrelated server behavior.

For complete details, see AI.md PART 13, 14, 15.
