## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-07-07 - Synchronizing ARIA and Visual State in Vanilla JS
**Learning:** In vanilla JavaScript SPAs, state-based ARIA attributes (like `aria-current` and `aria-expanded`) must be manually synchronized with their corresponding visual CSS classes (like `.active`) to ensure screen readers correctly interpret the UI state.
**Action:** Always map visual class toggles to corresponding ARIA attribute updates explicitly via JavaScript (e.g. `setAttribute("aria-expanded", "true")`).
