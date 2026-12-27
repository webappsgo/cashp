# AI Assistant Rules (PART 0, 1, 37)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never edit `AI.md`; it is the read-only implementation source of truth.
- Never guess requirements, paths, values, ownership, or ordering; search, read, verify, or ask.
- Never weaken security to simplify a workflow or freeze current behavior into tests when it conflicts with AI.md.
- Never skip required security, validation, accessibility, platform, documentation, or test work.
- Never create report files or add project work to the template-maintainer inbox.

## CRITICAL — ALWAYS DO

- Read the complete current AI.md PART and every cross-reference before implementing; read relevant IDEA.md business logic first.
- Search and read the whole topic before each change: code, tests, docs, configuration, translations, templates, examples, CI, Makefiles, rule files, IDEA.md, and TODO files. Classify every hit, update all applicable locations, then search again.
- Verify every named route, key, file, role, ordering, and failure behavior against its owning implementation before documenting it.
- Treat SPEC.md as the project exception layer, AI.md as implementation authority, and IDEA.md as product intent; global configuration is only a fallback.
- Check the on-disk AI.md, IDEA.md, SPEC.md, TODO.AI.md, TODO.md, and PLAN.AI.md fingerprints at the prescribed moments; use the newest contents.
- Fix findings immediately or track project implementation in TODO.AI.md. Record AI.md defects only in the named parent template inbox after searching for duplicates.
- Run the required gate once after related changes are complete and verify actual output before claiming completion.

## Key rules

- Never add a test that asserts behavior contrary to AI.md; tests prove the specification.
- Keep product WHAT in IDEA.md and technical exceptions in SPEC.md. Never copy AI.md implementation rules into IDEA.md.
- User-facing features are secure, accessible, responsive, localized, and usable without JavaScript unless AI.md explicitly requires it.
- AI.md PARTS 0–36 define implementation; PART 37 is the IDEA.md reference.

For complete details, see AI.md PART 0, 1, 37.
