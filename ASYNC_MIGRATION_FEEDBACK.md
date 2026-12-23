# 1. Check the branch first

Run `git branch --show-current`. If it says `feature/dev` and other people use that branch, move the work to its own branch:

```
git switch -c feature/async-migration
```

# 2. Message for the agent

```
Phase 0 and 1 commits look good. Go ahead with Phase 2 only, using fake executors.
1. Share the SQL and row mapping between the sync and async versions. Don't copy them.
2. asyncpg handles types differently from the sync driver. List every query parameter and returned column that could behave differently (dates, UUID, JSON, arrays, vectors, NULLs) and how you handle each one.
3. Make sure database errors and logs never include the connection URL, password or query parameter values.
4. Add tests: pool timeout and query timeout both become DatabaseError, and the engine is disposed on shutdown.
5. Write a small read-only script for step 2.7 that runs each query through both the sync and async paths on the dev database and compares the rows. Don't run it. Show it to me first.
Commit Phase 2 locally as its own commit, don't push, then stop and show me the summary and test results.
```
