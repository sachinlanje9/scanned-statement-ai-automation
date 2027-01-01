# Step 3 – Person checks the details

| | |
|---|---|
| **Type** | Manual |
| **Input** | Claude's answer from step 2, and the scan |
| **Output** | Checked identity details and column order |
| **Next** | [Step 4 – Process the statement](step4_process.md) |

## Required values

These can't be empty. If one is missing, the statement isn't submitted:

| Required value | Why it is needed |
|---|---|
| **Account number** | Shows which account the statement belongs to |
| **Transaction date** | Puts each transaction in the right order and period |
| **Transaction note** (description) | Shows what the transaction was |
| **Amount, with credit or debit** | Shows how much came in or went out. It can be two columns (debit and credit), or one amount column marked Cr or Dr |
| **Balance** | Needed to check that every row is correct |

## What happens

- Make sure every required value is there.
- Compare every value with the scan, and correct it if needed.
- Check every point that Claude marked as unclear.
- Look carefully at the details that are easiest to get wrong:

| Detail | What to look for |
|---|---|
| Account number | Every digit, including zeros at the start |
| Dates | Day and month not swapped |
| Opening balance | The balance before the first transaction; negative if it is overdrawn (Dr) |
| Columns | Same order as the scan, including columns that are empty |
