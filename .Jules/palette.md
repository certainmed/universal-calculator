## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.
## 2024-06-03 - State-based ARIA Synchronization
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-expanded` and `aria-current`) are easily overlooked because visual CSS classes (like `.active`) dictate the UI state for sighted users.
**Action:** Always manually synchronize ARIA string values (`"true"`/`"false"` or `"page"`) alongside CSS class toggles in event handlers to ensure the accessibility tree accurately reflects the visual state.
