## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-06-12 - Navigation State Accessibility
**Learning:** State-based accessibility attributes (like `aria-current="page"`) are not automatically linked to visual CSS classes (like `.active`) in vanilla JavaScript SPAs.
**Action:** When updating visual active states via JavaScript class manipulation, always explicitly synchronize the corresponding ARIA attributes (`aria-current`, `aria-expanded`, etc.) to ensure parity for screen reader users.
