# Step 1 – Open the scan: confirm it can be processed

| | |
|---|---|
| **Type** | Manual |
| **Input** | Scanned statement (PDF) |
| **Output** | Accepted for processing, or rejected with a reason |
| **Next** | [Step 2 – Claude reads the scan](step2_claude_reads.md) |

## What happens

- Check that it is a genuine bank statement: bank name, account holder, account number and a transaction table are visible.
- Check that it is readable: not cropped, too blurred or edited.
- Check whether the same statement was already received. A duplicate isn't processed again.

## When to reject

| Reason | Action |
|---|---|
| Not a bank statement | Reject and report |
| Same statement received before | Reject as a duplicate |
| Not readable | Ask for a better copy |
