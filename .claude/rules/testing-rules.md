# Testing, Documentation, and I18N Rules (PART 29, 30, 31)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never run machine-affecting tests or use the repository for runtime/test data.
- Never use production or development Compose files for AI testing.
- Never ship hardcoded human-readable strings outside the untranslated exceptions in PART 31.
- Never let locale key sets, placeholders, plural categories, or registry metadata drift.

## CRITICAL — ALWAYS DO

- Run tests in the prescribed isolated container/VM and use `/tmp/{project_org}/{internal_name}-XXXXXX/` for runtime data.
- Use the project test scripts and verify the actual command result; use Docker only as specified in PART 29.
- Keep `docs/` exclusively for MkDocs/ReadTheDocs and document every shipped operator, admin, API, and integration feature.
- Translate all human-visible web, admin, API, CLI, agent, email, health, and legal text; set HTML `lang` and `dir` correctly.

## Key rules

- English is the source catalog; every supported locale has identical keys and required CLDR plural categories.
- Unsupported locales fall back silently to English. Missing English keys fail the build.
- Keep README, docs, translation credits, and supported-language counts synchronized with actual files and features.
- Preserve server-rendered, keyboard-accessible, mobile-first pages and no-JavaScript forms.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Where do test/runtime artifacts go? | A unique child under the stable project temp root; never the checkout. | PART 29, Temp Workflow |
| Which Compose file may tests use? | Only the automated test Compose file through the project test scripts. | PART 29, Test Procedure |
| What does `docs/` contain? | MkDocs/ReadTheDocs prose/reference docs covering every shipped user/operator/admin/API/integration feature. | PART 30, Required Files |
| What is the locale source? | English catalog; every registered locale has identical keys/tokens and required plural forms. | PART 31, Catalog Integrity |
| What text remains untranslated? | Only named technical/brand/license/error/offline exceptions in PART 31. | PART 31, Translation Exceptions |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| E2E | Browser workflow verification of real rendered pages and application behavior. |
| Registered page | A route included in the shared page route/markup conformance coverage. |
| Locale registry | Single source of language code, names, direction, and plural categories. |
| Translation key parity | Identical message keys, placeholders, and required CLDR plural categories in every locale. |
| Untranslated exception | A specific fixed English surface explicitly listed in PART 31. |

## QUICK REFERENCE

| Check | Rule |
|---|---|
| Tests | Use prescribed isolated toolchain and test scripts; verify the actual child status. |
| Docs | Keep README, MkDocs pages, API, admin, security, integration, CLI, and translation docs current. |
| Pages | Preserve SSR, no-JS forms, keyboard access, mobile layout, themes, RTL, lang, and dir. |
| Catalogs | Keep registry/file/default sets aligned; validate keys, placeholders, plurals, and credits. |
| Artifacts | Keep coverage, runtime data, logs, builds, and generated candidates in project temp. |

---

For complete details, see AI.md PART 29, 30, 31.
