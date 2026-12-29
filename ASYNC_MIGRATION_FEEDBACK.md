# Message for the agent

```
Cards approved with one change, then go ahead with Experiment A.

1. Keep the full country lists. Do not cap them.
2. Add a "legal entities" field to each card: entity names copied exactly from
   the description, or "not stated". Do not infer countries from them.
3. GAU 141: check "Colombia" against the description and correct it if needed.
4. GAUs 981 and 1101: show me their full descriptions. If there is text the
   card missed, add it. If there is none, keep them as "not stated".
5. Rebuild the cards and give me the new total token count. If it is under
   60,000, continue without waiting. If not, stop and tell me.
6. Run Experiment A and report as in Steps 2 and 3 of the earlier message.
   Then STOP. No rule changes yet.
```
