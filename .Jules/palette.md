## 2024-06-03 - Contextual ARIA labels for repeating elements
**Learning:** When adding ARIA labels to icon-only buttons in repeating elements (like tables or lists), relying on generic labels like "Edit" or "Delete" causes screen reader users to hear the same label repeatedly without knowing which item it applies to.
**Action:** Always inject contextual row data (e.g., description or ID) into the label so screen reader users can distinguish between them, such as `aria-label={"Edit " + transaction.description + " transaction"}`.
