## 2026-02-15 - Calculator Focus Management
**Learning:** Loading new content into a main region without moving focus leaves screen reader users stranded at the navigation trigger.
**Action:** Always shift focus to the main heading of the new content (`tabindex="-1"`) when performing client-side navigation or content replacement.

## 2026-07-04 - Decorative SVGs and Focus Visibility
**Learning:** Decorative SVGs without aria-hidden create redundant noise for screen readers, and custom styled interactive elements often lose default browser focus indicators, hindering keyboard navigation.
**Action:** Always add `aria-hidden="true"` to non-informative SVG icons and ensure a distinct `:focus-visible` style is globally defined for interactive elements like buttons, links, and elements with tabindex.
