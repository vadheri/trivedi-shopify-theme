# Trivedi.io – Shopify theme (development)

Base: Shopify Dawn 16.2.0 (OS 2.0) + custom `tat-*` sections. Target store: **trivedi-development** (dev only).
Layout patterns follow tive.com; content/brand from trivedi.io and the Dishpuck D700 datasheet.

> Generated code: requires human review before any production use. Do not publish this theme on the live store without approval.

## Custom files
- `assets/tat.css`: all custom styles (loaded in `layout/theme.liquid`)
- `sections/tat-header.liquid`: utility bar, dropdown nav, **Book a Demo** CTA, mobile menu
- `sections/tat-footer.liquid`: newsletter (native customer form), brand block, 4 menu columns, legal menu
- `sections/tat-hero|tat-logo-strip|tat-stats|tat-feature-rows|tat-cards|tat-product-cards|tat-cta-band|tat-page-hero|tat-page-content|tat-spec-table|tat-demo-form`
- `snippets/tat-icon.liquid`: inline SVG icon set
- Templates: `index.json`, `product.dishpuck.json`, `page.book-demo|compatibility|service|support|raise-ticket|track-order|about.json`, `page.contact.json` (hero added)

## Setup in the dev store (in this order)
1. Upload theme ZIP (Online Store > Themes > Add theme > Upload). Leave it **unpublished**; use Preview.
2. Create menus from `setup/menus.json` (handles must match: main-menu, utility-menu, footer-shop, footer-services, footer-resources, footer-support, footer-legal).
3. Create product from `setup/dishpuck-d700-product.json` as DRAFT, template suffix `dishpuck`.
4. Create pages and assign templates:
   | Page | Handle | Template |
   |---|---|---|
   | Book a Demo | book-demo | page.book-demo |
   | Compatibility | compatibility | page.compatibility |
   | Software / Calibration Services / Cloud Support | software / calibration-services / cloud-support | page.service |
   | Support | support | page.support |
   | Raise a Ticket | raise-ticket | page.raise-ticket |
   | Track Order | track-order | page.track-order |
   | About Us | about-us | page.about |
   | Contact | contact | page.contact |
   | Cookie Policy | cookie-policy | page |
5. Create blogs: `blog`, `case-studies`, `news`. Policies: Settings > Policies (privacy, terms, refund).
6. URL redirects so sitemap URLs work: /about-us→/pages/about-us, /contact→/pages/contact, /book-demo→/pages/book-demo, /compatibility→/pages/compatibility, /support→/pages/support, /support/raise-ticket→/pages/raise-ticket, /support/track-order→/pages/track-order, /services/software→/pages/software, /services/calibration-services→/pages/calibration-services, /services/cloud-support→/pages/cloud-support, /blog→/blogs/blog, /case-studies→/blogs/case-studies, /news→/blogs/news, /product/dishpuck→/products/dishpuck-d700, /privacy-policy→/policies/privacy-policy, /terms-and-conditions→/policies/terms-of-service, /return-and-refund-policy→/policies/refund-policy, /cookie-policy→/pages/cookie-policy.

## Security notes
- No API keys or secrets in the theme. Forms use Shopify's native contact/customer forms (built-in bot protection); submissions go to the store's contact email.
- No third-party scripts loaded. Social links only render if set in Theme settings.
