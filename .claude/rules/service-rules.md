# Service Rules (PART 24, 25)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never run a privileged operation before validating its action and target.
- Never assume an init system or service manager exists from the OS alone.
- Never silently broaden privilege escalation, retry via a different identity without the prescribed consent, or hide an escalation failure.
- Never remove user data or the binary during service disable; uninstall follows the exact PART 24 deletion contract.

## CRITICAL — ALWAYS DO

- Detect the running service manager and implement its specified install, enable, disable, start, stop, restart, reload, status, and uninstall behavior.
- Follow the OS-specific elevation method order, explicit consent flow, and least-required operation scope.
- Honor the documented permanent-root exception in PART 24; this project activates it in SPEC.md.
- Keep service accounts, directory ownership, PID behavior, logging, and generated service definitions consistent across supported managers.
- Preserve platform-specific unsupported behavior and exit codes.

## Key rules

- PART 24 examples show the English default rendering; at runtime, human-readable service, maintenance, shell, and update help uses `cli.*` translation keys from PART 31. Command syntax, flags, subcommands, paths, configuration keys, and exit codes stay literal.
- PART 25 service support preserves user data and follows each manager's install path, process lifecycle, configuration reload, and status contract.
- Windows uses its specified Virtual Service Account; Unix behavior follows the applicable privilege model and system user/group rules.
- Service templates are platform-specific and must keep generated scripts/units aligned with the current paths, permissions, hardening, signals, and restart semantics.
- Cover service configuration and lifecycle behavior on every supported platform and init system.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Is the server permanently root? | Yes for this project by SPEC.md exception; tenant workloads remain isolated. | PART 24, SPEC Privilege Override |
| May escalation silently change identity or scope? | No; use exact OS method order, operation scope, consent, and failure behavior. | PART 24, Escalation |
| How is Unix service behavior selected? | Detect the actual installed manager; OS alone does not establish it. | PART 24, Service Manager Detection |
| How does help language work? | Human-readable runtime help is translated; command syntax and identifiers remain literal. | PART 24, CLI Help; PART 31 |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Privilege escalation | OS-specific consented elevation for one validated operation. |
| Service manager | Detected systemd/OpenRC/runit/SysV/launchd/rc.d/Windows manager. |
| Permanent-root exception | SPEC.md override preserving root for native host administration. |
| User service | Per-user service registration and paths, distinct from system service. |
| Unsupported operation | A platform/manager action that returns its specified safe error/exit code. |

## QUICK REFERENCE

| Lifecycle | Rule |
|---|---|
| Install/manage | Validate action/target first; use the correct manager and minimum privilege scope. |
| Disable/uninstall | Preserve user data and binary except for exact uninstall-contract deletions. |
| Runtime | Keep service account, ownership, PID, logs, signals, restart, and reload semantics aligned. |
| Platform | Follow each manager's native files/paths and explicit unsupported behavior. |
| Windows | Use the specified Virtual Service Account and Windows service contract. |

---

For complete details, see AI.md PART 24, 25.
