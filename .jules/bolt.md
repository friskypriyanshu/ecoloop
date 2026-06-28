## 2024-05-24 - [Eager Loading in Hidden Tabs]
**Learning:** In client-side routed apps where index.php renders all content (including hidden tabs) upfront, external resources (like QR codes via API) and marketplace images inside hidden sections block initial page rendering.
**Action:** Use `loading="lazy"` on images within hidden tabs to defer their loading until they become visible, speeding up the initial page load.
