# Trial a lint-enforced /human folder for hand-tweakable logic

> Back to [[experiments-index]]

Source: **[The Revolution vs The Renaissance — Thariq Shihipar, OpenAI](https://www.youtube.com/watch?v=Qe9d9dWyED0)** · ls · 2026-11-25

**Status:** `backlog` · **Effort:** `medium`

---

## Hypothesis

If we split one small project into an agent-written core and a /human folder in a readable scripting language, with strict lint rules (high comment density, no single-letter variables, short lines), then the operator can read and change behavior directly without asking an agent, because the lint rules force agent-written code in that folder to stay legible.

## What they did

Thariq had agents write the engine primitives, such as a WebAssembly game engine. He put the gameplay logic in a separate /human folder written in a readable scripting language. Strict lint rules in that folder require high comment density, ban single-letter variable names and cap line length. This lets a human edit gameplay directly. He also ran thousands of automated balance simulations on his card game.

## Relevance to YOLO loop

high: A lint-enforced human-readable layer that keeps agent output editable by the operator is not among the existing practices, which cover review, gates and specs but not legibility enforcement.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-11-30 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `ls-2026-11-25-human-folder-lint-enforced-readable-layer` |
| Channel | ls |
| Video | [The Revolution vs The Renaissance — Thariq Shihipar, OpenAI](https://www.youtube.com/watch?v=Qe9d9dWyED0) |
| Published | 2026-11-25 |
| Ingested upstream | 2026-11-30 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
