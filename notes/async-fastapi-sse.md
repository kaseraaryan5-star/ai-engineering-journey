# Async FastAPI & SSE Streaming Architecture

- Offload blocking Qdrant/LLM calls with `asyncio.to_thread`.
- Stream incremental tokens via `StreamingResponse(..., media_type='text/event-stream')` with TTFT tracking.
