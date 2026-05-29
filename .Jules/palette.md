## 2024-05-29 - Contextual ARIA labels in repeating elements
**Learning:** When adding ARIA labels to icon-only buttons in repeating elements (like tables or lists), standard labels like "Edit" or "Delete" are insufficient as they lack context, making it hard for screen reader users to distinguish between rows.
**Action:** Always inject contextual row data (e.g., description, ID, or vendor name) into the `aria-label` (and matching `title` attribute) for repeating action buttons, e.g., `aria-label={\`Edit \${t.description}\`}`.
