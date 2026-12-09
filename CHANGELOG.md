# Changelog

## 0.2.0 (2026-12-09)

- **Spawn conductor at the core.** The skill now exists to stop an EGM elephant or Swarm lead on a frontier model from spawning goldfish and workers on that same model. Every spawn sets an explicit model and effort (Claude Code `model` / `effort` on the subagent tool; Codex and Antigravity equivalents in `references/model-tiers.md`).
- **Served-model check.** After Wave 1, confirm each child ran on the model it was given, and stop on a silent fallback.
- **Usage baseline and report.** Step 0 notes usage before the first spawn; the end-of-run report now has a `Usage` line and an "elephant only" form for runs with no children.
- **Standalone.** All handoffs to other skills are removed. The optional permanent `goldfish` subagent file is included in `references/model-tiers.md`, shown before anything is written.
- **Fewer orders.** Steps are framed as settings on the user's own run, with reasons; no review steps are added between waves.
- Test cases rewritten for the standalone scope (12 suite cases, 7 boundary rows); README, site page and discovery kit updated to match.
- Live run 2 (`evidence/2026-12-09-live-run-2-pinned-egm.md`): slim EGM on this skill, `2` goldfish pinned to `haiku` @ `low`. `0` blockers; 6 of 8 findings applied (Wave 2 gate, `worker` file, Codex effort, seat counts, `/effort` hedge). Each goldfish counted ~86k tokens for a ~3k-token packet, so `SKILL.md` now advises read-only goldfish (`tools: Read`). The served model wasn't visible in this harness.
- Live run 1 evidence (`evidence/2026-12-09-live-run-docs-pr.md`): `1` executed, `0` fail, on `0.1.0`. A docs-only PR review (2 files, +105 lines) was sized to the elephant alone (`0` goldfish), found `3` nits and `0` blockers, and the fixes were pushed.

## 0.1.0 (2026-12-09)

- Initial release of `economize-swarm` (Workflow 1: `draft-skill` -> `tune-skill` -> `prompts-to-skill-release`, plus `findable` discovery kit and MIT `LICENSE`).
- Structure & listing checks (`check_skill.py`, `check_listing.py`): `0 fail, 0 warn` (`866` description chars, `103` body lines; `257`-char GitHub About, `12` topics).
- Trigger tests (`TEST-CASES.md`): `0` live executed, `10` suite cases + `7` boundary-pair rows `reviewed-only` (`17` reviewed pass, `0` fail).
- Wave-1 EGM Swarm self-audit: `PASS` across `egm-correctness` and `egm-boundaries` on `Gemini 4 Hydrogen (Low)`.
