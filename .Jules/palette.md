## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - Dynamic Content Accessibility
**Learning:** Single-page applications dynamically updating results must inform screen reader users of the change; otherwise, they may miss critical feedback entirely.
**Action:** Always add `aria-live="polite"` and `aria-atomic="true"` to result containers or empty states that receive dynamic content updates.
