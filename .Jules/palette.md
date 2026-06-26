## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-02-15 - State-based Accessibility Synchronization
**Learning:** In vanilla JavaScript SPAs, state-based ARIA attributes (like `aria-expanded` and `aria-current`) must be manually kept in sync with CSS classes (like `.active`) in all event handlers, and boolean ARIA attributes must be explicitly set as string values (`"true"`/`"false"`).
**Action:** Always verify all UI state toggles and closures (e.g. click outside) to ensure corresponding ARIA attributes are updated alongside visual classes.
