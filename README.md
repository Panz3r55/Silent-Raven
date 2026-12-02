# Bryant Creative website

Site for Bryant Creative, a studio that builds websites, brand identities, photography, SEO and AI solutions for local businesses. AI drafts fast. People make it yours.

The home page tells the story. The five services are told as chapters, each with its own page that shows the work.

Live at https://silent-raven.vercel.app (the repository and Vercel project keep their original names).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `services/<chapter>/index.html` | The five chapter pages: `web-development`, `brand-identity`, `photography`, `seo`, `ai-solutions` |
| `assets/site.css` | One stylesheet for every page |
| `sitemap.xml`, `robots.txt` | Help search engines find every page |

No build step, no framework. Any static host works. Pages use root paths like `/assets/site.css`, so preview them through a local server (for example `python3 -m http.server`) rather than opening the file directly.

## Design

- **Colors:** black `#0A0A0A` and off-white `#F7F7F5`, with a gray `#9C9C9A` for secondary text. Sections with the `invert` class flip to white. All colors are CSS variables at the top of `assets/site.css`.
- **Fonts (Google Fonts):** Bebas Neue for every headline and the wordmark, Inter for everything else.
- **Hero:** BRYANT CREATIVE in Bebas Neue, sized by a small script to fill the page width edge to edge.
- **Layout:** a 12-column feel with hairline rules, square buttons and numbered sections.

## Home page sections

1. Hero: the wordmark, the one-line offer and two buttons
2. Statement
3. The work: five chapters, each linking to its own page
4. Approach
5. Process
6. Proof
7. Questions
8. Contact form

## Chapter pages

Each chapter page has a header with a chapter progress bar, the work (case studies or a photo gallery), what is included, the steps, two questions, a call to action and links to the previous and next chapter. Every "Get a quote" button links to `/?service=<chapter>#contact`, which opens the home page form with that service already chosen.

## Still to do

- **Fill the portfolio slots.** Each chapter page has placeholder projects, shown with dashed underlines and marked in the code with `PORTFOLIO SLOT` comments. Swap in real project names, images (put them in `assets/work/`) and the three story beats: before, what we did, after.
- **Connect the contact form to an inbox.** It is in preview mode and sends nothing. The thank-you message says so.
- If the site moves to a custom domain, update the canonical and `og:` URLs marked `DEPLOY STEP` on every page, plus `sitemap.xml` and `robots.txt`.

The Silent Raven version of the site (the raven video hero) is in this repository's history.
