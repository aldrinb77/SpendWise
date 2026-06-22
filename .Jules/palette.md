## 2024-06-22 - Transaction Table Action Buttons Accessibility
**Learning:** Icon-only buttons in repeating elements (like data tables) require contextual labels so screen reader users can distinguish them. Relying solely on visual placement is insufficient for accessibility. Adding standard focus rings improves keyboard navigation.
**Action:** When adding edit/delete buttons to table rows, always inject row-specific identifiers (like description or ID) into the aria-label and title attributes, and apply consistent focus states.
