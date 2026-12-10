# Shilpify Packaging: website

Static website (HTML, CSS, JS) for **Shilpify Packaging**, a paper packaging maker from Rajkot, Gujarat. Live domain: https://shilpify.in

## Structure
- `index.html`, `about.html`, `products.html`, `industries.html`, `contact.html`, `404.html`
- `products/`: 5 category pages and 20 product pages
- `export.html`, `markets/`: export page and six regional market pages
- `guides.html`, `guides/`: packaging guides
- `corrugated-box-manufacturer-rajkot.html`, `packaging-box-manufacturer-india.html`, `ecommerce-packaging-india.html`, `box-size-calculator.html`: landing pages and tool
- `assets/css/style.css`: all styles (Shilpify kraft theme at the end of the file)
- `assets/js/main.js`: mobile menu, animations, quote form, calculators
- `assets/img/`: images. Logos: `shilpify-logo.svg` (colour), `shilpify-logo-light.svg` (on dark), `shilpify-logo-black.svg` (one colour), `shilpify-mark.svg` (emblem only)
- `sitemap.xml`, `robots.txt`, `site.webmanifest`, `CNAME`: SEO and hosting files

The pages are plain HTML. Edit them directly; there is no build step.

## Contact details
Phone/WhatsApp: `+91 90169 99061` (links use `919016999061`). Email: `sales@shilpify.in` (Zoho Mail).

## Hosting (GitHub Pages)
1. Push this folder to a new GitHub repository and enable Pages on the `main` branch.
2. Custom domain: `shilpify.in` (already in `CNAME`).
3. DNS at the domain provider: A records for `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; CNAME `www` → `<username>.github.io`.
4. Tick "Enforce HTTPS".

## Quote form
The form posts to FormSubmit at sales@shilpify.in. The first submission sends an activation email to that inbox. Click the link in it once to start receiving enquiries.

## Photo credits
- Paper carry bags photo: "Bolsas de asa plana" by Bolsapubli, CC BY-SA 3.0, via Wikimedia Commons.
- Product photos in `assets/img/products/`: Pexels (free licence, https://www.pexels.com/license/).
- `assets/img/paper-packaging-warehouse.jpg`: "Warehouse Cardboard Stacks", StockCake (AI-generated, free for commercial use; https://stockcake.com/i/warehouse-cardboard-stacks_256046_50171).
- `assets/img/packaging-factory-hall.jpg`: "Warehouse Cardboard Stacks", StockCake (AI-generated, free for commercial use).
- `assets/img/export-cartons-forklift.jpg`: "Warehouse Pallet Cargo", StockCake (AI-generated, free for commercial use).
- `assets/img/corrugated-box-open.jpg`: "Brown Cardboard Box on White Table", Pexels (https://www.pexels.com/photo/9594423/).

## Lead tracking

All tracking lives at the top of `assets/js/main.js`. GA4 property "shilpify.in" (ID G-67QM4H0YJ2, in its own "Shilpify Packaging" Analytics account) is set in `ANALYTICS`; a Microsoft Clarity ID can be added there too. Analytics only loads on shilpify.in, so local test visits are not counted.

Events sent to GA4 (each carries `page_path`, `page_name` and, for clicks, `link_location` such as hero, mobile_bar, floating_button, closing_band, header, footer):

| Event | When |
|---|---|
| `whatsapp_click` | Any WhatsApp button or link |
| `phone_click` / `email_click` | Phone or email links |
| `quote_button_click` | Any "Get a quote" button or Contact link |
| `form_start` | Visitor starts filling the quote form |
| `quote_form_attempt` | Visitor pressed Send with valid details (counted even if they leave while it sends) |
| `quote_form_submit` | Quote form sent successfully |
| `form_error` | Form blocked (no email or phone) or failed to send |

In GA4, mark `whatsapp_click`, `phone_click` and `quote_form_submit` as key events.

Each quote email also includes the page it was sent from, the visitor's traffic source, their first visit (source and landing page) and the pages they viewed. WhatsApp chats open with the page name the visitor was reading.

Add `?debug_tracking=1` to any URL to see events in the browser console.
