## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-06-10 - Synchronizing State-Based ARIA Attributes
**Learning:** In vanilla JS SPAs, dynamic CSS classes (like `.active`) used to indicate visibility or current-page states do not automatically update the accessibility tree, leaving screen readers unaware of the UI state.
**Action:** When manually toggling state classes for elements like navigation items and sidebars, explicitly synchronize their corresponding ARIA attributes (`aria-current="page"` and `aria-expanded`) via JavaScript `setAttribute` using string values (`"true"`/`"false"`).
