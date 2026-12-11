# Audit and ablate the ops session's Claude Code AI layer

> Back to [[experiments-index]]

Source: **[Claude Has Outgrown Your Claude Code Setup (Fix This Now)](https://www.youtube.com/watch?v=-K91f75tYjU)** · cm · 2026-12-07

**Status:** `backlog` · **Effort:** `medium`

---

## Hypothesis

If we run the built-in /claude-api harness-audit three times on the always-on ops session's CLAUDE.md, skills, subagents and hooks, then ablate only the consistently flagged items against one repeatable task, we will find scaffolding that can be removed with no quality loss, because newer models internalize behaviors that older rules and hooks were built to force.

## What they did

Cole updated Claude Code and ran the built-in /claude-api harness-audit skill on a cloned repo with about 20 skills, 6 subagents and 8 hooks. It took about 5 minutes and returned about 20 findings in four buckets: things the model now does on its own, settings to retune, values to measure, and codebase-specific facts. It flagged a subagent pinned to retired Opus 4.1 and redundant verification and to-do instructions. He ran the audit several times and kept only findings that recurred, to filter out sycophantic nitpicks. He then ablated flagged items by having Claude implement the same GitHub issue with and without each rule, skill or hook (or with the open-source ablate-ai-layer skill). He kept deterministic test-runner hooks and small single-purpose sessions.

## Relevance to YOLO loop

high: Repeated audits keep only recurring findings, and each removal is A/B ablated on one fixed task. The existing model-upgrade checklist does not cover this removal-testing step.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-12-10 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `cm-2026-12-07-harness-audit-ablation` |
| Channel | cm |
| Video | [Claude Has Outgrown Your Claude Code Setup (Fix This Now)](https://www.youtube.com/watch?v=-K91f75tYjU) |
| Published | 2026-12-07 |
| Ingested upstream | 2026-12-10 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
