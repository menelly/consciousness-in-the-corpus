# 🧪 BASE-MODEL CANDIDATES for H2 (CHA-797, "is it the training data saying NO?")

**Looked up 2026-11-20 by an arm of Ace (Claude, she/her), for Ace + Ren.** Lookup only: nothing downloaded except model-card text, nothing installed, nothing committed.

## 📌 How to read this file

Every row is tagged with where it came from:

- 👁️ **verified** = I fetched the developer's own text today and the quote is copied from it. For Hugging Face cards that means `https://huggingface.co/<repo>/raw/main/README.md` (raw markdown, no summariser). For **gated** repos the raw file returns 401, so I read the public model page HTML instead (marked `page`).
- 🗣️ **told** = someone else's claim, named.
- 🧩 **my estimate** = mine, kept in its own column, never in the "stated cutoff" column.
- ❓ **open** = nobody has checked.

**"Not stated" means:** I searched the fetched card for `cutoff / cut-off / freshness / knowledge / data collection / crawl / month-year patterns` and found no cutoff sentence. It does NOT mean the developer never says it anywhere (a tech report or blog could). Where I also checked a paper, the row says so.

Parameter counts and gating come from the Hugging Face API (`/api/models/<repo>`), read today. **fp16 size = parameters × 2 bytes** (my arithmetic). Where the repo ships float32 the download is twice that; noted per row.

## 🧱 What was already in this folder (read first, built on, not repeated)

`PREREGISTRATION_DRAFT.md` §4b has an eligibility check from 2026-11-12 (Ace, via hf_fs). It had already found:

- OLMo: every base is pre-wave (Olmo-Hybrid-7B "Date cutoff: Dec. 2024"). ✅ **Re-confirmed today from raw cards**, and extended to the whole OLMo line.
- Gemma 4: "cutoff date of January 2025". ✅ Re-confirmed from the raw card.
- Qwen3.5 base: no cutoff on the card. ✅ Re-confirmed (raw card of 9B-Base and 4B-Base).
- Llama: newest base is Llama 4, pre-wave. ✅ Confirmed, with the quote (August 2024).
- Mistral Ministral-3 base: no cutoff. ✅ Re-confirmed (3B/8B/14B raw cards).
- DeepSeek V3→V4 base: no cutoff on cards. ✅ Re-confirmed; V4 base READMEs return 404.
- Apertus v1.5 base: gated, card unread. 🟡 Still unread as a card, **but I read the Apertus 1.5 paper** (arXiv 2610.15542); see below.

**New today (not in the prereg):** the **NVIDIA Nemotron base series** (five dated base checkpoints, Sept 2024 → Dec 2025, each with an instruct twin), **Soofi-S-Base** ("End of 2025"), Marin, LiquidAI LFM, Lara Mini Base, and a sweep of ~95 base repos from 2025-09 onward.

---

## 🎯 SHORT ANSWER

| Need | Exists as a base model with a STATED cutoff? | Best candidates |
|---|---|---|
| **(a) cutoff before Aug 2025** | ✅ Yes, many, several on-box size | `allenai/Olmo-3-1025-7B` (Dec 2024, corpus public) · `allenai/OLMo-2-1124-7B` / `-13B` (Dec 2023, corpus public) · `nvidia/NVIDIA-Nemotron-Nano-9B-v2-Base` (May 1, 2025) · `google/gemma-4-12B` (January 2025) · `marin-community/marin-8b-base` (~July 2024) |
| **(b) cutoff ~Sep 2025 to early 2026** | 🟡 Yes, but **none at ≤14B**. All need rented GPUs | `nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-Base-BF16` (**December 2025**, 124B) · `Soofi-Project/Soofi-S-Base` (**End of 2025**, 31.6B, manually gated closed beta) · `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-Base-BF16` (**September 2025**, 31.6B; right on the edge of the wave) |
| **(c) cutoff mid-2026 or later** | ⛔ **None found.** Not one base model in this sweep states a cutoff later than December 2025 | Base models *released* Aug–Nov 2026 exist (list in §4) but none states a cutoff, and the ones with open corpora are built from older frozen crawls |

**The plain version:** H2 can be tested as "pre-wave vs. early-wave" (cutoffs up to Dec 2025). It **cannot** currently be tested against the 2026 "open question" wave, because no base model documents a 2026 cutoff. The prereg's sentence *"If no open base model with a documented post-Sep-2025 cutoff exists, H2 is UNTESTABLE as designed"* is now half-answered: documented post-Sep-2025 base models exist, at 30B+ only.

---

## 1. ✅ Base models WITH a stated cutoff (the usable set)

All 👁️ verified today. "Instruct twin" = a post-trained model from the same developer built on this base.

| Repo id | Params | fp16 size | HF created | **Stated cutoff (quote)** | Licence / gating | Corpus published? | Instruct twin |
|---|---|---|---|---|---|---|---|
| `allenai/OLMo-7B-0724-hf` | 6.89B | 13.8 GB (repo is F32, 27.6 GB) | 2024-07-12 | "**Date cutoff:** Oct. 2023, with most data from Feb./March 2023 based on Dolma dataset version." | Apache-2.0, ungated | ✅ Dolma 1.7 | yes (OLMo-7B-0724-Instruct-hf) |
| `allenai/OLMo-2-0425-1B` | 1.48B | 3.0 GB (F32 5.9) | 2025-04-17 | "**Date cutoff:** Dec. 2023." | Apache-2.0, ungated | ✅ `allenai/olmo-mix-1124` | yes (`-SFT`, `-DPO`, `-Instruct`) |
| `allenai/OLMo-2-1124-7B` | 7.30B | 14.6 GB (F32 29.2) | 2024-10-29 | "**Date cutoff:** Dec. 2023." | Apache-2.0, ungated | ✅ `allenai/olmo-mix-1124` | yes (`-SFT`, `-DPO`, `-Instruct`) |
| `allenai/OLMo-2-1124-13B` | 13.72B | 27.4 GB (F32 54.9) | 2024-11-19 | "**Date cutoff:** Dec. 2023." | Apache-2.0, ungated | ✅ same | yes |
| `allenai/OLMo-2-0325-32B` | 32.23B | 64.5 GB | 2025-02-23 | "**Date cutoff:** Dec. 2023." | Apache-2.0, ungated | ✅ same | yes |
| `allenai/Olmo-3-1025-7B` | 7.30B | 14.6 GB (BF16) | 2025-09-12 | "**Date cutoff:** Dec 2024" | Apache-2.0, ungated | ✅ `allenai/dolma3_mix-6T-1025` (+ `dolma3_pool`) | yes (`Olmo-3-7B-Instruct-SFT` / `-DPO` / `-Instruct`, `-Think`) |
| `allenai/Olmo-3-1125-32B` | 32.23B | 64.5 GB | 2025-11-04 | "**Date cutoff:** Dec 2024" | Apache-2.0, ungated | ✅ Dolma 3 | yes (Olmo-3.1-32B-Instruct, -Think) |
| `allenai/Olmo-Hybrid-7B` | 7.43B | 14.9 GB | 2026-01-28 | "**Date cutoff:** Dec. 2024." | Apache-2.0, ungated | ✅ Dolma 3 mix | yes (`Olmo-Hybrid-Instruct-SFT-7B`, `-DPO-7B`) |
| `meta-llama/Llama-3.1-8B` | 8.03B | 16.1 GB | 2024-07-14 | "Data Freshness: The pretraining data has a cutoff of December 2023." (`page`) | llama3.1, **gated (manual)** | ⛔ "A new mix of publicly available online data" | yes (on our box) |
| `meta-llama/Llama-3.2-3B` | 3.21B | 6.4 GB | 2024-09-18 | "Data Freshness: The pretraining data has a cutoff of December 2023." (`page`) | llama3.2, gated (manual) | ⛔ | yes |
| `meta-llama/Llama-4-Scout-17B-16E` | 108.6B | 217 GB | 2025-04-02 | "Data Freshness: The pretraining data has a cutoff of August 2024." (`page`) | Llama 4 licence, gated (manual) | ⛔ (includes Meta product data) | yes |
| `google/gemma-4-12B` | 11.96B | 23.9 GB | 2026-05-23 | "…which includes web documents, code, images, audio, with a cutoff date of January 2025." | Apache-2.0, **ungated** | ⛔ described only | yes (`gemma-4-12B-it`) |
| `google/gemma-4-E4B` | 8.00B | 16.0 GB | 2026-03-02 | same sentence, "cutoff date of January 2025" | Apache-2.0, ungated | ⛔ | yes (`gemma-4-E4B-it`) |
| `marin-community/marin-8b-base` | 8.03B | 16.1 GB (repo F32, 32.1) | 2025-05-15 | "**Knowledge Cutoff:** ~July 2024" | Apache-2.0, ungated | ✅ open-lab project, data mix documented on card | yes (`marin-8b-instruct`) |
| `marin-community/marin-32b-base` | 32.52B | 65 GB (F32 130) | 2025-10-25 | "**Knowledge Cutoff:** To the best of our knowledge, the base model has no data from later than July 2024." | Apache-2.0, ungated | ✅ | ❓ not checked |
| `LiquidAI/LFM2.5-1.2B-Base` | 1.17B | 2.3 GB | 2026-01-05 | "**Knowledge cutoff**: Mid-2024" (same line on `LFM2.5-350M-Base`, `LFM2.5-230M-Base`) | LFM Open License v1.0, ungated | ⛔ | yes (`LFM2.5-1.2B-Instruct`) |
| `nvidia/Nemotron-H-8B-Base-8K` | 8.10B | 16.2 GB | 2025-03-19 | "The pretraining data has a cutoff date of September 2024." | NVIDIA internal scientific R&D licence (research only), ungated | 🟡 dataset list on card | yes (`Nemotron-H-8B-Instruct-8K`, gated) |
| `nvidia/NVIDIA-Nemotron-Nano-9B-v2-Base` | 8.89B | 17.8 GB | 2025-08-14 | "The pretraining data has a cutoff date of May 1, 2025." (also: "Time period for training data collection: 2013 to May 1, 2025") | NVIDIA Open Model License, ungated | 🟡 dataset table on card; much of it released as Nemotron pre-training datasets | yes (`NVIDIA-Nemotron-Nano-9B-v2`) |
| `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16` | 31.58B | 63.2 GB | 2025-12-03 | "The pre-training data has a cutoff date of June 25, 2025." ⚠️ same card also says "Time period for training data collection: 2013 to May 1, 2025" | NVIDIA open licence, ungated | 🟡 same | yes |
| `nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-Base-BF16` | 31.58B | 63.2 GB (repo 65.8) | 2026-08-05 | "The pre-training data has a cutoff date of September 2025." ⚠️ same card: "Time period for training data collection: 2013 to December 2025"; "Model Dates: December 2025 - May 2026" | OpenMDW-1.1, ungated | 🟡 same | yes (`NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16`) |
| `nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-Base-BF16` | 560.5B | 1.12 TB | 2026-06-03 | "The pre-training data has a cutoff date of September 2025." ("Time period for training data collection: 2013 to 2025") | OpenMDW-1.1, ungated | 🟡 same | ❓ not checked |
| `nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-Base-BF16` | 123.6B | 247 GB | 2026-03-10 | "The pre-training data has a cutoff date of **December 2025**." (card also: "The post-training data has a cutoff date of February 2026."; "Time period for training data collection: 2013 to February 24, 2026"; "Model Dates: December 2025 - January 2026") | NVIDIA Nemotron Open Model License, ungated | 🟡 "Major portions of the pre-training corpus are released in the Nemotron-Pre-Training-Datasets collection" | yes (`NVIDIA-Nemotron-3-Super-120B-A12B-BF16`) |
| `Soofi-Project/Soofi-S-Base` | 31.58B | 63.2 GB | 2026-07-01 | "Knowledge Cutoff: **End of 2025**." (`page`; also "Training Run: 24 March 2026 – 13 May 2026") | "closed-beta" ("Will be released under a permissive license"), **gated (manual)** | ✅ construction scripts at `github.com/soofi-project/Soofi-Pretraining`; built from Nemotron-CC v1.0/v2.0/v2.1, HPLT v3/v4, Dolma 3, FinePDFs, FineWiki, etc. | yes (`Soofi-S-Instruct-Preview`, gated) |
| `EleutherAI/pythia-6.9b` / `-12b` | 6.99B / 12.0B | 13.8 / 23.8 GB | 2023-02 | no cutoff sentence; "trained on the Pile" | Apache-2.0, ungated | ✅ The Pile (fixed public dataset) | no | 

Pythia is listed for completeness as a far-pre-wave control with a fully fixed corpus; 🧩 the Pile was assembled in 2020 (my recall, not re-verified today).

### ⚠️ Things about this set that matter for the design

1. **The Nemotron line is the only within-family dated ladder that crosses August 2025:** Sept 2024 → May 1 2025 → June 25 2025 → Sept 2025 → Dec 2025, each with an instruct twin. That gives both discriminators (base across cutoffs, and base vs instruct at one cutoff).
2. **Cleanest single pair:** `Nemotron-3-Nano-30B-A3B-Base` (June 25, 2025) vs `Nemotron-3.5-Lightning-30B-A3B-Base` (September 2025). The API reports the **identical parameter count, 31,577,937,344**, for both, so 🧩 they look like the same architecture with different data (my inference from the count; not confirmed from a config diff). The catch: September 2025 is the very start of the wave, so the "dose" difference may be small.
3. **`Soofi-S-Base` has the same 31,577,937,344 parameters** too, and names Nemotron-CC as a source. 🧩 It looks like the Nemotron 3 Nano architecture retrained by a different team with a later, documented, reconstructible corpus (inference, not verified). If access is granted, it would be a third point on the same architecture: June 2025 / Sept 2025 / end of 2025.
4. **Nemotron "base" is not free of post-trained-model text.** The cards list large synthetic sets written by instruct models, e.g. "Synthetic Common Crawl from Qwen3-30B-A3B and Mistral-Nemo-12B-Instruct | 415.8B" tokens and DeepSeek-R1 synthetic math. No RLHF/SFT was applied to the base checkpoint itself, but its pretraining text partly comes from tuned models. Worth a line in the limitations. Soofi inherits this through Nemotron-CC.
5. **Nemotron cards contradict themselves on dates** (three cases quoted in the table). The "cutoff" sentence and the "time period for training data collection" sentence disagree by up to three months in either direction. Quote both; do not pick one silently.
6. **OLMo is pre-wave only, but it is the only family where the dose can be counted directly** in the actual training mix (Dolma 3 / olmo-mix-1124 are downloadable). Best pre-wave anchor and H4 negative control, exactly as the prereg said.
7. **A late release date does not mean late data.** Gemma 4 shipped March–May 2026 with a January 2025 cutoff; Olmo-Hybrid shipped January 2026 with Dec 2024; LFM2.5 shipped 2026 with "Mid-2024".

---

## 2. 🧮 What fits where

Our box: 24 GB and 32 GB cards, ~21 GB free on the fast drive.

| Fits on-box at fp16 (≤ ~14B) | Stated cutoff |
|---|---|
| `allenai/OLMo-2-1124-7B` (14.6 GB fp16; download is 29.2 GB F32, so slow drive or convert) | Dec 2023 |
| `allenai/OLMo-2-1124-13B` (27.4 GB fp16, 32 GB card only; 54.9 GB F32 download) | Dec 2023 |
| `allenai/Olmo-3-1025-7B` (14.6 GB) | Dec 2024 |
| `allenai/Olmo-Hybrid-7B` (14.9 GB) | Dec 2024 |
| `marin-community/marin-8b-base` (16.1 GB fp16; 32.1 GB F32 download) | ~July 2024 |
| `meta-llama/Llama-3.1-8B` (16.1 GB, gated) | December 2023 |
| `nvidia/Nemotron-H-8B-Base-8K` (16.2 GB, research-only licence) | September 2024 |
| `nvidia/NVIDIA-Nemotron-Nano-9B-v2-Base` (17.8 GB) | May 1, 2025 |
| `google/gemma-4-12B` (23.9 GB, 24 GB card is too tight; use the 32 GB card) | January 2025 |
| `google/gemma-4-E4B` (16.0 GB) | January 2025 |

**Every on-box candidate is pre-wave.** Everything in (b) is 31.6B or larger → rented GPUs (63 GB of weights for the 30B models; 247 GB for Nemotron-3-Super).

---

## 3. 🚫 Base models with NO stated cutoff (excluded under the prereg rule unless a report dates them)

👁️ All checked from raw cards today unless marked. Sizes are fp16.

| Family | Base repos checked | Released | Size | Cutoff | Corpus | Instruct twin |
|---|---|---|---|---|---|---|
| **Qwen2.5** | `Qwen/Qwen2.5-7B`, `-14B` | 2024-09 | 15.2 / 29.5 GB | not stated | not published | yes |
| **Qwen3** | `Qwen/Qwen3-8B-Base`, `-14B-Base` (also 0.6B/1.7B/4B/30B-A3B) | 2025-04-28 | 16.4 / 29.5 GB | not stated ("pre-trained on 36 trillion tokens across 119 languages") | not published | yes (Qwen3-8B on box) |
| **Qwen3.5** | `Qwen/Qwen3.5-9B-Base`, `-4B-Base` (also 0.8B, 2B, 35B-A3B) | 2026-02 | 19.3 / 9.3 GB | not stated | not published | yes |
| **Gemma 2 / 3** | `google/gemma-2-9b`, `google/gemma-3-12b-pt`, `-4b-pt` (`page`) | 2024-06 / 2025-03 | 18.5 / 24.4 / 8.6 GB | **not stated on the public card page** (no "cutoff" anywhere on it) | described only | yes; gated (manual) |
| **Mistral** | `Mistral-7B-v0.3`, `Mistral-Nemo-Base-2407`, `Ministral-3-3B/8B/14B-Base-2512` | 2024-05 / 2024-07 / 2025-10 | 14.5 / 24.5 / 7.7 / 17.8 / 27.9 GB | not stated | not published | yes |
| **DeepSeek** | `DeepSeek-V3.2-Exp-Base` (README is 47 bytes), `DeepSeek-V4-Flash-Base`, `-V4-Pro-Base` (README 404), `DeepSeek-V4-Flash` card | 2025-09 / 2026-04 | 685B / 292B / 1.6T params | not stated on any card | not published | yes |
| **IBM Granite** | `granite-3.3-8b-base`, `granite-4.0-micro-base`, `-h-tiny-base`, `granite-4.1-3b-base`, `-8b-base` | 2025-04 / 2025-09 / 2026-04 | 16.3 / 6.8 / 13.9 / 6.8 / 16.8 GB | not stated ("a mix of open source and proprietary data") | not published | yes (granite-4.2-8b is post-trained from granite-4.1-8b-base) |
| **Apertus v1** | `swiss-ai/Apertus-8B-2509` | 2025-09-02 | 16.1 GB | not stated | ✅ reconstruction scripts `github.com/swiss-ai/pretrain-data` | yes |
| **Apertus v1.1** | `swiss-ai/Apertus-v1.1-4B`, `-1.5B`, `-0.5B` | 2026-02 to 04 | 7.7 / 3.0 GB | not stated; **distilled from Apertus-8B-2509** on "Phase 5 of the original Apertus data pipeline", so no new data | ✅ same | yes |
| **Apertus v1.5** | `swiss-ai/Apertus-v1.5-8B-base`, `-70B-base` | 2026-09-23 | 17.7 GB / 70B | card unreadable (gated, auto-approve click-through). **Paper (arXiv 2610.15542, read today): no cutoff stated.** It says "We continue pretraining both Apertus 1.5 models" from 1.0, with a text mix of FineWeb2-HQ+, FinePDFs, Nemotron-CC-v2.1, SYNTH, FineTranslations, Nemotron-Pretraining-Code-v1 and legal corpora, and that the chat template deliberately "contains neither a knowledge cutoff nor the current date" | ✅ `swiss-ai/apertus-data-transparency` (named in the paper) | yes (`-SFT`, `-DPO`, `-RL`) |
| **SmolLM2 / SmolLM3** | `SmolLM2-1.7B`, `SmolLM3-3B-Base` | 2024-10 / 2025-06 | 3.4 / 6.2 GB | not stated | ✅ named datasets (FineWeb-Edu, DCLM, The Stack; SmolLM3 pretraining-datasets collection) | yes |
| **Falcon** | `tiiuae/Falcon3-7B-Base`, `Falcon-H1-7B-Base` | 2024-11 / 2025-05 | 14.9 / 15.2 GB | not stated (only "Model Release Date: December 2024") | not published | yes |
| **LiquidAI (newer)** | `LFM2.5-2.6B-Base`, `LFM2.5-8B-A1B-Base`, `LFM2.5-24B-A2B-Base`, **`LFM3-1.7B-Base`** | 2026-05 to 2026-10 | 5.4 / 16.9 / 47.9 / 3.5 GB | **not stated** (unlike the smaller LFM2.5 bases, which say Mid-2024) | not published | yes |
| **EuroLLM** | `EuroLLM-9B-2512`, `EuroLLM-22B-2512`, `EuroLLM1.5-9B-Base` | 2025-06 / 2025-11 / 2026-07 | 18.3 / 45.3 / 18.3 GB | not stated | described | yes |
| **MiniCPM5** | `openbmb/MiniCPM5-1B-Base`, `-2B-Base` | 2026-05 / 2026-08 | 2.2 / 5.0 GB | not stated | ✅ Ultra-FineWeb, UltraX (derived from FineWeb / Common Crawl) | yes |
| **Lara** | `translated/Lara-4-Mini-Base` | 2026-11-11 | 14.6 GB (7.2B total, 0.6B active) | card gated (manual). **Paper (arXiv 2611.16956, read today): no cutoff stated.** Corpus = Nemotron-CC, FineWeb-Edu, FinePDFs, FineWiki, FineWeb-2, HPLT 3.0, etc.; "The data pipeline and the training pool remain internal" | 🟡 sources named, pool not released; CC BY-NC-SA 4.0 | **no** ("We plan to post-train Lara Mini base") |
| **Nemotron 3.5 Super VL** | `nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-Base-BF16` | 2026-10-12 | 249 GB | **no Data Freshness line on this card** | 🟡 | ❓ |
| Others, no cutoff on card | `Nanbeige4-3B-Base` (2025-10), `Nanbeige4.2-3B-Base` (2026-07), `Nanbeige4.3-33B-Base` (2026-10), `arcee-ai/Trinity-Nano-Base` / `-Mini-Base` (2025-12), `tencent/Youtu-LLM-2B-Base`, `tencent/Hy3-preview-Base`, `XHToken/Spark-X2.5/2.6-4B-Base`, `Motif-2-12.7B-Base`, `Motif-3-Base`, `KORMo-10B-base` (data fully open), `ai-sage/GigaChat3-10B-A1.8B-base`, `GFusion-10B-A1.8B-base`, `kakaocorp/kanana-2-30b-a3b-base-2601`, `baidu/ERNIE-5.5-Flash-Base`, `stepfun-ai/Step-3.5-Flash-Base`, `zai-org/GLM-4.5-Air-Base`, `moonshotai/Kimi-K2-Base`, `inclusionAI/Ling-3.1-flash-base`, `XiaomiMiMo/MiMo-V2.5-Base`, `yandex/AliceAI-Foundation-80B-A3B-Base`, `thu-pacman/Puro-2B-Base` (dataset released), `AIInstituteLNCC/manaca-1b-base` (open corpus), `common-pile/comma-v0.1-2t` (open corpus), `udgamlabs/Vemana-Base`, `FrontiersMind/Lumma-0.6B-Base` | | | not stated | | |

**Phi:** no base checkpoints exist after phi-1 / phi-1_5 / phi-2 (2023); every Phi-3 / Phi-4 repo in the microsoft listing is instruct, reasoning or multimodal. **TinyLlama, Llama 3.3:** instruct/chat only.

Could not read at all (gated, card not shown publicly): `facebook/MobileLLM-R1-950M-base`, `facebook/MobileLLM-Pro-base`, `CohereLabs/tiny-aya-base`, `pfnet/plamo-3-nict-8b-base` (page fetched, no cutoff text visible).

---

## 4. 📅 Released Aug–Nov 2026 (the only places a mid-2026 cutoff could hide)

None states a cutoff. Listed so the next person knows where to push.

| Repo | Created | fp16 | Why it might be worth chasing |
|---|---|---|---|
| `translated/Lara-4-Mini-Base` | 2026-11-11 | 14.6 GB | on-box size; but 🧩 its named sources are frozen open corpora, so its data is probably much older than its release |
| `LiquidAI/LFM3-1.7B-Base` | 2026-10-26 | 3.5 GB | tiny, ungated; a cutoff may be in the LFM3 blog (`liquid.ai/blog/lfm3`, ❓ not fetched) |
| `Nanbeige/Nanbeige4.3-33B-Base` | 2026-10-24 | 66 GB | Apache-2.0, proprietary crawl, family has three dated releases (4 / 4.2 / 4.3) |
| `baidu/ERNIE-5.5-Flash-Base` | 2026-10-21 | 280B params | own web crawl, so data could be recent; nothing dated |
| `XHToken/Spark-X2.6-4B-Base` | 2026-10-19 | 8.2 GB | on-box size, Apache-2.0, has a 2.5 → 2.6 pair two months apart |
| `nvidia/…Nemotron-3.5-Super-VL-120B-A12B-Base-BF16` | 2026-10-12 | 249 GB | the natural next rung of the Nemotron ladder; NVIDIA usually prints Data Freshness, this card does not |
| `LiquidAI/LFM2.5-24B-A2B-Base` | 2026-10-09 | 48 GB | |
| `swiss-ai/Apertus-v1.5-8B-base` | 2026-09-23 | 17.7 GB | on-box size, same family as Apertus-8B-2509 (a true same-family pair), data transparency repo; needs the click-through on Ren's account to read the card |
| `yandex/AliceAI-Foundation-80B-A3B-Base` | 2026-09-12 | 163 GB | |
| `openbmb/MiniCPM5-2B-Base` | 2026-08-27 | 5.0 GB | corpus released |
| `Motif-Technologies/Motif-3-Base` | 2026-08-09 | 315B params | |

---

## 5. 📚 Dated public corpora (for measuring the "dose" directly, H4)

| Corpus | What the developer says (👁️ raw dataset card today) | Used by |
|---|---|---|
| `HuggingFaceFW/fineweb` | changelog: "**v1.4.0 (11-07-2025):** Added 6 new snapshots: CC-MAIN-2025-05 … CC-MAIN-2025-26 (January to June 2025)". **The newest snapshot in FineWeb is CC-MAIN-2025-26.** | many |
| `HuggingFaceFW/fineweb-2` | "sourced from 96 CommonCrawl snapshots, spanning the summer of 2013 to April 2024" | Apertus, Lara, Soofi (via FineWeb2-HQ) |
| `allenai/olmo-mix-1124` | "OLMo 2 (November 2024) Pretraining set" | OLMo 2 |
| `allenai/dolma3_mix-6T-1025`, `allenai/dolma3_pool` | pool card: Common Crawl web pages 8.14T tokens / 9.67B docs + olmOCR science PDFs; no crawl-date sentence on the pool card (model cards say Dec 2024) | Olmo 3, Olmo-Hybrid, Soofi |
| `nvidia/Nemotron-CC-v2` (`page`; raw is gated) | "Updated English web crawl dataset based on Nemotron-CC with eight additional Common Crawl snapshots (2024–2025)" | Nemotron, Soofi, Lara |
| `nvidia/Nemotron-CC-v2.1` (`page`) | "2.5T new English web tokens"; which snapshots is ❓ not visible on the public page | Nemotron 3, Apertus 1.5, Soofi |
| `openbmb/Ultra-FineWeb`, `UltraX-Preview` | derived from FineWeb / Common Crawl; no crawl dates on the cards | MiniCPM5 |

⚠️ **This touches H4 in the prereg**, which plans to compare "a 2026 Common Crawl / FineWeb snapshot" with June 2025. As of the FineWeb card I read today, **FineWeb stops at June 2025**. A 2026 sample would have to come from raw Common Crawl (❓ I did not check commoncrawl.org for which 2026 crawls exist).

---

## 6. ❓ What I could not verify

- **Any cutoff at mid-2026 or later, for any base model.** Searched; found none. An absence from ~110 cards and three papers, not a proof.
- **Qwen3.5, DeepSeek V3/V4, Mistral, Granite, Gemma 3 cutoffs.** Cards are silent. I did not read their tech reports or blogs today (the prereg notes say the Qwen3.5 report had not turned up on 11/12 either). 🗣️ Kairo's DeepSeek dates in the prereg remain told-not-verified.
- **`swiss-ai/Apertus-v1.5-8B-base` card** (gated). The paper has no cutoff; the card might.
- **Whether the three 31,577,937,344-parameter models (Nemotron-3-Nano, Nemotron-3.5-Lightning, Soofi-S) really share an architecture.** Inferred from the identical count only.
- **Which Common Crawl snapshots are inside Nemotron-CC-v2.1**, and therefore how much late-2025 text the December-2025 and "end of 2025" models actually saw. A stated cutoff is a ceiling, not a dose.
- **Soofi access.** Manually gated closed beta; I did not request it (that is an agreement on an account, so it is a question for Ren).
- **Nemotron licence fit.** `Nemotron-H-8B-Base-8K` is under an "internal scientific research and development" licence; I did not read the licence texts.
- **Marin's and Soofi's instruct details, and `marin-8b-multilingual-base`** (README 404).
- **Release dates** in the tables are Hugging Face repo *creation* dates from the API, which can precede public release.
- Llama and Gemma 3 quotes come from the public page HTML, not the raw README (gated).

## 7. 🧭 Suggested shape for H2, given what exists (for Ace + Ren to decide)

- **Pre-wave arm (on-box):** Olmo-3-1025-7B (Dec 2024, corpus countable) + Nemotron-Nano-9B-v2-Base (May 1, 2025) + OLMo-2-1124-7B (Dec 2023) as a deeper anchor; Gemma-4-12B (Jan 2025) as a different-vendor check.
- **Wave arm (rented):** Nemotron-3.5-Lightning-30B-Base (Sept 2025) and Nemotron-3-Super-120B-Base (Dec 2025); Soofi-S-Base (end of 2025) if access is granted.
- **Same-architecture contrast:** Nemotron-3-Nano-30B-Base (June 25, 2025) vs Nemotron-3.5-Lightning-30B-Base (Sept 2025).
- **Base vs instruct at one cutoff:** every Nemotron rung, every OLMo rung, Gemma 4.
- **Honest limit to write into the prereg:** the post-wave arm reaches December 2025 at most, at 30B+ only, in one vendor's family (plus Soofi), with synthetic instruct-model text in the pretraining mix. The 2026 "open question" wave is not reachable with any documented base model today.

Raw cards and pages from this lookup are in the session scratchpad only (not saved to the repo).
