## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2024-06-08 - SPA State Synchronization for ARIA
**Learning:** In vanilla JS single-page applications, visual state changes (like adding an `.active` class to a sidebar or a nav item) don't automatically update accessibility trees. Users relying on screen readers won't know a menu has expanded or which page is active.
**Action:** Always manually synchronize ARIA attributes (e.g., `aria-expanded="true/false"`, `aria-current="page"`) alongside CSS class toggles via JavaScript event handlers.
