# Hi, I'm Tseng Kuang (曾曠 / 日廣)

**Full-Stack AI Systems Engineer** based in Taiwan — building end-to-end web/mobile products and production AI systems from **hardware procurement & model fine-tuning/deployment** to **real-time Voice AI**, a **4,000+ player commercial AI game**, and **Apple Silicon MLX / Metal open-source kernels**.

[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-dsif2012-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/dsif2012)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kuangtseng-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kuangtseng/)
[![Mugen Trial Space](https://img.shields.io/badge/Product-Mugen%20Trial%20Space-10B981)](https://mugentrialspace.com/)

---

## Full-Stack & Production AI Systems

- **[Mugen Trial Space (無限試煉空間)](https://mugentrialspace.com/)** *(Co-Founder)* — Commercial AI-agent narrative game with **4,000+ registered players** and **10,000+ turns/hour** capacity on Cloudflare Workers / Durable Objects / D1, pairing cloud LLMs with self-trained local decision models to control per-turn latency and cost.
- **Full-Stack Web & Cross-Platform Apps** — End-to-end architecture, UI/backend, payment integration, and cloud deployment across Next.js, Vue, TypeScript, FastAPI, Refine, Flutter, and React Native (including company web platform [shacom.tw](https://shacom.tw/), internal ops dashboards, and client apps).
- **FinTech AI, Model Fine-Tuning & Hardware Deployment** *(Data & AI Engineer, 3+ yrs)* — Solely owned the full lifecycle from **GPU / Apple Silicon hardware sizing & procurement** through **model fine-tuning, quantization, and production serving**:
  - **Credit Risk & Scheduled Review**: Cut review turnaround from days to **< 1 hour**, reducing default rate by **70%**.
  - **Real-Time Voice AI Telephony**: Self-hosted multi-line SIP server, custom Answering Machine Detection (AMD), fine-tuned local routing models, and streaming ASR / LLM / TTS in production.
  - **High-Throughput Data & Retrieval**: Hybrid cloud-local multi-model pipeline (**10,000+ tasks/hr**), Redis Stack feature search (minutes → **< 3 s**), CNN-assisted web scraping, and OCR/ASR + LLM extraction.
- **NextEdge AI Studio** *(Co-Founder)* & Technical Advisor for **Qitu (歧途)** and **SausageMenu** — custom LINE/voice AI agents, local deployment & hardware advisory, and full-stack product delivery.

---

## Open-Source Contributions & Local Inference (MLX / Metal)

### Active Pull Requests
| Project | PR | Highlights |
|---|---|---|
| [`ml-explore/mlx-lm`](https://github.com/ml-explore/mlx-lm) | [#2203](https://github.com/ml-explore/mlx-lm/pull/2203) | Mistral 5 / NemoChonk-Nano-95B-A7B architecture, custom fused Metal Gated DeltaProduct (Householder) kernel & DSA sparse attention (**72.8 tok/s** on M5 Max) |
| [`OpenFormosa/BlueMagpie-TTS-v2`](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | [#6](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/6) | Apple Silicon MLX flow/text-encoder backend (**2.86×** speedup, 61.9–64.4 dB SNR) |

### Merged Upstream PRs (9)
- **[`jundot/omlx`](https://github.com/jundot/omlx)**: [#6580](https://github.com/jundot/omlx/pull/6580) O(1) GDP snapshot rollback, native MoE combine (`moe_weighted_sum`), 1-pass wide-residual RMSNorm, fused H=4 DSA Indexer Metal kernel & verify SDPA (**+25% 8K prefill / +3% MTP decode** on M5 Ultra); [#6581](https://github.com/jundot/omlx/pull/6581) per-model `skip_vision_encoder` / Memory Saving option (**−3.34 GB** RAM for 48–64 GB Macs)
- **[`OpenFormosa/BlueMagpie-TTS-v2`](https://github.com/OpenFormosa/BlueMagpie-TTS-v2)**: [#2](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/2) Fast Euler ODE sampling (**2.9×** speedup on RTX 4090), [#5](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/5) speech intelligibility/speaker/acoustic evaluation suite
- **[`OpenFormosa/BlueMagpie-TTS`](https://github.com/OpenFormosa/BlueMagpie-TTS)**: [#7](https://github.com/OpenFormosa/BlueMagpie-TTS/pull/7), [#8](https://github.com/OpenFormosa/BlueMagpie-TTS/pull/8) — Apple Silicon MLX backend (**3.5×** faster), int8/int4 quantization, CLI & batch inference
- **[`OpenFormosa/Barbet`](https://github.com/OpenFormosa/Barbet)**: [#1](https://github.com/OpenFormosa/Barbet/pull/1), [#2](https://github.com/OpenFormosa/Barbet/pull/2) — MLX backend for Taiwanese Mandarin/Hokkien/Hakka acoustic front-end
- **[`OpenFormosa/BlackBear-ASR`](https://github.com/OpenFormosa/BlackBear-ASR)**: [#6](https://github.com/OpenFormosa/BlackBear-ASR/pull/6) — Apple Silicon MLX inference + int8/int4 quantization

### Hugging Face Releases ([`dsif2012`](https://huggingface.co/dsif2012))
- **[NemoChonk-Nano-95B-A7B · oMLX oQ + MTP + Vision](https://huggingface.co/collections/dsif2012/nemochonk-nano-95b-a7b-mlx-mtp-6b24355420354b8287418de9)** — 6 official oMLX oQ checkpoints (`oQ4e` / `oQ3e` / `oQ2e` × Preview & Uncensored) spanning 48–128 GB Apple Silicon Macs.
- **Qwen4-35B-A3B** MLX/oMLX quantized releases (`oQ4e`/`oQ3e` + MTP).

---

## Awards, Publications & Certifications

- **[BackdoorCTF 2026](https://ctftime.org/event/3472/)** *(CTFtime Weight 77.38, Open / LLM-Assisted Division)*: **#56 / 1,366 registered teams** (**#56 / 975 scored**, **25/30 challenges solved**, **9,343 pts**; 100% Pwn & Rev clear) — [Writeups & Technical Summary](https://github.com/dsif2012/backdoorctf-2026-writeups).
- **MODA AIGO Rising Star Cup (數位發展部 113 年度 AIGO 潛力新星盃)**: **Excellence Award (優等獎)** *(AI speech analysis for teaching quality)* & **Potential Award (潛力獎)**.
- **AIdea Singing-to-Score Competition**: Top 10%.
- **Publications & Speaking**:
  - **IEEE ICASI 2022 (Oral Presentation)**: *"Enhancing Natural Language Inference of Cross-lingual N-shot Transfer with Multilingual Data"*
  - **TANET 2020 Best Paper Award (優秀論文獎)**: *"Indoor Positioning Based on Channel State Information and CNN"*
  - **TSGDF (Taiwan Student Game Developers Forum)** Speaker & Founding President, Tunghai Univ. Game Dev Club.
- **Certifications**: **iPAS AI Application Planner** — Associate (2025-12) & Intermediate (2026-06).

---

## Tech Stack
`Python` · `TypeScript` · `Next.js` · `Vue` · `FastAPI` · `Flutter` · `React Native` · `Cloudflare Workers / DO / D1` · `Apple MLX` · `Metal` · `PyTorch` · `Fine-Tuning & Quantization` · `Redis Stack` · `SIP / ASR / TTS` · `Docker`

*Available for remote part-time / freelance full-stack development, custom AI systems/agents, local model deployment & hardware sizing, and technical consulting (excluding security audit / pentesting engagements).*
