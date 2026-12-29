# CI/CD Rules (PART 28)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never call Makefile targets from CI/CD.
- Never expose secrets to fork pull requests or untrusted code.
- Never use mutable/unverified third-party workflow actions where a pinned reference is required.
- Never publish a release or image from an unapproved branch or tag event.

## CRITICAL — ALWAYS DO

- Maintain equivalent required workflows for GitHub, Gitea/Forgejo, GitLab, and Jenkins.
- Run build, tests, lint, coverage, security, workflow-policy, and required platform checks.
- Pin external actions/plugins as specified and verify pinned revisions.
- Keep release artifacts, provenance, tags, and release notes consistent across providers.
- Secret scans use event-specific ranges: PR base/head or push before/after; new branches, schedules, and manual runs scan full history. Fail on `verified` always and `unknown` only for range scans, with `.github/trufflehog-exclude.txt` passed on every provider.
- Read `OFFICIAL_SITE` secrets through a step environment variable, validate it as a single-line HTTP(S) URL before writing the provider environment file, and pass it to linker flags as quoted shell data.

## Key rules

- CI commands are explicit shell commands and use the prescribed isolated toolchain.
- Provider-specific trigger and secret behavior must be checked against PART 28 before edits.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| May CI call Makefile targets? | No. CI uses explicit commands in the prescribed container; Jenkins uses its Docker toolchain. | PART 28, CI/CD vs Local Development |
| Which providers must be represented? | GitHub, GitLab, Gitea, Forgejo, and Jenkins; GitHub Pages docs workflow is GitHub-only. | PART 28, Workflow Files |
| Which secret-scan results fail? | `verified` always; `unknown` on range scans only. Full-history schedules/manual/new branches fail only verified results. | PART 28, Secret Scanning |
| How is `OFFICIAL_SITE` handled? | Read via step env, select site.txt first line or provider secret/variable, validate single-line HTTP(S) before env-file/build use. | PART 28, Build Info |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Code-changing workflow | CI/devel/image pipeline triggered for eligible non-documentation changes. |
| Release ref | Exact tag ref; only another run for that same tag may cancel it. |
| Build metadata | Explicit VERSION, COMMIT_ID, and BUILD_EPOCH for artifact/image jobs. |
| Full-history scan | Secret scan used for new branches, schedules, and manual runs. |

## QUICK REFERENCE

| Workflow concern | Rule |
|---|---|
| Permissions/actions | Least privilege; SHA-pin third-party actions and verify revisions. |
| Triggers | No fork-secret exposure or untrusted `pull_request_target`; no unapproved release event. |
| Caches | Only canonical project Go cache paths; provider-native cache is optional. |
| Outputs | Keep platforms, artifacts, checksums, tags, notes, SBOM, and provenance consistent. |
| Verification | Run build, tests, lint, coverage, security, workflow policy, and platform checks. |

---

For complete details, see AI.md PART 28.
