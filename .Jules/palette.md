## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA State Synchronization in Vanilla SPAs
**Learning:** In vanilla JavaScript SPAs without declarative data binding, state-based accessibility attributes (like `aria-current="page"` for active navigation items and `aria-expanded` for toggled menus) easily fall out of sync with visual CSS classes (like `.active`).
**Action:** Always manually synchronize these ARIA attributes via JavaScript event handlers immediately whenever the corresponding CSS classes are toggled or modified to ensure screen readers accurately reflect visual state.
