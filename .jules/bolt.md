## 2026-05-28 - Eager Loading in Hidden Tabs
**Learning:** EcoLoop's index.php renders all HTML for hidden tabs on initial load, causing eager fetching of all nested media (QR codes, marketplace images).
**Action:** Always add loading="lazy" to media elements within hidden sections to mitigate this bottleneck.
