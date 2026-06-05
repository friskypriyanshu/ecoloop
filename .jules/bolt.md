## 2024-06-05 - Lazy Load Hidden Tab Images
**Learning:** EcoLoop's client-side routing hides tabs by default. This causes an eager loading bottleneck since `index.php` renders all HTML content (including hidden sections and their nested media) on the initial page load.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
