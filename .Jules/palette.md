## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-03-01 - ARIA State Synchronization
**Learning:** In vanilla JavaScript SPAs, state-based ARIA attributes (like `aria-expanded` on toggles and `aria-current` on navigation items) do not automatically sync with visual CSS classes (like `.active`).
**Action:** Always manually synchronize these ARIA attributes via event handlers when adding/removing the corresponding visual CSS classes to ensure accessibility tree correctness.
