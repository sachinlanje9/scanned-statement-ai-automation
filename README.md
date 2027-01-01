# Scanned Statement Processing: From Manual Entry to AI-Assisted Review (Business Analysis Project)

I redesigned a manual data-entry task for scanned bank statements. Claude, used through its browser extension, now reads
the details from each scan, and a person checks and approves them.

> This page describes the process only. It contains no code, company information or customer data. The example is made up.

## The problem

A scanned statement is a picture, so its text can't simply be copied. Before it can be processed, someone has to provide:

1. **Identity details:** account holder, account number, address, dates, opening balance and similar fields
2. **A template:** a description of the transaction table, because every bank arranges its columns differently

Doing this by hand was slow and repetitive, and one wrong digit or column could make the whole statement fail.

## My role

- **Mapped the manual process** and found the steps that took the most repeated effort
- **Designed the new process:** what Claude does, what the system checks, and what a person decides
- **Wrote the instructions for Claude:** which details to read, in what order, and what to do when something isn't printed
- **Reviewed the results** against the scans and improved the process when something went wrong
- **Defined the checks** needed before a statement is approved

## Required values

A statement can't be processed without these:

| Required value | Why it is needed |
|---|---|
| **Account number** | Shows which account the statement belongs to |
| **Transaction date** | Puts each transaction in the right order and period |
| **Transaction note** (description) | Shows what the transaction was |
| **Amount, with credit or debit** | Shows how much came in or went out. It can be two columns (debit and credit), or one amount column marked Cr or Dr |
| **Balance** | Needed to check that every row is correct |

Other details, such as address or branch code, are added when they are printed. If not, they stay empty (Null).

## Before and after

| Step | Before (manual) | After (with Claude) |
|---|---|---|
| Identity details | Read the scan and type every field | Claude reads the fields, I check them |
| Table template | Write a regex template by hand | Claude lists the columns in order, and the template is built from that list |
| Unclear scans | Easy to miss | Claude points out what is hard to read |
| Finding mistakes | Often only after processing failed | Checked before approval |
| Final decision | Person | Still a person |

## Process I designed

```mermaid
flowchart LR
    A["1 · Open the scan"] --> B["2 · Claude reads it"]
    B --> C["3 · Person checks details"]
    C --> D["4 · Process"]
    D --> E{"All parts completed?"}
    E -- no --> F["Fix the failed part"] --> D
    F -. still failing .-> H["Debug separately"]
    E -- yes --> G["5 · Check and approve"]
```

| Step | What happens |
|---|---|
| **1. Open the scan** | Confirm it is a genuine, readable bank statement |
| **2. Claude reads it** | With the scan open in the browser, the Claude extension returns the identity details and the table columns from left to right |
| **3. Person checks** | Every value is compared with the scan and corrected if needed |
| **4. Process** | Identity, transactions, fraud check and processing must all be completed. If one fails, its cause is corrected and it is tried again |
| **5. Approve** | The balance must follow from row to row, and the number of rows is compared with the scan |

## Handling failures

A statement is successful only when all four parts are completed. If one fails, I go back to that part:

| Failed part | Action |
|---|---|
| Identity | Check the details against the scan, correct and retry |
| Transactions | Correct missing or wrong rows, then extract again |
| Fraud check | Check the error, correct the cause and retry |
| Processing | Check the error, correct the cause and retry |
| Still failing | Debug the issue separately |

More detail is in [step 4](step4_process.md).

## Example (made up)

A scan for "XYZ Traders" has the columns Date, Narration, Ref No, Withdrawal, Deposit and Balance. Claude returns:

| Detail | Value |
|---|---|
| Name | XYZ TRADERS |
| Account number | 100200300401 |
| Period | 1 April to 30 April 2026 |
| Opening balance | 18250.40 |
| Address | Null (not printed) |
| Columns | date, description, reference, debit, credit, balance |

I compare this with the scan, correct anything that is wrong, and continue.

## Business rules & decisions

- **Required values:** the account number and the transaction date, note, amount (credit or debit) and balance must always be there.
- **Never guess:** if an optional detail isn't printed, it stays empty. If a required value is missing, the statement isn't submitted.
- **Person in control:** Claude reads, but a person approves every statement.
- **A passed balance check is not enough:** balances can agree even when rows are missing, so the row count is checked too.
- **Success rule:** a statement is complete only when identity, transactions, fraud check and processing are all completed.
- **Fix the cause, then retry:** a retry without a correction rarely helps, so the error is checked first.
- **Duplicates first:** a statement that was already received isn't processed again.
- **Confidentiality:** no real statement, customer detail or company information is shared here.

## Result

- Typing every field changed to checking every field
- No regex template to write by hand for each layout
- Mistakes can be found before approval
- One repeatable process for different banks and layouts

## Skills

Process mapping · Process improvement · Prompt writing · AI-assisted data extraction ·
Data validation · Root-cause analysis · Documentation

**Tools:** Claude, Claude browser extension

## Supporting files

| File | Purpose |
|---|---|
| `step1_open_scan.md` … `step5_approve.md` | One file per step, in order: who does it, input, output and what happens |
| `claude_instructions.md` | Example instructions for Claude to read a scan |
| `review_checklist.md` | What a person checks before approving |

No code or data is included in this repository.
