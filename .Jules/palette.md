## 2024-05-18 - Improve icon-only button accessibility
**Learning:** Using `aria-hidden="true"` on SVG icons inside icon-only buttons prevents redundant screen reader announcements alongside the `aria-label` applied to the button itself.
**Action:** Always include `aria-hidden="true"` on the inner SVG icon when relying on the wrapper button's `aria-label` for screen reader text.
