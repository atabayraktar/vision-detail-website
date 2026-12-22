# Vision Detail

Website for Vision Detail, the official Turkish distributor of ChemicalWorkz car care products.

**Live:** https://visiondetail.com.tr

## What's in it

- Glass-style design with light and dark theme
- Hero slider and category slider
- Product catalogue with search, filters, sorting, stock filter and pagination
- Product pages with gallery, lightbox, variants and related products
- About ChemicalWorkz section and a polishing banner
- Promo card and a floating WhatsApp button
- Turkish, German and English
- SEO: sitemap and robots generated at build time

## Tech stack

| | |
|---|---|
| Framework | Next.js 14 (Pages Router), React 18 |
| Styling | Sass (SCSS) |
| Scrolling | Lenis |
| Hosting | Firebase Hosting (static export) |
| Tooling | Claude Code |

## Running it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build   # static output: out/
firebase deploy
```

Products live in `src/data/products.js`, components in `src/components/`, build scripts in `scripts/`.
