# Docker Rules (PART 27)

⚠️ **These rules are NON-NEGOTIABLE. Violations are bugs.** ⚠️

## CRITICAL — NEVER DO

- Never put a Dockerfile in the repository root; use `docker/`.
- Never run production or development Compose stacks during automated AI testing.
- Never use the project tree for runtime volume data or secrets.
- Never run the container as root when a non-root runtime is specified.

## CRITICAL — ALWAYS DO

- Keep Dockerfiles, Compose files, rootfs overlays, and image documentation under `docker/`.
- Use minimal, reproducible images and the prescribed non-root user, paths, health checks, and signal handling.
- Use only the automated test Compose file through project test scripts, with runtime data in project-scoped temp storage.
- Test cleanup must identify the exact project container and remove it with `docker rm -v` so anonymous volumes are removed too.

## Key rules

- Runtime directories follow `{config_dir}`, `{data_dir}`, and `{log_dir}`; image paths must preserve those contracts.
- Keep image tags, labels, and build arguments aligned with project metadata.

## KEY DECISIONS (pre-answered)

| Question | Answer | Spec Reference |
|---|---|---|
| Where are Dockerfiles and Compose files? | Under `docker/`, including production, development, test, and AIO files. | PART 27, Directory Structure |
| Which Compose file may automated tests use? | Only `docker/docker-compose.test.yml`, through project test scripts. | PART 27, Compose |
| What is the runtime identity? | The prescribed non-root runtime unless a project SPEC explicitly defines an exception. | PART 27, Runtime User |
| Where does test runtime data live? | A unique project-scoped temp run directory, never the checkout. | PART 27, Test Workflow |

## TERMINOLOGY

| Term | Meaning |
|---|---|
| Rootfs overlay | Committed build-time files under `docker/rootfs/` or `docker/rootfs-aio/`. |
| Test Compose | The isolated test stack definition; it is not a production/development deployment file. |
| Runtime paths | Container paths for config, data, cache, and logs defined by PART 4. |
| AIO image | The all-in-one image with its own overlay and service supervision configuration. |

## QUICK REFERENCE

| Concern | Rule |
|---|---|
| Build | Reproducible multi-stage image, static binaries, metadata annotations, complete platform matrix. |
| Runtime | Preserve path contracts, non-root identity, health checks, signal handling, and service lifecycle. |
| Secrets/data | Do not bake secrets or runtime volumes into the image or use checkout paths for runtime state. |
| Cleanup | Remove only the exact project test container with `docker rm -v`; preserve unrelated resources. |

---

For complete details, see AI.md PART 27.
