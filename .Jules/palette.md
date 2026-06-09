
## 2024-06-09 - Accessibility for Icon-only Buttons
**Learning:** In Next.js/React applications, when adding `aria-label` to buttons containing SVG icons (like Lucide React icons), the icons themselves should have `aria-hidden="true"` to prevent screen readers from reading out both the label and potentially confusing icon details.
**Action:** When creating or fixing icon-only buttons, always apply the pattern: `<button aria-label="Action"><Icon aria-hidden="true" /></button>` to ensure clean screen reader output.
