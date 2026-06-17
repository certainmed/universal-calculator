## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - Synchronizing State-Based ARIA Attributes
**Learning:** In vanilla JavaScript SPAs, state-based accessibility attributes (like `aria-current="page"` and `aria-expanded`) must be manually synchronized with their corresponding visual CSS classes (like `.active`) via JavaScript event handlers. Relying solely on CSS classes leaves screen reader users unaware of the UI's state.
**Action:** Always map toggle functions (like `.classList.toggle()`) to boolean string variables and explicitly set the corresponding `aria-*` attributes (`"true"` or `"false"`) alongside class changes.
