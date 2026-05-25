## 2024-05-15 - [Lazy Loading Images in Single-Page Applications]
**Learning:** EcoLoop's architecture renders all HTML tabs upfront (`index.php`) and hides them via client-side JavaScript. This eager loading causes all images (like marketplace items and QR codes) in hidden tabs to be requested concurrently on initial page load, creating a significant bottleneck.
**Action:** Always add `loading="lazy"` to images (and consider similar deferred loading for external API calls/iframes) within sections of the UI that are hidden on initial load to defer network requests until they become visible.
