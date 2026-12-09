<h1 align="center">Muhammed Salim K T</h1>

<p align="center">
  <strong>Software Engineer (AI/ML): Speech AI (Whisper, vLLM) · RAG · Async System Design (Celery, Redis)</strong><br>
  4+ years shipping production AI · Ajman, UAE
</p>

<p align="center">
  <a href="https://muhammed-salim.onrender.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/muhammed-salim-k-t-498125165">LinkedIn</a> ·
  <a href="mailto:mohdsalimkt@gmail.com">mohdsalimkt@gmail.com</a>
</p>

---

I design and run production AI systems in Python. I'm the lead developer of a production speech-AI platform that a US telephony provider uses to transcribe and analyse its customers' calls, and a core developer of a self-hosted RAG service behind an enterprise AI chat product. I built the Celery and Redis queues in both: heavy, slow work (ingestion, transcription, analytics) goes onto queues processed by scalable workers, so user-facing APIs stay fast, failures retry safely, and nothing is lost when a pod dies.

### At a glance

- **Production speech AI (lead developer):** Whisper on vLLM and NVIDIA Canary with automatic fallback, separate Celery queues for transcription and call analytics, recordings up to 10 hours, speaker diarization
- **Self-hosted RAG (core developer):** **10M+ embeddings**, **10k+ queries/day**, **1.8 s** average response, **99.7%** uptime, no customer data leaves the client
- **Measured answer quality:** **+45%** answer accuracy, **−70%** retrieval time, and a Ragas evaluation tool that raised answer recall from **0.87 to 1.0**
- **In-house agent engine (maintainer):** 73 integration toolsets (about 330 tools); the on-prem DGX deployment runs every model tier on a single 12B model on one GPU node
- **Kubernetes across 21 environments**, leading **6**, including on-premise NVIDIA DGX GPU nodes
- **50k+ concurrent users** on real-time WebSocket / REST services

### What I have built at work

**A production speech-AI platform (lead developer).** A client-facing, revenue-bearing service that transcribes and analyses voicemails and call recordings for a US hosted-telephony provider. A FastAPI service places jobs on Celery queues backed by Redis; transcription and call analytics run on separate queues, so slow LLM work never delays a customer's transcript, and queued jobs can be re-prioritised through the API. Whisper served by vLLM and NVIDIA Canary, with automatic fallback from Canary to Whisper; empty or repeating model output is detected, split and transcribed again, so a bad model response never reaches the customer. Recordings up to 10 hours are split on detected speech to fit the model's limits, with language detection (SpeechBrain), speaker diarization, stereo cross-talk removal and cleanup of filler words Whisper invents. Call analytics (LLM summaries, keywords, sentiment) keep data separate per tenant. Idempotent uploads (a hash of the audio plus its options blocks duplicate processing), a watchdog that restarts services on GPU errors, resilience to database outages, call content kept out of the logs, and about 40 regression tests. Containerised workers: one image runs different roles, and a role scales by adding workers.

**A self-hosted enterprise RAG service (core developer).** The retrieval service behind an enterprise AI chat product, on Kubernetes in the client's own infrastructure: 10M+ embeddings, 10,000+ queries a day, 1.8 s average response, 99.7% uptime. Durable ingestion on Celery and Redis with an in-process fallback, so uploads survive pod restarts and dead workers, can be reprocessed and show live in a queue view. Keycloak JWT and API-key authentication with search kept separate per tenant. Grounded answers with citations, structured spreadsheet answers, neighbouring-passage context, and hybrid keyword + semantic search with reranking: +45% answer accuracy and −70% retrieval time. A Ragas evaluation tool I built generates its own test questions and diagnoses failures; it raised answer recall from 0.87 to 1.0 on a customer knowledge base, correct answers from 8/10 to 10/10 on a 176-file test set, and from 5/10 to 7/10 on a 498-file library while using about 97% fewer prompt tokens.

**In-house agent engine (biggest contributor and maintainer).** Tool-call execution, parallel tool calls, timing reports, handling for models that write tool calls as text, and small/large model tiers. It drives 73 integration toolsets (about 330 tools), and the on-prem DGX deployment runs every model tier on a single 12B model on one GPU node, which keeps hardware cost to one node. I'm also the top contributor to an n8n-style visual studio for building and running agentic AI workflows.

**Model training, real-time and documents.** LLM fine-tuning with LoRA / QLoRA in Unsloth on Alpaca-format datasets, and Whisper fine-tuning with Hugging Face Transformers. Whisper STT (94%), Tacotron2 TTS and live captions (92%) in a video-calling product. PaddleOCR-VL and Qwen-VL served through Transformers, and LayoutLMv3 fine-tuned to 91% F1 on 100K+ documents a month.

### Selected public work

| Project | What it is |
|---|---|
| **[Runway Sentinel](https://github.com/salimkt/runway-sentinel)** · [live demo](https://salimkt.github.io/runway-sentinel/) | LangGraph multi-agent system that warns a CEO 13 weeks ahead when cash will get tight, attributes the breach to concrete drivers and proposes the cheapest fix. A human approves the plan before the brief is written, and every number comes from the simulator, not the model. LangGraph, FastAPI, SQLite checkpoints. |
| **[Brand Pulse](https://github.com/salimkt/brand-pulse)** · [live app](https://salimkt.github.io/brand-pulse/) | Mobile-first browser agent: a React PWA drives a real cloud Chrome (Browserbase + Playwright over CDP) through a LangGraph agent, with human approval before anything is posted. |
| **[DataRat](https://github.com/salimkt/DataRat)** · [live demo](https://salimkt.github.io/DataRat/) | AI data analyst. Connect 11 kinds of data source and get KPIs, anomalies and Holt-Winters forecasts; a Planner → SQL → Analyst → Narrator agent pipeline answers plain-English questions, with a rules engine as fallback and a read-only SQL guard. FastAPI, DuckDB, React. |
| **[3xDezine](https://github.com/salimkt/3xdezine)** · [live demo](https://salimkt.github.io/3xdezine/) | Home design and costing. 2D floor plan to WebGPU 3D walkthrough with a live material estimate and GST-ready quotation; 300+ unit tests and 136 pgTAP database assertions. TypeScript, Fastify, Supabase, Kotlin. |
| **[small-model-agents](https://github.com/salimkt/small-model-agents)** | Reference implementation of reliable agents on small models: schema-validated tool calling, tiered routing, evidence-based escalation, an MCP server, and an eval harness whose CI gate blocks regressions. Python stdlib. |
| **[web-share](https://github.com/salimkt/web-share)** · [live demo](https://salimkt.github.io/web-share/) | Peer-to-peer WebRTC file sharing as a PWA, with end-to-end-encrypted MQTT signalling or offline QR pairing. No server, no accounts. |

<p>
  <a href="https://salimkt.github.io/DataRat/"><img src="https://github.com/salimkt/DataRat/raw/main/docs/overview.png" alt="DataRat executive dashboard with KPI cards, a Holt-Winters forecast and generated key findings" width="49%"></a>
  <a href="https://salimkt.github.io/3xdezine/"><img src="https://github.com/salimkt/3xdezine/raw/main/docs/screenshots/studio.jpg" alt="3xDezine studio with floor plan editor, WebGPU 3D view and live estimate" width="49%"></a>
</p>

### Open-source contributions

| Project | Contribution | Status |
|---|---|---|
| [Celery](https://github.com/celery/celery) | [Log at INFO when a prefork child is recycled](https://github.com/celery/celery/pull/10968) | In review |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | MCP server and doc2md fixes: [#18416](https://github.com/PaddlePaddle/PaddleOCR/pull/18416), [#18417](https://github.com/PaddlePaddle/PaddleOCR/pull/18417), [#18418](https://github.com/PaddlePaddle/PaddleOCR/pull/18418) | In review |
| [vLLM](https://github.com/vllm-project/vllm) | [Design for multi-channel audio reduction](https://github.com/vllm-project/vllm/issues/55986) | Proposed |
| [silero-vad](https://github.com/snakers4/silero-vad) | [Asymmetric speech padding](https://github.com/snakers4/silero-vad/issues/798) | Proposed |

### Stack

`Python` `FastAPI` `Django` `Celery` `vLLM` `Ollama` `Hugging Face` `PyTorch` `LangGraph` `LangChain` `MCP`
`Cassandra` `pgvector` `Qdrant` `FAISS` `PostgreSQL` `DuckDB` `Redis` `Kafka` `RabbitMQ`
`Whisper` `NVIDIA Canary` `Tacotron2` `LayoutLMv3` `PaddleOCR-VL` `Qwen-VL`
`Kubernetes` `Docker` `GCP` `GitLab CI` `GitHub Actions`
`TypeScript` `React` `React Native` `three.js` `Kotlin`

---

Software engineer (AI/ML) since June 2022. Contact: **mohdsalimkt@gmail.com**
