# Aditya Singh

**Builder of AI-powered developer tools & safety-critical applications** · TypeScript · Python · Next.js

[![GitHub followers](https://img.shields.io/github/followers/techyuser?label=Follow&style=flat&color=0891b2)](https://github.com/techyuser)
[![GitHub stars](https://img.shields.io/github/stars/techyuser?style=flat&color=fbbf24)](https://github.com/techyuser?tab=stars)
[![Open Source](https://img.shields.io/badge/Open%20Source-MIT-8b5cf6?style=flat)](https://github.com/techyuser?tab=repositories)

---

## What I Build

| Domain | Projects | Stack |
|--------|----------|-------|
| **Developer Tooling** | `envguard` — zero-dep `.env` linter & secret scanner | Python, CLI |
| **AI Safety & Security** | `scamshield-ai` — real-time scam detection (Web + Android) | Next.js, Gemini, Capacitor |
| **Industrial AI** | `KaamIQ` — offline-first multilingual construction safety | Next.js, Python, TensorFlow Lite |
| **EdTech / Learning** | `visualmind` — animated concept playback + Socratic AI tutor | TypeScript, Gemini, Canvas API |
| **Climate Resilience** | `jal-agni-ai` — hyperlocal heat/water risk grid | TypeScript, Vite, GeoJSON |

---

## Featured Work

### [`envguard`](https://github.com/techyuser/envguard) ⭐ **Secret scanning · Env validation · Zero deps**
> Production-grade CLI that lints `.env` against `.env.example`, detects leaked keys (AWS, Stripe, GitHub, OpenAI, etc.), auto-redacts in logs, and generates safe templates. Used in CI pipelines.

```bash
# Quick scan
envguard check --redact

# CI integration
envguard check --format=github-actions
```

**Tech:** Python 3.10+ · `click` · `pyyaml` · Regex AST for secret patterns · GitHub Actions native

---

### [`scamshield-ai`](https://github.com/techyuser/scamshield-ai) 🛡️ **Real-time scam detection · On-device fallback**
> Analyzes URLs, messages, QR codes, and screenshots for phishing/scam signals. Gemini 1.5 Flash for cloud analysis; heuristic engine (TLD age, brand spoofing, urgency cues) runs fully offline on Android via Capacitor.

**Architecture:** Next.js 15 (App Router) → Capacitor Android → TensorFlow Lite (planned)  
**Signals:** Domain reputation · Visual similarity (phash) · Language urgency scoring · Crypto wallet drain patterns

---

### [`KaamIQ`](https://github.com/techyuser/KaamIQ) 🏗️ **Offline-first · Multilingual (Hi/En/Ta/Te) · Construction safety**
> Workers scan site hazards → AI classifies risk (PPE, fall, electrical, fire) → Generates multilingual voice alerts + PDF reports. Works underground/remote via IndexedDB sync.

**Stack:** Next.js 15 · Python FastAPI · TensorFlow Lite · Workbox · Web Speech API  
**Deployed:** Pilot with 2 construction firms in Tamil Nadu & Maharashtra

---

### [`visualmind-ai-learning-companion`](https://github.com/techyuser/visualmind-ai-learning-companion) 🧠 **Animated concepts · Prediction checkpoints · Socratic tutor**
> Learners watch step-by-step animated proofs (math/physics/CS) → Pause to predict next step → Gemini explains *why* their prediction was right/wrong in conversational style.

**Innovation:** Canvas-based animation timeline · Prediction checkpoint state machine · Few-shot Socratic prompting

---

### [`jal-agni-ai`](https://github.com/techyuser/jal-agni-ai) 🌊 **Hyperlocal climate risk · Heat + Water stress**
> 100m-resolution grid overlay for Indian cities: wet-bulb temperature projections, groundwater depletion, flood return periods. Built for urban planners & community orgs.

**Data:** IMD historical · CGWB aquifer · ERA5 reanalysis · SRTM elevation  
**Visualization:** WebGL heatmaps (custom shader) · GeoJSON tiles · Time-scrubber

---

## Currently Exploring

- **On-device LLMs** for privacy-first apps (llama.cpp, MLC-LLM, MediaPipe LLM)
- **Formal verification** of safety-critical AI outputs (Z3, Lean 4)
- **Agent orchestration** for multi-step dev workflows (LangGraph, custom)

---

## By the Numbers

```
├── 16 public repositories
├── 5 production-grade OSS projects (MIT)
├── 3 domains: DevTools, AI Safety, Climate/Industrial
├── 2 pilot deployments (construction, climate)
└── 0 abandoned repos — every project ships
```

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-singh-680065309/))
[![Twitter](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/AdityaS59558795)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:adityasingh2008012@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/techyuser)

---

> *“Code that ships > code that’s clever.”* — Building tools that solve real problems for real people.
