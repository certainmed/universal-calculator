## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2024-06-06 - ARIA State Sync in Vanilla SPAs
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-expanded` and `aria-current="page"`) must be manually synchronized with their corresponding visual CSS classes via JavaScript event handlers. Setting them initially in HTML is not enough.
**Action:** When creating or modifying dynamic UI components (like navigation menus or sidebars) that toggle CSS classes for visual state, always ensure the corresponding ARIA attributes are updated simultaneously in the JavaScript handlers.
