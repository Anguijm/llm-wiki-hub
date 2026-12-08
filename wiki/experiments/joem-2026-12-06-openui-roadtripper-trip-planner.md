# Prototype OpenUI generative-UI chat for Roadtripper trip planning

> Back to [[experiments-index]]

Source: **[Terminal AI Is Bad At Sales](https://www.youtube.com/watch?v=aIxzqBUTtjo)** · joem · 2026-12-06

**Status:** `backlog` · **Effort:** `medium`

---

## Hypothesis

If we run the open-source OpenUI Next.js chat app against a direct OpenAI-compatible endpoint (the local llama.cpp server on the Strix Halo box, with no Thesys key) and give it Roadtripper-style trip-planning prompts, then we can tell whether interactive itinerary components are worth their token overhead, because OpenUI injects component rules into context (10,534 input / 4,525 output tokens versus 307 / 144 for plain chat in the speaker's test).

## What they did

Pasted OpenUI's 'setup for agents' prompt into a coding agent in a new directory, chose the generative UI chat app, and told the agent to use a .env file with a direct provider URL, API key and model instead of a Thesys key. Pointed it at a free OpenRouter endpoint (Ernie 5.5) and ran it with bun. Tested a nutrition table, a compound-interest slider and a Friday-the-13th calendar widget. Then compared token logs with Open WebUI on the same prompt and model, and tried the built-in Trip Planner and Sales Dashboard demos.

## Relevance to YOLO loop

medium: generative UI via a component-rule prompt is a different way for agents to present output, but it is a product pattern rather than a development-process technique.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-12-07 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `joem-2026-12-06-openui-roadtripper-trip-planner` |
| Channel | joem |
| Video | [Terminal AI Is Bad At Sales](https://www.youtube.com/watch?v=aIxzqBUTtjo) |
| Published | 2026-12-06 |
| Ingested upstream | 2026-12-07 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
