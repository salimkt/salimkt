<h1 align="center">Muhammed Salim K T</h1>

<p align="center">
  <strong>Software Engineer (AI/ML): LLM systems, RAG, agent orchestration, speech &amp; vision</strong><br>
  4+ years shipping production AI · Kochi, India
</p>

<p align="center">
  <a href="https://muhammed-salim.onrender.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/muhammed-salim-k-t-498125165">LinkedIn</a> ·
  <a href="mailto:mohdsalimkt@gmail.com">mohdsalimkt@gmail.com</a>
</p>

---

I build production LLM systems end to end: agent orchestration, retrieval, speech pipelines, model serving, and the evaluation that keeps them honest. Most of it runs on-premise and air-gapped inside enterprise customers' own infrastructure.

### At a glance

- **12B → 32B-class results:** my advanced custom agentic system lets a compact 12B model deliver 32B-class results, moving each deployment from a GPU cluster to a single node
- **10M+ embeddings** in production RAG, serving **10k+ queries/day**
- **+45%** answer accuracy over the bare-LLM baseline, **1.8 s** average inference latency, **99.7%** uptime
- **94%** speech-to-text accuracy and **92%** live-caption accuracy in production
- **50k+ concurrent users** on real-time WebSocket / REST services
- **8 Kubernetes environments**, including **two GPU/DGX clusters**

### What I have built at work

**Advanced custom agentic system.** I architected the multi-agent system that replaced the CrewAI-based orchestration of an on-premise enterprise LLM platform; it now serves all of that platform's agent traffic. Schema-validated tool calling with retry on violation, 73 integrated toolsets behind one registry, ReAct agents with evidence-based escalation, an intelligent FAST / SMALL / LARGE / THINKING model router over vLLM and Ollama, and Redis admission control. Because the SSE event contract was kept exactly, the UI cut over with a single config change.

**Enterprise RAG.** Docling + RapidOCR ingestion, Sentence-Transformers embeddings, a Cassandra vector schema, and hybrid keyword + semantic retrieval with re-ranking over 10M+ embeddings. Quantization, batching and caching brought average inference to 1.8 s; model failover and warm caching hold 99.7% uptime.

**Speech AI in production.** A transcription service for a US hosted-telephony provider's voicemail and call recordings: NVIDIA Canary and Whisper on vLLM with automatic failover, Redis priority queues and Celery workers, recordings up to 10 hours, and speaker diarization. Also: Whisper STT (94%), Tacotron2 TTS and live captions (92%) in a video-calling product.

**Vision and documents.** PaddleOCR-VL and Qwen-VL served through Transformers, a pluggable OCR layer feeding RAG, and LayoutLMv3 fine-tuned to 91% F1 on 100K+ documents a month.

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
