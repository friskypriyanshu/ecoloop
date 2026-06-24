## 2024-05-24 - Client-Side Routing Eager Loading
**Learning:** EcoLoop uses client-side routing to hide/show tabs, meaning `index.php` renders all HTML content (including hidden sections and their nested media) on the initial page load. This causes eager loading of off-screen images.
**Action:** Always add `loading="lazy"` to media elements (like images and external API calls) within hidden sections to defer loading until they become visible.
