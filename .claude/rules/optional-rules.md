# Optional Feature Rules (PART 34–36)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never implement PART 34, 35, or 36 unless `SPEC.md` explicitly activates it.
- Never assume a route, table, middleware, or UI exists when its optional feature is disabled.
- Never allow cross-user, cross-organization, or custom-domain ownership bypasses.

## CRITICAL — ALWAYS DO

- When enabled, implement the full feature contract, including schema, migration, auth, API, pages, admin controls, and tests.
- Enforce user ownership, organization roles, and domain proof at every operation.
- Keep optional routes absent when their feature is not mounted.
- Audit sensitive membership, ownership, token, and domain changes.

## Key rules

- Activation is declared only under `## Optional parts` in `SPEC.md`; `IDEA.md` describes product intent but does not activate these PARTs.
- Multi-user, organization, and custom-domain flows share the baseline security, localization, and accessibility requirements.
- Expose organization `show_activity` only when IDEA.md defines public organization-owned activity and which resources count; otherwise omit it from forms and API responses and leave its schema column unused.
- Public organization activity never includes private, unlisted, deleted, draft, test, member, audit, IP, or inferred activity.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which file activates PARTS 34-36? | SPEC.md `## Optional parts`; IDEA.md does not activate them. | PART 34, Activation |
| Are these parts optional after activation? | No. Every activated PART is non-negotiable and fully implemented. | PART 34, Scope |
| Can public organization activity be inferred? | No. Only IDEA-defined public organization-owned activity may be exposed. | PART 35, Public Activity |
| What protects a custom domain? | Proof/ownership validation and the exact TLS/host-routing contract. | PART 36, Verification |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Regular user | Non-admin account governed by PART 34. |
| Organization owner | User with the explicit owner role and organization-level authority. |
| Membership role | Organization permission level checked at each resource operation. |
| Verified custom domain | A domain with the proof required by PART 36 and an authorized owner. |
| Public activity | Only the resources IDEA.md explicitly says are public and organization-owned. |

## QUICK REFERENCE

| Part | Required boundary |
|---|---|
| Multi-user | Hash tokens, enforce ownership, and keep admin/user authentication separate. |
| Organizations | Check membership role and resource ownership at every handler/data boundary. |
| Custom domains | Verify proof, isolate routing/cookies/TLS, and prevent ownership reassignment bypass. |
| Disabled part | No tables, routes, config switches, stubs, or hidden UI for absent optional features. |

---

For complete details, see AI.md PART 34, 35, 36.
