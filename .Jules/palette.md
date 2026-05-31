## 2025-02-13 - Data table icon-only action buttons accessibility
**Learning:** For repeatable table action buttons, injecting contextual text from the row (e.g., `t.description`) into the `aria-label` and `title` attributes allows screen reader users to discern the target element properly, overcoming generic action definitions.
**Action:** Always include item context alongside action name (e.g., `Delete Test Vendor`) when augmenting ARIA labels inside iterative lists or tables.
