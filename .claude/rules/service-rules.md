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

For complete details, see AI.md PART 24, 25.
