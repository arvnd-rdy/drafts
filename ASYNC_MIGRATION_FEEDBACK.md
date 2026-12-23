# 1. Before you paste

Start a new chat with the agent, and send this first:

```
Read local_planning/async_migration_plan.md, including the progress log, and the last 7 commits. Phases 0 to 5 are done, except 5.4. Don't change anything yet.
```

# 2. Message for the agent

```
Phase 5 is approved. Next:
A. Fix the step 2.7 script, but don't run it:
1. Compare row order too, wherever the SQL has ORDER BY. Tell me about any query where order matters but has no ORDER BY, especially document chunks.
2. Refuse to run unless the environment is dev.
3. Give me the exact command to run it myself.

B. Then do Phase 6, as its own commit:
4. On shutdown, stop taking new requests and let running ones finish, up to request_timeout_s. Set the uvicorn graceful timeout and the Helm terminationGracePeriodSeconds to match, and test it.
5. Measure memory per process with the caches loaded. Recommend 1 worker per pod with more pods, or several workers per pod, and explain why.
6. Log time per pillar, time waiting for an LLM slot, retries, and the number of 503s.
7. Write the load test with a fake LLM that takes 12-35 s per call. Run it locally with fakes only. Report requests per minute, p95 time, 503s and timeouts.
Don't connect to the real database or LLM. Commit locally, don't push, then stop and show me the results.
```
