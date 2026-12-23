# 1. Before you paste

If your team shares `feature/dev`, move to your own branch first:

```
git switch -c feature/async-migration
```

# 2. Message for the agent

```
Phase 4 is approved. Go ahead with Phase 5 steps 5.1, 5.2, 5.3 and 5.5 only, as one commit. Don't do 5.4 (removing the sync code).
1. Check the in-flight limit before any DB or LLM work. Always free the place: on success, error, timeout, cancel and client disconnect. Test each one.
2. Turn off the library retries in the Dockerfile and Helm values. At startup, log a clear warning if either setting is missing, so local runs don't end up with double retries.
3. If the DB or cache load fails at startup, stop with a clear error. If only the first token fetch fails, log a warning and try again on the first request.
4. Health endpoints must still answer quickly when all in-flight places are taken. Add a test.
5. Test client disconnect against a real uvicorn server with our actual middleware, using fake LLM and DB. Middleware can hide disconnects from the handler.
6. On the same server, test 200, 200 with one failed pillar, 404, 502, 503 with Retry-After, and 504.
7. Confirm that reverting this one commit brings back the old behaviour.
Don't connect to the real database or LLM. Commit locally, don't push, then stop and show me the summary, the test results, the app.py and router diffs, and the full step 2.7 script.
```
