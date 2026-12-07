# Homework 01: GPU Media Worker
 
**Project:** Pip and the Lost Kite
 
---
 
## 1. Creative idea
 
**What is the creative idea behind your asset? Why did you choose this topic?**
 
> My idea is a 10-page children's picture book about Pip, a little fox in a yellow raincoat who finds a lost kite and returns it to an owl. I went with a soft watercolor style with pastel colors, so it feels like a real bedtime storybook. I picked this because keeping the same character across many scenes is hard for image models, and I wanted to see how far a detailed prompt and a fixed seed could get me.
 
### Prompts
 
Each prompt is built as `CHARACTER + STYLE + Scene`, with the same seed (42) for all 10 pages.
 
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
 
> `Efficient-Large-Model/Sana_1600M_1024px_diffusers` (Sana 1.6B, 1024x1024)
 
---
 
## 3. Modality
 
> Image
 
---
 
## 4. Run type
 
> Endpoint (Nebius Serverless AI Endpoint, called from my laptop)
 
---
 
## 5. GPU
 
> 1x NVIDIA L40S (48 GB), preemptible ($0.81/hr = $0.000225/s)
 
---
 
## 6. Median generation time per asset
 
> 3.8 s
 
---
 
## 7. Projected cost per asset at 1,000 assets
 
> $0.0009
 
```text
fixed_cost        = (startup_s + model_load_s) x $0.000225
cost_per_asset    = median_generation_s x $0.000225
projected_at_1000 = (fixed_cost + 1000 x cost_per_asset) / 1000
```
 
| Item                                           |     Value |
|------------------------------------------------|----------:|
| Price per second (USD)                         | $0.000225 |
| Startup + model load (s)                       |       360 |
| Fixed cost per run (USD)                       |    $0.081 |
| Cost per asset (USD)                           | $0.000855 |
| Projected cost per asset at 1,000 assets (USD) | $0.00094 (~$0.0009) |
 
