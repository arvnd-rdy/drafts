```
Don't push yet. feature/dev is my own branch. Once the checks pass, we'll push it and raise a PR into feature/baseline.
1. Recalculate the 7.3 overlaps without md-7888 and md-4da3, and show the product numbers per document.
2. Confirm the old and new LLM calls use identical settings: model, temperature, top_p, seed, thinking budget, max tokens and response schema.
3. Give me the command to compare 10-20 more documents, running the new build twice as well, and comparing candidate IDs, not just counts.
4. A wrong embedding size is permanent, but 502 tells callers to retry. Recommend a better status code. Don't change it yet.
5. What exactly does the rate-limit header's 100 mean: requests or tokens, and per second, minute or day? Quote the header names and values, without any tokens.
6. Check whether feature/baseline has new commits that aren't in feature/dev, and whether they would conflict. Don't merge anything yet.
```
