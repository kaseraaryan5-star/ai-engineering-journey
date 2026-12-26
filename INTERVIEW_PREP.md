# AI Engineering & Backend Interview Walkthrough & System Design Cheatsheet (v3.0.0)

## 1. 60-Second Intro Pitch (Call Opening)
> "Hi, I'm Aryan Kasera—a self-taught AI Systems and Python Backend Engineer from India. Instead of stopping at Jupyter notebooks, I've built, containerized, and deployed three production-style AI backends (v3.0.0) using async FastAPI, Qdrant/pgvector, LangGraph, Upstash Redis, Docker Compose, and GitHub Actions CI. For example, in Ask the Repo, switching from naive fixed-size chunking to AST symbol parsing with deterministic citation-span verification lifted top-1 retrieval from 53% to 71% in directional evals, and I recently added a multi-repo cross-service AST graph and native MCP server. I'm available 6–8 hours a day async for a paid remote AI Engineering or Backend internship and would love to tackle a small trial task first."

---

## 2. Project-by-Project 90-Second Technical Walkthroughs

### A. Ask the Repo (v3.0.0) — AST Codebase RAG, Multi-Repo Graph & MCP Server
- **Problem:** Naive character chunking splits Python functions mid-body and causes LLMs to hallucinate `file:line` citations.
- **Architecture:**
  1. `ast.parse()` indexes intact functions, classes, and decorators with exact `start_line`–`end_line` spans.
  2. Hybrid retrieval (`Qdrant` dense embeddings + `PostgreSQL pgvector` HNSW + `tsvector` GIN Reciprocal Rank Fusion).
  3. Deterministic post-generation citation verifier (`citations.py`) checks every `[file:start-end]` claim against actual file line spans.
  4. **v3.0.0:** Cross-service AST dependency graph (`POST /v3/multi-repo/graph`) resolving HTTP route calls across microservices + JSON-RPC 2.0 MCP Server (`POST /mcp`) for Claude Code / Cursor.
- **Numbers to Quote:** **53% -> 71% top-1 retrieval**, **14 automated Pytest CI checks**, SHA-256 Upstash Redis caching, and per-IP sliding-window rate limiting (`429`).

### B. Signal Desk (v3.0.0) — Guarded Multi-Agent LangGraph & Quant Backtest API
- **Problem:** Financial LLM agents suffer from prompt-injection via scraped news, unverified quotes, and uncalibrated position sizing.
- **Architecture:**
  1. Multi-node LangGraph pipeline (Sanitizer -> Bull/Bear Debate -> Quote Verifier -> Risk Sizer).
  2. Deterministic substring quote verifier drops any claim not present verbatim in retrieved filings/news.
  3. Real-time SSE pipeline streaming (`text/event-stream`), Upstash Redis caching, and **v3.0.0** inverse-volatility multi-ticker screener (`POST /v3/screen`) + SMA crossover backtest engine (`POST /v3/backtest`) with Sharpe & max drawdown telemetry.
- **Numbers to Quote:** **28 automated Pytest CI checks**, zero unverified quotes in output, PromptWaves Hackathon credentialed.

### C. AI Content Extractor (v3.0.0) — Multilingual Video RAG & Cross-Source Synthesis
- **Architecture:** Non-blocking async FastAPI (`asyncio.to_thread`), Qdrant semantic search over timestamped Hindi/English transcripts, SSE token streaming with **TTFT (Time-To-First-Token)** metrics, Upstash Redis auto-invalidation on new ingestion, and **v3.0.0** cross-video consensus synthesis (`POST /v3/compare-videos`) + structured study-guide generator (`POST /v3/study-guide`).

---

## 3. Rapid-Fire System Design Trade-Offs (Likely Founder Questions)

| Question | Crisp Engineering Answer |
| :--- | :--- |
| **Why SSE instead of WebSockets?** | LLM generation is unidirectional (server -> client). SSE runs over standard HTTP/1.1 & HTTP/2, works natively with load balancers/proxies, auto-reconnects, and avoids stateful WebSocket connection overhead. |
| **How do you prevent stale Redis cache?** | Normalize `(query, k)` into a SHA-256 key with TTL; whenever a repo or video is re-indexed, trigger prefix/version invalidation so stale embeddings are never served. |
| **Why Hybrid Search (RRF) over pure vector?** | Pure dense embeddings miss exact symbol/function names (`_make_key`, `verify_citations`), while pure BM25/tsvector misses semantic intent. Reciprocal Rank Fusion (`1 / (60 + rank)`) combines both without fragile score normalization. |
| **Why multi-repo AST when agents have grep?** | Inside a single repo, frontier agents are RL-trained to rely on `grep`. Across microservice boundaries (`checkout-gateway` calling `billing-service/v1/invoices/charge`), single-repo grep loses the cross-service contract—AST route-to-caller graphs resolve it deterministically. |
| **How do you handle LLM hallucinations?** | Never trust raw LLM citations or quotes. Run deterministic post-processing verifiers (line-range bounds + exact substring matching) and return explicit `citation_precision` telemetry. |
