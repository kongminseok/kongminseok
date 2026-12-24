<!-- ────────────────────────────────────────────────────────────────
     Minseok Kong · GitHub profile
     Banner lives in assets/banner-light.svg + assets/banner-dark.svg
     and adapts to the viewer's color scheme automatically.
     ──────────────────────────────────────────────────────────────── -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Minseok Kong · AI Engineer. Production AI agents, retrieval, and Physical AI safety." width="100%">
</picture>

<p align="center">
  <a href="https://kongminseok.github.io/"><img src="https://img.shields.io/badge/Portfolio-6C5CE7?style=flat&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/minseokkong/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjUgMHoiLz48L3N2Zz4%3D" alt="LinkedIn"></a>
  <a href="https://www.instagram.com/minseokzero/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="mailto:ksjscott@naver.com"><img src="https://img.shields.io/badge/Email-03C75A?style=flat&logo=naver&logoColor=white" alt="Email"></a>
  <img src="https://hitscounter.dev/api/hit?url=https%3A%2F%2Fgithub.com%2Fkongminseok&label=Views&icon=eye-fill&color=%2324292e&tz=Asia%2FSeoul" alt="Profile views (today / total)">
</p>

<br>

I build production AI agents, centralized retrieval gateways, and safety guardrails at **SK Inc. AX** in Seoul.

My background spans economics and graduate research in robotics vision, unsupervised semantic segmentation, and deep reinforcement learning. Recently, I have been bridging production agent architectures with **Physical AI** (ROS 2, MuJoCo 3D simulation, and local VLM fleet orchestration).

### Featured Projects

- **[ros2-vlm-fleet-guard](https://github.com/kongminseok/ros2-vlm-fleet-guard)** · Heterogeneous Robot Fleet Safety & VLM Orchestration<br>
  <sub>Python 3.12 · ROS 2 Jazzy (rclpy) · MuJoCo 3D · Qwen3.5-9B (Ollama / OpenAI-compatible) · gRPC · FastAPI · React/TS</sub><br>
  <sub>Live `Qwen3.5-9B` 12-scenario ablation: <b>12/12 (100%) completion, 0 safety violations, 4/4 adversarial blocks</b> with a deterministic &lt;1ms Fail-Closed SafetyGuard and Docker ROS 2 CI (20/20).</sub>
- **[SMRV](https://github.com/kongminseok/SMRV)** · Simulating Mobile Robot Vision (IEEE ICAIIC 2025)<br>
  <sub>ROS Noetic · Intel RealSense D435i · YOLOv8n · MobileNetV2 (KITTI) · OpenVINO · TFLite PTQ (int8)</sub><br>
  <sub>CPU-only real-time RGB-D vs. RGB monocular depth benchmark built with Cyberworks Robotics (Canada), cutting CPU load by <b>34.7% relative (RGB-D)</b> and <b>20.0% relative (RGB)</b>.</sub>
- **[EAASTUDRL](https://github.com/kongminseok/EAASTUDRL)** · Deep Reinforcement Learning for Automated Stock Trading (Applied Sciences 2023)<br>
  <sub>PyTorch · Stable Baselines · 7 Actor-Critic DRL algorithms (A2C, DDPG, PPO, ACKTR, SAC, TD3, TRPO)</sub><br>
  <sub>3-market (KOSPI, JPX, DJIA) × 5-run empirical study (150 backtests); action-space redesign lifted KOSPI ensemble return by <b>+50.87%p</b> (5/5 benchmark beats).</sub>

### Focus

- **Agent systems**: autonomous tool-calling loops, deterministic DAG/toposort pipelines, multi-agent orchestration, and prompt caching
- **Physical AI & robotics vision**: ROS 2 and MuJoCo simulation, local VLM perception, fail-closed safety guards, and CPU edge optimization (OpenVINO, PTQ)
- **Context & retrieval**: hybrid search (BM25, vector, semantic, RRF), structured long-term memory, and centralized LLM/RAG gateways
- **Reliability & safety**: fail-closed / fail-soft failure-mode design, prompt-injection defense, boot-time contract validation, and adversarial regression

### Publications

- **Simulating Mobile Robot Vision: An Analysis of RGB-D versus RGB-Based Distance Accuracy and CPU Optimization**<br>
  <sub>IEEE ICAIIC 2025 · co-first author (1st listed) · <a href="https://ieeexplore.ieee.org/document/10920652">IEEE Xplore</a> · <a href="https://github.com/kongminseok/SMRV">GitHub (SMRV)</a></sub>
- **Unsupervised Semantic Segmentation Leveraging Masking-Based Feature Reconstruction**<br>
  <sub>M.S. thesis, Sogang University, 2024 · sole author</sub>
- **Empirical Analysis of Automated Stock Trading Using Deep Reinforcement Learning**<br>
  <sub>Applied Sciences (SCIE), 2023 · first author · <a href="https://www.mdpi.com/2076-3417/13/1/633">MDPI</a> · <a href="https://github.com/kongminseok/EAASTUDRL">GitHub (EAASTUDRL)</a></sub>

### Education

- **Sogang University** · M.S. in Computer Science & Engineering, Applied Big Data Engineering (2022–2024)
- **University of Toronto** · Faculty of Applied Science & Engineering, IITP Applied AI Program (2024)
- **Sogang University** · B.S. in Economics & Big Data Science (2014–2022)

### Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/gRPC-244C5A?style=flat" alt="gRPC">
  <img src="https://img.shields.io/badge/PostgreSQL%20%C2%B7%20pgvector-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL with pgvector">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat&logo=opensearch&logoColor=white" alt="OpenSearch">
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat" alt="FAISS">
  <img src="https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xOS4zNSAxMC4wNEMxOC42NyA2LjU5IDE1LjY0IDQgMTIgNCA5LjExIDQgNi42IDUuNjQgNS4zNSA4LjA0IDIuMzQgOC4zNiAwIDEwLjkxIDAgMTRjMCAzLjMxIDIuNjkgNiA2IDZoMTNjMi43NiAwIDUtMi4yNCA1LTUgMC0yLjY0LTIuMDUtNC43OC00LjY1LTQuOTZ6Ii8%2BPC9zdmc%2B" alt="Azure OpenAI">
  <img src="https://img.shields.io/badge/Azure%20AI%20Search-0078D4?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xOS4zNSAxMC4wNEMxOC42NyA2LjU5IDE1LjY0IDQgMTIgNCA5LjExIDQgNi42IDUuNjQgNS4zNSA4LjA0IDIuMzQgOC4zNiAwIDEwLjkxIDAgMTRjMCAzLjMxIDIuNjkgNiA2IDZoMTNjMi43NiAwIDUtMi4yNCA1LTUgMC0yLjY0LTIuMDUtNC43OC00LjY1LTQuOTZ6Ii8%2BPC9zdmc%2B" alt="Azure AI Search">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

<sub>Physical AI &amp; research</sub>

<p>
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat&logo=ros&logoColor=white" alt="ROS 2">
  <img src="https://img.shields.io/badge/MuJoCo-1B1F23?style=flat" alt="MuJoCo">
  <img src="https://img.shields.io/badge/Ollama%20%C2%B7%20VLM-000000?style=flat&logo=ollama&logoColor=white" alt="Ollama and VLM">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/OpenVINO-0071C5?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xNSA5SDl2Nmg2Vjl6bS0yIDRoLTJ2LTJoMnYyem04LTJWOWgtMlY3YzAtMS4xLS45LTItMi0yaC0yVjNoLTJ2MmgtMlYzSDl2Mkg3Yy0xLjEgMC0yIC45LTIgMnYySDN2MmgydjJIM3YyaDJ2MmMwIDEuMS45IDIgMiAyaDJ2Mmgydi0yaDJ2Mmgydi0yaDJjMS4xIDAgMi0uOSAyLTJ2LTJoMnYtMmgtMnYtMmgyem0tNCA2SDdWN2gxMHYxMHoiLz48L3N2Zz4%3D" alt="OpenVINO">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn">
</p>
