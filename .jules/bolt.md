## 2024-05-22 - Eager Loading in Client-Side Routed Hidden Tabs
**Learning:** EcoLoop uses client-side routing that renders all tab content (including external API calls and images) upfront. This causes all media in hidden tabs to eagerly load, creating a massive initial page load bottleneck.
**Action:** Always verify if client-side rendered hidden sections contain eagerly loaded media, and defer them using the `loading="lazy"` attribute.
