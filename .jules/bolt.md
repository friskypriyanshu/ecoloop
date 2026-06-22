## 2024-05-18 - Eager Loading Bottleneck in Hidden Tabs
**Learning:** In client-side routed PHP applications like EcoLoop where all tabs (and their media) are rendered upfront but hidden via CSS, eager loading images in non-active tabs causes significant initial load bottlenecks.
**Action:** Always add `loading="lazy"` to media elements (images, iframes) inside hidden or below-the-fold UI components to defer loading until they become visible, preserving the speed of the initial page load.
