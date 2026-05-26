## 2024-06-25 - Contextual ARIA labels for repeating icon buttons
**Learning:** When dealing with repeating icon-only buttons in lists or tables (like edit/delete actions for transactions), generic aria-labels (e.g. "Edit", "Delete") create a poor screen reader experience as users can't tell which item the action applies to.
**Action:** Always inject contextual row data (e.g. `aria-label="Edit Vendor transaction"`) into the labels of repeating icon buttons so screen reader users can distinguish between them.
