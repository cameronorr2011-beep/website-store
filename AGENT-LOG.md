# Agent log

## 2026-12-13 — the three shop links leave the store header and bar

- The header's Algae dropdown and its Culture kits link are gone. The nav is
  now Blends, Store, Articles, About and the cart.
- The shop bar keeps `Shop` (to https://orrbiologicals.com/store) and
  `All three on one page →`; the Algae, Nutrient media and Culture kits links
  are gone.
- The footer's `Live algae, all strains`, `f/2 nutrient media`, `Microalgae
  culture kit` and `Strain list` links are gone.
- The page's sections, prices, products and cart are unchanged.
- The bar's label is now “Shop”, and the unused `.nav-drop` dropdown CSS is gone.

## 2026-12-13 — the shop bar points at the one store page

- The main site has one store page with all three groups at
  https://orrbiologicals.com/store. This store stays behind it as
  the cart and checkout.
- `index.html`: the shop bar's `Shop` label is a link to `/store`,
  and its right-hand link reads `All three on one page →` and goes
  there too. The section links still jump inside this page.
- The footer lists `One page — algae, media and kits`, same URL.
- No product, price or cart change; no CSS change, so the asset
  version stays `20261211a`.
- Checked on the local clone at 1440 and 390.
## 2026-12-11 — cookie choice, opt-out by default

### What changed

- `assets/consent.js`: a byte-identical copy of the main site's
  `js/consent.js`. It runs synchronously in `<head>` before `store.js`, so the
  gate exists before any other script. It reads and writes the store-origin
  `ob-cookie-consent` record; the choice is remembered for 365 days on this
  origin.
- `index.html`: the consent script sits after `<meta charset>` with
  `data-privacy="https://orrbiologicals.com/privacy#cookies"`. The footer now
  has Privacy and Cookie settings links. Cookie settings opens the same bar.
- `Blends/index.html`: a 761-byte noindex redirect to `/#blends` carries the
  same gate before its inline redirect. It has no header, footer or cart.
- Before a choice, only the store cart key (`orr-biologicals-store-v1`) and
  the choice record can use storage. The checkout is a mailto form and stores
  nothing. Optional records are blocked; Reject clears them.
- The bar uses the store's Questrial font and monochrome/live-green palette.
  It is fixed at the bottom: 119 px high at 390 px, 70 px at 1440 px. It does
  not cover the header or the cart and creates no sideways scroll. Reject and
  Accept are equal 44 px buttons on the first layer.
- The asset URL is `?v=20261211d`.

### Checks

- The store was served locally and checked at 390 and 1440 px. The bar does
  not overlap the header or the `Cart 0` button; the page has no sideways
  scroll.
- Adding the f/2 bottle before a choice writes only
  `orr-biologicals-store-v1`; the badge shows `Cart 1`, the drawer opens, and
  `document.cookie` is empty.
- Ignore: no consent record, no optional key, a test gated script does not
  run, the bar stays.
- Reject: record `choice: "reject"`, bar gone, the cart is kept, the test key
  is removed, no cookie. Reload keeps the cart and hides the bar.
- Footer link: reopens the bar with "Current choice: Rejected" and Close.
  Accept then stores `choice: "accept"`, hides the bar, runs a test gated
  script and allows an optional key. No cookie at any point.
- There is no test suite in this repo. The main repo's tests and build pass.

### Deployed

- Store `main` on GitHub. Hostinger builds it. The exact commit id is in the
  final report for this job.

### Still open

- Google Fonts is still a third-party font request. It sets no cookies.
- No real analytics service is installed; the gate is tested with a synthetic
  gated script.

## 2026-12-11 — f/2 nutrient media, shop bar, deployed

### Nutrient media product

- `index.html`: a third product card, `id="media"`, in the shelf grid next to
  Nannochloropsis, T-Iso and the kit. One litre of 500× liquid f/2 concentrate,
  dosed at 2 mL per litre, so one bottle treats about 500 litres. Price $24.
  The card uses the existing `.prod` markup, quantity stepper and "Add to cart"
  button, so the existing cart and checkout code is unchanged.
- `assets/store.js`: `media` added to `CATALOG` (kind `media`), to
  `isValidLine`, to `unitPrice` ($24.00) and to `variantLabel`
  ("1 L · 500× f/2 concentrate"). No existing price changed.
- `index.html` JSON-LD: `numberOfItems` 4 and the f/2 product added.
- The order desk summary now lists "f/2 media $24 · 1 L, 500×".
- The page title, meta description and hero lead now name the f/2 media, so
  the store's own summary matches the shelf.

### The f/2 picture is a drawing

- `assets/images/f2-concentrate.svg`: a small line drawing of a one-litre
  bottle, a sample vial and a measuring cylinder, in the store's dark panel and
  live green. It is a drawing, not a photograph of the shipped bottle, and the
  shelf note says so. A drawing was chosen over a stock photo because there is
  no photograph of the real bottle yet.
- The cart thumbnail uses the same file.

### Shop bar

- `index.html`: a `.store-bar` strip under the header with Algae (#shelf),
  Nutrient media (#media), Culture kits (#kit) and a link back to
  https://orrbiologicals.com/. The header's Algae menu and Culture kits link
  now stay inside the store.
- `assets/store.css`: `.store-bar` styles, plus a fix so the ghost button on
  the dark hero ("Build the kit") has visible light text.
- The stylesheet and the cart script are cached for a week at their URL, so
  `index.html` now asks for `store.css?v=20261211a` and
  `store.js?v=20261211a`. A returning browser fetches both again.

### Deployed

- `main` on GitHub: `ab09080` (cart catalogue), `de82632` (shop bar styles),
  `af3e7f4` (the drawing and the cart thumbnail), `d786688` (the shelf card,
  the shop bar, the structured data, the title and the lead), `461f6fc` (the
  asset versions), and this log.
- The push from the workspace failed on credentials, so the same files were
  committed to `main` with the GitHub app. The blob hashes of `index.html`,
  `store.js`, `store.css` and the drawing match the workspace files.
- Hostinger deployed `main`; the live pages were checked after that.

### Checks

- Live at https://store.orrbiologicals.com, 1440 px and 390 px:
  - the shop bar shows Algae, Nutrient media, Culture kits and the way back;
  - `#shelf`, `#media` and `#kit` each land on their section;
  - the f/2 card shows $24 and adds one line at $24.00 to the cart;
  - the page is 375 px wide at a 390 px viewport, so there is no sideways
    scroll.
- No test suite exists in this repo.
