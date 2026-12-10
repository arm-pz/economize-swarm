# Discovery Kit: economize-swarm

## 0. Baseline (2026-12-09)

### Name & Repo Search Baseline

| Query / Check | Project found? | Exact hits / Who ranks instead | Notes |
| :--- | :--- | :--- | :--- |
| `economize-swarm` (GitHub repo name) | No | `0` repo hits, `0` topic hits | Exact-name-free and topic-free |
| `economize-egm` (GitHub repo name) | No | `0` repo hits, `0` topic hits | Exact-name-free and topic-free |
| `swarm-budget` (GitHub repo name) | N/A | `7` repo hits, `0` topic hits | Collides with existing repos |
| `lean-swarm` (GitHub repo name) | N/A | `8` repo hits, `0` topic hits | Collides with existing repos |
| `"economize-swarm"` OR `"arm-pz/economize-swarm"` (Web) | No | `0` indexed results | Not yet published or indexed |

### Task Search Baseline (GitHub + Web)

| Query | Project found? | Comparable repos / results ranking | Where listed |
| :--- | :--- | :--- | :--- |
| `reduce subagent token usage` (GitHub) | No | `0` repo hits | — |
| `multi-agent token optimization skill` (GitHub) | No | `0` repo hits | — |
| `claude code subagent quota skill` (GitHub) | No | `0` repo hits | — |
| `subagent token` (GitHub) | No | `harshmann10/Antigravity-Telemetry` (26★), `ice-lfernandes/claude-code-mods` (12★), `njbraun/opencode-plugin-session-token-summary` (5★) | GitHub |
| `claude code token` (GitHub) | No | `teamchong/pxpipe` (8067★), `phuryn/claude-usage` (2353★), `soulduse/ai-token-monitor` (370★) | GitHub |
| `agent-skills token` (GitHub) | No | `yangyue1974/rams-braun-ui` (5★), `aliepratama/taiga-cli` (3★), `Zedan2552000/skill-token_efficiency` (0★) | GitHub |
| `"claude code" subagent token usage skill` (Web) | No | Official Anthropic Claude Code docs, community blogs (Composio, TrueFoundry, Streaver) | Web docs & blogs |

### Metadata Gaps (Local Folder)

- Repository is local only (`C:\Users\abdul\.gemini\antigravity\scratch\economize-swarm`); no GitHub remote, About text, topics, or tagged `v0.1.0` release yet.
- No `LICENSE` file present yet (must ask user to pick a license before publishing).
- No custom social preview image set yet (recommended: 1280×640 PNG under 1 MB showing name, one-line pitch, and install command).

---

## 1. Target Queries

1. `reduce subagent token usage claude code`
2. `stop claude code subagents inheriting xhigh effort`
3. `token efficient multi agent swarm skill`
4. `agent skill limit parallel code review tokens`
5. `economize multi agent llm quota codex claude`
6. `prevent subagent quota drain agent teams`
7. `shared context packet multi agent review skill`
8. `antigravity swarm token optimization skill`

---

## 2. Name Decision

| Candidate | GitHub `in:name` hits | GitHub `topic:` hits | Assessment |
| :--- | :--- | :--- | :--- |
| **`economize-swarm`** *(Recommended)* | `0` | `0` | Clean namespace, task-clear to strangers, covers both Swarm and multi-lens EGM runs |
| `economize-egm` | `0` | `0` | Clean namespace, but strangers searching for multi-agent token optimization do not search the acronym `egm` |
| `swarm-budget` | `7` | `0` | Collides with 7 existing repos |
| `lean-swarm` | `8` | `0` | Collides with 8 existing repos |

**Decision:** Lock **`economize-swarm`** (`arm-pz/economize-swarm`) — zero collisions, immediately clear to someone searching for multi-agent/subagent token control. *(Confirm before `gh repo create`.)*

---

## 3. GitHub Listing

**About (description, 350 character limit):**

```
Standalone agent skill that stops EGM goldfish and Swarm workers inheriting the lead's frontier model. Pins haiku/flash per spawn, checks what served, shares one context packet, stops on blockers, and reports usage before and after. Claude Code, Codex, Antigravity.
```

**Topics:** `agent-skills`, `claude-code`, `codex-cli`, `antigravity`, `multi-agent`, `subagents`, `token-optimization`, `quota-management`, `code-review`, `prompt-engineering`, `skill-sh`, `llm-cost`

**Homepage:** Leave empty until `site-page.md` is deployed to a live URL (e.g. on `skillsmith.tech`), then pass `--homepage "<live-url>"`.

**Social Preview Brief:** 1280×640 image (under 1 MB) showing `economize-swarm`, `"Gate fan-out, pin worker tiers, share one context packet"`, and `npx skills add arm-pz/economize-swarm --skill economize-swarm`.

**License Check:** MIT `LICENSE` file added (`Copyright (c) 2026 Abdul Rahman P Z`).

---

## 4. README Opening

From `0.2.0` the README opening is the live `README.md`: it leads with the inheritance problem
("your elephant runs on Opus, so every goldfish does too") and lists no sibling skills, because
the skill is standalone.

---

## 5. Release Notes (`v0.1.0`)

```markdown
Initial release of `economize-swarm` (v0.1.0):

- Four-step token guardrail for multi-agent Swarm and multi-lens EGM (Goldfish) runs:
  1. Pre-spawn fan-out gate (single agent vs. slim 2–3 lens Wave 1 vs. bounded Swarm)
  2. Per-seat model and effort pinning (`references/model-tiers.md`) to prevent silent frontier/`xhigh` inheritance
  3. Single-read shared context packet and compact bullet-only return schema (`references/egm-lens-tiers.md`)
  4. Wave-1 fail-fast circuit breakers, served-model verification, `/usage` checkpoint, and 2-return cap
- Validation: `check_skill.py` passed (`0 fail, 0 warn`, `866` description chars, `103` body lines); `TEST-CASES.md` includes `10` trigger/near-miss cases and `7` boundary-pair rows (`reviewed-only`; `0` live-executed).

Install: `npx skills add arm-pz/economize-swarm --skill economize-swarm`
```

---

## 6. Site Page

Drafted as a separate portable Markdown file at `site-page.md` (ready to publish on your skill site once a URL is chosen).

---

## 7. Distribution List & Entry Text

### Prepared Entry Text

- **One line (114 chars):** `Cut multi-agent Swarm and EGM review token burn via fan-out gates, role tiering, and Wave-1 stops. npx skills add arm-pz/economize-swarm`
- **Short description:** Agent skill for Claude Code, Codex, and Antigravity that stops spawned subagents and multi-lens reviewers from inheriting flagship models and `xhigh` effort, replaces repeated repo reads with one shared context packet, and halts Wave 2 on blockers.
- **Tags:** `agent-skills`, `claude-code`, `codex-cli`, `antigravity`, `multi-agent`, `subagents`, `token-optimization`
- **Links:** Repo `https://github.com/arm-pz/economize-swarm` · Install `npx skills add arm-pz/economize-swarm --skill economize-swarm`

### Target Surfaces *(submission/ingestion rules to confirm live at publish time)*

| Surface | Effort | Expected value | Action |
| :--- | :--- | :--- | :--- |
| **skills.sh (`npx skills`)** | Low (auto-indexes public GitHub repos with `SKILL.md` & `agent-skills` / `skill-sh` topics) | High (direct installer resolution) | Push public repo with topics above, then verify install command |
| **Caffeinity / Skillsmith (`arm-pz/caffeinity-skills`)** | Low (owned repo) | High (owned listing; the skill is standalone) | Add to marketplace / `workflow-router` W12 or cross-link |
| **Curated `awesome-agent-skills` lists** | Medium (PR following each repo's template) | Medium | Check live guidelines and open PR only after `v0.1.0` tag + `LICENSE` are live |
| **Community post (X / r/ClaudeAI)** | Medium | Medium | Post only after capturing a real before/after token or `/usage` trace from an actual Swarm/EGM run |

---

## 8. Apply Commands for `v0.1.0` *(historical; already applied)*

> Prerequisites before running: confirm final name (`economize-swarm`) and add a `LICENSE` file.

```bash
# 0. Initialize git locally (if not yet initialized)
cd C:\Users\abdul\.gemini\antigravity\scratch\economize-swarm
git init
git add .
git commit -m "feat: initial economize-swarm skill (v0.1.0)"

# 1. Create public GitHub repo and push
gh repo create arm-pz/economize-swarm --public --source=. --remote=origin --push

# 2. Apply GitHub About description and topics (add --homepage once site page is live)
gh repo edit arm-pz/economize-swarm \
  --description "Standalone agent skill that stops EGM goldfish and Swarm workers inheriting the lead's frontier model. Pins haiku/flash per spawn, checks what served, shares one context packet, stops on blockers, and reports usage before and after. Claude Code, Codex, Antigravity." \
  --add-topic agent-skills,claude-code,codex-cli,antigravity,multi-agent,subagents,token-optimization,quota-management,code-review,prompt-engineering,skill-sh,llm-cost

# 3. Tag and publish v0.1.0 release
git tag v0.1.0 && git push origin v0.1.0
gh release create v0.1.0 --title "v0.1.0" --notes "Initial release of economize-swarm (v0.1.0): 4-step fan-out gate, role/effort pinning, shared context packet, and Wave-1 circuit breakers for Swarm and EGM runs. Install: npx skills add arm-pz/economize-swarm --skill economize-swarm"
```

---

## 8b. `v0.2.0` Release *(run only after PR #1 is merged, and with the owner's go-ahead)*

Release notes:

```markdown
economize-swarm 0.2.0: a standalone spawn conductor for EGM and agent Swarms.

- Sets model and effort on every goldfish and worker spawn, so children stop inheriting the elephant's frontier model (`haiku`/`flash` @ `low` for goldfish, `sonnet` @ `medium` for workers).
- Checks which model served after Wave 1; captures usage before the first spawn and reports the delta.
- Standalone: no other skill needed. Optional `goldfish` (`model: haiku`, `tools: Read`) and `worker` subagent files, shown before anything is written.
- Live evidence: two runs in `evidence/`, including a pinned slim EGM where each general-purpose goldfish counted ~86k tokens for a ~3k-token packet.

Install: npx skills add arm-pz/economize-swarm --skill economize-swarm
```

Commands:

```bash
git checkout main && git pull
gh repo edit arm-pz/economize-swarm \
  --description "Standalone agent skill that stops EGM goldfish and Swarm workers inheriting the lead's frontier model. Pins haiku/flash per spawn, checks what served, shares one context packet, stops on blockers, and reports usage before and after. Claude Code, Codex, Antigravity." \
  --add-topic egm
git tag v0.2.0 && git push origin v0.2.0
gh release create v0.2.0 --title "v0.2.0" --notes-file release-notes-0.2.0.md
```

Save the release notes above as `release-notes-0.2.0.md` before the last command.

---

## 9. Re-Check Plan

- **Baseline date:** `2026-12-09` (`0` search hits; unpublished).
- **Re-check date:** `2026-12-30` (3 weeks after publishing).
- **What to compare:**
  1. Re-run all 8 target queries from Section 1 in web search and `gh search repos`.
  2. Check GitHub Insights (Traffic views, unique visitors, referring sites) and `skills.sh` visibility.
  3. Confirm cross-links from `arm-pz/caffeinity-skills` and sibling skills resolve cleanly.
