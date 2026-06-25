## 2024-05-18 - [Lazy Loading in Hidden Tabs]
**Learning:** EcoLoop uses client-side routing that renders all hidden tab content (including images) in `index.php` upfront. This causes an eager loading bottleneck where the browser fetches media for tabs the user hasn't even clicked on yet.
**Action:** Always add `loading="lazy"` to `<img>` tags or other media elements within sections that are hidden by default to defer fetching until they are actually displayed.
