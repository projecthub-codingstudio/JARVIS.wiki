# JARVIS

> **Just A Rather Very Intelligent System**

A privacy-first, local AI assistant for Apple Silicon — inspired by Iron Man's JARVIS.

JARVIS runs entirely on your MacBook Pro with **zero cloud dependencies**. It provides document-grounded Q&A with citations, multimodal vision, session-based learning, and a rich web interface — all processed locally on Apple Silicon.

## Core Values

| | Value | Description |
|---|---|---|
| :lock: | **Privacy-first** | All data stays on your device. No cloud APIs, no telemetry, no data leaving your machine. |
| :computer: | **Local-only** | Every model — LLM, STT, TTS, embeddings — runs on Apple Silicon with Metal acceleration. |
| :kr: | **Korean-first** | Native Korean morphological analysis (Kiwi), bilingual query planning, optimized for Korean documents. |
| :recycle: | **Model-agnostic** | Swap EXAONE, Gemma, Qwen freely. Learning layer is decoupled from the generation LLM. |

## Key Features

- **Personal RAG** — Document-grounded Q&A over PDF, DOCX, XLSX, HWP, PPTX, Markdown, code files
- **Web Interface** — React SPA with Terminal chat, Repository file browser, Skills registry, Admin panel
- **Repository Viewer** — 12 specialized format renderers with syntax highlighting, GFM markdown, encoding detection
- **Vision Q&A** — Upload images for Gemma 4 E4B multimodal analysis (128K context)
- **Session Query Learning** — 3-layer system that captures failure→success reformulations and injects learned hints
- **Citation-backed Answers** — Every factual response includes source file references with quoted text + relevance scores
- **Answerability Gate** — Pre-generation layer protects against hallucination on weak/ambiguous evidence
- **Hybrid Retrieval** — FTS5 (morpheme-expanded Korean) + LanceDB vectors + RRF + cross-encoder reranking
- **AI Query Planner** — Heuristic baseline + lightweight LLM enrichment with Korean-English bilingual translation
- **Real-time Indexing** — File watcher auto-indexes new/modified documents as they change
- **Resource Governor** — System monitoring (memory, swap, thermal, battery) with automatic model tier selection
- **Voice Interaction** — Local STT/TTS with file mode, push-to-talk, and menu bar live loop

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Generation LLM (Fast)** | EXAONE-3.5-7.8B-Instruct-4bit (MLX, 1.5s, default) |
| **Generation LLM (Deep)** | EXAONE-4.0-32B-4bit (128K context) |
| **Vision LLM** | Gemma 4 E4B (multimodal, 128K context, via mlx-vlm) |
| **Alternative LLMs** | Qwen3.5:9B, EXAONE-Deep, Gemma 4 E2B |
| **Embeddings** | BGE-M3 (multilingual, CPU) |
| **Vector DB** | LanceDB (serverless, file-based) |
| **Reranker** | cross-encoder/mmarco-mMiniLMv2-L12-H384-v1 |
| **FTS** | SQLite FTS5 + Kiwi morphological analyzer |
| **STT / TTS** | whisper.cpp / Qwen3-TTS |
| **Backend** | Python 3.12 + FastAPI + uvicorn |
| **Frontend** | React 19 + TypeScript + Vite + Zustand + Tailwind CSS v4 |

## Current Status

**Active Development** — 420+ passing tests | Python + TypeScript | MIT License

Recent milestones (2026-04-05):
- Web UI overhaul with Repository/Terminal/Skills/Admin workspaces
- 12-renderer viewer system (PDF, DOCX, PPTX, XLSX, HWP, code, markdown, text, HTML, image, video, web)
- Gemma 4 E4B multimodal integration with vision Q&A
- Session Query Learning system (research-grounded, model-agnostic)

## Wiki Pages

| Section | Page | Description |
|---------|------|-------------|
| **Start Here** | [[Getting Started]] | Installation, first run, "Hello World" |
| **Understand** | [[Architecture Overview]] | System design, data flow, module layers |
| | [[Tech Stack]] | Technology choices with rationale |
| | [[Configuration]] | Settings, environment variables, tuning |
| **Features** | [[Web Interface]] | Frontend workspaces and workflow |
| | [[Viewer System]] | 12 renderers + WRAP/NOWRAP, encoding |
| | [[Session Query Learning]] | Reformulation learning, entity hint injection |
| | [[API Reference]] | HTTP + WebSocket endpoints |
| **Deep Dive** | [[Retrieval Pipeline]] | FTS5 + Vector + RRF hybrid search |
| | [[Voice Pipeline]] | STT/TTS, wake word, menu bar |
| | [[Menu Bar App]] | SwiftUI app, Python bridge |
| | [[Security Model]] | Privacy boundaries, path validation |
| **Meta** | [[Design Decisions]] | Architectural trade-offs |
| | [[Contributing]] | How to contribute |
| | [[FAQ & Troubleshooting]] | Common issues |
