# Hi, I'm Ayomide Caleb Ibigbemi 👋

**AI/ML & Systems Builder** focused on **Local-First Edge AI**, **Privacy-Preserving ML (Federated Learning)**, and **Autonomous Agent Systems**.

🌐 **Portfolio:** [ayomideibigbemi00-tech.github.io](https://ayomideibigbemi00-tech.github.io) · 📫 **Email:** [ayomideibigbemi00@gmail.com](mailto:ayomideibigbemi00@gmail.com)

I build end-to-end ML systems that run reliably under real-world hardware and privacy constraints—from 4 GB VRAM local multimodal LLM & voice agents to cross-silo federated learning and hand-coded neural networks.

---

### Featured Projects

#### 1. [Tinsel Connect](https://github.com/ayomideibigbemi00-tech/tinsel-connect) — *Local-First Edge AI Assistant*
A privacy-first personal assistant linking an iPhone PWA to a Windows desktop agent with zero cloud AI dependencies.
- **Hybrid Edge AI & Benchmarks:** Local `gemma4:e4b` (2,647 MiB VRAM via Ollama) co-scheduled with CPU `faster-whisper` STT; 36-case eval harness shows **100% (20/20) tool accuracy**, **100% (6/6) multi-step chaining**, and **0.1 ms p50** fast-path latency via hybrid rules + LLM routing.
- **Hybrid RAG & Visual Prompt-Injection Defense:** SQLite FTS5 + `nomic-embed-text` cosine Reciprocal Rank Fusion (**100% vs. 50% recall**) plus structural turn-level taint tracking blocking **6/6 (100%)** web, file, clipboard, shell, and visual screenshot injections.
- **Zero-Knowledge Networking & Packaging:** AES-256-GCM E2EE Cloudflare Workers Durable Objects relay (`#k=` key fragment), Tailscale Serve HTTPS, VAPID Web Push, and slim 33.6 MB standalone `.exe` (**214 passing tests**, Ubuntu & Windows CI).

#### 2. [TinselFL-Edu](https://github.com/ayomideibigbemi00-tech/TinselFL) — *Privacy-Preserving Adaptive Learning Platform*
A multi-tenant personalized learning platform with cross-silo Federated Learning for school-isolated data.
- **Federated Learning (`tinsel_fl`):** Second-order federated Rasch/IRT question-difficulty calibration exchanging only per-question gradients and curvature—halving difficulty error for small schools without moving raw learner data.
- **Adaptive Engine (`tinsel_edu`):** Bayesian-style mastery estimation, prerequisite-DAG recommendations, and adaptive question selection across NERDC JSS1–SS3 mathematics.
- **Full-Stack Production Design:** FastAPI, Clerk RS256 JWT auth, React/TypeScript SPA, encrypted backups, and CI (**807 Pytest & 57 Vitest tests**).

#### 3. [RunGuard AI](https://github.com/ayomideibigbemi00-tech/runguard-ai) — *Time-Series ML & Backtesting Engine*
A full-stack forecasting and backtesting web app featuring a neural network implemented from scratch.
- **ML From Scratch:** Pure-NumPy 2-layer ReLU MLP with He initialization, manual backpropagation, mini-batch Adam, L2 regularization, gradient clipping, and early stopping.
- **Evaluation Rigor:** Horizon-purged chronological train/val/test splits, train-only scalers, validation-only baseline selection, and `.npz` artifact caching (**37 passing tests**).

---

### Core Stack

- **AI / ML:** Python, PyTorch, NumPy, ONNX Runtime, Ollama, `faster-whisper`, Hybrid RAG (RRF), Agent Evals, Federated Learning, Time-Series Backtesting
- **Backend & Systems:** FastAPI, SQLite (WAL / FTS5), WebSockets, Docker, Cloudflare Workers (TypeScript), Tailscale, Windows Automation
- **Frontend & Quality:** React, TypeScript, Vite, PWAs (Service Workers / Web Push), Pytest, Vitest, Ruff, GitHub Actions

---

### Open To
- **AI/ML Engineering & Backend Internships**
- **Freelance Projects:** Local AI agents, FastAPI backends, automation pipelines, and custom ML/forecasting tools
