---
layout: archive
title: "Linxing Huang"
permalink: /
author_profile: true
redirect_from:
  - /resume
  - /cv
---

{% include base_path %}

About
======
Software Engineering MSc student at the **University of Tartu**, backend engineer, and 0-to-1 product builder.

I enjoy owning products end to end — from low-latency Go and PostgreSQL architectures to shipping cross-platform tools real users actually rely on. Having interned on backend and on-chain risk analytics systems in the Web3 industry, I'm actively expanding deeper into Web3 engineering while building toward launching my own business in software and Web3.

Currently open to high-ownership backend, software engineering, and Web3-adjacent internships or part-time roles in Estonia or remote — and always glad to connect with founders and builders.

Experience
======

**Software Engineer Intern**  
Xiamen Xunlian Information Technology Co., Ltd. (Bitdinosaur Technology Co., Ltd.) · Xiamen, China  
September 2025 – March 2026

- Refactored user data-access layers in Go and PostgreSQL, cutting API response latency from ~1,700 ms to under 180 ms (~90% reduction / ~10x faster).
- Designed and built a real-time backend analytics dashboard API supporting internal operations and **on-chain address risk assessment**.
- Engineered a proactive risk-monitoring module using Go and PostgreSQL views to automatically detect and flag anomalous account and IP activity.
- Re-architected notification push, IAM, and subscription services into a microservices architecture to improve scalability and maintainability.

Selected Projects
======

**[DecMa](https://github.com/LanceHuang245/DecMa)** *(May 2026 – Present)*  
*Independent Builder · Crypto Market Analysis Platform (Flutter · Dart · Genkit · MCP)*

A cross-platform cryptocurrency derivatives analysis platform combining real-time market streams, quantitative indicators, financial news aggregation, and AI-assisted trade decision support.

- Engineered a Bybit Linear market-data pipeline with 1-second candlestick updates, paginated historical retrieval, and multi-timeframe technical indicators (EMA, MACD, RSI, ATR, VWAP, volatility).
- Built a deterministic trade-plan validation and risk engine to verify entry zones, stop-loss/take-profit levels, and reward-to-risk ratios before surfacing AI-generated trade plans.
- Integrated multi-provider LLM agents (Anthropic, OpenAI, Codex via Genkit) with streaming tool calling and dynamic MCP integrations for market, on-chain, and web data.
- Aggregated macroeconomic and market feeds (Federal Reserve, BLS, BEA, Finnhub, Marketaux) with source-specific caching and fault isolation, plus OAuth 2.0 PKCE, encrypted local credential storage, and automated cross-platform CI/CD releases.

**[Calliope](https://github.com/LanceHuang245/Calliope)** *(2026 – Present)*  
*Independent Builder · Local-First Knowledge Base (Rust · Native UI)*

A local-first, cross-platform Markdown knowledge base written in Rust, designed around user-owned plain files and zero intermediary servers.

- Architected a modular Rust workspace (`calliope-core`, `calliope-sync`, native `app` layer) rendering native UI across Windows, macOS, Linux, Android, and iOS via Native Shell (`nsh`).
- Implemented vault-wide wiki links, backlinks, an interactive graph view, and native Rust Mermaid diagram rendering without a WebView.
- Built direct three-way sync over WebDAV and S3 with conflict-safe copies, atomic writes, and OS keyring credential storage.

**[Feas Online Judge](https://github.com/LanceHuang245/FeasOJ)** *(May 2024 – Present)*  
*Independent Builder · High-Concurrency Online Judge (Go · Docker · RabbitMQ · Vue.js)*

A production-grade microservices online judge for competitive programming focused on sandboxed execution performance and throughput.

- Designed a Docker container pooling strategy that increased concurrent code evaluation capacity by **500%**, supporting sandboxed execution across Java, C++, Python, Pascal, Rust, and PHP.
- Engineered an asynchronous judging pipeline with RabbitMQ, achieving a **4x throughput improvement** and significantly lower queue latency.
- Built a real-time Vue.js frontend with Server-Sent Events (SSE) live submission tracking, community forums, and automated content moderation (reducing policy violations by ~85%).
- Published a 2025 journal paper documenting the Go + Docker container-pool performance optimization.

<p style="text-align: center;">
  <a href="https://github.com/LanceHuang245" target="_blank" rel="noopener noreferrer" class="btn">View More Projects on GitHub</a>
</p>

Education
======
**MSc in Software Engineering**  
University of Tartu, Tartu, Estonia · *September 2026 – Present*

**BEng in Computer Application Engineering**  
Quanzhou Vocational and Technical University, Quanzhou, China · *September 2022 – June 2026*

Publications
======
<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

Technical Skills
======
- **Languages:** Go, Dart, Rust, Python, JavaScript, C++
- **Backend & Data:** PostgreSQL, Redis, MySQL, RabbitMQ, NATS, Consul, Gin, Flask, Microservices
- **Systems & Infrastructure:** Docker, Linux, Nginx, GitHub Actions / CI/CD
- **Apps & Web:** Flutter, Vue.js, React
- **Applied AI Tooling:** Tool Calling, Model Context Protocol (MCP), Genkit

Honors & Awards
======
- Third Prize, Huawei ICT Competition (Programming Track, Fujian Province), 2025
- Third Prize, Huawei ICT Competition (Linux Track, Fujian Province), 2023
- Second Prize, Program Algorithm Design Competition, Quanzhou Vocational and Technical University, 2022