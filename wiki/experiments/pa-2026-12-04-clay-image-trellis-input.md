# Feed a gray clay image to TRELLIS in mini-forge and compare meshes

> Back to [[experiments-index]]

Source: **[This Local 3D AI Beats Trellis 2 on Detail (8GB VRAM)](https://www.youtube.com/watch?v=a6HRIrXJEkA)** · pa · 2026-12-04

**Status:** `backlog` · **Effort:** `low`

---

## Hypothesis

If we generate a grayscale clay version of each input image with an open-source image model (the video uses Qwen Image 2.1) and compare TRELLIS meshes made from the color image and the clay image, then geometry detail may improve because the video says the clay image sharpens geometry in Direct3D V3 refinement. Whether the effect carries over to plain TRELLIS is untested.

## What they did

The presenter ran a ComfyUI workflow (07) that uses Qwen Image 2.1 to turn the input image into a gray clay render. He fed the color and clay images together into Direct3D V3 (workflow 01) after a coarse mesh from VecShape or Trellis 2. He reports that VecShape plus Direct3D V3 usually stays truer to the input image than the Trellis 2 base mesh. The Direct3D nodes are Windows-only and need DINOv3 access, so the clay-image step is the only part we can try as-is on our setup.

## Relevance to YOLO loop

none: this is a 3D generation input trick, not an AI development practice.

## Status history

| Date | Status | Note |
|---|---|---|
| 2026-12-04 | `backlog` | Extracted from YOLO Watch Log sheet (Gemini) |

---

## Metadata

| Field | Value |
|---|---|
| Experiment ID | `pa-2026-12-04-clay-image-trellis-input` |
| Channel | pa |
| Video | [This Local 3D AI Beats Trellis 2 on Detail (8GB VRAM)](https://www.youtube.com/watch?v=a6HRIrXJEkA) |
| Published | 2026-12-04 |
| Ingested upstream | 2026-12-04 |
| Source | [yolo-projects/experiments.json](https://github.com/Anguijm/yolo-projects/blob/main/experiments.json) |

---

## Related pages

- [[yolo-projects]] - upstream pipeline that synthesized this experiment
- [[yolo-phase4-integration]] - how experiments are synced into this wiki
- [[experiments-index]] - all experiments
- [[index]] - wiki home
