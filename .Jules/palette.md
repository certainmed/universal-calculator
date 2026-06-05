## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-06-05 - ARIA Attribute Synchronization in SPAs
**Learning:** In vanilla JavaScript SPAs, standard state-based accessibility attributes like `aria-current="page"` and `aria-expanded` are not automatically synchronized when visual CSS classes (like `.active`) change.
**Action:** Always manually synchronize state-based ARIA attributes alongside CSS class toggles in JavaScript event handlers to maintain parity between the visual UI and the accessibility tree.
