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

Computer Engineer focused on building production-oriented AI systems, safe LLM-to-database workflows, and resilient backend architectures.

- **Focus Areas:** Multi-agent LLM orchestration, Hybrid RAG, Model Context Protocol (MCP), and distributed backend systems.
- **Engineering Scope:** Java Spring Boot & Python FastAPI services, Next.js / Tauri applications, and GPU-accelerated numerical computing.
- **Currently Building:** Expanding [AIDB](https://github.com/KdirG/AIDB) and developing [SREntry](https://github.com/KdirG/srentry) for AI-assisted log anomaly detection and incident troubleshooting.

---

## Featured Projects

| Project | Status | Summary | Core Stack |
| :--- | :--- | :--- | :--- |
| [**AIDB**](https://github.com/KdirG/AIDB) | `Active` | Self-hostable natural language database workspace supporting 5 SQL dialects with multi-agent SQL verification, non-locking DML dry-run/undo, MCP document workflows, and a PII privacy shield. | Java Spring Boot, Python, Next.js, Tauri, AutoGen, ChromaDB, Redis, Docker |
| [**GPUPy**](https://github.com/KdirG/GPUPy) | `Active` | Python numerical methods library with automatic CPU (`NumPy`/`SciPy`) and GPU (`CuPy`/`CUDA`) backend switching, built-in benchmarking, and visualization. | Python, CuPy, CUDA, NumPy, SciPy |
| [**SREntry**](https://github.com/KdirG/srentry) | `In Progress` | AI-powered log anomaly detector and troubleshooting agent designed to surface root causes from operational logs. | Python, LLMs, AI Agents |

### Quick Start

```bash
# Run AIDB with Docker Compose (UI: http://localhost:3000, API: http://localhost:8089)
git clone https://github.com/KdirG/AIDB.git && cd AIDB && cp .env.docker.example .env && docker compose up -d

# Try GPUPy locally
git clone https://github.com/KdirG/GPUPy.git && cd GPUPy && pip install -r GPUPy/requirements.txt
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

### GPUPy — CPU vs. GPU Integration Benchmark

<p align="center">
  <img src="https://raw.githubusercontent.com/KdirG/GPUPy/main/GPUPy/benchmarks/integration_benchmark_results.png" alt="GPUPy CPU vs GPU Integration Benchmark" width="700" />
</p>

> **Takeaway:** On small arrays, host-to-device memory transfer overhead keeps CPU ahead; in trapezoidal integration, GPU reaches break-even around 10⁵ points and delivers ~2.2x speedup at 10⁶ points, while analytical integration stays lightweight enough for CPU to lead across sizes. This trade-off is why GPUPy implements automatic CPU/GPU backend switching—offloading only large-scale workloads (such as high-point integration, dense linear systems, and coupled ODE benchmarks in `GPUPy/benchmarks`).

---

## Design Decisions (AIDB)

- **Hybrid Schema RAG (25-Table Threshold):** Sending full DDL works well on small databases but breaks context budgets on enterprise schemas. AIDB injects full DDL below 25 tables and switches to ChromaDB vector retrieval with 1-hop foreign-key graph expansion above 25 tables so join paths stay intact.
- **Non-Locking DML Dry-Run & 1-Click Undo:** Holding open database transactions while waiting for human approval causes table locks. Instead, AIDB parses `INSERT`/`UPDATE`/`DELETE` batches with `JSqlParser`, runs read-only preview queries, executes confirmed changes inside a short `@Transactional` block, and records snapshots/PKs in `dml_audit_logs` to support reverse-FK rollback.
- **Egress-Only In-Memory PII Privacy Shield:** Sensitive values (national IDs, IBANs, phone numbers, emails) are masked in memory before calling cloud LLMs (Gemini, OpenAI, Groq) and re-hydrated on response, while bypassing the shield automatically when running locally via Ollama. Mapping tables are never persisted to disk or logs.

---

## Tech Stack

### Core Stack
<p>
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

**Also Worked With:** React, Tailwind CSS, Tauri, AutoGen, Vanna, ChromaDB, Ollama, Google Gemini, OpenAI, Redis, SQLAlchemy, Microsoft SQL Server, MySQL, Oracle, Firebird, CuPy/CUDA, NumPy, SciPy, GitHub Actions, Maven.
