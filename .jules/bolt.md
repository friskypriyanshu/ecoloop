## 2024-06-08 - [Optimize Image Loading in Hidden Tabs]
**Learning:** [The application's client-side routing architecture initially renders all hidden tabs, causing an eager loading bottleneck for off-screen media elements.]
**Action:** [Mitigate the bottleneck by adding `loading="lazy"` attributes to all `<img>` tags in the main view files (e.g., `index.php`, `admin.php`, `factory_dashboard.php`).]
