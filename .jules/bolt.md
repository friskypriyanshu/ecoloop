## 2025-02-18 - [Lazy Load Images in Hidden Tabs]
**Learning:** Client-side JavaScript routing in this PHP app hides tabs by default, but index.php renders all HTML content (including hidden sections and their nested media) upfront on the initial page load. This causes eager loading bottlenecks.
**Action:** Always add `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
