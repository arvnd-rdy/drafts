Send this after the agent finishes and commits Phase 6:

```
Phase 6 notes look good. One more commit, for Helm settings and tests only:
1. Add a preStop sleep of 10 s. Keep terminationGracePeriodSeconds at least preStop + 270 + 15, and add that to the settings test.
2. Raise the memory request to 320Mi and keep the limit at 500Mi.
3. Make the replica count a clear setting in values.yaml, and note that CPU-based scaling won't react to LLM load. Tell me the current min and max replicas. Don't change them yet.
4. Simulate the 400m CPU limit: send 8 requests at once with 188 chunks, then with 2000 chunks. Report how slow the health endpoint gets, compare it with the probe timeouts in Helm, and recommend a CPU limit.
Fakes only. Commit locally, don't push, then stop and show me the results.
```
