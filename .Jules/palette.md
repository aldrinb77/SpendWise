## 2026-06-06 - Contextual ARIA labels on repeating elements
**Learning:** When adding ARIA labels to icon-only buttons in repeating elements (like a table or list), injecting row-specific context (e.g., `Delete ${t.description} transaction`) significantly improves the screen reader experience compared to a generic 'Delete' label.
**Action:** Always include contextual data in ARIA labels for actions within mapped arrays/lists.
