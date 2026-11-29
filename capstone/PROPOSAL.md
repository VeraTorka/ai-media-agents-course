# Capstone Proposal: Retention Creative Factory

A media agent that turns player stats into a personalized creative for every player: a season recap for engaged players, a progress nudge for mid-engaged ones, and a win-back message for players at risk of churning.

Course: [Production AI Agents for Generative Media](https://github.com/DataTalksClub/production-ai-agents-for-media-generation) (DataTalks.Club × Nebius, 2026). Template: [proposal-template.md](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/projects/proposal-template.md).

## 1. Problem and User

- **User:** a game studio's LiveOps / CRM team (product manager, marketing, community) that needs personalized retention creatives for thousands of players. The game universe is fictional; no real studio data or brand assets are used.
- **Asset set per record:** the agent reads one player's stats, picks a campaign by segment and produces:

  | Segment (`EngagementLevel`) | Campaign | Assets |
  |---|---|---|
  | High | **Season Wrapped** — "your season in numbers" | Card image + voice recap |
  | Medium | **Next milestone** — progress nudge with a reward | Card image + voice message |
  | Low | **Win-back** — "we miss you" with a comeback gift | Card image + voice message; top 10 players by purchases also get a 5 s video |

- **Why it matters:** personalized recaps and win-back messages drive retention and reactivation, but making them by hand does not scale past a few segments. The factory reports the cost per accepted creative, so a PM can compare it with an agency or a per-call API before scaling to the full player base.

## 2. Input Records (CSV)

- **Dataset:** [Predict Online Gaming Behavior Dataset](https://www.kaggle.com/datasets/rabieelkharoua/predict-online-gaming-behavior-dataset) by Rabie El Kharoua, **synthetic** ("generated for educational purposes"), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). About 40k players; no real personal data.
- **Schema:** `PlayerID` (id), `Age`, `Gender`, `Location`, `GameGenre`, `PlayTimeHours`, `InGamePurchases`, `GameDifficulty`, `SessionsPerWeek`, `AvgSessionDurationMinutes`, `PlayerLevel`, `AchievementsUnlocked`, `EngagementLevel`. A derived `nickname` (e.g. `Player_9012`) is added from `PlayerID`.
- **Target batch:** `data/players_100.csv` — 100 records, stratified by `EngagementLevel` (seed 42), for `image` + `speech`. Video for 10 records: Low-engagement players with the highest `InGamePurchases` (deterministic).

## 3. GPU Media Models

| Role | Exact Model ID & Revision | Modality | Target GPU & Preset | Licence |
|---|---|---|---|---|
| `image` | `Efficient-Large-Model/Sana_1600M_1024px_diffusers` (`ac0da2ff...`) | Text-to-image, 1024×1024 PNG keyframe | `gpu-l40s-a` (`1gpu-8vcpu-32gb`) | [Apache-2.0 + Gemma terms](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers) |
| `speech` | `hexgrad/Kokoro-82M` (`f3ff3571...`) | Text-to-speech, MP3 voice message | `gpu-l40s-a` (`1gpu-8vcpu-32gb`) | [Apache-2.0](https://huggingface.co/hexgrad/Kokoro-82M) |
| `video` (10 records) | `Wan-AI/Wan2.2-TI2V-5B-Diffusers` (`b8fff731...`) | Image-to-video, 832×480 MP4, 5 s | `gpu-l40s-a` (`1gpu-8vcpu-32gb`) | [Apache-2.0](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B-Diffusers) |
| `check` (optional) | `openai/whisper` (size and revision pinned in Module 2) | Speech-to-text, voice QA | same worker | [MIT](https://github.com/openai/whisper) |

Planner and judge: an open LLM (text + vision) via Nebius Token Factory, OpenAI-compatible; the exact model is pinned in Module 2.

Exact text and numbers on the card are drawn with Pillow on CPU, not by the image model: Sana cannot render legible text, and the stats must be exact.

## 4. Pipeline & Quality Checks

**Brief → Planner (LLM) → GPU tools → Judge/Checks → Object Storage**

1. **Plan (LLM):** reads the record, chooses the campaign by segment and writes JSON: headline, card copy with 2–3 stats, `image_prompt` themed by `GameGenre`, `voice_script`, and `motion_prompt` for video records.
2. **Keyframe (`image`) + judge:** Sana renders the illustration; a vision LLM judge checks it. Failed keyframes retry up to 2 times with a new seed.
3. **Card (CPU):** Pillow composes the card: illustration + headline + the player's stats.
4. **Voice (`speech`):** Kokoro reads the script with one fixed preset voice for the whole run.
5. **Clip (`video`, async Job):** for the 10 selected win-back records, a GPU Job animates the accepted keyframe; the agent tracks the job ID and polls its state.
6. **Store:** every asset, the plan JSON and a per-record trace go to an S3-compatible bucket under `runs/<run_id>/<PlayerID>/`. A killed run resumes from the records whose assets are already stored.

**Which step runs asynchronously:** the video step, as Nebius Serverless Jobs with job IDs and persisted state.

**Acceptance criteria before an asset is accepted:**
1. **Keyframe matches the brief:** the judge confirms the genre theme from `image_prompt` is clearly visible and the image has no garbled text, logos or watermarks.
2. **Voice says the right thing:** the Whisper transcript of the voice message contains the player's nickname and the key stat from the record (e.g. `PlayerLevel`), and the clip is 5–20 s long.

## 5. Initial Budget Estimate (Lesson 1.5 cost model)

- **GPU rate:** L40S `gpu-l40s-a`, regular price **$1.5484/h** → `rate = $0.0004301/s` ([Nebius Compute pricing](https://docs.nebius.com/compute/resources/pricing), as quoted in the course). The preemptible price ($0.75/h) would roughly halve the totals.
- **Per-asset time (`t_gen`) and fixed cost (`F`)** from the Module 1 L40S measurements: image 4.42 s, speech 1.88 s, video 157.49 s; `F_image = $0.1140`, `F_speech = $0.1042`, `F_video = $0.3106` per worker run.
- **Marginal cost per asset (`c = rate × t_gen`):** image $0.00190, speech $0.00081, video $0.0677.

| Step | Generations (incl. ~20% retries) | Worker runs | Fixed, $ | Marginal, $ | Total, $ |
|---|---|---|---|---|---|
| Image | 120 | 2 | 0.228 | 0.228 | 0.456 |
| Speech | 120 | 1 | 0.104 | 0.097 | 0.201 |
| Video | 12 | 2 | 0.621 | 0.813 | 1.434 |
| **Total GPU** | | | | | **≈ $2.09** |

Planner and judge LLM calls (~200 calls) on Token Factory are expected to add under $1. Target: the whole capstone batch under **$5**, i.e. **≤ $0.05 per accepted player package**.

**Draft SLO for the run:** success rate ≥ 95% of records accepted; p95 time per image + voice package ≤ 30 s of GPU time; cost per accepted package ≤ $0.05.

## Reference from Homework 1

[hw1](../hw1/): Sana 1600M on a free Colab T4 took 12.6 s per 512×512 image (median of 10). On a T4 one image costs more than a per-call API image, which is why the capstone targets an L40S.
