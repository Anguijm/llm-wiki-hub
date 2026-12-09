# Plant bugs to prove PDF to CSV gates can fail

> Back to [[experiments-index]]

Source: **[Cursor Engineer's Fastest Growing Repo Is The Best Claude Code System](https://www.youtube.com/watch?v=NAcXnV03r_w)** · ail · 2026-12-06

**Status:** `backlog` · **Effort:** `low`

---

## Hypothesis

If we inject a handful of deliberate bugs (a shifted column, a dropped row, a rounded amount) into the PDF to CSV extraction and require each existing gate and twin script to fail on at least one of them, then we will find checks that pass vacuously, because a check that has never been seen failing gives no evidence that it can catch anything.

## What they did

The 100x system requires every verification check to fail once on a planted mistake before it counts toward a run finishing. It also tracks which code each check covers and marks a check out of date when that code is edited. The host showed this on a Spanish-learning app build, where checks were combined with a separate judge model. An extra final judge round caught a timezone bug that the earlier checks missed.

## Relevance to YOLO loop

high: Making each gate prove it can fail by catching a planted mutation is a different technique from the listed hard gates and twin scripts, since it tests the checks themselves rather than the work.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-12-08 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `ail-2026-12-06-planted-bug-check-validation` |
| Channel | ail |
| Video | [Cursor Engineer's Fastest Growing Repo Is The Best Claude Code System](https://www.youtube.com/watch?v=NAcXnV03r_w) |
| Published | 2026-12-06 |
| Ingested upstream | 2026-12-08 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
