## 2024-05-18 - [Contextual ARIA Labels for Repeating Elements]
**Learning:** When generating dynamic `aria-label` attributes from mapped data (e.g., table rows), ensure the data properties are strictly verified. If a property might be null or undefined, use a fallback that matches the visually rendered text (e.g., `t.description || 'Vendor'`) to maintain alignment between visual output and screen reader announcements.
**Action:** Always inject contextual row data (e.g., description or ID) into the label so screen reader users can distinguish between them.
