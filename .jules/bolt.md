## 2024-05-22 - Eager Loading in Hidden Tabs
**Learning:** EcoLoop's client-side routing hides tabs by default, meaning `index.php` renders all HTML content (including hidden sections and their nested media like images and external API calls) on the initial page load.
**Action:** Add `loading="lazy"` to media elements within hidden sections to defer loading until they become visible, mitigating eager loading bottlenecks.
