## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - ARIA State Sync in Vanilla SPAs
**Learning:** In vanilla JavaScript SPAs, screen readers fail to detect active navigation and toggled states when only visual CSS classes (like `.active`) are used.
**Action:** Always manually synchronize corresponding ARIA attributes (e.g., `aria-current="page"` for active navigation items, `aria-expanded="true/false"` for toggles) alongside visual CSS state updates.
