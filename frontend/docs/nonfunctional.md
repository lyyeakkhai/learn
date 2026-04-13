# Non-Functional Requirements (Production Checklist)

## Security
- **Authentication** required for all user data endpoints.
- Enforce **row-level ownership**: every query filtered by `owner_id`.
- Protect uploads with size limits, MIME validation, and safe parsing.
- Add rate limiting on AI endpoints (per user/IP).

## Privacy & Data Handling
- Avoid logging raw uploaded content by default.
- Store only what is needed for product features.
- Provide deletion flows (documents, sessions).
- Optional future: PII redaction for documents/JDs.

## Reliability (AI)
- Prefer **structured JSON** outputs for quiz/eval/feedback.
- Validate schema server-side; retry with “repair JSON” prompt on failure.
- Persist evaluation artifacts to reproduce/compare reports later.

## Performance
- Make document ingestion asynchronous (upload returns quickly; status polling).
- Stream assistant responses for chat responsiveness.
- Cache embeddings and retrieval results where possible.

## Cost Controls
- Rate limit and quota heavy endpoints (quiz generation, long interviews).
- Use smaller/cheaper models for evaluation when acceptable.
- Avoid re-embedding unchanged documents (hash-based).

## Observability
- Capture: request ids, latency, model used, token usage, failure rates.
- Track ingestion status per document.
- Track conversion metrics: upload→quiz→interview completion.

