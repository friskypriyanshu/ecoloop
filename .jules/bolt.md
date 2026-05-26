## 2024-05-24 - Eager Loading in Hidden Client-Side Routed Tabs
**Learning:** EcoLoop uses client-side JavaScript routing to show/hide sections (e.g., `#marketplace`), meaning all HTML content for hidden tabs is rendered and requested on initial page load in `index.php`. This causes a performance bottleneck as images and resources for hidden sections are downloaded eagerly.
**Action:** Always add `loading="lazy"` to media elements (like `<img>`) within these hidden sections to defer their loading until they actually become visible.
