## 2024-11-20 - Ensure Keyboard Focus and ARIA for Dynamic Icon Buttons
**Learning:** Found an accessibility pattern where interactive icon-only buttons (like toggle camera and retake snapshot) change states without providing text equivalents to screen readers, missing dynamic `aria-label`s, and lacking keyboard `focus-visible` styles.
**Action:** When creating toggleable or state-dependent icon buttons, always apply dynamic `aria-label`s, use `aria-hidden="true"` on the SVG itself, and include `focus-visible` ring classes to support keyboard navigation explicitly.
