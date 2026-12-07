# SpineCorteks

Maja, this repository is the live storefront at <https://spinecorteks.github.io>. It is a preview archive of industrial silver jewellery. Names, prices, and photographs on the site are placeholders. Checkout is not connected, and the site does not take payment.

The files at the root of `main` are the published build. `index.html` is the homepage. This README is for the repository only.

## Run it locally

Local work happens in the Vite storefront project. Use Node.js 22 or newer.

```bash
npm install
npm run dev
```

The dev server listens on `0.0.0.0:5173`. Open <http://localhost:5173>.

## Publish a change

From that same project, with Vite `base` set to `/` and the router basename set to `/`:

```bash
npm run build
```

`npm run build` typechecks and writes `dist/`. The build also writes `404.html` as a copy of `index.html`, and an empty `.nojekyll`.

Copy the contents of `dist/` to the root of this repository and push `main`. The built files stay at the repo root, including:

- `index.html`
- `404.html`
- `.nojekyll`
- `assets/`, `images/`, `textures/`, and `favicon.svg`

`404.html` is what opens `/shop`, `/faq`, and `/contact` on GitHub Pages. `.nojekyll` keeps GitHub Pages from running Jekyll on the site. Leaving those files at the root is what keeps <https://spinecorteks.github.io> working.

## Edit the catalogue, FAQ, and contact details

In the storefront project:

- `src/data/products.ts` — catalogue entries: names, placeholder prices, categories, descriptions, and which photographs each piece uses.
- `src/data/crops.ts` and `public/images/` — photograph files, size, and alt text. Keep the images in WebP.
- `src/data/faq.ts` — FAQ questions and answers.
- `src/data/brand.ts` — site name, currency, Instagram handle, and the contact email shown on the site.

Amounts in `products.ts` are placeholders, not a price list. The catalogue does not record stock. No payment provider is connected. The bag stays in the browser under `spinecorteks-cart`. The contact form checks the note in the browser and does not send it. The email in `brand.ts` is a placeholder, not a monitored inbox.
