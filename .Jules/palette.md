## 2026-06-19 - Accessible Icon-Only Buttons
**Learning:** Icon-only buttons lack inherent screen reader context. To ensure true accessibility, these buttons require explicit `aria-label` attributes to communicate their function. Furthermore, inner SVGs must be explicitly hidden from screen readers using `aria-hidden="true"` to prevent redundant or confusing announcements.
**Action:** Always verify that every icon-only interactive element has a descriptive `aria-label`, and always add `aria-hidden="true"` to any SVG element inside it.
