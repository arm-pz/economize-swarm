# economize-swarm

Agent skill that cuts token and quota burn in multi-agent swarms and multi-lens EGM (Goldfish)
reviews for Claude Code, Codex, and Antigravity. Before spawning workers or reviewers, it gates
whether fan-out is warranted, pins lighter models and effort per role instead of inheriting
frontier defaults, distributes one shared context packet with bullet-only return caps, and halts
Wave 2 on the first blocker or quota spike.

## Install

```bash
npx skills add arm-pz/economize-swarm --skill economize-swarm
```

Other options:
- Upload `economize-swarm.zip` in your skills settings, or
- Copy the `economize-swarm/` folder into `~/.claude/skills/`, `~/.codex/skills/`,
  `~/.agents/skills/`, or `~/.gemini/config/skills/`.

## Ask it things like

- "Run an EGM Goldfish review on this auth PR without burning my Claude Pro window."
- "Set up a token-lean Swarm to refactor these four independent modules."
- "Stop my spawned reviewers from inheriting xhigh effort and eating credits."
- "We have 7 reviewers about to scan the whole repo for a small config tweak—make it cheap."

## Boundaries

- **Handles:** Pre-spawn fan-out gating, per-seat model/effort tiering, single-read shared context
  packets, compact bullet return schemas, Wave-1 circuit breakers, and Wave-1 quota checkpoints
  across EGM and Swarm runs.
- **Does not handle:** Single-agent tool batching (`economize-calls`), 1-to-1 worker delegation
  and diff checks (`opus-playbook`), single-task effort levels (`choose-effort`), persistent
  `~/.claude` or `.codex` config edits (`setup-claude-advisor`), post-run `/usage` drain audits
  (`diagnose-usage`), or fixed 4-seat architecture debates (`crash-test`).

## Test results

- **Version `0.1.0`:** `0` live executed, `0` fail, `10` suite cases + `7` boundary-pair rows
  `reviewed-only` (all pass by description read-through).
- **Structural & listing validators (`check_skill.py`, `check_listing.py`):** `0` fail, `0` warn.
- **Live runs:** `1` executed, `0` fail. A docs-only PR review was routed by step 1 to a single
  agent (`0` lenses), which found `3` nits and `0` blockers. See
  [`evidence/2026-12-09-live-run-docs-pr.md`](evidence/2026-12-09-live-run-docs-pr.md).
- **Wave-1 EGM Swarm self-audit:** `PASS` across `egm-correctness` and `egm-boundaries` (`Gemini 4 Hydrogen (Low)`).

## Version

See `CHANGELOG.md`.

## License

MIT — see [LICENSE](LICENSE).
