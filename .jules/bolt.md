## 2026-06-18 - Eager loading in hidden tabs
**Learning:** EcoLoop uses client-side routing, meaning all hidden tabs (like the marketplace) are rendered upfront. Images and API calls inside these tabs load eagerly, causing unnecessary performance bottlenecks on the initial load.
**Action:** Always add `loading="lazy"` to images or external API calls inside hidden tabs to defer their load until they become visible.
