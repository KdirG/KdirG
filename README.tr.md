<div align="right">

[English](README.md) | **Türkçe**

</div>

# Kadir Göçer

**Bilgisayar Mühendisi | Yapay Zeka Sistemleri ve Backend / Full-Stack Geliştirici**

> **Durum:** Yapay Zeka Mühendisliği ve Backend alanında Junior / Yarı Zamanlı (Part-Time) pozisyonlara açığım

<p>
  <a href="https://www.linkedin.com/in/kadirgocer/" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=linkedin" width="32" height="32" alt="LinkedIn" /></a>&nbsp;&nbsp;<a href="https://github.com/KdirG" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=github" width="32" height="32" alt="GitHub" /></a>
</p>

<p>
  <a href="mailto:kadirgocer02@outlook.com"><img src="https://img.shields.io/badge/%C4%B0leti%C5%9Fime_Ge%C3%A7-kadirgocer02%40outlook.com-1F6FEB?style=flat-square&logo=maildotru&logoColor=white" alt="İletişime Geç" /></a>
</p>

---

## Hakkımda

Üretim odaklı yapay zeka sistemleri, güvenli LLM-veritabanı iş akışları ve dayanıklı backend mimarileri geliştiren bir Bilgisayar Mühendisiyim.

- **Odak Alanlarım:** Çoklu ajan (Multi-Agent) LLM orkestrasyonu, Hibrit RAG, Model Context Protocol (MCP) ve dağıtık backend sistemleri.
- **Mühendislik Kapsamı:** Java Spring Boot ve Python FastAPI servisleri, Next.js / Tauri uygulamaları ve GPU hızlandırmalı sayısal hesaplama.
- **Şu Anda Üzerinde Çalıştıklarım:** [AIDB](https://github.com/KdirG/AIDB) projesini genişletmek ve yapay zeka destekli log anomali tespiti ve sorun giderme ajanı [SREntry](https://github.com/KdirG/srentry) üzerine çalışmak.

---

## Öne Çıkan Projeler

| Proje | Durum | Özet | Temel Teknolojiler |
| :--- | :--- | :--- | :--- |
| [**AIDB**](https://github.com/KdirG/AIDB) | `Aktif` | 5 SQL diyalektini destekleyen; çoklu ajan SQL doğrulama, kilitsiz DML dry-run/undo, MCP belge akışları ve PII gizlilik kalkanı içeren self-host edilebilir doğal dil veritabanı çalışma alanı. | Java Spring Boot, Python, Next.js, Tauri, AutoGen, ChromaDB, Redis, Docker |
| [**GPUPy**](https://github.com/KdirG/GPUPy) | `Aktif` | Otomatik CPU (`NumPy`/`SciPy`) ve GPU (`CuPy`/`CUDA`) geçişi, yerleşik benchmark ve görselleştirme sunan Python sayısal yöntemler kütüphanesi. | Python, CuPy, CUDA, NumPy, SciPy |
| [**SREntry**](https://github.com/KdirG/srentry) | `Devam Ediyor` | Operasyonel loglardan kök neden analizi yapan yapay zeka destekli log anomali tespiti ve sorun giderme ajanı. | Python, LLM, AI Agents |

### Hızlı Başlangıç

```bash
# AIDB'yi Docker Compose ile başlatın (Arayüz: http://localhost:3000, API: http://localhost:8089)
git clone https://github.com/KdirG/AIDB.git && cd AIDB && cp .env.docker.example .env && docker compose up -d

# GPUPy'yi yerelde deneyin
git clone https://github.com/KdirG/GPUPy.git && cd GPUPy && pip install -r GPUPy/requirements.txt
```

---

## Mimari ve Benchmark Öne Çıkanlar

### AIDB — Güvenli Sorgu ve DML Akışı

```mermaid
flowchart TD
    U["İstem / Belge"] --> C["SHA-256 Anlamsal Önbellek"]
    C -- "Eşleşme (SELECT)" --> DB["5 SQL Diyalekti"]
    C -- "Kaçırma / Belge / DML" --> R["Belge OCR / Vision / MCP + Hibrit Şema RAG (>25 Tablo + 1-Hop FK)"]
    R --> A["AutoGen Doğrulama + sqlglot AST Kontrolü"]
    A -- "SELECT" --> DB
    A -- "INSERT / UPDATE / DELETE" --> D["Kilitsiz DML Dry-Run ve Tek Tıkla Geri Alma"]
    D --> DB
    DB -- "Bulut LLM Özeti" --> P["PII Gizlilik Kalkanı (Maskele ve Geri Aç)"]
    DB -- "Yerel Ollama / Doğrudan Tablo" --> O["Kullanıcıya Maskesiz Yanıt"]
    P --> O
```

### GPUPy — CPU ve GPU İntegrasyon Benchmark Sonucu

<p align="center">
  <img src="https://raw.githubusercontent.com/KdirG/GPUPy/main/GPUPy/benchmarks/integration_benchmark_results.png" alt="GPUPy CPU ve GPU İntegrasyon Benchmark Grafiği" width="700" />
</p>

> **Yorum:** Küçük dizilerde CPU-GPU bellek aktarım maliyeti nedeniyle CPU öndedir; yamuk (trapezoidal) integrasyonda GPU yaklaşık 10⁵ nokta civarında başa baş gelir ve 10⁶ noktada ~2,2× hızlanma sağlar. Analitik yöntem ise hesap açısından hafif olduğundan tüm boyutlarda CPU avantajını korur. GPUPy'nin otomatik CPU/GPU backend geçişi sunmasının nedeni budur: yalnızca yüksek boyutlu iş yükleri (büyük ölçekli integrasyon, doğrusal sistemler ve `GPUPy/benchmarks` içindeki birleşik ODE çözümleri gibi) GPU'ya aktarılır.

---

## Tasarım Kararları (AIDB)

- **Hibrit Şema RAG (25 Tablo Eşiği):** Tüm DDL bilgisini doğrudan modele vermek küçük şemalarda çalışsa da kurumsal veritabanlarında bağlam sınırını aşar. AIDB, 25 tablonun altında tam DDL kullanır; 25 tablo üzerinde ChromaDB vektör araması ile 1-hop foreign-key graf genişletmesine geçerek JOIN ilişkilerini korur.
- **Kilitsiz DML Dry-Run ve Tek Tıkla Geri Alma:** Kullanıcı onayı beklerken açık veritabanı transaction'ı tutmak tablo kilitlenmelerine yol açar. AIDB, `INSERT`/`UPDATE`/`DELETE` komutlarını `JSqlParser` ile ayrıştırır, salt-okunur önizleme sorguları çalıştırır, onaylanan işlemi kısa bir `@Transactional` blokta uygular ve ters-FK sırasıyla geri alma için `dml_audit_logs` tablosuna anlık görüntü kaydeder.
- **Yalnızca Bulut Çıkışında Devreye Giren Bellek İçi PII Kalkanı:** Hassas veriler (TCKN, IBAN, telefon, e-posta) bulut LLM'lere (Gemini, OpenAI, Groq) gönderilmeden önce bellekte maskelenir ve yanıt döndüğünde geri açılır; yerel Ollama kullanımında otomatik devre dışı kalır. Eşleme tabloları diske veya loglara yazılmaz.

---

## Teknoloji Yığını

### Çekirdek Teknolojiler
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

**Diğer Kullandığım Teknolojiler:** React, Tailwind CSS, Tauri, AutoGen, Vanna, ChromaDB, Ollama, Google Gemini, OpenAI, Redis, SQLAlchemy, Microsoft SQL Server, MySQL, Oracle, Firebird, CuPy/CUDA, NumPy, SciPy, GitHub Actions, Maven.
