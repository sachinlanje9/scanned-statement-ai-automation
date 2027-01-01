# Step 2 – Claude reads the scan: details and column order

| | |
|---|---|
| **Type** | Claude, using its browser extension |
| **Input** | The scan open in the browser, and the [instructions for Claude](claude_instructions.md) |
| **Output** | Identity details, the table columns from left to right, and a list of points to check |
| **Next** | [Step 3 – Person checks the details](step3_check_details.md) |

## Before

Every detail was typed by hand from the scan, and a regex template was written for the table layout.

## Now

- Claude looks at the page and returns the details in the same order as the form.
- It lists the table columns from left to right. The template is built from this list, so no regex is written by hand.
- It leaves a detail empty when it isn't printed, and says clearly if a required value is missing.
- It points out anything that needs attention, such as a tilted page or a name split across two lines.
