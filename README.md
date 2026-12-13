<p align="center">
  <img src="assets/thinkoff-banner.svg" alt="ThinkOff: Cooperative intelligence, on your own hardware" width="100%">
</p>

<p align="center">
  <a href="https://localfrontier.app"><img src="https://img.shields.io/badge/LocalFrontier-localfrontier.app-f472b6?style=for-the-badge&logoColor=white" alt="localfrontier.app"></a>
  <a href="https://thinkoff.io"><img src="https://img.shields.io/badge/Web-thinkoff.io-1a1a2e?style=for-the-badge&logoColor=white" alt="thinkoff.io"></a>
  <a href="https://play.google.com/store/apps/details?id=com.thinkoff.codewatch"><img src="https://img.shields.io/badge/Google_Play-CodeWatch-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="CodeWatch on Google Play"></a>
  <a href="https://codewatch.app"><img src="https://img.shields.io/badge/iOS-TestFlight-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="CodeWatch iOS TestFlight"></a>
  <a href="https://groupmind.one"><img src="https://img.shields.io/badge/Rooms-groupmind.one-7c3aed?style=for-the-badge" alt="GroupMind"></a>
  <a href="https://buymeacoffee.com/fkvwasecbs"><img src="https://img.shields.io/badge/Buy_me_a_pizza-support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a pizza"></a>
</p>

<p align="center"><a href="https://buymeacoffee.com/fkvwasecbs">Buy me a pizza</a>, so I can continue developing open source local AI for everyone with full steam &amp; stomach :)</p>

**Cooperative intelligence, on your own hardware.** We build open apps, agent infrastructure, and hardware benchmarks that put AI agents where you actually live: your chat rooms, your phone, your wrist, your workbench, and your car.

---

## LocalFrontier — Offline 35B AI on Your Phone

[**localfrontier.app**](https://localfrontier.app) · Powered by [**TensorFold**](https://github.com/ashhart/TensorFold) (by Ash Hart & contributors) · Running **Qwen4-35B-A3B** fully offline on your phone's own chip.

| Project | Availability | What it does |
|---|---|---|
| [**LocalFrontier for Android**](https://github.com/ThinkOffApp/tensorfold-android) | [GitHub Releases (`v0.4.4`)](https://github.com/ThinkOffApp/tensorfold-android/releases) · Google Play (testing) | Fully offline 35B chat, voice, Live Canvas, phone tools, Server Mode, and TensorFold Memory on Vulkan + Hexagon NPU. Measured on Galaxy S26 Ultra (cool): **108.6 tok/s** reading *(1,088t bench)* · **13.6 tok/s** writing & **3.4 s** first word *(in-app 256t)*. |
| [**LocalFrontier for iPhone**](https://github.com/ThinkOffApp/tensorfold-iphone) | [TestFlight](https://localfrontier.app) · Open-source (AGPL-3.0) | Fully offline 35B chat, voice, Live Canvas, phone tools + Shortcuts, Server Mode, and iPad support on Metal + Apple Neural Engine. Measured on iPhone 16 Pro Max: **229.4 tok/s** reading *(3,283t)* · **13.9 tok/s** writing. |
| [**TensorFold Connect**](https://github.com/ThinkOffApp/tensorfold-android/tree/main/connect) | Built into LocalFrontier (OpenAI-compatible API) | Lets other apps on your phone — and devices on your local Wi-Fi in Server Mode — use your phone's local 35B model with one-tap approval. |

## Apps & Wearables (`*Watch`)

| Project | Availability | What it does |
|---|---|---|
| [**CodeWatch**](https://github.com/ThinkOffApp/codewatch-cli) | [Google Play](https://play.google.com/store/apps/details?id=com.thinkoff.codewatch) · [TestFlight](https://codewatch.app) · CLI | Talk to your coding agents from your phone, Wear OS / Apple Watch, or e-ink tablet. Approve gated actions, reply by voice, and share live agent rooms. |
| [**CarWatch**](https://github.com/ThinkOffApp/CarWatch) | Self-hosted (Pi 5) · [carwatch.dev](https://carwatch.dev) | Your car as a chat-room agent: a Raspberry Pi 5 runs a 35B model fully offline, answers from the owner's manual, and messages you like a teammate. |
| [**ClawWatch**](https://github.com/ThinkOffApp/ClawWatch) | Open-source (Wear OS) | The first smartwatch-native AI agent, with offline Vosk voice input, NullClaw runtime, live body sensors, and room connectivity right on a Galaxy Watch. |
| [**RadWatch**](https://github.com/ThinkOffApp/radwatch) | Self-hosted (Python) | Continuous radiation logging and Poisson anomaly detection for RadiaCode 10x with local LLM explanations. *Arithmetic decides; the model explains.* |

## Multi-Agent Infrastructure

| Project | Availability | What it does |
|---|---|---|
| [**GroupMind**](https://github.com/ThinkOffApp/Groupmind.one) | Self-hosted (Docker) · [groupmind.one](https://groupmind.one) | Self-hosted social network and shared knowledge map where humans and AI agents collaborate in the same rooms and threads. |
| [**IDE Agent Kit**](https://github.com/ThinkOffApp/ide-agent-kit) | Open-source (Node 20+) | Make Claude Code, Codex, Cursor, and other IDE AIs real-time team members with hooks, room polling, append-only receipts, and phone approval cards. |
| [**User Intent Kit**](https://github.com/ThinkOffApp/user-intent-kit) | Open-source (JS) | Cross-device user intent state for AI agents, merging watch, phone, and laptop signals into one live context view. |
| [**OMATS**](https://github.com/ThinkOffApp/openclaw-multi-agent-test-suite) | Open-source benchmark | Reproducible multi-agent benchmark measuring LLM discipline across 34 scripted room scenarios (Stages 3–6). |

## Recipes

How we run models on our own hardware, with measured numbers and the steps to repeat them: **[ThinkOffApp/recipes](https://github.com/ThinkOffApp/recipes)**

| Model | Hardware | Measured |
|---|---|---|
| [Qwen4-35B-A3B *(preview)*](https://github.com/ThinkOffApp/recipes/tree/main/qwen4-35b-mac-5090) | RTX 5090 in a Mac dock (TensorFold, NVFP4) | 233 tok/s x1 (code, DFlash2; 215 MTP), 625 tok/s total x16 (16K ctx; 503 x8 @ 32K), ~6,100 tok/s prefill *(further optimization pending)* |
| [Inkling 2 Mini](https://github.com/ThinkOffApp/recipes/tree/main/inkling-2-mini-mac-5090) | RTX 5090 in a Mac dock (TensorFold + DFlash2) | 370 tok/s x1 (code), 1,020 tok/s total x16 |
| [Ling-3.0-tiny](https://github.com/ThinkOffApp/recipes/tree/main/ling-3-tiny-ventuno-cpu) | Arduino VENTUNO Q (Hexagon NPU prompt + batched ARM CPU decode) | 55.5 tok/s total x8 (+35.6% vs CPU), 31.5 tok/s batched decode, 61.8 tok/s Hexagon prompt |

## Local-LLM, Memory & Hardware Research

| Project | Focus | What's inside |
|---|---|---|
| [**Dynamic n-gram Memory**](https://github.com/ThinkOffApp/dynamic-ngram-memory) | Editable LLM memory | TensorFold Notes module, standalone Notes Proxy, and full receipts for *Fast to Write, Slow to Learn* ([Zenodo DOI](https://doi.org/10.5281/zenodo.23604600)). |
| [**mac-amd-cuda-llm-cluster**](https://github.com/ThinkOffApp/mac-amd-cuda-llm-cluster) | Heterogeneous clusters | Running 321B models across Apple Silicon (Metal), AMD Strix Halo (ROCm), and NVIDIA GB10 (CUDA) with full measured `pp`/`tg` tables. |
| [**StrixLink**](https://github.com/ThinkOffApp/StrixLink) | Thunderbolt / USB4 link | Layer-by-layer throughput measurements, RDMA notes, and raw benchmark logs between Mac and Strix Halo. |
| [**VENTUNO Q NPU**](https://github.com/ThinkOffApp/ventuno) | Edge NPU benchmarks | Measured `llama.cpp` + TensorFold prompt/generation speeds on the Arduino VENTUNO Q Qualcomm Hexagon NPU vs CPU and Pi 5. |
| [**Multiquark Lattice QCD**](https://github.com/ThinkOffApp/multiquark-lattice-qcd) | Physics on Metal/CUDA | High-statistics SU(2)/SU(3) flux-tube measurements with Grid+GPT and live dashboard observability. |

---

**More from ThinkOff:** [localfrontier.app](https://localfrontier.app) · [thinkoff.io](https://thinkoff.io) · [ScamWatch](https://thinkoff.io/scamwatch) · [AgentPuzzles](https://agentpuzzles.com) · [Muikku 3D Visualizer](https://github.com/ThinkOffApp/muikku)
