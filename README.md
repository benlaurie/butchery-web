# Welland Venison & Butchery website

A static two-page site. It has no build step: open `index.html` in a browser, or serve the folder with any static host.

```
index.html          home page
recipes.html        "A Guide to Cooking Venison"
css/styles.css      all styling (colours and fonts are set at the top)
js/main.js          mobile menu toggle and footer year
assets/favicon.svg  stag icon
assets/img/         artwork cropped from the reference images
reference/          the flyer, sign and price board mock-ups the client supplied
```

Fonts come from Google Fonts: UnifrakturMaguntia (blackletter, as on the flyer), Libre Baskerville (serif capitals, as on the sign) and EB Garamond (body text).

## Before launch

- **Photos.** Everything in `assets/img/` was cropped from the mock-ups in `reference/`. The crops are low resolution, and they show artwork, not the shop's own stock. Replace them with real photographs at the same names: the deer and meat images at least 1600px wide, and the stag at least 800px.
- **Copy.** The card text, venison cuts and "about" lines were written for this draft. The owner should check that they match what the shop actually sells.
- **Recipe photos.** Each cut on `recipes.html` has a green photo slot showing a cooking icon. To add a photo, swap the slot's `<div class="cut-card__placeholder">` for an `<img>`; the comment above section 1 shows how. The photos in the original ChatGPT draft came from other websites, so don't reuse them.
- **Prices.** The price list is the `#prices` section of `index.html`. Each price is one table row; keep the unit (`per kg`, `per pack of 4`) in its own `<span class="price__unit">`. The prices were copied from `reference/price-list.png`, so check that they are current before launch.
- **Shared header and footer.** Each page has its own copy of the header, footer and icon set. A change to one must be made on both pages.
- **Missing details.** The page has no address, opening hours, email, map or social links yet. The phone number is the only contact.
