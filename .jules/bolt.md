## 2024-06-15 - Lazy Loading Images in Hidden Tabs
**Learning:** Due to client-side routing hiding tabs by default in this architecture, index.php eagerly renders all HTML content upfront. Eagerly loading external media (like QR codes and marketplace images) blocks the main thread and unnecessarily consumes bandwidth on initial page load.
**Action:** Add `loading="lazy"` to all image tags inside hidden tabs to defer network requests until the tabs become visible or scroll into view.
