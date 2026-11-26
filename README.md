# VAKANÜVİS — Digital History Museum & Civilizations Collection

[![Live Site](https://img.shields.io/badge/Live%20Site-vakanuvis.tr-d4af37?style=flat-square&logo=googlechrome&logoColor=white)](https://vakanuvis.tr)
[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-334155?style=flat-square)](#closed-source-notice)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **VAKANÜVİS** ([vakanuvis.tr](https://vakanuvis.tr)), **1.100** tarihî devlet ve imparatorluğu, **28.637** şahsiyeti, **11.472** muharebeyi, **9.096** mimari başyapıtı ve **6.494** küratöryel yayını 33 tablolu ilişkisel SQLite + FTS5 tam metin arama arşivi üzerinde sunan Türkçe bir dijital tarih müzesi ve medeniyetler külliyatıdır. 6.500 yıllık etkileşimli tarihî sınırlar haritası, derin şahsiyet/devlet dosyaları, kitap okuma modu + sessiz okuma rehberi ve karşılaştırma stüdyosu içerir. Tüm Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasını inceleyebilirsiniz.

---

## Overview

**VAKANÜVİS** is a full-stack Turkish-language digital history museum and interactive encyclopedia live at **[vakanuvis.tr](https://vakanuvis.tr)**, built to present world civilizations with archival depth and a refined museum-grade reading experience. Instead of shallow wiki summaries, every civilization, ruler, battle, treaty, and architectural monument is structured into a normalized relational knowledge graph with academic citations, historical border maps, and an interactive editorial book reader.

> This repository is a **public architecture & product showcase**. Source code, datasets, and curation scripts are kept in a private repository.

---

## Scale at a Glance

| Domain | Curated Coverage |
|---|---|
| Historical States & Empires | **1,100** civilizations & dynasties |
| Historical Figures & Rulers | **28,637** biographies & dossiers |
| Battles & Military Campaigns | **11,472** documented engagements |
| Architectural Masterpieces | **9,096** monuments & works |
| Curated Articles & Monographs | **6,494** structured publications |
| Treaties, Rebellions & Primary Docs | **5,242** treaties · **4,303** rebellions · **4,051** primary documents |
| Universal FTS5 Search Index | **56,799** indexed entities across **33** relational SQLite tables |

---

## Core Features

- **6,500-Year Cartographic Time Machine & Historical Borders Map:** Powered by Leaflet.js with era-based GeoJSON historical border overlays, civilization basin filters, animated timeline scrubber, and curated thematic exhibitions.
- **Deep Entity Dossiers & Structured Military Records:** Multi-tab historical profiles covering long-form monographs, dynastic reigns, notable statesmen/scholars/architects, military organization, palace & court life, economy & society, treaties, rebellions, primary documents, and academic bibliographies. Figure dossiers explicitly separate **direct-command battles** from **reign-era subordinate engagements**, distinguish victory / defeat / inconclusive / draw outcomes accurately, and filter lifespan anachronisms.
- **Interactive Editorial Book Reader & Silent Reading Pacer:** Responsive two-page desktop spread and swipeable mobile single-page book reader with adjustable serif typography, light/sepia/dark museum themes, and a distraction-free silent yellow reading pacer (configurable WPM).
- **Zero-RAM Universal FTS5 Search:** Instant full-text search across 56,799 states, figures, battles, monuments, and articles via SQLite FTS5 without loading the corpus into application memory.
- **Civilization Comparison & Contemporaries Explorer:** Side-by-side comparison workspace (`/karsilastir`) and chronological contemporaries lookup to trace overlapping empires and leaders.
- **Contextual Historical Lexicon & Trivia:** 436-term historical lexicon with strict boundary/stem matching to annotate genuine historical terms inline without false triggers on everyday vocabulary, plus 303 interactive trivia items.

---

## Offline AI & Media Curation Pipeline

To populate and maintain a multi-thousand-entity historical archive consistently without runtime AI latency or third-party runtime costs:

- **Multi-Stage Relational Curation Pipeline:** Offline Python stages combining **OpenAI `gpt-4o-mini`** monograph generation with deterministic relational repair, ruler/commander disambiguation, and lifespan/anachronism validation across all 33 relational tables.
- **Automated Wikimedia & Wikidata Ingestion:** Fetches architectural photography and curated ruler portraits from Wikimedia Commons and Wikidata while automatically filtering out flags, maps, and SVG placeholders, paired with per-portrait focal framing calibration.

---

## Engineering & Performance Highlights

- **Ultra-Lean Runtime (~50 MB Live RAM):** Zero heavy runtime dependencies (`Flask`, `Werkzeug`, `Gunicorn` only). Production containers bootstrap the read-only SQLite database from a private S3-compatible bucket onto a persistent volume (`start.py`), generate pre-gzipped static boot API snapshots on disk, evict OS page cache via `posix_fadvise`, and run with `MALLOC_ARENA_MAX=2`.
- **Server-Side Dynamic SEO for SPA Routes:** Serves route-aware `<title>`, meta descriptions, canonical URLs, JSON-LD structured data, Open Graph, Twitter Cards, `robots.txt`, and dynamic `sitemap.xml` directly from Flask for deep routes (`/devlet/<id>`, `/sahsiyet/<id>`, `/eser/<id>`, `/muharebe/<id>`, `/mimari`, `/karsilastir`).
- **Self-Hosted Assets & GPU-Composited UI Polish:** All fonts, icons, and Tailwind builds are self-hosted; card hover-zoom animations use `overflow: clip`, `contain: paint`, and `will-change: transform` to eliminate Chromium nested-layer flicker.
- **Security Hardening & Cloudflare Edge Caching:** Strict Content Security Policy (CSP) headers, `no-referrer` metadata, canonical host redirection, non-root container execution (`appuser`), and ETag / `s-maxage` edge caching on Cloudflare.
- **Production Deployment:** Dockerized multi-threaded Gunicorn runtime on **Railway** backed by persistent volume storage and automated `/health` readiness probes.

---

## System Architecture

```mermaid
flowchart LR
    Client["User Browser (SPA, Leaflet.js Historical Borders Map, Book Reader & Silent Pacer)"]
    Edge["Cloudflare Edge (TLS, CDN & API Edge Cache)"]
    Server["Flask and Gunicorn Server (Dynamic SSR SEO, FTS5 Search, Pre-Gzipped Boot Snapshots)"]
    Database["Read-Only SQLite + FTS5 Archive (33 Tables · 56,799 Indexed Entities on /data Volume)"]
    Factory["Offline Curation & Relational Repair Pipeline (gpt-4o-mini, Wikidata, Wikimedia -> S3 Bucket)"]

    Client -->|"HTTPS Requests and Deep Links"| Edge
    Edge -->|"Cached / Origin Requests"| Server
    Server -->|"Zero-RAM FTS5 & Indexed Queries"| Database
    Factory -->|"Compressed DB Snapshots (.db.gz)"| Database
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11, Flask 3, Werkzeug, Gunicorn (threaded WSGI) |
| **Database & Search** | SQLite (33-table relational schema + FTS5 full-text search index) |
| **Frontend** | Vanilla JavaScript, Self-Hosted Tailwind CSS, Leaflet.js (Historical GeoJSON), Self-Hosted SVG Icons & Fonts |
| **Offline Curation** | OpenAI `gpt-4o-mini`, Wikimedia Commons & Wikidata APIs, Python relational audit scripts |
| **Infrastructure** | Docker (`python:3.11-slim`, non-root), Railway (persistent volume + S3 bucket bootstrap), Cloudflare |

---

## Screenshots & Demo Preview

- **Live Platform:** [https://vakanuvis.tr](https://vakanuvis.tr)
- **Technical Walkthrough:** Visual walkthroughs, interactive historical border maps, book reader flows, and dossier architecture can be presented live during technical interviews.

---

## Closed-Source Notice

> **Note:** This project is closed-source due to proprietary content curation pipelines and archive assets. A **live demonstration and full code walkthrough** are available upon request during technical interviews.
