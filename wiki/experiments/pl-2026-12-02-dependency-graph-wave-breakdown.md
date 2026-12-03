# Break one Flutter calendar feature into a wave-based dependency graph

> Back to [[experiments-index]]

Source: **[How I turned my app idea into a dependency graph - Watch me ship an app #2](https://www.youtube.com/watch?v=XprUPQyZZEA)** · pl · 2026-12-02

**Status:** `backlog` · **Effort:** `medium`

---

## Hypothesis

If we have an agent interview us and turn one multi-part calendar feature into small chunks grouped in dependency waves, and then run each wave's chunks as parallel agents, then fewer chunks will need rework and merge conflicts will drop, because every chunk has a locked scope, an explicit contract and known upstream dependencies.

## What they did

Philipp used a custom project-breakdown skill. He fed it a voice-dictated brain dump and the existing prototype. The skill interviewed him on architecture, UI, auth and MVP scope. It produced an HTML dependency graph of 38 chunks, which he pushed back on until it held 59 chunks in 12 parallelizable waves. He wrote a shared domain glossary and contract first, using OpenSpec. Agents then one-shot individual chunks. He found they do well on well-scoped tasks from a careful plan and struggle to fix broken existing solutions.

## Relevance to YOLO loop

high: A chunk-level dependency graph with parallel waves and a shared contract written before any implementation is a planning-and-dispatch technique that none of the listed practices cover.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-12-03 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `pl-2026-12-02-dependency-graph-wave-breakdown` |
| Channel | pl |
| Video | [How I turned my app idea into a dependency graph - Watch me ship an app #2](https://www.youtube.com/watch?v=XprUPQyZZEA) |
| Published | 2026-12-02 |
| Ingested upstream | 2026-12-03 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
