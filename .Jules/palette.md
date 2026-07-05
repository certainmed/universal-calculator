## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-16 - Synchronizing ARIA and Visual States
**Learning:** In vanilla JavaScript SPAs, updating visual state classes (like `.active`) is not sufficient for accessibility; screen readers require corresponding state-based ARIA attributes.
**Action:** Always manually synchronize state-based ARIA attributes (like `aria-current="page"` and `aria-expanded`) with their corresponding CSS classes when managing state via JavaScript event handlers.
