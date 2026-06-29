
## 2024-03-24 - Contextual ARIA labels in dynamic repeating elements
**Learning:** When using mapped/repeating elements like table rows, strictly verifying available data properties is essential. If a property like `description` might be null or undefined, a fallback matching the visually rendered text (e.g., `t.description || "Vendor"`) ensures the screen reader announcement aligns with what sighted users see.
**Action:** Always inspect the actual data structure or use visual fallbacks when generating dynamic `aria-label` attributes to prevent undefined or misleading announcements.
