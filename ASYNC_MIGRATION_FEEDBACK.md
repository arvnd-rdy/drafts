# Message for the agent

```
Do not change the prompt yet. Using the last GAU eval run, report:
1. For every missed GAU: RC id, gau_bus_key, name, and whether it was in
   {candidates}. Give totals by category.
2. For every extra pick: RC id, name, verdict and rationale. Give totals
   by verdict (explicit / moderate / weak).
3. Correct vs extra picks by verdict.
4. Precision and recall per document and overall.
5. The 2 name mismatches: expected name vs predicted name.
6. Token count of all 272 GAUs (id, name, description), and of the longest
   eval document.
```
