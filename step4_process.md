# Step 4 – Process the statement and fix failures

| | |
|---|---|
| **Type** | System, with manual investigation of failures |
| **Input** | Checked details and column order from step 3 |
| **Output** | All four parts completed, or an issue to debug separately |
| **Next** | [Step 5 – Check and approve](step5_approve.md) |

## When is a statement successful?

All four parts must be completed:

| Part | Completed means |
|---|---|
| **1. Identity** | The account details are extracted correctly |
| **2. Transactions** | Every row is extracted correctly |
| **3. Fraud check** | The fraud check has finished |
| **4. Processing** | The final processing has finished |

## When something fails

I go to the part that failed, find the cause, correct it and try again:

| Failed part | What I check | What I do |
|---|---|---|
| **Identity** | Missing or wrong details, or a value in the wrong format | Compare with the scan, correct it and retry |
| **Transactions** | Missing rows, wrong amounts or wrong column order | Correct the rows or the columns and extract again |
| **Fraud check** | The error, and whether identity and transactions are correct | Correct the cause and retry |
| **Processing** | The error, and whether the earlier parts are completed | Correct the cause and retry |

```mermaid
flowchart TD
    A["Submit"] --> B{"All four parts completed?"}
    B -- yes --> C["Step 5 · Check and approve"]
    B -- no --> D["Find the failed part and its cause"]
    D --> E["Correct and retry"]
    E --> F{"Completed now?"}
    F -- yes --> C
    F -- "no, another cause found" --> D
    F -- "no, still failing" --> G["Debug separately"]
```

## If it still fails

Repeating the same retry doesn't help. The statement is taken out of the normal flow and debugged separately:

- Note which part fails, the error, and what was already tried.
- Find out whether the cause is the scan, the details entered or the system.
- Report system problems with these facts, and process the statement again after the fix.

This step is carried out on the processing system; this file only describes it.
