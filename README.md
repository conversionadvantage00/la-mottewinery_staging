# la-motte_staging

La Motte microsite, based on Sean's rebuild (his latest commit 29fff46, 25 Nov 2026) and updated from 26 Nov to 8 Dec 2026 to match the new la-motte.com.

Static site, no build step and no dependencies: open `index.html` or upload the folder to any host.

## What changed from Sean's rebuild
- Shop sections follow the order of the la-motte.com homepage (checked 8 Dec 2026): Wines, The Collector’s Club, Skincare & Scents, Home & Table, Art, Gifting. The hiking film, Experiences, On the Estate, Gallery and Contact stay where Sean had them.
- Removed: Wine Gift Catalogue and Curated Gifting (these products no longer exist on la-motte.com), and the old delivery notes (no longer stated on la-motte.com).
- The Collector’s Club section copies la-motte.com/collectors-club (checked 8 Dec 2026): invitation, R1250 per quarter, benefits and FAQ. It is linked from the hero index, menu and footer; Sean's top bar has no room for a tenth link below 1380px.
- Images: product, wine and art cards use la-motte.com's 4:5 frame. Photos that would lose more than 20% in their frame, and all popup photos, are shown whole on a blurred copy of themselves.
- Every product, artwork, experience and estate venue is taken from la-motte.com as it was on 8 Dec 2026: titles, prices, descriptions, wine details, sold-out status and images. Products are in the same order as their shop ("Newest to Oldest").
- Every card opens a popup with the full details. Buttons go to the exact page on la-motte.com (`/shop/products/...`, `/experiences/...`, `/on-the-estate/...`). Art uses "Contact the Curator", as on their site.
- Design, layout, fonts and scripts are Sean's, including his Lenis smooth scroll and parallax. Added: two buttons side by side in popups, product hover images, 4:5 product frames and uncropped popup photos.

## Files
- `index.html`: all content
- `assets/css/style.css`: design tokens at the top (colours, fonts)
- `assets/js/main.js`: smooth scroll, carousels, detail popup, gallery lightbox, menu, contact form
- `assets/js/lenis.min.js`: Lenis smooth scroll library (Sean's)
- `robots.txt`: keeps search engines off the staging site
- `assets/img/shop`, `assets/img/experiences`, `assets/img/estate`: current images from la-motte.com, as WebP
- `assets/img/`: hero, gallery, logos (from Sean's rebuild)
- `assets/video/`: the hiking experience film

## Notes
- Prices and stock were checked against la-motte.com on 8 Dec 2026 (products unchanged since 26 Nov; Experiences updated: Sip & Paint removed, five workshop titles now carry dates; Ateljee and Parshuis buttons, tabs and one Ateljee photo updated). They do not update automatically when La Motte changes their shop.
- To refresh, from the La Motte folder run, in order: `_rebuild-tools/fetch.py <raw>`, `scrape.py <raw>`, `images.py <raw> la-motte_staging`, `build.py <raw> _rebuild-tools/sean-index-29fff46.html la-motte_staging/index.html` (each with `python3 -I`).
- Fonts: Newsreader, Inter and Montserrat (Google Fonts), as Sean set them up. la-motte.com uses the licensed serif "anko".
- Contact form posts to the CA Microsites form (`FRYJHHEER0`) with the same reCAPTCHA key as before. The key must allow the domain this is hosted on.
