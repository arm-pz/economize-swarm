# Changelog

## Unreleased

- Live run evidence (`evidence/2026-12-09-live-run-docs-pr.md`): `1` executed, `0` fail. A docs-only PR review (2 files, +105 lines) was gated to Single (`0` lenses), found `3` nits and `0` blockers, and the fixes were pushed. Seat pinning, the shared packet and Wave-1 halts are still `reviewed-only`.

## 0.1.0 (2026-12-09)

- Initial release of `economize-swarm` (Workflow 1: `draft-skill` -> `tune-skill` -> `prompts-to-skill-release`, plus `findable` discovery kit and MIT `LICENSE`).
- Structure & listing checks (`check_skill.py`, `check_listing.py`): `0 fail, 0 warn` (`866` description chars, `103` body lines; `257`-char GitHub About, `12` topics).
- Trigger tests (`TEST-CASES.md`): `0` live executed, `10` suite cases + `7` boundary-pair rows `reviewed-only` (`17` reviewed pass, `0` fail).
- Wave-1 EGM Swarm self-audit: `PASS` across `egm-correctness` and `egm-boundaries` on `Gemini 4 Hydrogen (Low)`.
