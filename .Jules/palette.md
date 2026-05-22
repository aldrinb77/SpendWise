## 2024-05-24 - Contextual ARIA labels for Data Tables
**Learning:** In repeating elements like data tables, identical action buttons (e.g., "Edit", "Delete") can be completely ambiguous for screen reader users if they all have the same generic `aria-label="Edit"`.
**Action:** Always inject contextual row data (like the transaction description or ID) into the `aria-label` and `title` attributes of icon-only buttons inside lists or tables to ensure each action is uniquely identifiable.
