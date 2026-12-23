# 1. Back up the commits

First check that pushing a feature branch doesn't trigger a deployment.

```
git switch -c feature/async-migration
git push -u origin feature/async-migration
```

# 2. Message for the agent

```
Good work. Before we merge:
1. Show me the 7.3 results: number of documents, old-vs-old and old-vs-new overlap per pillar, whether retrieval candidates matched exactly, any failures, and time per document old vs new.
2. The sync DB code is gone, so give me the exact steps to run the 2.7 script from the commit before 848ee06, in a separate worktree. Don't run it.
3. Give me the exact 6.5 load test commands for 8 and 16 clients.
4. For doc md-61d8, show that the old version also returns no product picks. If it doesn't, treat it as a migration bug.
5. Show /health times before and after the freeze fix, at 400m and 1000m.
6. Set the Helm CPU limit to 1000m and request to 250m, in a separate commit.
7. Draft the pull request description: what changed, new status codes, new settings, how to roll back, and open items.
Don't push.
```
