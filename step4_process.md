# Step 4 – Process the statement

| | |
|---|---|
| **Type** | System, with a manual check of failures |
| **Input** | Checked details and column order from step 3 |
| **Output** | Transactions read from the statement, or a failure to investigate |
| **Next** | [Step 5 – Check and approve](step5_approve.md) |

## What happens

- The details and column order are submitted, and the system reads the transactions.
- If it fails, the cause is found before trying again:

| Root cause | Action |
|---|---|
| Wrong detail or column order | Go back to step 3, correct it and submit again |
| Value in the wrong format | Correct the format and submit again |
| Problem in the system | Report it with the facts and wait for a fix |

This step is carried out on the processing system; this file only describes it.
