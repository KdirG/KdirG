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

Üretim odaklı yapay zeka sistemleri, güvenli LLM-veritabanı iş akışları ve yerel-öncelikli backend mimarileri geliştiren bir Bilgisayar Mühendisiyim.

- **Odak Alanlarım:** Çoklu ajan (Multi-Agent) LLM orkestrasyonu, Hibrit RAG ve anlamsal arama, Model Context Protocol (MCP) ve dayanıklı backend sistemleri.
- **Mühendislik Kapsamı:** Go (`CGO_ENABLED=0`), Java Spring Boot ve Python FastAPI servisleri, Tauri v2 / SvelteKit / Next.js uygulamaları ve gömülü ONNX Runtime çıkarımı.
- **Şu Anda Üzerinde Çalıştıklarım:** [AIDB](https://github.com/KdirG/AIDB) projesini genişletmek, [Semantic File OS](https://github.com/KdirG/semantic-file-os) projesini geliştirmek ve log anomali tespiti ajanı [SREntry](https://github.com/KdirG/srentry) üzerine çalışmak.

---

## Öne Çıkan Projeler

| Proje | Durum | Özet | Temel Teknolojiler |
| :--- | :--- | :--- | :--- |
| [**AIDB**](https://github.com/KdirG/AIDB) | `Aktif` | 5 SQL diyalektini destekleyen; çoklu ajan SQL doğrulama, kilitsiz DML dry-run/undo, MCP belge akışları ve PII gizlilik kalkanı içeren self-host edilebilir doğal dil veritabanı çalışma alanı. | Java Spring Boot, Python, Next.js, Tauri, AutoGen, ChromaDB, Redis, Docker |
| [**Semantic File OS**](https://github.com/KdirG/semantic-file-os) | `Aktif` | Sıfır Python bağımlılıklı, yerel-öncelikli Windows masaüstü belge arama motoru; gömülü ONNX embedding & PP-OCRv4/v5, SQLite `FTS5` + `sqlite-vec` RRF hibrit arama, sanal koleksiyonlar, kopya tespiti ve geri alınabilir güvenli yeniden adlandırma sunar. | Go (`CGO_ENABLED=0`), ONNX Runtime, SQLite (`FTS5`, `sqlite-vec`), Tauri v2, SvelteKit, Tailwind CSS |
| [**SREntry**](https://github.com/KdirG/srentry) | `Devam Ediyor` | Operasyonel loglardan kök neden analizi yapan yapay zeka destekli log anomali tespiti ve sorun giderme ajanı. | Python, LLM, AI Agents |

### Hızlı Başlangıç

```bash
# AIDB'yi Docker Compose ile başlatın (Arayüz: http://localhost:3000, API: http://localhost:8089)
git clone https://github.com/KdirG/AIDB.git && cd AIDB && cp .env.docker.example .env && docker compose up -d

# Semantic File OS: Releases sayfasından Windows kurulum paketini (.exe / .msi) indirin veya kaynaktan derleyin
git clone https://github.com/KdirG/semantic-file-os.git && cd semantic-file-os
powershell -ExecutionPolicy Bypass -File .\scripts\build-sidecar.ps1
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

### Semantic File OS — Sıfır Python Hibrit Motor ve Kaos Test Sonuçları

```mermaid
flowchart LR
    FS["fsnotify İzleyici + 1000ms Debounce + OneDrive Koruması"] --> P["Saf Go Ayrıştırıcılar (.pdf, .docx, .xlsx, .txt) + PP-OCRv4/v5"]
    P --> E["pure-onnx/ort (multilingual-e5-small INT8)"]
    E --> DB["Tek Dosya SQLite (FTS5 BM25 + sqlite-vec 384d)"]
    DB --> RRF["Hibrit RRF Arama + Sanal Koleksiyonlar + Kopya Tespiti + Geri Alınabilir Adlandırma"]
    RRF --> UI["Tauri v2 + SvelteKit Masaüstü Uygulaması (TR / EN, Alt+Space)"]
```

Windows üzerinde `sfos-chaos-gen --small --seed 42` ile ölçüldü (30 Türkçe referans belge, 20 benzer yanıltıcı belge, bozuk Office/PDF uç durumları, 260+ karakterli yollar, kilitli dosyalar ve korumalı kod klasörleri dahil 300 deterministik dosya):

| Ölçüm | Mod | Gerçek Sonuç |
| :--- | :--- | :--- |
| **30 Parafraz Türkçe Sorgu (300 Dosyanın Tamamında)** | FTS5 (BM25) | Top-1: **%46,7** (14/30) · Top-5: **%80,0** (24/30) · 5,7–8,2 ms |
| **30 Parafraz Türkçe Sorgu (300 Dosyanın Tamamında)** | Hibrit RRF (FTS5 + ONNX) | Top-1: **%66,7** (20/30) · Top-5: **%80,0** (24/30) · 375 ms *(CPU sorgu embedding dahil)* |
| **300 Dosya İndeksleme** | ONNX kapalı / ONNX açık (CPU) | **4,07 sn** (~70 dosya/sn) · **193–195 sn** (~1,5 dosya/sn) |
| **Daemon Yük Testi (500 dosya/sn × 10 sn)** | ONNX kapalı (`-no-embed -no-ocr`) | 60,3 sn boşalma penceresinde **4.176 / 5.000** indekslendi · **91,7 MB** en yüksek RAM · **%4,0** ort. CPU · **0** çökme |
| **Bütünlük ve Güvenli Adlandırma Regresyonu** | Otomatik Kaos Testi | **0** izinsiz değişiklik · **0** kod klasörü adlandırması · süreç ortada `Kill` edilse bile **0** kayıp dosya |

---

## Tasarım Kararları (AIDB)

- **Hibrit Şema RAG (25 Tablo Eşiği):** Tüm DDL bilgisini doğrudan modele vermek küçük şemalarda çalışsa da kurumsal veritabanlarında bağlam sınırını aşar. AIDB, 25 tablonun altında tam DDL kullanır; 25 tablo üzerinde ChromaDB vektör araması ile 1-hop foreign-key graf genişletmesine geçerek JOIN ilişkilerini korur.
- **Kilitsiz DML Dry-Run ve Tek Tıkla Geri Alma:** Kullanıcı onayı beklerken açık veritabanı transaction'ı tutmak tablo kilitlenmelerine yol açar. AIDB, `INSERT`/`UPDATE`/`DELETE` komutlarını `JSqlParser` ile ayrıştırır, salt-okunur önizleme sorguları çalıştırır, onaylanan işlemi kısa bir `@Transactional` blokta uygular ve ters-FK sırasıyla geri alma için `dml_audit_logs` tablosuna anlık görüntü kaydeder.
- **Yalnızca Bulut Çıkışında Devreye Giren Bellek İçi PII Kalkanı:** Hassas veriler (TCKN, IBAN, telefon, e-posta) bulut LLM'lere (Gemini, OpenAI, Groq) gönderilmeden önce bellekte maskelenir ve yanıt döndüğünde geri açılır; yerel Ollama kullanımında otomatik devre dışı kalır. Eşleme tabloları diske veya loglara yazılmaz.

---

## Teknoloji Yığını

### Çekirdek Teknolojiler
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

**Diğer Kullandığım Teknolojiler:** SvelteKit, React, Tailwind CSS, Tauri v2, Rust, ONNX Runtime, SQLite (`FTS5` / `sqlite-vec`), AutoGen, Vanna, ChromaDB, Ollama, Google Gemini, OpenAI, Redis, SQLAlchemy, Microsoft SQL Server, MySQL, Oracle, Firebird, GitHub Actions, Maven.
