## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-03-01 - Synchronization of State-Based Accessibility Attributes
**Learning:** In vanilla JavaScript SPAs, visual state changes (like adding an `.active` class to a navigation item or opening a sidebar) do not automatically inform screen readers. State-based accessibility attributes (`aria-current` and `aria-expanded`) must be manually synchronized via JavaScript event handlers to accurately reflect the visual state to assistive technologies.
**Action:** Always ensure that when toggling visual CSS classes for state changes (e.g., `.active`, `.hidden`), the corresponding ARIA attributes (e.g., `aria-current`, `aria-expanded`, `aria-hidden`) are explicitly updated in the same JavaScript logic block.
