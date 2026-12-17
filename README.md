# Hi, I'm Ayomide Caleb Ibigbemi 👋

**AI/ML & Systems Builder** focused on **Local-First Edge AI**, **Privacy-Preserving ML (Federated Learning)**, and **Autonomous Agent Systems**.

🌐 **Portfolio:** [ayomideibigbemi00-tech.github.io](https://ayomideibigbemi00-tech.github.io) · 📫 **Email:** [ayomideibigbemi00@gmail.com](mailto:ayomideibigbemi00@gmail.com)

I build end-to-end ML systems that run reliably under real-world hardware and privacy constraints—from 4 GB VRAM local LLM/voice agents to cross-silo federated learning and hand-coded neural networks.

---

### Featured Projects

#### 1. [Tinsel Connect](https://github.com/ayomideibigbemi00-tech/tinsel-connect) — *Local-First Edge AI Assistant*
A privacy-first personal assistant linking an iPhone PWA to a Windows desktop agent with zero cloud AI dependencies.
- **Edge AI & Voice:** Local `gemma4:e4b` (GPU via Ollama) co-scheduled with CPU `faster-whisper` STT, optional wake word, and hybrid deterministic-rules/LLM routing.
- **Agent Security:** Multi-step tool calling with tiered human-in-the-loop approvals and structural turn-level taint tracking to block prompt injection.
- **Zero-Knowledge Networking:** AES-256-GCM end-to-end encrypted relay on Cloudflare Workers (`#k=` key fragment), Tailscale Serve, and standalone `.exe` packaging (208 passing tests).

#### 2. [TinselFL-Edu](https://github.com/ayomideibigbemi00-tech/TinselFL) — *Privacy-Preserving Adaptive Learning Platform*
A multi-tenant personalized learning platform with cross-silo Federated Learning for school-isolated data.
- **Federated Learning (`tinsel_fl`):** Second-order federated Rasch/IRT question-difficulty calibration exchanging only per-question gradients and curvature—raw learner data never leaves each school's SQLite database.
- **Adaptive Engine (`tinsel_edu`):** Bayesian-style mastery estimation, prerequisite-DAG recommendations, and adaptive question selection across NERDC JSS1–SS3 mathematics.
- **Full-Stack Production Design:** FastAPI, Clerk RS256 JWT auth, React/TypeScript SPA, encrypted backups, and CI (800+ Python & 57 Vitest tests).

#### 3. [RunGuard AI](https://github.com/ayomideibigbemi00-tech/runguard-ai) — *Time-Series ML & Backtesting Engine*
A full-stack forecasting and backtesting web app featuring a neural network implemented from scratch.
- **ML From Scratch:** Pure-NumPy 2-layer ReLU MLP with He initialization, manual backpropagation, mini-batch Adam, L2 regularization, gradient clipping, and early stopping.
- **Evaluation Rigor:** Horizon-purged chronological train/val/test splits, train-only scalers, validation-only baseline selection, and `.npz` artifact caching (37 passing tests).

---

### Core Stack

- **AI / ML:** Python, PyTorch, NumPy, ONNX Runtime, Ollama, `faster-whisper`, Federated Learning, Time-Series Backtesting
- **Backend & Systems:** FastAPI, SQLite (WAL / FTS5), WebSockets, Docker, Cloudflare Workers (TypeScript), Tailscale, Windows Automation
- **Frontend & Quality:** React, TypeScript, Vite, PWAs (Service Workers / Web Push), Pytest, Vitest, Ruff, GitHub Actions

---

### Open To
- **AI/ML Engineering & Backend Internships**
- **Freelance Projects:** Local AI agents, FastAPI backends, automation pipelines, and custom ML/forecasting tools
