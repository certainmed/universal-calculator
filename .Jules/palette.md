## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-16 - ARIA State Synchronization in Vanilla JS
**Learning:** In vanilla JavaScript SPAs, visual state classes (like `.active`) don't automatically update accessibility trees. Screen reader users can miss context changes like a menu opening or an item becoming selected.
**Action:** Always manually synchronize state-based accessibility attributes (like `aria-current="page"` and `aria-expanded`) with their corresponding visual CSS classes via JavaScript event handlers or state management functions.
