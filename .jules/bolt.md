
## 2024-05-24 - [Lazy Loading in Client-Side Routing]
**Learning:** Client-side routing that hides tabs via `display: none` causes eager loading of all media on the initial page load, leading to performance bottlenecks.
**Action:** Mitigate this by adding `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
