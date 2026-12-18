# Tseng Kuang (日廣)

AI systems & local inference engineer based in Taiwan (M.S. in CS, National University of Tainan). Focused on **Apple Silicon (MLX / Metal)**, **custom GPU kernels**, **post-training quantization (MXFP4 / oQ)**, and **production LLM & Voice AI systems**.

- Hugging Face: [huggingface.co/dsif2012](https://huggingface.co/dsif2012) · LinkedIn: [linkedin.com/in/kuangtseng](https://www.linkedin.com/in/kuangtseng/)

---

### Selected Open-Source Contributions

#### Merged
| Project | PR | Summary |
|---|---|---|
| [OpenFormosa/BlueMagpie-TTS-v2](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | [#5](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/5) | Faster Euler flow sampling & GPU watermark (RTX 4090 median `0.59 s → 0.20 s`, 127 dB SNR in fp32) |
| [OpenFormosa/BlueMagpie-TTS-v2](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | [#9](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/9), [#2](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/2) | Cross-pause pitch reset evaluation metric (`eval/pitch_reset.py`) & release loader fixes |
| [OpenFormosa/Barbet](https://github.com/OpenFormosa/Barbet) | [#7](https://github.com/OpenFormosa/Barbet/pull/7) | Apple Silicon MLX inference backend (`barbet.mlx`) with int8 / int4 quantization |
| [OpenFormosa/blackbear-asr](https://github.com/OpenFormosa/blackbear-asr) | [#8](https://github.com/OpenFormosa/blackbear-asr/pull/8), [#15](https://github.com/OpenFormosa/blackbear-asr/pull/15) | MLX Barbet decoder for Apple Silicon + long-run finetuning safeguards (alignment checks, OOM halving, resume) |
| [OpenFormosa/BlueMagpie-TTS](https://github.com/OpenFormosa/BlueMagpie-TTS) | [#1](https://github.com/OpenFormosa/BlueMagpie-TTS/pull/1) | MLX int4 lite path, streaming, batched inference & speaking-rate control |

#### In Review (Open)
| Project | PR | Summary |
|---|---|---|
| [ml-explore/mlx-lm](https://github.com/ml-explore/mlx-lm) | [#2203](https://github.com/ml-explore/mlx-lm/pull/2203) | Mistral 5 / NemoChonk-Nano-95B-A7B text architecture with fused Metal GDP Householder kernel (`72.8 tok/s` on M5 Max) |
| [jundot/omlx](https://github.com/jundot/omlx) | [#6580](https://github.com/jundot/omlx/pull/6580) | `mistral_large5` MTP verify, O(1) snapshot rollback, fused H=4 DSA indexer & wide-residual kernels (`+11%` at 16K context) |
| [jundot/omlx](https://github.com/jundot/omlx) | [#6581](https://github.com/jundot/omlx/pull/6581) | Per-model `skip_vision_encoder` load option for text-only VLM serving (`-3.34 GB` RAM on 95B checkpoints) |
| [OpenFormosa/BlueMagpie-TTS-v2](https://github.com/OpenFormosa/BlueMagpie-TTS-v2) | [#6](https://github.com/OpenFormosa/BlueMagpie-TTS-v2/pull/6) | Apple Silicon MLX backend for flow + Barbet encoder (`2.86×` speedup, `61.9–64.4 dB` SNR with per-frame tail guidance & CFG schedules) |

---

### Hugging Face Releases

Maintaining Apple Silicon MLX & oMLX quantized checkpoints (with Lightning MTP & multimodal vision support) at [**huggingface.co/dsif2012**](https://huggingface.co/dsif2012):

- **NemoChonk-Nano-95B-A7B (oMLX oQ + MTP + Vision)**: `oQ4e-mtp` (96/128 GB), `oQ3e-mtp` (64 GB), `oQ2e-mtp` (48/64 GB) — both Original Preview and Uncensored variants
- **NemoChonk-Nano-95B-A7B (mlx-lm pure-text)**: Lossless MXFP4 experts + MXFP8/BF16 trunk + MTP
- **Qwen4-35B-A3B (oMLX oQ + MTP)**: `oQ4e-mtp` / `oQ3e-mtp` / `oQ6e-mtp` series

---

### Production AI Systems & Shipped Products

- **Enterprise FinTech AI & Data Systems (3+ yrs, sole contributor)**: Automated credit-risk scoring (turnaround days → <1 hr, default rate `-70%`); end-to-end SIP Voice AI agent (self-hosted SIP + AMD + local fine-tuned ASR/LLM/TTS); hybrid cloud/local multi-model pipeline (`10,000+` jobs/hr) & Redis Stack feature retrieval (`minutes → <3 s`).
- **Mugen Trial Space ([mugentrialspace.com](https://mugentrialspace.com/))** — *Co-Founder*: Commercialized AI-agent interactive RPG (`3,800+` registered players, `10,000+` turns/hr capacity) with server-authoritative state adjudication, long-term memory, and inference cost routing.
- **Nextedge AI Studio** — *Co-Founder*: Custom AI agents, technical advisory, and shipped apps (SausageMenu, KeyPairDrop WebRTC E2E encrypted P2P transfer).

---

### Publications & Credentials

- **IEEE ICASI 2022** — First Author · **TANET30** — Best Paper Award
- **iPAS Certified AI Application Planner** (Intermediate & Associate, MOEA Taiwan)
- **M.S. in Computer Science**, National University of Tainan · **B.S. in Computer Science**, Tunghai University
