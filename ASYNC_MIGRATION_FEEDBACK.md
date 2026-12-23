```
Check whether the CPU runs have finished, then carry on:
1. Show /health times before and after the fix, for 188 and 2000 chunks at 400m and 1000m. Tell me what caused the freeze and whether the liveness probe would restart the pod.
2. Commit the fix locally.
3. Re-run the step 6.5 load test on the fixed code, with nothing else running: 8 clients, then 16 clients. Save results to a file as it goes, so an interruption doesn't lose them. Report requests per minute, p95 time, 503s and timeouts.
4. Then finish 7.1, 7.2 and 7.4, and write the 7.3 script without running it.
5. Give me the exact step 2.7 command and the ORDER BY findings.
Fakes only. Don't push.
```

While the load test runs, don't press Ctrl + C or close that terminal.
