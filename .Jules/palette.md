## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - Synchronizing State-Based Accessibility Attributes
**Learning:** In vanilla JavaScript SPAs, visual CSS classes (like `.active`) don't naturally communicate state to screen readers.
**Action:** Manually synchronize state-based accessibility attributes (like `aria-current="page"` for active navigation items and `aria-expanded` for toggles) with their corresponding visual CSS classes via JavaScript event handlers, explicitly passing mapped string values (`"true"` or `"false"`).
