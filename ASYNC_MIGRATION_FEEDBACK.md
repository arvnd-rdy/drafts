Phase 0 looks good. Before Phase 1, make these changes and log them as Plan v3:

1. Set call_timeout_s to 60 and max_inflight_requests to 8, in common-config.json, the model defaults and the tests. First check our logs for typical and p95 LLM call times, and tell me if 60 is too low.
2. Pillar deadline = min(pillar_timeout_s, time left in the request - 10s). Add this to Phase 4, with a test: a slow DB fetch plus one slow pillar still returns the finished pillars.
3. Step 2.2: also check whether PgBouncer accepts search_path and statement_timeout as startup settings.
4. Phase 5: switch over in one commit. Remove the sync code in a separate commit, only after the 7.3 comparison passes.
5. Tell me why the 15 cyberark/vault_secrets tests are deselected, and whether they run in CI.

Re-run the tests and show me the diff. I'll commit Phase 0, then you start Phase 1 only.
