## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-03-05 - Manual Synchronization of ARIA State Attributes
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes like `aria-current="page"` must be explicitly set and removed alongside their corresponding visual CSS classes to ensure accurate screen reader representation.
**Action:** Always map programmatic active state changes to both visual indicators (like `.active`) and ARIA attributes (like `aria-current`) via element attribute manipulation.
