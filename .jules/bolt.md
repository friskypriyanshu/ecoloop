## 2024-05-27 - [Eager Loading in Hidden Tabs]
**Learning:** The application uses client-side JavaScript routing to hide/show tabs, meaning index.php renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes eager loading bottlenecks.
**Action:** Add `loading="lazy"` to media elements (like images) within hidden sections to defer loading until they become visible via client-side routing.
