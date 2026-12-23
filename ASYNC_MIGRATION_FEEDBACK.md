```
Phase 1 looks good. Before I commit, fix or confirm these:
1. The library's own 429 retry must stay on for the current sync path. Turn it off only at the Phase 5 switch-over, including in the Helm values. Confirm it hasn't changed for the running app, and add this to step 5.1.
2. Refresh the token before taking an LLM slot, so a slow refresh doesn't block all 8. Add a test.
3. Confirm the attempt timeout is min(call_timeout_s, time left until the deadline), and that waiting for a slot also stops at the deadline. Add a test for both.
Re-run the tests and show me the diff for these changes. Once I've committed, start Phase 2 only. Don't connect to the real database without asking me.
```

After it finishes:

1. Click Keep in Copilot.
2. Run `git status` and check that no secrets or `.env` files are listed.
3. Commit it as its own Phase 1 commit. If Phase 0 isn't committed yet, do that first.
