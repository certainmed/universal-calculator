## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA State Synchronization
**Learning:** In vanilla JavaScript SPAs, visual state classes (like `.active`) do not automatically convey their meaning to screen readers. Relying solely on CSS classes for active navigation or expanded menus leaves assistive technologies blind to the UI state.
**Action:** Always manually synchronize state-based accessibility attributes (like `aria-current="page"` for active navigation and `aria-expanded` for toggles) with their corresponding visual CSS classes via JavaScript event handlers.
