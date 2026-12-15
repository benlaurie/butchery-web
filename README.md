# Welland Venison & Butchery website

A static site in two styles, in `public/`. Neither needs a build step: open the HTML in a browser, or serve `public/` with any static host.

- **Traditional** (`public/index.html`, `public/recipes.html`): follows the client's sign, flyer and price board, with racing green, gold, blackletter and wood grain.
- **Modern** (`public/modern/index.html`, `public/modern/recipes.html`): an editorial take with a warm off-white background, ink-black text, a venison-red accent and Fraunces + DM Sans type. It has the same content and prices.

Both versions use the images in `public/assets/` and the script in `public/js/main.js`. Each has its own stylesheet.

```
public/                    everything the website serves
  index.html               home page
  recipes.html             "A Guide to Cooking Venison"
  modern/                  modern version: index.html, recipes.html, css/modern.css
  css/styles.css           traditional styling (colours and fonts are set at the top)
  js/main.js               mobile menu toggle and footer year
  assets/favicon.svg       stag icon
  assets/img/              artwork cropped from the reference images, plus three Unsplash photos
  _headers, robots.txt     keep search engines off the staging site
reference/                 the flyer, sign and price board mock-ups the client supplied (not served)
wrangler.toml              Cloudflare Worker config for the staging site
```

## Staging site

The site deploys to Cloudflare as a Worker that serves `public/` as static files. Nothing outside `public/` is published.

- **Deploys.** In the Cloudflare dashboard, the Worker `butchery-web` is connected to this repo's GitHub `main` branch, with deploy command `npx wrangler deploy`. Every push to `main` deploys, so don't push work in progress.
- **Local preview.** `npx wrangler dev` serves the site at http://localhost:8787 exactly as Cloudflare will.
- **Addresses.** Cloudflare drops `.html`: `/recipes.html` redirects to `/recipes`, and `/modern/` is the modern home page.
- **Search engines.** Staging sends `X-Robots-Tag: noindex` (`public/_headers`) and a `robots.txt` that disallows everything. Remove both when the site goes live on the shop's own domain.

Fonts come from Google Fonts. The name and page titles copy the shop sign: Libre Baskerville Bold in spaced capitals, with "Venison & Butchery" in gold. Libre Baskerville also sets the other headings, and EB Garamond the body text. The flyer's blackletter was tried and dropped: in the Fraktur fonts the W reads as a B, and Cloister Black, which matches the flyer, still wasn't quite right.

## Before launch

- **Photos.** Most of `public/assets/img/` was cropped from the mock-ups in `reference/`. The crops are low resolution, and they show artwork, not the shop's own stock. Replace them with real photographs at the same names: the deer and meat images at least 1600px wide, and the stag at least 800px.
- **Unsplash photos.** The modern version's three photos are free stock from Unsplash, under the [Unsplash License](https://unsplash.com/license). It allows commercial use, and credit isn't required, but it is appreciated. The modern home page credits the photographers in the footer. If you swap a photo, update that line:
  - `butcher-cutting.jpg`: Kyle Mackie, https://unsplash.com/photos/xOVDJ3hUjvw (home page hero)
  - `red-deer-stag.jpg`: Yuya Yoshioka, https://unsplash.com/photos/0U1TsyC7RZE
  - `roe-deer.jpg`: Filip Kvasnak, https://unsplash.com/photos/1VdflMWHYUw

  The other deer photos there are mostly of American species: white-tailed deer, mule deer and elk. Red, roe and fallow deer look right for a British shop. Most of the free meat photos show marbled beef, which looks nothing like lean venison. The hero photo isn't of the shop's own meat either, so a photo of their own counter would be better still.
- **Copy.** The card text, venison cuts and "about" lines were written for this draft. The owner should check that they match what the shop actually sells. On both home pages, the deer management sections (Our Mission through "Concerned About Deer on Your Land?") are the owner's own text: keep it as written.
- **Recipe photos.** Each cut on `public/recipes.html` has a green photo slot showing a cooking icon. To add a photo, swap the slot's `<div class="cut-card__placeholder">` for an `<img>`; the comment above section 1 shows how. The photos in the original ChatGPT draft came from other websites, so don't reuse them.
- **Prices.** The price list is the `#prices` section of `public/index.html` (and of `public/modern/index.html`: update both while both versions exist). Each price is one table row; keep the unit (`per kg`, `per pack of 4`) in its own `<span class="price__unit">`. The prices were copied from `reference/price-list.png`, so check that they are current before launch.
- **Shared header and footer.** Each page has its own copy of the header, footer and icon set. A change to one must be made on every page of that version.
- **Missing details.** The page has no address, opening hours, email, map or social links yet. The phone number is the only contact.
