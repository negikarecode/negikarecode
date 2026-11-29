Aryan Negi — Backend & Distributed Systems Engineer
===================================================

New Delhi, India | B.Sc. (Hons.) Computer Science, Sri Venkateswara College, Delhi University ('28)

**Links:** [Portfolio](https://negi-needs-a-job.vercel.app/) | [LinkedIn](https://www.linkedin.com/in/aryannegi29/) | [aryannegiofficial@gmail.com](mailto:aryannegiofficial@gmail.com)

Selected Systems & Architecture
-------------------------------

- **[FluxGuard](https://github.com/negikarecode/FluxGuard)** — Async Python 3.12 distributed API & LLM cost-control gateway. Implements atomic Redis Lua token-bucket rate limiting (RPM + `tiktoken` TPM with post-stream reconciliation), `pgvector` semantic caching (91.3% hit rate, 88.6% single-request latency cut in 300-request concurrency benchmarks), deterministic in-flight PII/secret scrubbing, half-open circuit breakers, and Prometheus metrics.
- **[LedgerFlow](https://github.com/negikarecode/LedgerFlow)** — Idempotent double-entry payment & webhook delivery engine in TypeScript, Node.js, PostgreSQL 16, Redis 7, and BullMQ. Enforces `BIGINT` paise accounting across 11 SQL migrations, deadlock-free `ORDER BY id FOR UPDATE` row locking, Redis compare-and-delete Lua idempotency locks, and a transactional outbox worker with HMAC signing, SSRF guards, and per-endpoint circuit breakers.
- **[CUET](https://github.com/negikarecode/CUET)** | [Live](https://cuetard.vercel.app) — Full-stack assessment & adaptive preparation platform built with Next.js 14 App Router, TypeScript, Python, and Supabase PostgreSQL.

Core Stack
----------

- **Languages & Runtimes:** Python 3.12, TypeScript, Node.js, SQL, C++, Bash
- **Frameworks:** FastAPI, Express, Next.js, React, Django
- **Data & Infrastructure:** PostgreSQL (`pgvector`), Redis (Lua scripting, BullMQ), Docker, Linux, Prometheus, Grafana
