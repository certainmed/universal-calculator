## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA Live Regions for Dynamic Results
**Learning:** Without explicit ARIA live regions, dynamically updating calculator results are invisible to screen reader users, forcing them to manually re-navigate to the result section after every calculation.
**Action:** Always add `aria-live="polite"` and `aria-atomic="true"` to containers whose content is updated asynchronously without full page reloads to ensure screen readers automatically announce the new content.
