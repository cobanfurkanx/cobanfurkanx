# Furkan Çoban

**Implementation & Integration Engineer** — APIs, Payment & Cloud SDKs, Python, TypeScript, and SQL.  
Final-year BSc Computer Engineering at Bülent Ecevit University (TR, June 2027) · Erasmus+ exchange at Hochschule Schmalkalden (DE, Oct 2025 – Mar 2026).

<p>
  <a href="https://cobanfurkanx.github.io"><img src="https://img.shields.io/badge/Portfolio-cobanfurkanx.github.io-111827?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cobanfurkanx.github.io/cv.html"><img src="https://img.shields.io/badge/CV-PDF_(EN/TR)-2563eb?style=for-the-badge" alt="CV PDF" /></a>
  <a href="https://shepardai.pro"><img src="https://img.shields.io/badge/Shepard_AI-live-06b6d4?style=for-the-badge" alt="Shepard AI" /></a>
  <a href="https://guruguard.shepardai.pro"><img src="https://img.shields.io/badge/GuruGuard-live-10b981?style=for-the-badge" alt="GuruGuard" /></a>
  <a href="https://github.com/cobanfurkanx/webhook-reliability-lab"><img src="https://img.shields.io/badge/Webhook_Lab-OSS-6366f1?style=for-the-badge" alt="Webhook Reliability Lab" /></a>
</p>

## API, SDK & Open Source Contributions

### Merged Upstream PRs (5)
- **[`Adyen/adyen-node-api-library#1796`](https://github.com/Adyen/adyen-node-api-library/pull/1796)** *(Merged)* — `TerminalCloudAPI` endpoint configuration validation and Node 18/20/22 unit tests.
- **[`apify/apify-client-python#1244`](https://github.com/apify/apify-client-python/pull/1244)** *(Merged)* — Opt-in exponential-backoff retries and rate-limit handling for unprocessed requests in `batch_add_requests` with sync/async unit tests.
- **[`apify/apify-client-python#1228`](https://github.com/apify/apify-client-python/pull/1228)** *(Merged)* — Exposed request statistics via `ApifyClient.stats` (`ClientStatistics`) across sync/async and custom HTTP clients.
- **[`ScaDS/KGpipe#23`](https://github.com/ScaDS/KGpipe/pull/23)** *(Merged)* — Lazy-loaded heavy ML/LLM dependencies (`torch`, `gliner`, `transformers`) in `kgpipe_llm` with AST import-isolation regression tests.
- **[`NandhaKishorM/laya#1440`](https://github.com/NandhaKishorM/laya/pull/1440)** *(Merged)* — Wide-integer (`> float64`) calibration `binning_map` validation across Python and .NET (`v0.4.21`).

### Active API & Platform PRs
[`mollie/mollie-api-python#399`](https://github.com/mollie/mollie-api-python/pull/399) · [`Giskard-AI/giskard-oss#2971`](https://github.com/Giskard-AI/giskard-oss/pull/2971) · [`langwatch/langwatch#9813`](https://github.com/langwatch/langwatch/pull/9813) · [`rossumai/deployment-manager#188`](https://github.com/rossumai/deployment-manager/pull/188) · [`e2b-dev/code-interpreter#368`](https://github.com/e2b-dev/code-interpreter/pull/368) · [`keboola/ai-kit#175`](https://github.com/keboola/ai-kit/pull/175) · [`Adyen/adyen-dotnet-api-library#1885`](https://github.com/Adyen/adyen-dotnet-api-library/pull/1885) · [`Adyen/adyen-node-api-library#1820`](https://github.com/Adyen/adyen-node-api-library/pull/1820) · [`Adyen/adyen-python-api-library#511`](https://github.com/Adyen/adyen-python-api-library/pull/511) · [`supabase/supabase-js#2797`](https://github.com/supabase/supabase-js/pull/2797) · [`dlt-hub/dlt#4618`](https://github.com/dlt-hub/dlt/pull/4618) · [`qdrant/qdrant-client#1655`](https://github.com/qdrant/qdrant-client/pull/1655) · [`crate/cratedb-toolkit#926`](https://github.com/crate/cratedb-toolkit/pull/926) · [`gooddata/gooddata-python-sdk#1865`](https://github.com/gooddata/gooddata-python-sdk/pull/1865) · [`iyzico/iyzipay-python#108`](https://github.com/iyzico/iyzipay-python/pull/108) · [`craftgate/craftgate-python-client#49`](https://github.com/craftgate/craftgate-python-client/pull/49)

## Integration & Production Projects

### [Webhook Reliability Lab](https://github.com/cobanfurkanx/webhook-reliability-lab) — Payment Webhook & API Integration Harness
Production reference harness demonstrating constant-time HMAC-SHA256 verification + replay protection, database idempotency, monotonic out-of-order state reconciliation, `Retry-After` exponential backoff, Dead-Letter Queue (DLQ) replay, interactive Chaos Console UI, Docker Compose (PostgreSQL 16 + FastAPI), and automated `ruff`/`mypy`/`pytest` CI.  
[Repo](https://github.com/cobanfurkanx/webhook-reliability-lab)

### [Shepard AI](https://shepardai.pro) — Multi-Source API Ingestion & LLM Failover Pipeline
15-minute Binance & SHA-256 deduplicated RSS ingestion, 4-provider LLM API router with `Retry-After` cooldown failover, and cache-first PostgreSQL + Supabase (PostgREST) reads.  
[Live App](https://shepardai.pro) · [Teardown](https://cobanfurkanx.github.io/shepard-case-study/) · [Repo](https://github.com/cobanfurkanx/shepard-engine)

### [GuruGuard](https://guruguard.shepardai.pro) — Edge REST API & Chrome MV3 Integration
Cloudflare Worker + D1 (SQLite) backend paired with an MIT-licensed Chrome MV3 extension, deterministic policy checks, atomic quota tracking, and **326 automated tests**.  
[Web Directory](https://guruguard.shepardai.pro) · [Teardown](https://cobanfurkanx.github.io/guruguard-case-study/) · [Repo (MIT)](https://github.com/cobanfurkanx/guruguard-extension)

### [TrendRadar](https://trendradar.shepardai.pro/) — Multi-Source Product Research Pipeline
Scheduled TypeScript collection pipeline aggregating Hacker News, GitHub, and TrustMRR signals into a static Next.js research desk with JSON import/export.  
[Product](https://trendradar.shepardai.pro/) · [Teardown](https://cobanfurkanx.github.io/trendradar-case-study/) · [Source](https://github.com/cobanfurkanx/trend-arbitrage-radar)

## Technical Focus

- **APIs & Integrations:** REST APIs, Webhooks (HMAC-SHA256, Idempotency, DLQ), Payment & Cloud SDKs (Adyen, Mollie, Apify), HTTP Clients, Rate-Limit & Retry Design, SSO/SCIM Auth Flows
- **Languages & Data:** Python, TypeScript, JavaScript, SQL (PostgreSQL / SQLite D1 / Supabase), C#, Java
- **Backend, Cloud & Testing:** Node.js, FastAPI, Celery, Cloudflare Workers, Docker, pytest, Vitest, GitHub Actions CI

## Contact

[cobanfurkanx.github.io](https://cobanfurkanx.github.io/) · [linkedin.com/in/furkancoban1337](https://linkedin.com/in/furkancoban1337) · [furkancobanbusiness@gmail.com](mailto:furkancobanbusiness@gmail.com)
