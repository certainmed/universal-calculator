## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - Synchronize State-Based ARIA Attributes
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-expanded` and `aria-current`) easily fall out of sync with their corresponding visual CSS classes (like `.active`) if not explicitly managed together.
**Action:** Always manually synchronize these ARIA attributes with their respective CSS class toggles via JavaScript event handlers, explicitly passing mapped string values (`"true"` or `"false"`) for boolean attributes to ensure correct accessibility tree behavior.
