## 2024-05-24 - Defer loading hidden media
**Learning:** The application uses client-side JavaScript routing to hide/show tabs, meaning index.php renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes eager loading bottlenecks for images in hidden tabs like the marketplace or dashboard.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
