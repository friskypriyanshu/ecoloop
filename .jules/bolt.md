
## 2024-06-25 - Prevent Eager Loading of Hidden Images
**Learning:** The application uses client-side routing to hide/show tabs, but `index.php` renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes eager loading bottlenecks as all images in hidden tabs are loaded immediately.
**Action:** Add `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible. Note: Under-the-hood HTML modifications that do not alter the visual appearance of the application do not strictly require a frontend visual verification tool call.
