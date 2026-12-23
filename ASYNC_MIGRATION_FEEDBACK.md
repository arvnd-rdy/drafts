# Message for the agent

```
Phase 3 looks good. Go ahead with Phase 4 only. Don't connect it to the router yet, that's Phase 5.
1. Work out the pillar deadline after the DB fetch: min(pillar_timeout_s, time left in the request - 10s). Pass the same deadline to the LLM calls.
2. If the DB fetch itself fails, keep today's error response. Don't report it as failed pillars or as the all-pillars 502.
3. Return 502 only when every requested pillar that has a runner failed or timed out. not_implemented pillars don't count.
4. Set the request id and document id for logging in classify_async. If the request id comes from a header, limit its length and allowed characters. Check that ids don't leak between concurrent requests.
5. If the client disconnects, cancel all pillars and free their LLM slots. Add a test.
6. Also test: a slow DB fetch plus one slow pillar still returns the finished pillars, one pillar failing, all failing, and a mix of failed and not_implemented.
7. Check that error responses contain no exception text.
Also list every change so far that affects the current sync app (log format, timestamps, error messages), so I can check each one.
Commit Phase 4 locally as its own commit, don't push, then stop and show me the summary and test results.
```
