# Repository instructions

- Follow the [review gates](docs/review.md) and
  [project verification guide](docs/conventions.md).
- For Go changes, apply the [Go style](.agents/skills/go-style/SKILL.md) and
  the [Go architecture](.agents/skills/go-architecture/SKILL.md) rules where
  package boundaries or ownership change.
- Run focused tests during development. Before completing a Go change, run
  `build.cmd check` on Windows or `bash build.sh check` on Unix.
  Report the actual results and any checks that could not run.
- Keep existing lint and convention debt from increasing. Remove exceptions
  when their underlying findings are fixed.
- Use project-specific live or integration verification when changing the
  behavior it covers, and record which scenarios were actually exercised.

## Shared Go skills

Use a substantive `<package>.go` for new or restructured multi-file packages
and `cmd/<command>/main.go` for commands. Keep project-specific rules here. The two Go
skills are local copies maintained in OREM. From an OREM checkout alongside
this repository, run `python .agents/sync_go_skills.py server-domme`
to check for drift. Pass `--write` to update clean copies from OREM.
