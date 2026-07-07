## 2024-05-24 - Eager Loading in Hidden Tabs
**Learning:** The application renders all tabs upfront in `index.php` and hides them using client-side routing. This causes all images and external API calls (like QR code generation) to load eagerly even if the tab is not visible, creating a significant performance bottleneck.
**Action:** Add `loading="lazy"` to all media elements (images, external API calls) inside hidden sections to defer loading until the user navigates to that tab and it becomes visible.
