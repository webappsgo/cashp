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

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Which binaries ship? | `cashp`, required `cashp-cli`, and IDEA-enabled `cashp-agent`. | PART 7, PART 33 |
| Which targets are required? | Linux, macOS, Windows, FreeBSD × amd64 and arm64, with CGO disabled. | PART 7, Platform Matrix |
| What do bootstrap commands depend on? | No root, server, or runtime config for help, completion, or version. | PART 8, Bootstrap Commands |
| How is language selected? | Explicit flag, binary config, system locale, then English; bootstrap uses its no-config order. | PART 33, Language |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Server binary | `cashp`, the application server and service process. |
| Client binary | `cashp-cli`, the required operator/user command-line client. |
| Agent binary | `cashp-agent`, the lightweight headless component enabled by IDEA.md. |
| Bootstrap command | Help, completion, or version handling that works without service setup. |
| Display mode | Headless, CLI, TUI, or GUI capability selected by the prescribed detector. |

## QUICK REFERENCE

| Interface | Rule |
|---|---|
| Flags | Use only specified names, short forms, defaults, output streams, and sysexits codes. |
| Paths | Resolve per-OS config/data/cache/log/security paths; keep temporary/build output outside checkout. |
| Output | Respect JSON/text format, locale, terminal color/emoji capability, and `NO_COLOR`. |
| Client/agent | Follow server API contracts and do not expose credentials in args, output, logs, or errors. |
| Services | Use platform-specific service and privilege behavior; unsupported operations fail with specified codes. |

---

For complete details, see AI.md PART 7, 8, 33.
