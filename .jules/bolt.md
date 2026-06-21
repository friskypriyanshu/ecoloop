## 2024-05-24 - Eager Loading in Hidden Tabs
**Learning:** EcoLoop uses client-side JavaScript routing to hide/show tabs, meaning index.php renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes unnecessary eager loading of images and external API calls.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
