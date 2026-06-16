## 2024-06-16 - Add lazy loading to images to prevent eager loading
**Learning:** EcoLoop's client-side routing hides tabs by default, meaning index.php renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes eager loading bottlenecks.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
