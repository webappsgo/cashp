# AI Assistant Rules (PART 0, 1, 37)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL - NEVER DO

- Never edit AI.md; it is the read-only template source of truth.
- Never guess. Search the complete topic, read the owning PART and cross-references, and ask only when the spec remains silent or contradictory.
- Never treat IDEA.md, existing code, or global instructions as an override of AI.md; SPEC.md alone defines project-specific overrides.
- Never leave an implementation partial, an applicable check failed, or a completed task uncommitted.
- Never create report files except temporary AUDIT.AI.md for an explicit audit with more than five findings.
- Never put project work, code findings, or build failures in the template-maintainer inbox; it is only for AI.md defects.
- Never add AI attribution, weaken a gate, or add code/tests that contradict AI.md.

## CRITICAL - ALWAYS DO

- Read current AI.md PARTs and cross-references for the task; read IDEA.md business logic before changing product behavior.
- Inventory the whole topic across code, tests, docs, config, translations, templates, examples, CI, Makefiles, instruction files, IDEA, and TODO; classify every hit and search again after edits.
- Keep IDEA.md limited to product WHAT, SPEC.md to explicit overrides/optional activation, and AI.md to implementation HOW.
- Update IDEA.md when product features or business behavior change; do not duplicate AI.md implementation rules there.
- Recheck current on-disk AI.md, IDEA.md, and SPEC.md when their fingerprints change or context is compacted.
- Fix findings directly; use TODO.AI.md only for unfinished project implementation and the parent template inbox only for AI.md defects.
- Verify actual output with the prescribed gates before claiming completion; report checks that could not run.
- Refresh all 14 rule summaries from their current AI.md PARTs whenever AI.md is newer.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which file wins when rules conflict? | SPEC.md overrides AI.md for project-specific rules; AI.md wins over IDEA.md and global configuration. | PART 0, AI.md Structure |
| May AI.md be edited in the project? | No. It is read-only; template changes belong in the template source repository. | PART 0, Reading AI.md |
| What belongs in IDEA.md? | Product features, data models, business rules, audience, and explicitly permitted project declarations. | PART 0, IDEA.md Alignment |
| When is an audit report allowed? | Only for an explicit audit with more than five findings; delete it when resolved. | PART 0, Project Audit |
| What does task completion require? | All applicable requirements and gates pass, the TODO is true, the diff is reviewed, and the change is committed and pushed. | PART 1, Definition of Done |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| WHAT | Product behavior and business logic owned by IDEA.md. |
| HOW | Implementation patterns and requirements owned by AI.md PARTS 0-36. |
| Override | A project-specific rule recorded in SPEC.md; it outranks AI.md. |
| Requirement walk | A PART-by-PART comparison of every concrete AI.md requirement with its implementation. |
| Template inbox | `~/Projects/github/claudemgr/TODO.TEMPLATES.md`, for AI.md defects only. |

## QUICK REFERENCE

| Before | Do |
|---|---|
| A change | Read current task PARTs, cross-references, IDEA business logic, and task tracking. |
| Editing | Inventory all topic references; preserve user work; use exact spec names and behavior. |
| Finishing | Update docs/IDEA/TODO as required; run gates; inspect actual results; commit through the project workflow. |
| Finding an AI.md contradiction | Follow AI.md as written unless SPEC overrides it; report/log only the template defect in the designated inbox. |

---
For complete details, see AI.md PART 0, 1, 37.
