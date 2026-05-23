## 2024-05-18 - Contextual ARIA labels for repeatable icon-only buttons
**Learning:** Adding static ARIA labels to icon-only buttons in repeating elements (like a table row) makes it hard for screen reader users to distinguish which item the button acts upon.
**Action:** When adding ARIA labels to icon-only buttons in repeating elements, inject contextual row data (e.g., description or ID) into the label so screen reader users know exactly what the action affects.
