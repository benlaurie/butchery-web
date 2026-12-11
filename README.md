# Welland Venison & Butchery website

A static site in two styles. Neither needs a build step: open the HTML in a browser, or serve the folder with any static host.

- **Traditional** (`index.html`, `recipes.html`): follows the client's sign, flyer and price board, with racing green, gold, blackletter and wood grain.
- **Modern** (`modern/index.html`, `modern/recipes.html`): an editorial take with a warm off-white background, ink-black text, a venison-red accent and Fraunces + DM Sans type. It has the same content and prices.

Both versions use the images in `assets/` and the script in `js/main.js`. Each has its own stylesheet.

```
index.html          home page
recipes.html        "A Guide to Cooking Venison"
modern/             modern version: index.html, recipes.html, css/modern.css
css/styles.css      all styling (colours and fonts are set at the top)
js/main.js          mobile menu toggle and footer year
assets/favicon.svg  stag icon
assets/img/         artwork cropped from the reference images, plus three Unsplash photos
reference/          the flyer, sign and price board mock-ups the client supplied
```

Fonts come from Google Fonts: UnifrakturMaguntia (blackletter, as on the flyer), Libre Baskerville (serif capitals, as on the sign) and EB Garamond (body text).

## Before launch

- **Photos.** Most of `assets/img/` was cropped from the mock-ups in `reference/`. The crops are low resolution, and they show artwork, not the shop's own stock. Replace them with real photographs at the same names: the deer and meat images at least 1600px wide, and the stag at least 800px.
- **Unsplash photos.** The modern version's three photos are free stock from Unsplash, under the [Unsplash License](https://unsplash.com/license). It allows commercial use, and credit isn't required, but it is appreciated. The modern home page credits the photographers in the footer. If you swap a photo, update that line:
  - `butcher-cutting.jpg`: Kyle Mackie, https://unsplash.com/photos/xOVDJ3hUjvw (home page hero)
  - `red-deer-stag.jpg`: Yuya Yoshioka, https://unsplash.com/photos/0U1TsyC7RZE
  - `roe-deer.jpg`: Filip Kvasnak, https://unsplash.com/photos/1VdflMWHYUw

  The other deer photos there are mostly of American species: white-tailed deer, mule deer and elk. Red, roe and fallow deer look right for a British shop. Most of the free meat photos show marbled beef, which looks nothing like lean venison. The hero photo isn't of the shop's own meat either, so a photo of their own counter would be better still.
- **Copy.** The card text, venison cuts and "about" lines were written for this draft. The owner should check that they match what the shop actually sells.
- **Recipe photos.** Each cut on `recipes.html` has a green photo slot showing a cooking icon. To add a photo, swap the slot's `<div class="cut-card__placeholder">` for an `<img>`; the comment above section 1 shows how. The photos in the original ChatGPT draft came from other websites, so don't reuse them.
- **Prices.** The price list is the `#prices` section of `index.html` (and of `modern/index.html`: update both while both versions exist). Each price is one table row; keep the unit (`per kg`, `per pack of 4`) in its own `<span class="price__unit">`. The prices were copied from `reference/price-list.png`, so check that they are current before launch.
- **Shared header and footer.** Each page has its own copy of the header, footer and icon set. A change to one must be made on every page of that version.
- **Missing details.** The page has no address, opening hours, email, map or social links yet. The phone number is the only contact.
