# Prompt an agent to find implicit state machines in the Flutter calendar app

> Back to [[experiments-index]]

Source: **[Execution Is Free. How Ambitious Are You? — Jason Liu, OpenAI](https://www.youtube.com/watch?v=bFcob2p6u3A)** · aie · 2026-11-26

**Status:** `backlog` · **Effort:** `low`

---

## Hypothesis

If we prompt a coding agent with "find all the implicit state machines in my app" on the Flutter family calendar app, then we will surface scattered boolean-flag logic that can be made explicit and may remove bugs or speed up the app, because hidden state transitions are a common source of bugs and wasted work that agents can spot across a whole codebase.

## What they did

Jason Liu cited a tweet from Steve where the prompt "find all the implicit state machines in my app" was given to an agent. Commenters then reported their apps running about 20% faster. He used it as an example of asking naive but ambitious questions that apply software judgment, and he said good results still need multi-pass iteration rather than one-shot prompting.

## Relevance to YOLO loop

high: A whole-codebase structural-audit prompt that looks for hidden state machines is not among the existing review, gating or loop practices.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-11-28 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `aie-2026-11-26-implicit-state-machines-audit` |
| Channel | aie |
| Video | [Execution Is Free. How Ambitious Are You? — Jason Liu, OpenAI](https://www.youtube.com/watch?v=bFcob2p6u3A) |
| Published | 2026-11-26 |
| Ingested upstream | 2026-11-28 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
