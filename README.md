### Aryan Negi — Backend & Distributed Systems Engineer

New Delhi, India | B.Sc. (Hons.) Computer Science, Delhi University ('28)
[Portfolio](https://negi-needs-a-job.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/aryannegi29/) · [aryannegiofficial@gmail.com](mailto:aryannegiofficial@gmail.com)

#### Selected Systems & Architecture

* **[JudgeBox](https://github.com/negikarecode/Judgebox)** — Distributed multi-language code execution and sandboxed container worker engine in Python 3.12 & FastAPI with allowlist `seccomp` and cgroup/rlimit isolation, Redis Streams (`XREADGROUP` + `XAUTOCLAIM` dead-worker recovery), and lossless WebSocket `stdout`/`stderr` streaming (`XRANGE` cursor replay + Redis Pub/Sub fan-out, 19.57 submissions/sec across 200 concurrent hostile workloads with 0 leaked processes).
* **[SeatLock](https://github.com/negikarecode/SeatLock)** — High-concurrency event ticketing and flash-sale seat-reservation backend in Python 3.12, FastAPI, PostgreSQL 16, Redis 7, and Nginx (`least_conn` across multi-replica workers) enforcing zero oversells via ascending `SELECT ... FOR UPDATE SKIP LOCKED`, partial unique indexes, a Redis `ZSET` waiting room with signed JWT admission tokens, and a Lua-locked background hold reaper (162.4 RPS seat-map reads, 0.267 ms index scans).
* **[FluxGuard](https://github.com/negikarecode/FluxGuard)** — Async Python 3.12 distributed API & LLM cost-control gateway with atomic Redis Lua token-bucket rate limiting (RPM + `tiktoken` TPM with post-stream reconciliation), `pgvector` semantic caching (91.3% hit rate, 88.6% single-request latency cut in 300-request concurrency benchmarks), deterministic in-flight PII/secret scrubbing, half-open circuit breakers, and Prometheus metrics.
* **[LedgerFlow](https://github.com/negikarecode/LedgerFLow)** — Idempotent double-entry payment & webhook delivery engine in TypeScript, Node.js, PostgreSQL 16, Redis 7, and BullMQ, with `BIGINT` paise accounting across 11 SQL migrations, deadlock-free `ORDER BY id FOR UPDATE` row locking, Redis compare-and-delete Lua idempotency locks, and a transactional outbox worker with HMAC signing, SSRF guards, and per-endpoint circuit breakers.

#### Core Stack

* **Languages & Runtimes:** Python 3.12, TypeScript, Node.js, C++, SQL, Bash
* **Frameworks & Protocols:** FastAPI, Express, WebSockets, REST, Next.js, React, Django
* **Data & Infrastructure:** PostgreSQL 16 (`pgvector`, row-level locking), Redis 7 (Streams, Pub/Sub, Lua scripting, BullMQ), Docker (Seccomp, Cgroups, Compose), Nginx, Linux
