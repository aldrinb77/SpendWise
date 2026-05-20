## 2024-05-18 - Inject Contextual Row Data in Icon-Only Buttons
**Learning:** Screen reader users struggle to distinguish between multiple repeating icon-only buttons (like Edit/Delete) in tables or lists if they just say "Edit".
**Action:** Always inject contextual row data (e.g., description or ID) into the ARIA label and title of repeating icon-only buttons, and use `aria-hidden="true"` on the inner icons to prevent duplicate screen reader announcements.
