## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - Synchronizing State-Based ARIA Attributes
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-expanded` and `aria-current`) are not automatically linked to visual state classes (like `.active`). When UI state changes, visual indicators update but assistive technologies remain unaware unless ARIA attributes are also manually synchronized.
**Action:** When implementing toggles, navigation, or other stateful components in vanilla JS, explicitly synchronize corresponding ARIA attributes (e.g., `aria-expanded="true/false"`, `aria-current="page"`) alongside CSS class changes in event handlers and initialization logic.
