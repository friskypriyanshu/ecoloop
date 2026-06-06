## 2026-06-06 - Eager loading bottlenecks in client-side routing
**Learning:** The application uses client-side routing to hide/show tabs, meaning index.php renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes unnecessary network requests for images and external API calls that are not visible.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
