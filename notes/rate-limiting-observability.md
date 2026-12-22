# Sliding-Window Rate Limiting & Structured JSON Logs

- Per-IP sliding-window throttling returning HTTP 429 with `Retry-After`.
- Emit structured JSON logs with `X-Request-ID` and `latency_ms`.
