## 2024-05-24 - [Eager Loading Hidden Images]
**Learning:** The application uses client-side routing and hides tabs by default. Consequently, all images inside hidden tabs (like the Marketplace items and Dashboard QR codes) are eagerly loaded by the browser on the initial render of `index.php`, blocking the main thread and wasting bandwidth.
**Action:** Always add `loading="lazy"` to images (and other media like iframes) that are contained within initially hidden tabs in this architecture to defer loading until the user actually navigates to them.
