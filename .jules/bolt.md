## 2024-05-18 - [Add lazy loading to hidden tab images]
**Learning:** EcoLoop's client-side routing hides tabs by default, but index.php still renders all content initially. Images in hidden tabs cause eager loading bottlenecks on initial page load.
**Action:** Always add loading="lazy" to images in hidden tabs like #dashboard and #marketplace to defer loading.
