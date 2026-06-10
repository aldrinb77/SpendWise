## 2026-06-10 - Contextual Tooltips for Icon-Only Actions
**Learning:** Icon-only action buttons (like Edit/Delete) in repeating rows require highly specific ARIA labels and tooltips that inject contextual row data. Otherwise, screen reader users and sighted keyboard users alike cannot distinguish which row an action belongs to.
**Action:** Always inject contextual identifier strings (like descriptions or IDs) into the `aria-label` and `title` attributes of repeated icon buttons, and remember to apply consistent `focus-visible` states for keyboard navigation.
