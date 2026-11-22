# VAKANÜVİS — Digital History Museum & Civilizations Collection

[![Status](https://img.shields.io/badge/Status-Closed--Source%20Showcase-d4af37?style=flat-square)](#closed-source-notice)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-13--Table%20Relational-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet.js-GeoJSON%20Atlas-199900?style=flat-square&logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-Responsive%20UI-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Edge-TTS](https://img.shields.io/badge/Audio-Edge--TTS%20Museum%20Guide-5E5E5E?style=flat-square)](#core-features)
[![Docker](https://img.shields.io/badge/Docker-Gunicorn-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://railway.app/)

[🇬🇧 English](README.md) · [🇹🇷 Türkçe](README.tr.md)

> **🇹🇷 Türkçe Özet:** **VAKANÜVİS**, 230 tarihî devlet ve imparatorluğu, 15.500+ şahsiyeti, 6.390+ muharebeyi ve 3.010+ mimari başyapıtı 13 tablolu ilişkisel SQLite veritabanı üzerinde sunan Türkçe bir dijital tarih müzesi ve medeniyetler ansiklopedisidir. Etkileşimli GeoJSON harita atlası, derin şahsiyet/devlet dosyaları, karşılaştırma modülü ve Edge-TTS tabanlı sesli rehber sunar. Tüm Türkçe dokümantasyon için [README.tr.md](README.tr.md) dosyasını inceleyebilirsiniz.

---

## Overview

**VAKANÜVİS** is a full-stack Turkish-language digital history museum and interactive encyclopedia built to present world civilizations with archival depth and a refined museum-grade reading experience. Instead of shallow wiki summaries, every civilization, ruler, battle, treaty, and architectural monument is structured into a relational knowledge graph with academic citations, historical maps, and on-demand audio narration.

> This repository is a **public architecture & product showcase**. Source code, datasets, and curation scripts are kept in a private repository.

---

## Scale at a Glance

| Domain | Curated Coverage |
|---|---|
| Historical States & Empires | **230** civilizations |
| Historical Figures & Rulers | **15,500+** biographies & dossiers |
| Battles & Military Campaigns | **6,390+** documented engagements |
| Architectural Masterpieces | **3,010+** monuments & works |
| Database Schema | **13** normalized relational SQLite tables |

---

## Core Features

- **Interactive GeoJSON World Map & Civilization Atlas:** Powered by Leaflet.js with custom historical boundary overlays, era navigation trees, and responsive exhibition drawers.
- **Deep Entity Dossiers:** Multi-tab historical profiles covering concise summaries, long-form monographs (5,000+ characters), dynastic reigns, notable statesmen/scholars/architects, military organization, government hierarchy, palace & court life, economy & society, treaties, rebellions, primary documents, and academic bibliographies.
- **Civilization Comparison & Contemporaries Explorer:** Side-by-side comparison workspace (`/karsilastir`) and chronological contemporaries lookup to trace overlapping empires and eras.
- **Historical Lexicon, Articles & Trivia:** Dedicated terminology lexicon, curated historical essays with structured citations, and interactive discovery trivia.
- **On-Demand Audio Museum Guide:** Integrated neural narration via **Edge-TTS** (`POST /api/tts`) with local disk caching (`.tts_cache`) to avoid redundant synthesis requests.
- **Museum Typography & Reading Controls:** Custom dark editorial theme with configurable serif/book reading fonts and typography sizing persisted on the client.

---

## Offline AI & Media Curation Pipeline

To populate and maintain a multi-thousand-entity historical archive consistently without runtime AI latency:

- **AI Monograph & Curation Factory:** Offline Python pipeline leveraging **OpenAI `gpt-4o-mini`** to synthesize structured monographs, dossiers, and multilingual-clean Turkish historical entries across all 13 relational tables.
- **Automated Wikimedia & Wikidata Ingestion:** Fetches architectural imagery and historical portraits from Wikimedia Commons and Wikidata while automatically filtering out flags, maps, and SVG placeholders so exhibition cards feature genuine photography and artwork.

---

## Engineering & Performance Highlights

- **Server-Side Dynamic SEO for SPA Routes:** Serves route-aware `<title>`, meta descriptions, canonical URLs, Open Graph, Twitter Cards, `robots.txt`, and dynamic `sitemap.xml` directly from Flask for deep routes (`/devlet/<id>`, `/sahsiyet/<id>`, `/eser/<id>`, `/muharebe/<id>`, `/mimari`, `/karsilastir`).
- **In-Memory LRU Gzip + ETag API Cache:** High-traffic read endpoints are served pre-compressed (`gzip`) with strong ETag validation straight from memory, minimizing repeated SQLite queries and bandwidth.
- **Low-Memory Container Tuning:** Implements idle SQLite connection/heap eviction and `MALLOC_ARENA_MAX=2` tuning to keep memory footprint lean inside containerized deployments.
- **Security Hardening:** Strict Content Security Policy (CSP) headers, `no-referrer` metadata, canonical host redirection, and non-root container execution (`appuser`).
- **Production Deployment:** Dockerized multi-threaded Gunicorn runtime on **Railway** backed by automated `/health` readiness checks.

---

## System Architecture

```mermaid
flowchart LR
    Client["User Browser (SPA, Leaflet.js GeoJSON Map, Audio Player)"]
    Server["Flask and Gunicorn Server (Dynamic SEO, LRU Gzip + ETag Cache, Edge-TTS + Disk Cache)"]
    Database["Relational SQLite Archive (13 Tables: States, Figures, Battles, Works, Sources)"]
    Factory["Offline AI and Media Curation Factory (gpt-4o-mini, Wikidata, Wikimedia Commons)"]

    Client -->|"HTTPS Requests and Deep Links"| Server
    Server -->|"Cached JSON, SSR Meta, MP3 Audio"| Client
    Server -->|"Read-Optimized Queries and Heap Eviction"| Database
    Factory -->|"Structured Monographs and Filtered Media"| Database
```

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11, Flask 3, Werkzeug, Gunicorn (threaded WSGI) |
| **Database** | SQLite (13-table relational schema) |
| **Frontend** | Vanilla JavaScript, Tailwind CSS, Leaflet.js (GeoJSON), Lucide Icons |
| **Audio & AI Curation** | Edge-TTS (on-demand narration + disk cache), OpenAI `gpt-4o-mini` (offline factory), Wikimedia Commons & Wikidata APIs |
| **Infrastructure** | Docker (`python:3.11-slim`, non-root user), Railway (health-checked container deployment) |

---

## Screenshots & Demo Preview

Visual walkthroughs, interactive atlas previews, and dossier screenshots can be presented live during technical interviews. *(Project screenshot assets can be placed in `assets/` when prepared for public display.)*

---

## Closed-Source Notice

> **Note:** This project is closed-source due to proprietary content curation pipelines and archive assets. A **live demonstration and full code walkthrough** are available upon request during technical interviews.
