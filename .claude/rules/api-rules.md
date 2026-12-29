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

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Where do writes go? | REST; GraphQL is query-only. | PART 14, GraphQL |
| What does API base routing use? | `/api/{api_version}` with only explicitly defined unversioned aliases. | PART 14, API Routing |
| Which origin wins for generated URLs? | Use the prescribed validated request/config/DOMAIN/trusted-proxy order; never infer from an untrusted host. | PART 14, Origin Resolution |
| What replaces failed TLS renewal? | Keep the prior usable certificate and expose the failure; unrelated service behavior continues. | PART 15, Renewal |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Canonical API route | The versioned `/api/{api_version}/...` route defined by its route inventory. |
| Machine-only route | An API route with no browser page because it is consumed only by programs. |
| Route contract | Mounted routes plus IDEA/AI inventories, OpenAPI, GraphQL/MCP definitions, and generated snapshots. |
| Trusted proxy | A configured proxy whose observed origin data is accepted only under PART 14 rules. |

## QUICK REFERENCE

| Surface | Rule |
|---|---|
| Responses | Canonical success/error envelopes, status semantics, content negotiation, safe translated errors. |
| Routes | Lowercase plural nouns, hyphenated where needed, no trailing slash unless explicitly specified. |
| API parity | Match required admin actions and public page data; preserve documented machine-only exceptions. |
| Contracts | Keep route tables, mounted handlers, OpenAPI, GraphQL, MCP, and snapshots synchronized. |
| TLS | Validate hostnames, renew safely, and preserve service on ACME failures. |

---
For complete details, see AI.md PART 13, 14, 15.
