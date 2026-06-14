## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-06-14 - Visual vs. Accessibility State Synchronization
**Learning:** Vanilla JavaScript applications that manually toggle visual CSS classes (like `.active` for navigation or sidebars) often fail to update corresponding ARIA attributes (`aria-current` or `aria-expanded`), leaving screen reader users without critical context.
**Action:** Always map visual state classes directly to their semantic equivalents in JavaScript event handlers. When adding `.active` to a navigation item, simultaneously set `aria-current="page"`. When toggling a mobile menu, explicitly toggle `aria-expanded="true/false"` on its control button.
