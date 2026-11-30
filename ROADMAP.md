# tamlinux-tools roadmap

`tamlinux-tools` holds small, standalone C17 utilities statically linked
against `libtam` (`tam-file-select` and `tam-journal`).

- **Current version:** `0.1.3` (branch `dev`)
- **Progress:** All 1 phase done (in maintenance; no queued work)
- **Versioning:** `VERSION` tracks the suite version; individual tools
  may also report their own version with `--version`.

## Phase summary

| Phase | Versions | Goal | Plan | Status |
| --- | --- | --- | --- | --- |
| **P1** | 0.1.0–0.1.2 | Deliver `tam-file-select` and `tam-journal`, retire `tam-bundle`, and align with `libtam` | [P1-core-utilities.md](plans/P1-core-utilities.md) | Done (2026-11-26) |

## Phases and milestones

### Phase P1: Standalone Tamlinux C utilities (0.1.0–0.1.2) — [P1-core-utilities.md](plans/P1-core-utilities.md)

| Version | Milestone | Status |
| --- | --- | --- |
| **0.1.0** | `tam-file-select` (XDG Desktop Portal chooser via `libtam-portal`), `tam-journal` (plain-text daily journal), and retirement of `tam-bundle` | Done |
| **0.1.1** | Build against `libtam` 0.10.0 core fixes | Done (2026-11-26) |
| **0.1.2** | Adopt `libtam` shared-code primitives (`tam-journal` and `tam-file-select`) | Done (2026-11-26) |

## How a milestone is done

A milestone is done when `make test` passes and Fred has tried the build.
When a milestone changes tool code, bump `VERSION`, update the phase
plan, and update this roadmap in the same change.
