## 2026-06-02 - Eager Loading with Client-Side Routing
**Learning:** In applications using client-side routing to hide/show tabs (where all HTML content is rendered initially by index.php), media elements in hidden tabs are eagerly loaded by default, creating an unnecessary initial load bottleneck.
**Action:** Always add `loading="lazy"` to media elements (images, external API calls rendered via tags) within conditionally hidden UI sections to defer loading until the elements become visible via routing.
