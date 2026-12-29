# Message for the agent

```
Go with option 3. Raise the limit to 70,000 and keep entity names in full on
the cards. No short codes.

Before running:
1. GAUs 981 and 1101: set products to "not stated". Keep them in the list.
2. GAU 107: check whether the description writes "U.S.", "USA" or "United
   States". If so, restore the country. Make the code check treat these as the
   same as "US", and do the same for UK / U.K. / United Kingdom.
3. Rebuild only the cards affected.

Then run Experiment A without waiting, and report:
- Precision and recall for baseline vs A: overall, by category, per document.
- Of the 48 GAUs that search dropped, how many did A find?
- Which correct baseline picks did A lose?
- Correct vs extra picks by verdict.
- Input tokens and call duration per document.
Then STOP. No rule changes yet.
```
