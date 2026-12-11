# Agent log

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
