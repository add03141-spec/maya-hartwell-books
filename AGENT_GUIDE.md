# AGENT_GUIDE — maya-hartwell-books

Author site for Maya Hartwell (pen name; never claim professional credentials such as
nutritionist/dietitian/doctor) and The 30-Minute Healthy Air Fryer Series.
Read this file fully before editing.

## Iron rules

- Zero-build static only: HTML5/CSS3/vanilla JS, relative paths. No frameworks, no build step.
- No `<img>` tags and no external product/book-cover images. Book covers are CSS
  (`.book-cover`, `.cover-green`, `.cover-navy`, `.cover-burgundy` in `css/style.css`); icons are inline SVG.
- No hard-coded dollar amounts anywhere. Price tiers only: `$ Budget`, `$$ Mid-Range`,
  `$$$ Premium`.
- Every Amazon link: `https://www.amazon.com/dp/<ASIN>?tag=01zheming20-20` with
  `target="_blank" rel="nofollow sponsored noopener"`.
- Disclosure sentence, exact wording, on every page (top bar + footer):
  `As an Amazon Associate I earn from qualifying purchases.`
- Health claims stay conservative ("may help support…"); no cure/fat-loss guarantees.
- Contact email: add03141@gmail.com. Sister site link: Kettle & Skillet
  (https://add03141-spec.github.io/kettle-and-skillet-reviews/).
- Google verification file `google112a2b768178bf14.html` is live (pushed 2026-12-27,
  GSC ownership verified, sitemap submitted); never touch or remove it.
- Canonical, OG tags, and JSON-LD (WebSite/Book/AboutPage) on every page; no fake ratings.

## ASIN status

- Book 1, Anti-Inflammatory: `B0HXZWSZGL` — Live on KDP 2026-12-28, links updated
  (index.html ×1, book page ×2).
- Book 2, High-Protein: `B0HXZRR8J3` — Live on KDP 2026-12-28, links updated
  (index.html ×1, book page ×2).
- Book 3, Heart-Healthy: placeholder `YOUR_ASIN_3` (index.html ×1, book page ×2) —
  still In review on KDP as of 2026-12-28; replace every occurrence with the real
  ASIN once Live, then verify no `YOUR_ASIN` remains site-wide.

## Site structure

- `index.html` — author intro, series, three book cards, Kettle & Skillet cross-link
- `books/anti-inflammatory-air-fryer-cookbook.html` — Book 1 page
- `books/high-protein-air-fryer-cookbook.html` — Book 2 page
- `books/heart-healthy-air-fryer.html` — Book 3 page
- `about.html`, `privacy.html`
- `css/style.css`, `js/main.js`, `favicon.svg`, `robots.txt`, `sitemap.xml` (6 URLs)

New book = new `books/*.html` page (copy an existing book page), card on `index.html`,
nav/footer links, sitemap entry, JSON-LD Book schema. Keep counts in sync.

## Verification checklist

- [ ] `<img` count = 0 site-wide
- [ ] `$[0-9]` count = 0 (placeholder ASINs excepted until replaced)
- [ ] Disclosure sentence present on every page (top bar + footer = 2 per page;
      privacy page has it in body + top bar + footer = 3)
- [ ] Every Amazon link carries tag + `target="_blank" rel="nofollow sponsored noopener"`
- [ ] JSON-LD parses on every page; canonical/OG present
- [ ] `node --check js/main.js` passes; local preview serves all pages HTTP 200
- [ ] sitemap.xml URL count matches public pages
