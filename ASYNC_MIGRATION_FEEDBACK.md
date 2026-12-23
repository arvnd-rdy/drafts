# 1. Before you paste

- If your team shares `feature/dev`, move the work to its own branch and don't push your local `feature/dev`:

```
git switch -c feature/async-migration
```

- Start the app and classify one document to make sure it still works.

# 2. Message for the agent

```
Phase 2 looks good. Make these two fixes in a separate commit:
1. When the pgbouncer flag is on, also set prepared_statement_name_func to generate unique names, as the SQLAlchemy asyncpg docs recommend. Check their pooling advice too, and tell me what you chose. Add a test.
2. Retry a read query once if the connection drops mid-query, within the request deadline. Never retry a timeout. Add tests for both.
Also show me the asyncpg type differences table and the full step 2.7 script. Don't run the script.

Then do Phase 3 only:
3. Copy contextvars into the CPU pool threads, so request and document ids still appear in their logs.
4. Confirm the shared caches and BM25 index are never modified after startup, since several threads will read them at once.
5. A timed-out pillar can't stop a thread that's already running. Measure how long retrieval takes on our largest document, and tell me if that could block the pool.
6. Test that sync and async give identical results for all three pillars.
Commit Phase 3 locally as its own commit, don't push, then stop and show me the summary and test results.
```
