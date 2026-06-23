## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - State-based ARIA Synchronization
**Learning:** In vanilla JS SPAs, dynamic state attributes like `aria-current="page"` and `aria-expanded` easily fall out of sync with their visual CSS classes (`.active`) during client-side navigation or component toggling.
**Action:** Always map ARIA boolean attributes directly with their corresponding CSS class additions/removals in the same JS event handlers, ensuring string values ("true"/"false") are explicitly passed to `setAttribute()`.
