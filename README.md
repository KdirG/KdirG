<div align="right">

**English** | [Türkçe](README.tr.md)

</div>

# Kadir Göçer

**Computer Engineer | AI Systems & Backend / Full-Stack Developer**

> **Status:** Open to Junior / Part-Time Roles in AI Engineering & Backend Development

<p>
  <a href="https://www.linkedin.com/in/kadirgocer/" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=linkedin" width="32" height="32" alt="LinkedIn" /></a>&nbsp;&nbsp;<a href="https://github.com/KdirG" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=github" width="32" height="32" alt="GitHub" /></a>
</p>

<p>
  <a href="mailto:kadirgocer02@outlook.com"><img src="https://img.shields.io/badge/Contact_Me-kadirgocer02%40outlook.com-1F6FEB?style=flat-square&logo=maildotru&logoColor=white" alt="Contact Me" /></a>
</p>

---

## About Me

Computer Engineer focused on building production-oriented AI systems, safe LLM-to-database workflows, and local-first backend architectures.

- **Focus Areas:** Multi-agent LLM orchestration, Hybrid RAG & semantic search, Model Context Protocol (MCP), and resilient backend systems.
- **Engineering Scope:** Go (`CGO_ENABLED=0`), Java Spring Boot & Python FastAPI services, Tauri v2 / SvelteKit / Next.js applications, and embedded ONNX Runtime inference.
- **Currently Building:** Expanding [AIDB](https://github.com/KdirG/AIDB), maintaining [Semantic File OS](https://github.com/KdirG/semantic-file-os), and developing [SREntry](https://github.com/KdirG/srentry) for AI-assisted log anomaly detection.

---

## Featured Projects

| Project | Status | Summary | Core Stack |
| :--- | :--- | :--- | :--- |
| [**AIDB**](https://github.com/KdirG/AIDB) | `Active` | Self-hostable natural language database workspace supporting 5 SQL dialects with multi-agent SQL verification, non-locking DML dry-run/undo, MCP document workflows, and a PII privacy shield. | Java Spring Boot, Python, Next.js, Tauri, AutoGen, ChromaDB, Redis, Docker |
| [**Semantic File OS**](https://github.com/KdirG/semantic-file-os) | `Active` | Local-first, zero-Python Windows desktop document search engine with embedded ONNX embeddings & PP-OCRv4/v5, SQLite `FTS5` + `sqlite-vec` RRF hybrid search, virtual collections, duplicate detection, and reversible safe renaming. | Go (`CGO_ENABLED=0`), ONNX Runtime, SQLite (`FTS5`, `sqlite-vec`), Tauri v2, SvelteKit, Tailwind CSS |
| [**SREntry**](https://github.com/KdirG/srentry) | `In Progress` | AI-powered log anomaly detector and troubleshooting agent designed to surface root causes from operational logs. | Python, LLMs, AI Agents |

### Quick Start

```bash
# Run AIDB with Docker Compose (UI: http://localhost:3000, API: http://localhost:8089)
git clone https://github.com/KdirG/AIDB.git && cd AIDB && cp .env.docker.example .env && docker compose up -d

# Semantic File OS: download Windows installer (.exe / .msi) from Releases or build from source
git clone https://github.com/KdirG/semantic-file-os.git && cd semantic-file-os
powershell -ExecutionPolicy Bypass -File .\scripts\build-sidecar.ps1
```

---

## Architecture & Benchmark Highlights

### AIDB — Safe Query & DML Pipeline

```mermaid
flowchart TD
    U["Prompt / Document"] --> C["SHA-256 Semantic Cache"]
    C -- "Hit (SELECT)" --> DB["5 SQL Dialects"]
    C -- "Miss / Document / DML" --> R["Document OCR / Vision / MCP + Hybrid Schema RAG (>25 Tables + 1-Hop FK)"]
    R --> A["AutoGen Verification + sqlglot AST Guard"]
    A -- "SELECT" --> DB
    A -- "INSERT / UPDATE / DELETE" --> D["Non-Locking DML Dry-Run & 1-Click Undo"]
    D --> DB
    DB -- "Cloud LLM Summary" --> P["PII Privacy Shield (Mask & Re-hydrate)"]
    DB -- "Local Ollama / Direct Table" --> O["Unmasked Response to User"]
    P --> O
```

### Semantic File OS — Zero-Python Hybrid Engine & Chaos Benchmarks

```mermaid
flowchart LR
    FS["fsnotify Watcher + 1000ms Debounce + OneDrive Guard"] --> P["Pure-Go Parsers (.pdf, .docx, .xlsx, .txt) + PP-OCRv4/v5"]
    P --> E["pure-onnx/ort (multilingual-e5-small INT8)"]
    E --> DB["Single SQLite File (FTS5 BM25 + sqlite-vec 384d)"]
    DB --> RRF["Hybrid RRF Search + Virtual Collections + Dedup + Reversible Rename"]
    RRF --> UI["Tauri v2 + SvelteKit Desktop App (TR / EN, Alt+Space)"]
```

Measured on Windows with `sfos-chaos-gen --small --seed 42` (300 deterministic files including 30 Turkish ground-truth docs, 20 similar distractors, corrupt Office/PDF edge cases, >260-char paths, locked files, and protected code folders):

| Benchmark | Mode | Measured Result |
| :--- | :--- | :--- |
| **30 Paraphrased Turkish Queries (Full 300-file Corpus)** | FTS5 (BM25) | Top-1: **46.7%** (14/30) · Top-5: **80.0%** (24/30) · 5.7–8.2 ms |
| **30 Paraphrased Turkish Queries (Full 300-file Corpus)** | Hybrid RRF (FTS5 + ONNX) | Top-1: **66.7%** (20/30) · Top-5: **80.0%** (24/30) · 375 ms *(incl. CPU query embedding)* |
| **300-File Indexing** | ONNX off / ONNX on (CPU) | **4.07 s** (~70 files/sec) · **193–195 s** (~1.5 files/sec) |
| **Daemon Burst Load (500 files/sec × 10 s)** | ONNX off (`-no-embed -no-ocr`) | **4,176 / 5,000** indexed in 60.3 s drain · **91.7 MB** peak RAM · **4.0%** avg CPU · **0** crashes |
| **Integrity & Safe Rename Regressions** | Automated Chaos Suite | **0** unauthorized edits · **0** code-folder renames · **0** lost files after mid-batch `Kill` |

---

## Design Decisions (AIDB)

- **Hybrid Schema RAG (25-Table Threshold):** Sending full DDL works well on small databases but breaks context budgets on enterprise schemas. AIDB injects full DDL below 25 tables and switches to ChromaDB vector retrieval with 1-hop foreign-key graph expansion above 25 tables so join paths stay intact.
- **Non-Locking DML Dry-Run & 1-Click Undo:** Holding open database transactions while waiting for human approval causes table locks. Instead, AIDB parses `INSERT`/`UPDATE`/`DELETE` batches with `JSqlParser`, runs read-only preview queries, executes confirmed changes inside a short `@Transactional` block, and records snapshots/PKs in `dml_audit_logs` to support reverse-FK rollback.
- **Egress-Only In-Memory PII Privacy Shield:** Sensitive values (national IDs, IBANs, phone numbers, emails) are masked in memory before calling cloud LLMs (Gemini, OpenAI, Groq) and re-hydrated on response, while bypassing the shield automatically when running locally via Ollama. Mapping tables are never persisted to disk or logs.

---

## Tech Stack

### Core Stack
<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/MCP-181717?style=flat-square&logo=anthropic&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>

**Also Worked With:** SvelteKit, React, Tailwind CSS, Tauri v2, Rust, ONNX Runtime, SQLite (`FTS5` / `sqlite-vec`), AutoGen, Vanna, ChromaDB, Ollama, Google Gemini, OpenAI, Redis, SQLAlchemy, Microsoft SQL Server, MySQL, Oracle, Firebird, GitHub Actions, Maven.
