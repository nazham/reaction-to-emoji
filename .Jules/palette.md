## 2023-10-27 - Icon-only buttons accessibility and focus states
**Learning:** Found multiple instances of icon-only buttons (camera toggle, retake snapshot) missing `aria-label` attributes and missing keyboard `focus-visible` styles, making them inaccessible to screen readers and difficult to use via keyboard navigation.
**Action:** Added `aria-label` attributes to icon-only buttons, `aria-hidden="true"` to decorative icons inside them, and applied consistent `focus-visible` ring utility classes to ensure clear keyboard focus indication.
