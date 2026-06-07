## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-06-07 - Synchronize ARIA state with visual state
**Learning:** In vanilla JS SPAs, state-based ARIA attributes (like `aria-expanded` and `aria-current`) must be manually synced with CSS classes using JS event handlers, rather than relying on automatic syncs or raw boolean assignments.
**Action:** Always explicitly toggle mapped string values (e.g. "true"/"false") for ARIA attributes via `setAttribute()` to ensure consistent accessibility behavior alongside corresponding visual state changes.
