# Hi, I'm Ayomide Caleb Ibigbemi 👋

**AI/ML & Systems Builder** focused on **Local-First Edge AI**, **Privacy-Preserving ML (Federated Learning)**, and **Autonomous Agent Systems**.

🌐 **Portfolio:** [ayomideibigbemi00-tech.github.io](https://ayomideibigbemi00-tech.github.io) · 📫 **Email:** [ayomideibigbemi00@gmail.com](mailto:ayomideibigbemi00@gmail.com)

I build end-to-end ML systems that run reliably under real-world hardware and privacy constraints—from 4 GB VRAM local multimodal LLM & voice agents to zCDP differentially-private federated learning and quantized ONNX edge models.

---

### Featured Projects

#### 1. [Tinsel Connect](https://github.com/ayomideibigbemi00-tech/tinsel-connect) — *Local-First Edge AI Assistant*
A privacy-first personal assistant linking an iPhone PWA to a Windows desktop agent with zero cloud AI dependencies.
- **Hybrid Edge AI & Benchmarks:** Local `gemma4:e4b` (2,647 MiB VRAM via Ollama) co-scheduled with CPU `faster-whisper` STT; 36-case eval harness shows **100% (20/20) tool accuracy**, **100% (6/6) multi-step chaining**, and **0.1 ms p50** fast-path latency via hybrid rules + LLM routing.
- **Hybrid RAG & Visual Prompt-Injection Defense:** SQLite FTS5 + `nomic-embed-text` cosine Reciprocal Rank Fusion (**100% vs. 50% recall**) plus structural turn-level taint tracking blocking **6/6 (100%)** web, file, clipboard, shell, and visual screenshot injections.
- **Zero-Knowledge Networking & Packaging:** AES-256-GCM E2EE Cloudflare Workers Durable Objects relay (`#k=` key fragment), Tailscale Serve HTTPS, VAPID Web Push, and slim 33.6 MB standalone `.exe` (**214 passing tests**, Ubuntu & Windows CI).

#### 2. [TinselFL-Edu](https://github.com/ayomideibigbemi00-tech/TinselFL) — *Privacy-Preserving Adaptive Learning & Edge FL Platform* · [Benchmarks](https://github.com/ayomideibigbemi00-tech/TinselFL/blob/main/docs/benchmarks.md)
A multi-tenant personalized learning platform combining formal $(\varepsilon, \delta)$-DP cross-silo Federated Learning, offline "School-in-a-Box" edge sync, and an INT8 ONNX knowledge-tracing model.
- **zCDP Federated Learning & Edge Sync (`tinsel_fl`):** Second-order federated Rasch/IRT calibration with exact zCDP composition + Docker Compose School-in-a-Box worker/coordinator—cutting adaptive question-picking error by **14–15% across all 8 schools** with zero raw learner data shared.
- **On-Device Edge-DKT (PyTorch → INT8 ONNX):** Compact 1-layer Causal Self-Attention model (42k params) achieving **2.74× INT8 compression (63.4 KB)**, **0.149 ms p50 CPU latency** (4.54× faster than PyTorch), and lossless **0.7776 ROC-AUC** with zero PyTorch at runtime.
- **Hardened Adaptive Engine (`tinsel_edu`):** Bayesian mastery estimation, prerequisite-DAG recommendations, unit-tolerant NERDC Maths grading, SQLite WAL + `BEGIN IMMEDIATE` atomicity, Clerk RS256 auth, and React/TS SPA (**800+ Pytest & 57 Vitest tests**).

#### 3. [RunGuard AI](https://github.com/ayomideibigbemi00-tech/runguard-ai) — *Time-Series ML & Backtesting Engine*
A full-stack forecasting and backtesting web app featuring a neural network implemented from scratch.
- **ML From Scratch:** Pure-NumPy 2-layer ReLU MLP with He initialization, manual backpropagation, mini-batch Adam, L2 regularization, gradient clipping, and early stopping.
- **Evaluation Rigor:** Horizon-purged chronological train/val/test splits, train-only scalers, validation-only baseline selection, and `.npz` artifact caching (**37 passing tests**).

---

### Core Stack

- **AI / ML:** Python, PyTorch, NumPy, ONNX Runtime (INT8), Ollama, `faster-whisper`, Hybrid RAG (RRF), Agent Evals, Federated Learning, Differential Privacy (zCDP), Time-Series Backtesting
- **Backend & Systems:** FastAPI, SQLite (WAL / FTS5), WebSockets, Docker Compose, Cloudflare Workers (TypeScript), Tailscale, Windows Automation
- **Frontend & Quality:** React, TypeScript, Vite, PWAs (Service Workers / Web Push), Pytest, Vitest, Ruff, GitHub Actions

---

### Open To
- **AI/ML Engineering & Backend Internships**
- **Freelance Projects:** Local AI agents, FastAPI backends, automation pipelines, and custom ML/forecasting tools
