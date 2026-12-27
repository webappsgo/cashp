# Binary Rules (PART 7, 8, 33)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never enable CGO in required binaries or omit a required OS/architecture target.
- Never expose credentials in CLI output, logs, process arguments, or errors.
- Never make bootstrap help, completions, or version output require root, a server, or configuration files.
- Never use unapproved flags, environment variables, binary names, output formats, or configuration locations.

## CRITICAL — ALWAYS DO

- Build server `cashp`, required client `cashp-cli`, and the required agent `cashp-agent` because IDEA.md declares `Component: agent`.
- Build linux, darwin, windows, and freebsd for amd64 and arm64 with `CGO_ENABLED=0`; keep output outside the checkout.
- Support the prescribed flags, output/error streams, exit codes, formats, secure paths, shell completions, and no-argument behavior.
- Keep the client and agent aligned with server API contracts; pass the selected language to requests.
- Detect TTY, terminal, color, and emoji capabilities consistently; a non-empty `NO_COLOR` disables both color and emojis.

## Key rules

- Resolve output language from `--lang`, the binary's config key, system locale, then English; bootstrap help uses the no-config resolution order.
- Keep service, privilege, PID, signal, path, and install behavior platform-specific and fail safely when unsupported.
- Keep Tor/I2P control in the server binary; required dependencies and runtime data are not embedded.

For complete details, see AI.md PART 7, 8, 33.
