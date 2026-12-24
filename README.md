<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Minseok Kong · AI Engineer. LLM agents, centralized AI backends, and Physical AI systems." width="100%">
</picture>

<p align="left">
  <a href="https://kongminseok.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/minseokkong/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:ksjscott@naver.com"><strong>Email</strong></a>
  &nbsp;&nbsp;
  <img align="absmiddle" src="https://hitscounter.dev/api/hit?url=https%3A%2F%2Fgithub.com%2Fkongminseok&label=Views&icon=eye-fill&color=%230f2942&tz=Asia%2FSeoul" alt="Profile views">
</p>

AI Engineer at **SK Inc. AX** (2025–present). Over the past two years, I have designed and operated enterprise LLM agents, policy-based scoring backends, and centralized LLM/RAG gateways across five official projects (`2,760+` commits, `667` merged feature PRs in the main 2026 backend repository).

Prior to industry, I completed my M.S. in Computer Science & Engineering at **Sogang University**, including a six-month research visit at the **University of Toronto** collaborating with **Cyberworks Robotics** (Canada). My research covers CPU-only mobile robot vision, unsupervised semantic segmentation, and deep reinforcement learning, and I recently built an open-source heterogeneous robot safety controller bridging production agent architecture with ROS 2, MuJoCo 3D, and local VLMs.

### Selected Repositories

| Repository | Stack | Summary & Measured Results |
| :--- | :--- | :--- |
| **[ros2-vlm-fleet-guard](https://github.com/kongminseok/ros2-vlm-fleet-guard)** | Python 3.12, ROS 2 Jazzy (`rclpy`), MuJoCo 3D, Qwen3.5-9B (Ollama / OpenAI-compatible), gRPC, FastAPI, React/TS | Heterogeneous AMR + patrol fleet control decoupling slow VLM reasoning (`p50 5.92s`) from a `<1ms` Fail-Closed SafetyGuard (geofence, 20Hz LiDAR stop, battery veto, `plan_hash`, E-STOP). Live 12-scenario ablation: **12/12 completion, 0 violations, 4/4 adversarial blocks**, Docker ROS 2 CI `20/20`. |
| **[SMRV](https://github.com/kongminseok/SMRV)** | ROS Noetic, RealSense D435i, YOLOv8n, MobileNetV2 (KITTI), OpenVINO, TFLite PTQ (`int8`) | Companion code for IEEE ICAIIC 2025. Real-time CPU-only RGB-D vs. RGB distance benchmark with 2×2 bottleneck profiling: extended RGB-D from `3 → 5 FPS` (`-4.62%p`, `-34.7%` relative CPU) and cut RGB CPU by `-5.32%p` (`-20.0%` relative, std `5.32% → 2.23%`). |
| **[EAASTUDRL](https://github.com/kongminseok/EAASTUDRL)** | PyTorch, Stable Baselines, 7 Actor-Critic DRL algorithms | Companion code for Applied Sciences 2023 (SCIE). 3-market (KOSPI, JPX, DJIA) × 5-run empirical study (`150` backtests). Action-space redesign lifted KOSPI ensemble return from `33.85% → 84.73%` (`+50.87%p`, `5/5` benchmark beats). |

### Production Experience (SK Inc. AX, 2025–2026)

Details, diagrams, and context are documented on **[kongminseok.github.io](https://kongminseok.github.io/)**. Internal service and policy names are generalized by role.

| System | Period | Highlights (Dev / Local Verification) |
| :--- | :--- | :--- |
| **Executive Conversational AI Agent** | 2026.03 – 2026.12 | Extracted standalone service (`56` tools, `46` skills, `63` REST/SSE APIs, `3,593` tests incl. `231` security). Retired pre-classifier (`41% → 2%` follow-up misrouting, `38/38` attack blocks), split static/dynamic prompt bytes (`0% → 98.6%` cache hit), migrated to async `httpx` (`5/8 → 0/8` pool failures, `p50 5.01s → 1.88s`), unified `7` ETL pipelines (`0` diff). |
| **Scoring Backend & Evaluation Assistant** | 2026.09 – 2026.12 | Separated binary search, max-flow, and DP math from LLM specs with 2-stage write verification (`66/66` intent checks). Versioned JSON policy engine (`52` APIs, `873` tests), split scoring/detail prompts (`105.9s → 11.1s`), batched SQL (`88.2s → 28.5s`; `1,982 → 52` queries), dual-queue concurrency (`256` pairs in `92.6s`, `0` rate-limit errors). |
| **Centralized LLM & RAG Gateway** | 2025.03 – 2026.08 | Migrated zero-downtime to pure-SDK single contract (`305` prompts, `31` APIs, `894` tests) verified at `208/208` byte parity and `7/7` retrieval equivalence. Fixed `38%` (`57%` cached) cost over-reporting, cut analytics TTFT (`63.8s → 19.6s`), standardized 3-stage Docker (`1.8GB → tens of MB`), added `15` CI static guards and PostgreSQL scheduler. |
| **HR Hypervisor & IT Change Automation** | 2025.04 – 2026.02 | Rebuilt 9-node HR pipeline (`5` new nodes) using Kahn topological sort (`0` LLM calls in execution), 3-layer LangMem memory, and 5-layer permission checks. Implemented `6` ITSM AI functions with case-ID DB lookup to prevent fabricated IDs, plus TypeScript/React ops dashboards. |

### Publications

1. **Simulating Mobile Robot Vision: An Analysis of RGB-D versus RGB-Based Distance Accuracy and CPU Optimization**<br>
   Kong, M.\*, Park, J.\*, Lee, D.\*, Kourtzanidis, N. (Cyberworks Robotics), So, J. *IEEE ICAIIC 2025*, pp. 871–876 · Co-first author (1st listed) · [DOI](https://doi.org/10.1109/ICAIIC64266.2025.10920652) · [GitHub (SMRV)](https://github.com/kongminseok/SMRV)
2. **Unsupervised Semantic Segmentation Leveraging Masking-Based Feature Reconstruction**<br>
   Kong, M. *M.S. Thesis, Sogang University*, June 2024 · Sole author (Advisor: Prof. Jungmin So)
3. **Empirical Analysis of Automated Stock Trading Using Deep Reinforcement Learning**<br>
   Kong, M., So, J. *MDPI Applied Sciences*, Vol. 13, Issue 1, 633, Jan 2023 (SCIE) · First author · [DOI](https://doi.org/10.3390/app13010633) · [GitHub (EAASTUDRL)](https://github.com/kongminseok/EAASTUDRL)

### Education

- **Sogang University** · M.S. in Computer Science & Engineering, Applied Big Data Engineering (`2022.02 – 2024.08`)
- **University of Toronto** · Faculty of Applied Science & Engineering, IITP Applied AI Program (`2024.01 – 2024.06`, Cyberworks Robotics collaboration)
- **Sogang University** · B.S. in Economics & Big Data Science (`2014.02 – 2022.02`)

### Tech Stack

| Category | Technologies |
| :--- | :--- |
| **LLM & Agents** | ReAct / Tool-Calling loops, 9-node Kahn toposort pipelines, local VLM (`Qwen3.5-9B`, `Ollama`, `vLLM`), `OpenAI` / `Azure OpenAI` API, `LangGraph`, `LangMem`, `Langfuse`, `OpenTelemetry` |
| **Robotics & Vision** | `ROS 2 Jazzy` (`rclpy`), `ROS Noetic`, `MuJoCo 3D`, `Intel RealSense D435i`, `YOLOv8n`, `MobileNetV2`, `OpenVINO`, `TFLite PTQ (int8)`, `DINO (ViT)`, `PyTorch`, `TensorFlow` |
| **RL & Evaluation** | `A2C`, `DDPG`, `PPO`, `ACKTR`, `SAC`, `TD3`, `TRPO`, `Stable Baselines`, rolling ensembles, ablation & multi-run benchmarking |
| **Backend & Infra** | `Python`, `TypeScript` (`React`, `MUI`), `FastAPI`, `gRPC` (`Protobuf`), `Pydantic`, `SQLAlchemy (async)`, `httpx`, `PostgreSQL` (`pgvector`), `Redis`, `Azure AI Search`, `FAISS`, `OpenSearch`, `Docker`, `Kubernetes`, `GitHub Actions`, `pytest` |
