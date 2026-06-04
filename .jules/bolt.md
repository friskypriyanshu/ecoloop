## 2024-06-04 - Native Image Lazy Loading Optimization
**Learning:** In client-side routed PHP applications like EcoLoop where `index.php` renders all hidden tab content upfront, large external images (like API-generated QR codes) and user-uploaded media within these hidden tabs cause significant eager loading bottlenecks on initial page load.
**Action:** Always add `loading="lazy"` to `<img>` elements, especially those located within initially hidden UI sections, to defer their loading until they become visible and prevent them from blocking the main thread during initial render.
