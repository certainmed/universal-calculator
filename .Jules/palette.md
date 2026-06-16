## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2024-05-18 - Navigation Active State Accessibility
**Learning:** In vanilla JavaScript SPAs, visual `.active` classes on navigation items do not communicate the current page state to screen readers.
**Action:** Always manually synchronize `aria-current="page"` attribute alongside the visual `.active` class via JavaScript event handlers.
