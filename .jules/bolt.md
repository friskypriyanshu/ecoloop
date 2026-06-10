## 2024-05-24 - Defer loading hidden media elements
**Learning:** The application uses client-side JavaScript routing, meaning `index.php` renders all HTML content upfront (including hidden sections and nested media). This causes an eager loading bottleneck because images in hidden tabs block or delay the initial load.
**Action:** Always add `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
