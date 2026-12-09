<h1 align="center">Muhammed Salim K T</h1>

<p align="center">
  <strong>Software Engineer (AI/ML): Speech AI (Whisper, vLLM) · RAG at scale · System Design</strong><br>
  4+ years shipping production AI · Kochi, India
</p>

<p align="center">
  <a href="https://muhammed-salim.onrender.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/muhammed-salim-k-t-498125165">LinkedIn</a> ·
  <a href="mailto:mohdsalimkt@gmail.com">mohdsalimkt@gmail.com</a>
</p>

---

I design and run production AI systems in Python. My two main projects are a production speech-AI platform and an on-premise enterprise RAG platform, and both are built on asynchronous Celery queue architectures: heavy, slow work (ingestion, transcription, analytics) goes onto queues processed by scalable workers, so user-facing APIs stay fast and failures can be retried safely. Most of it runs on-premise and air-gapped inside enterprise customers' own infrastructure.

### At a glance

- **Production speech AI:** Whisper and NVIDIA Canary on vLLM, Redis priority queues (levels 0–99), Celery workers on stateless HA nodes, recordings up to 10 hours
- **RAG at scale:** **10M+ embeddings**, **10k+ queries/day**, **1.8 s** average response, **99.7%** uptime
- **+45%** answer accuracy over the bare-LLM baseline and **−70%** retrieval time
- **System design:** separate Celery queues for transcription, call analytics and document ingestion; idempotent jobs; three-step model failover
- **50k+ concurrent users** on real-time WebSocket / REST services
- **8 Kubernetes environments**, including **two GPU/DGX clusters**

### What I have built at work

**A production speech-AI platform.** It transcribes voicemails and call recordings for a US hosted-telephony provider, on Whisper and NVIDIA Canary served by vLLM. Jobs enter Redis priority queues (levels 0–99), so urgent work is processed first, and feed Celery workers on stateless, high-availability nodes that scale out with load. Transcription and call analytics (LLM summaries) run on separate Celery queues, so analytics never hold up transcription. Three-step model failover (Canary → Whisper → shared vLLM tier) is triggered by checking the transcript itself rather than trusting the HTTP status; jobs are idempotent through hash-based duplicate suppression; a GPU-error watchdog guards the nodes. Recordings up to 10 hours are split into 45-minute chunks, with language detection and speaker diarization.

**An on-premise enterprise RAG platform.** The retrieval-augmented generation platform behind an enterprise AI chat product: 10M+ embeddings, 10,000+ queries a day, 1.8 s average response, 99.7% uptime, and no customer data leaves the client's infrastructure. An asynchronous ingestion pipeline on Celery queues does layout-aware parsing of scanned documents and tables (Docling, RapidOCR), then structure-aware chunking and embedding, in the background while chat stays fast. Hybrid keyword + semantic search with re-ranking gave +45% answer accuracy over the base LLM and −70% retrieval time; quantization, batching and caching keep inference fast, and an LLM response-quality evaluation gates every release.

**Agent orchestration.** I also built the platform's agent orchestration layer (schema-validated tool calling, model routing, 73 tools). It lets a smaller 12B model handle work that used to need a 32B model, so each deployment runs on one GPU node.

**Model training, real-time and documents.** Fine-tuned LLMs (including Arabic) with LoRA / QLoRA in Unsloth, and Whisper with Hugging Face Transformers. Whisper STT (94%), Tacotron2 TTS and live captions (92%) in a video-calling product. PaddleOCR-VL and Qwen-VL served through Transformers, and LayoutLMv3 fine-tuned to 91% F1 on 100K+ documents a month.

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
