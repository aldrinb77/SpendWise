## 2024-06-14 - Improve Icon Button Accessibility in Data Tables
**Learning:** When adding ARIA labels to icon-only buttons in repeating elements (like tables or lists), always inject contextual row data (e.g., description or ID) into the label so screen reader users can distinguish between them.
**Action:** Consistently use dynamic template literals like `Edit transaction: ${t.description || "Vendor"}` for aria-labels in mapping functions rather than static strings.
