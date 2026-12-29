# Message for the agent

```
Next task: test GAU selection without search. Do not change or overwrite the
current prompt or pipeline. Build this as a separate experiment.

Step 1: Cards
- Create a short card for each of the 272 GAUs, about 100 tokens: id, name,
  products, client types, countries, and role (performs / oversees / advises).
- Use only the existing name and description. If something is not stated,
  write "not stated". Do not guess.
- Show me 10 cards, including 116, 49, 53, 299 and 113, plus the total token
  count. Then STOP and wait for my OK.

Step 2: Experiment A (only after my OK)
- Send the full document and all 272 cards in one call. No search, no top-60 cut.
- Keep the same model, temperature and rules. Change prompt wording only where
  it describes the inputs. Evidence quotes should still cite a chunk id.
- Run it on the same 13 documents and score by gau_bus_key, not name.

Step 3: Report
- Precision and recall for baseline vs A: overall, by category, per document.
- Of the 48 GAUs that search dropped, how many did A find?
- Which correct baseline picks did A lose?
- Input tokens and call duration per document.
Then STOP. Do not start any rule changes.
```
