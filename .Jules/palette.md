## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA Attribute Synchronization in SPAs
**Learning:** State-based ARIA attributes (like `aria-expanded` or `aria-current`) must be manually synchronized with their visual CSS classes (like `.active`) in JavaScript event handlers to accurately reflect component states to screen readers.
**Action:** When adding or removing state-indicating CSS classes (e.g., active, open, visible), always update the corresponding ARIA boolean attributes (e.g., setAttribute("aria-expanded", "true"/"false")) explicitly, and remember to define target IDs for `aria-controls`.
