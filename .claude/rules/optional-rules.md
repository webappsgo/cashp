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

For complete details, see AI.md PART 34, 35, 36.
