# P1: Standalone Tamlinux C utilities

- **Status:** done (version 0.1.2 on branch `dev`; in maintenance)
- **Versions:** 0.1.0 to 0.1.2

## Goal

Provide small, standalone C17 utilities statically linked against
`libtam`: `tam-file-select` (XDG Desktop Portal file chooser via
`libtam-portal`) and `tam-journal` (plain-text daily journal with private
drafts, per-day locks, and atomic replacement; design note in
`docs/plans/plain-text-journal.md`).

## Versions

- **0.1.0 (done):** Initial standalone utilities (`tam-file-select`,
  `tam-journal`) and retirement of `tam-bundle` after Tamlinux moved to
  direct pinned source builds.
- **0.1.1 (done 2026-11-26):** Adopted `libtam` 0.10.0 core fixes.
- **0.1.2 (done 2026-11-26):** Adopted `libtam` shared-code primitives.

## Acceptance

- `make test` (`tests/journal/test_journal.py`, `tests/run_tests.sh`,
  `tests/man.sh`) passes cleanly.

## Dependencies

`libtam` (`libtam.a`, `libtam-portal.a`) and POSIX libc.

## Risks

None (in maintenance).

## Open points

- New utilities or changes enter only from Tamlinux candidates on Fred's
  word.
