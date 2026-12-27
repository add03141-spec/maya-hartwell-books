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

## ASIN replacement procedure (placeholder → live)

Buy buttons currently use placeholder ASINs:

- `YOUR_ASIN_1` = Book 1, Anti-Inflammatory
- `YOUR_ASIN_2` = Book 2, High-Protein
- `YOUR_ASIN_3` = Book 3, Heart-Healthy

When 張德明 provides the real 10-character ASINs (after KDP status shows Live):

1. Replace every occurrence across the whole site:
   `grep -rl 'YOUR_ASIN_1' .` then substitute the real ASIN; same for `YOUR_ASIN_2`.
   Occurrences: `index.html` (1 each), `books/anti-inflammatory-air-fryer-cookbook.html`
   (YOUR_ASIN_1 ×2), `books/high-protein-air-fryer-cookbook.html` (YOUR_ASIN_2 ×2),
   `books/heart-healthy-air-fryer.html` (YOUR_ASIN_3 ×2).
2. Verify: `grep -rn 'YOUR_ASIN' .` returns nothing; every Amazon link matches
   `https://www.amazon.com/dp/<ASIN>?tag=01zheming20-20` with the sponsored attributes.
3. Push the full snapshot to `main` (snapshot-push procedure), record commit SHA in the
   adjacent sync record, then spot-check the live pages return HTTP 200 with the new links.
4. Update this section to record the live ASINs and date; remove placeholder wording
   from README if present.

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
