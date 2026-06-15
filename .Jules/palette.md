## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA State Synchronization in Vanilla SPAs
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-current="page"` and `aria-expanded`) must be manually synchronized with their corresponding visual CSS classes (like `.active`) via JavaScript event handlers.
**Action:** When implementing custom interactive elements (like custom sidebars or navigation toggles) that rely on CSS class toggling for visibility/active states, explicitly hook into the same click/change events to map the visual state to the appropriate boolean ARIA attributes to keep the accessibility tree accurate.
