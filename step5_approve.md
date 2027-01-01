# Step 5 – Check and approve

| | |
|---|---|
| **Type** | System check and manual decision |
| **Input** | A statement with all four parts completed in step 4, and the scan |
| **Output** | Approved statement |
| **Next** | Done |

## What happens

- **Balance check:** each balance must equal the previous balance, plus the credit or minus the debit.
- **Row count:** the number of transactions is compared with the scan.
- If one or a few rows are wrong or missing, they are corrected from the scan and checked again.
- If many rows are missing, the statement goes back to [step 4](step4_process.md) to be extracted again.
- A person gives the final approval, using the [review checklist](review_checklist.md).

## Example: why the row count matters (simplified)

A statement has 80 transactions, but only 2 were read. The balance check shows one small gap. Filling that gap could make
the check pass, although 78 transactions are still missing. Comparing the row count with the scan shows the real problem, so
the statement is extracted again instead.
