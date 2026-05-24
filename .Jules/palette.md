
## 2024-05-18 - Accessible Icon Buttons in Data Tables
**Learning:** Icon-only buttons within repeating rows (like data tables) create ambiguous experiences for screen reader users if standard static labels (like "Edit") are used, leading to multiple identical announcements. Providing contextual row data in the `aria-label` is required for clear a11y navigation.
**Action:** When adding ARIA labels to icon-only buttons in repeating elements, always inject contextual row data (e.g., description or ID) into the label so screen reader users can distinguish between them.
