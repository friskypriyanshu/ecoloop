## 2024-05-18 - [Add lazy loading to hidden tab images]
**Learning:** EcoLoop's client-side routing hides tabs by default, meaning index.php renders all HTML content upfront. Eager loading bottlenecks occur due to external API calls (QR codes) and media elements within hidden sections.
**Action:** Mitigate eager loading bottlenecks by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
