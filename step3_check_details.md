# Step 3 – Person checks the details

| | |
|---|---|
| **Type** | Manual |
| **Input** | Claude's answer from step 2, and the scan |
| **Output** | Checked identity details and column order |
| **Next** | [Step 4 – Process the statement](step4_process.md) |

## What happens

- Compare every value with the scan, and correct it if needed.
- Look carefully at the details that are easiest to get wrong:

| Detail | What to look for |
|---|---|
| Account number | Every digit, including zeros at the start |
| Dates | Day and month not swapped |
| Opening balance | The balance before the first transaction; negative if it is overdrawn (Dr) |
| Columns | Same order as the scan, including columns that are empty |
