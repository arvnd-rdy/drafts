# Message for the agent

```
Do not adopt Experiment A and do not change any prompt. Next is analysis of the
labels only. No LLM calls.

1. How many labelled records with expected GAUs exist in total, beyond these 13?
   Give counts by category. Use all of them for the points below.
2. Label frequency: for each GAU, how many records expect it. Show the top 40,
   and how many GAUs are never expected.
3. Groups: which GAUs are usually expected together? Check by name prefix
   (Markets, Banking, Wealth, Services, ICRM, Risk, Finance, Operations).
   When one unit in a group is expected, how often are the others?
4. Oversight vs business: share of expected GAUs by card role (performs /
   oversees / advises), compared with the share in Experiment A's extra picks.
5. Simple baseline, no LLM: for each record, predict the N most common GAUs
   from the OTHER records only. Report precision and recall for N = 5, 10, 15.
6. Are any expected GAUs among the 11 filtered out as retired? List them.
7. What do Category 1/2 and Category 3 mean, and were their labels made
   differently? Quote where you found it. If it is not documented, say so.
Then STOP.
```
