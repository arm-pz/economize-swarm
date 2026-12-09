# economize-swarm

Your EGM elephant runs on Opus, so every goldfish it spawns runs on Opus too. economize-swarm
is a standalone agent skill for Claude Code, Codex and Antigravity that conducts EGM (Elephant
Goldfish Model) reviews and agent Swarms so they stop paying frontier prices for narrow work.

- **Pins the model on every spawn.** Goldfish reviewers get `haiku` / `flash` at `low` effort,
  editing workers get `sonnet` at `medium`, and only the elephant stays on the frontier model.
- **Checks what actually ran.** After Wave 1 it confirms each child served on the model it was
  given, not a silent fallback, and stops if not.
- **Reads once.** One shared context packet (diff + `file:line` slices) instead of every
  goldfish re-reading the repo.
- **Short returns, early stops.** Bullet-only returns capped at 150–250 tokens; Wave 2 is
  skipped when Wave 1 finds a blocker.
- **Shows the saving.** Usage before and after, in a 6-line report at the end of every run.
- **Skips the swarm when it isn't worth it.** A docs tweak doesn't need seven goldfish.

Your lenses, waves and workers keep their shape. Only the settings that waste money change.

## Install

```bash
npx skills add arm-pz/economize-swarm --skill economize-swarm
```

Or copy the `economize-swarm/` folder into `~/.claude/skills/`, `~/.codex/skills/`,
`~/.agents/skills/` or `~/.gemini/config/skills/`, or upload `economize-swarm.zip` in your
skills settings.

Nothing else to install: it works on its own.

## Ask it things like

- "Run an EGM on this auth PR, but don't let the goldfish run on Opus."
- "My Antigravity swarm burned my whole quota in one run. Make the next one cheap."
- "Spawn four goldfish reviewers on this diff, haiku only, and tell me what it cost."
- "We have 7 reviewers about to scan the whole repo for a small config tweak. Make it cheap."

## What it changes, by runtime

| Runtime | Goldfish / scouts | Workers | Elephant |
| :--- | :--- | :--- | :--- |
| Claude Code | `model: haiku`, `effort: low` on each spawn | `model: sonnet`, `effort: medium` | session model |
| Codex | lightest model, `low` reasoning | mid-tier, `medium` | session model |
| Antigravity | `flash_lite` / `flash` | `flash` or mid-tier, `workspace: "share"` | coordinator |

Details, the fallback when a runtime forces inheritance, and an optional `goldfish` subagent
file that makes the pinning permanent are in [`references/model-tiers.md`](references/model-tiers.md).

## Scope

- **Handles:** EGM / Goldfish reviews, Antigravity `swarm` and `invoke_subagent` runs, and any
  run where a lead agent spawns parallel subagents.
- **Doesn't handle:** a single agent working alone with no subagents.

## Test results

- **Version `0.2.0`:** live runs in [`TEST-CASES.md`](TEST-CASES.md#live-runs); the rest of the
  suite is `reviewed-only`.
- **Live run 1 (`0.1.0`):** `1` executed, `0` fail. A docs-only PR review was routed to the
  elephant alone (`0` goldfish), which found `3` nits and `0` blockers. See
  [`evidence/2026-12-09-live-run-docs-pr.md`](evidence/2026-12-09-live-run-docs-pr.md).
- **Live run 2 (`0.2.0`):** slim EGM with `2` goldfish pinned to `haiku` @ `low` on this skill.
  `0` blockers, 6 of 8 findings applied. Each goldfish counted ~86k tokens for a ~3k-token
  packet, which is why the skill now recommends read-only goldfish. Served model not visible in
  that harness. See [`evidence/2026-12-09-live-run-2-pinned-egm.md`](evidence/2026-12-09-live-run-2-pinned-egm.md).
- **Wave-1 EGM Swarm self-audit (`0.1.0`):** `PASS` across `egm-correctness` and
  `egm-boundaries` (`Gemini 4 Hydrogen (Low)`).

## Version

See `CHANGELOG.md`.

## License

MIT — see [LICENSE](LICENSE).
