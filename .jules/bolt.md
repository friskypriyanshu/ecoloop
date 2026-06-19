## 2024-06-19 - Optimize Lazy Loading in Hidden Tabs
**Learning:** EcoLoop uses a client-side JavaScript router that hides and shows tabs (`.page`), meaning all HTML content (including media) in `index.php` is rendered and network requests are eagerly fired on the initial page load, even for sections that are not immediately visible.
**Action:** Always consider injecting `loading="lazy"` to `<img>` elements located in sections of the UI that are hidden on load (like `#dashboard` or `#marketplace`) to prevent unnecessary initial network payloads.
