## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-03-05 - Synchronize ARIA States with Visual Classes
**Learning:** In vanilla JS SPAs, visual state changes (like adding a `.active` class to show a sidebar or highlight a navigation item) do not automatically update the accessibility tree. Screen reader users remain unaware of the state change.
**Action:** Always manually synchronize state-based ARIA attributes (e.g., `aria-expanded="true/false"`, `aria-current="page"`) alongside their corresponding CSS visual classes via JavaScript event handlers.
