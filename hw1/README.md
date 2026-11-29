# Homework 1: GPU Media Worker

Module 1 of [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation) (DataTalks.Club × Nebius).

![10 holiday cards with one fox character](contact_sheet.png)

## Idea

A series of 10 holiday greeting cards with one character: a small red fox cub in a green knitted scarf, in different winter scenes. A recurring character is a good test of how consistent a text-to-image model stays without reference images.

## Run

| | |
|---|---|
| Model | [Efficient-Large-Model/Sana_1600M_1024px_diffusers](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers) |
| Modality | Image, 512×512, 20 steps, guidance 4.5 |
| How | Notebook on a GPU (Google Colab, free tier) |
| GPU | NVIDIA Tesla T4, 16 GB |
| Run | One startup, one model load, ten generations |

Code: [hw1_sana_colab.ipynb](hw1_sana_colab.ipynb). Raw numbers: [metrics.json](metrics.json).

## Results

| Metric | Value |
|---|---|
| Startup (library install) | 5.4 s |
| Model load (incl. 9.7 GB download) | 106.3 s |
| Generation time per image | 11.88–13.42 s, **median 12.62 s** |
| Peak VRAM | 13.3 GB |

## Cost per asset

Price used for the projection: NVIDIA T4 on Colab Enterprise, $0.42/h (the actual run was free).

| | Value |
|---|---|
| Fixed cost per run, F | $0.0130 |
| Cost per image, c | $0.00147 |
| Cost per image at N = 1000 | **$0.001486** |
| Per-call API (fal.ai Sana, $0.001/MP, 512×512) | $0.000262 |
| Self-host breakeven | never (0) |

On an old T4 one generation costs more than a per-call API image, so self-hosting this model only pays off on faster GPUs.

## Note

T4 has no hardware bf16, so the VAE runs in float32 (bf16 convolutions fail with `GET was unable to find an engine`).
