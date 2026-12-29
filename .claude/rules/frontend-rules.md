# Frontend Rules (PART 16, 17)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never use a client-rendered framework for application pages; use server-rendered Go templates.
- Never require JavaScript for core navigation, forms, validation, or CRUD that HTML and CSS can provide.
- Never add inline styles, page-specific copies of shared components, or JavaScript alert/confirm/prompt dialogs.
- Never expose admin routes, private data, or internal error details on public pages.
- Never use noncanonical viewport breakpoints or `max-width` media queries; use the named mobile-first `min-width` breakpoints and container queries.

## CRITICAL — ALWAYS DO

- Render every required page on the server with the shared shell, theme tokens, responsive layout, semantic landmarks, and keyboard operation.
- Support dark, light, and automatic themes across public, account, admin, Swagger, and GraphQL pages.
- Translate user-visible text and set document `lang` and `dir` from the resolved locale.
- Keep admin routes beneath `/server/{admin_path}` and implement the full required settings and management interface.
- Give forms an accessible no-JavaScript path; use scripts only for capabilities HTML and CSS cannot provide.

## Key rules

- Escape untrusted output, validate every value on the server, and enforce CSRF on frontend writes, except the initial setup-token entry form whose token is its credential and which has no cookie yet.
- Use exactly one page container and the shared design-token, component, and form-size system; interactive targets are at least 44×44 px below the `md` breakpoint.
- Use the shared search, filter, result, pagination, summary, tag, and progress patterns. The homepage may render its product tool without card wrappers.
- Long URLs, IPv6 addresses, Tor addresses, hashes, and tokens must wrap without widening the page.
- Error pages retain a navigable page shell and use canonical safe, localized messages.
- Lock each form to one in-flight browser submission while retaining its ordinary server-rendered submit behavior.
- Register and test page routes, route-to-template behavior, component state matrices, both themes, RTL, responsive edges, accessibility, and no-JavaScript flows.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which layout system applies? | Mobile-first shared tokens, canonical viewport breakpoints for page layout, and container queries for components; `.btn-sm` uses the documented viewport `md` exception for its touch-target size. | PART 16, Responsive Design and Size Scale |
| What is the default for JavaScript? | HTML/CSS/server behavior first; JavaScript only for a capability those cannot provide. | PART 16, JavaScript Budget |
| How many page containers are allowed? | One shared page container; page content uses shared components and tokens. | PART 16, Page Shell |
| How should admin paths be mounted? | Under `/server/{admin_path}` with the configured admin path and required API parity. | PART 17, Routing |
| Which themes must pages support? | Dark, light, and automatic across every required public/admin/API-doc surface. | PART 16, Themes |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Page shell | Shared semantic landmarks, navigation, skip links, footer, and theme behavior. |
| Container query | Responsive styling based on component/container size, where specified by PART 16. |
| No-JavaScript flow | Server-rendered forms and navigation remain functional without scripts. |
| Admin session | The privileged browser session separate from regular-user sessions. |
| Registered page | A page route included in the implementation's page registry and conformance sweep. |

## QUICK REFERENCE

| Area | Rule |
|---|---|
| Markup | Semantic, keyboard-accessible, translated, and server-rendered; no inline style/script. |
| Forms | CSRF-protected, server-validated, accessible, and usable without JavaScript. |
| Layout | Shared shell/components, wrapping long values, mobile-first sizes and 44px targets below `md`. |
| Admin | Protect every operation, keep routes under the admin root, and supply required UI/API surfaces. |
| Verification | Cover route/template, themes, RTL, viewport edges, accessibility, no-JS, and error states. |

---

For complete details, see AI.md PART 16, 17.
