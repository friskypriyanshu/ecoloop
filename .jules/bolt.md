## 2024-05-14 - [Eager Loading Bottlenecks in Hidden Tabs]
**Learning:** In this application architecture, client-side routing is used to hide tabs, meaning `index.php` renders all HTML content (including hidden sections and their nested media like images and external API calls) upfront. This causes eager loading of potentially unnecessary assets on initial load.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements within sections that are hidden by default, deferring loading until they become visible.
