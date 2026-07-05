## 2024-10-27 - Lazy Loading Images in Client-Routed Tabs
**Learning:** In applications using client-side JavaScript routing to show/hide tabs (like EcoLoop), all HTML content (including hidden sections and their nested media) is rendered on the initial page load. This causes eager loading bottlenecks for images in hidden tabs.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
