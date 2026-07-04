## 2026-07-04 - Eager Loading Bottlenecks in Client-Side Routing
**Learning:** In applications using client-side routing to hide/show tabs (where all HTML content is rendered on initial page load), nested media elements and external API calls in hidden sections are eagerly loaded, causing bottlenecks.
**Action:** Add `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
