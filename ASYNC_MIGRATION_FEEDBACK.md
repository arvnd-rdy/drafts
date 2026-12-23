# 1. Commit Phase 0

Skip the first line if already on a feature branch. `git status` should show only these 5 files ready to commit.

```
git switch -c feature/async-migration
git add src/config/common-config.json src/config/config.py src/models/common_config.py tests/unit/conftest.py tests/unit/test_config.py
git status
git commit -m "Add async runtime, LLM and DB config (Phase 0)"
```

# 2. Message for the agent

```
Phase 0 is committed. Start Phase 1 only.
- Keep call_timeout_s at 60 for now. Decide after the load test.
- From now on, deselect only the 4 file-mode tests on Windows, not all 15.
- Log the duration of every LLM call by step, including GAU, so we get real p95 numbers.
- Stop after Phase 1 and show me the diff and test results.
```
