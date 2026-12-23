# Async migration plan: feedback

Plan looks good. Update it with these changes before coding:

1. Add a per-pillar timeout shorter than `request_timeout_s`. A timed-out pillar is marked failed and the others are still returned.
2. Add a configurable limit on in-flight requests per process. Return 503 with `Retry-After` when full.
3. Retry 429s and transient LLM errors 2-3 times with exponential backoff and jitter, within the pillar timeout. Release the semaphore while waiting.
4. Keep the sync versions until Phase 5 so the app and tests work after every phase, then remove them.
5. Step 4.5: if all requested pillars fail, return 502.
6. DB: add query, connect and pool timeouts. Check for PgBouncer. Document total connections = pool x workers x pods.
7. Run the sync Google token refresh in a thread with a timeout.
8. Return generic pillar error messages to clients; log the details.
9. Step 7.3: compare old and new results on 20-30 documents.
10. Explain the known Windows test failure.

Show me the updated plan, then start Phase 0 only.
