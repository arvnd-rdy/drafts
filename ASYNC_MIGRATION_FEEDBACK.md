```
Let the CPU runs finish in the background. Meanwhile, give me:
1. The exact command to run the step 2.7 script on dev, and what a good result looks like.
2. The ORDER BY findings.
Don't run the script yourself.

When the CPU runs finish:
3. Tell me what caused the 23.8 s /health freeze. If chunk parsing is blocking the event loop, move it to the CPU pool, add a test, and re-run only 188 and 2000 chunks at 400m and 1000m.
4. Tell me if our liveness probe would restart the pod, and recommend a CPU limit.
Commit locally and don't push. Then do Phase 7 steps 7.1, 7.2 and 7.4, and write the 7.3 comparison script without running it.
```
