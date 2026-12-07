# Homework 01: GPU Media Worker
 
**Project:** Pip and the Lost Kite
**Author:** Evan Hofmeister
**Date:** 12/05/2026
 
---
 
## 1. Creative idea
 
**What is your creative idea, and why did you choose it?** (2–3 sentences)
 
> I created a 10-page children's picture book, "Pip and the Lost Kite," about a small fox cub in a yellow raincoat who finds a lost kite and returns it to its owner, a little owl. I chose it to test how well an open image model keeps one character consistent across ten different scenes, using only a fixed seed and an identical character description in every prompt. The story format turns ten prompt variations into one coherent piece, and I can reuse it in Homework 3 to add narration.
 
### Prompts
 
Each prompt is built as `CHARACTER + STYLE + Scene`, with the same seed for all 10 pages.
 
```python
CHARACTER = (
    "Pip, a small chubby red-orange fox cub with a big round head and short legs, "
    "large round black eyes, small black nose, pointed ears with dark brown tips, "
    "white chest fur and a fluffy white-tipped tail, "
    "wearing a bright yellow hooded raincoat with three round brown buttons "
    "and shiny green rubber boots"
)
 
STYLE = (
    "Children's picture book illustration in soft watercolor with light colored-pencil outlines, "
    "visible paper texture, warm pastel palette of peach, sage green and sky blue, "
    "soft diffused lighting, simple uncluttered background, cozy and gentle mood"
)
 
SCENES = [
    "Pip waking up in a cozy burrow under an old oak tree, rain falling outside the round doorway",
    "Pip happily jumping into a big puddle on a muddy forest path, splashes of water, light rain",
    "Pip discovering a tangled red diamond-shaped kite caught in a thorny bush, looking curious",
    "Pip holding the red kite and talking to a friendly green frog sitting on a lily pad in a pond",
    "Pip carefully crossing a small wooden bridge over a bubbling stream, holding the red kite",
    "Pip walking through a tall meadow of wildflowers as the sun breaks through the clouds",
    "Pip climbing a grassy hill toward a big tree where a sad little brown owl sits on a branch",
    "Pip handing the red kite to the little brown owl, who is smiling with wide happy eyes",
    "Pip and the little brown owl flying the red kite together on a hilltop, a rainbow in the sky",
    "Pip back home, curled up asleep in the cozy burrow, a small candle glowing, night outside",
]
 
PROMPTS = [f"{CHARACTER}. {STYLE}. Scene: {scene}." for scene in SCENES]
 
NEGATIVE = (
    "text, letters, words, watermark, signature, photorealistic, 3d render, "
    "extra limbs, deformed, blurry, dark, scary, multiple foxes"
)
```
 
---
 
## 2. Model
 
**Which model did you use?**
 
> `Efficient-Large-Model/Sana_1600M_1024px_diffusers` (Sana 1.6B, 1024x1024)
 
---
 
## 3. Modality
 
**Which modality: image, video, speech, music, or other?**
 
> Image
 
---
 
## 4. Run type
 
**How did you run it: Endpoint, DevLab, or Job?**
 
> Endpoint (Nebius Serverless AI Endpoint, called from my laptop)
 
---
 
## 5. GPU
 
**Which GPU: L40S, H100, H200, RTX PRO 6000, or other?**
 
> 1x NVIDIA L40S (48 GB), ____ (preemptible / on-demand)
 
---
 
## 6. Generation time
 
**What was your median generation time per asset, in seconds?**
 
> ____ s (TODO: fill in after the run)
 
| Asset | Generation time (s) |
|------:|--------------------:|
| 1     |                     |
| 2     |                     |
| 3     |                     |
| 4     |                     |
| 5     |                     |
| 6     |                     |
| 7     |                     |
| 8     |                     |
| 9     |                     |
| 10    |                     |
| **Median** |                |
 
---
 
## 7. Cost
 
**What is your projected cost per asset at 1,000 assets, in USD?**
 
> $____ (TODO: fill in after the run)
 
Formula:
 
```text
price_per_second  = price_per_hour / 3600
fixed_cost        = (startup_s + model_load_s) x price_per_second
cost_per_asset    = median_generation_s x price_per_second
projected_at_1000 = (fixed_cost + 1000 x cost_per_asset) / 1000
```
 
| Item                          | Value |
|-------------------------------|------:|
| GPU / tier                    | L40S, ____ |
| Price per hour (USD)          |       |
| Price per second (USD)        |       |
| Startup time (s)              |       |
| Model load time (s)           |       |
| Fixed cost per run (USD)      |       |
| Cost per asset (USD)          |       |
| Projected cost per asset at 1,000 assets (USD) |  |
 
---
 
## Setup
 
| Setting | Value |
|---|---|
| Platform | Nebius AI Cloud, Serverless AI Endpoint |
| Region | ____ |
| Model | `Efficient-Large-Model/Sana_1600M_1024px_diffusers` |
| GPU | 1x NVIDIA L40S (48 GB) |
| Resolution | 1024x1024 |
| Seed | 42 (fixed for all 10 pages) |
| Timing measured | ____ (server-side / client-side) |
 
---
 
## Results
 
Images: ____
 
Code: ____
 
Post: ____
 
