## 2023-10-25 - Eager Loading in Client-Side Routing
**Learning:** In applications using client-side routing to switch between tabs (like EcoLoop), all tab content is rendered in the DOM upfront. Media elements inside hidden tabs will load immediately, causing a performance bottleneck.
**Action:** Always add `loading="lazy"` to media elements (images, iframes) inside hidden sections or lists to defer loading until the elements become visible to the user.
