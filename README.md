> **Retired (December 2026).** Bryant Creative has merged into https://www.burkebryant.com. `vercel.json` forwards every address on creative.burkebryant.com to the matching place there: photos and the photo-use page keep working at their new addresses. The files below are kept for reference only.

# Bryant Creative website

Site for Bryant Creative, a studio that builds websites, brand identities, photography, SEO and AI solutions for local businesses. AI drafts fast. People make it yours.

The home page tells the story. The five services are told as chapters, each with its own page that shows the work.

Live at https://creative.burkebryant.com (the repository and Vercel project keep their original name, silent-raven).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `services/<chapter>/index.html` | The five chapter pages: `web-development`, `brand-identity`, `photography`, `seo`, `ai-solutions` |
| `assets/site.css` | One stylesheet for every page |
| `sitemap.xml`, `robots.txt` | Help search engines find every page |

No build step, no framework. Any static host works. Pages use root paths like `/assets/site.css`, so preview them through a local server (for example `python3 -m http.server`) rather than opening the file directly.

## Design

- **Colors:** a white page with black type. The only accent is a medium grey `#9A9A9A`, used for the second ribbon, highlights, hover states and the spinning badge. The palette is white, black and medium grey only. All colors are CSS variables at the top of `assets/site.css`.
- **Fonts (Google Fonts):** Anton for the hero wordmark, Bebas Neue for every headline, Courier Prime for small typewriter labels and buttons, Inter for body text.
- **Hero:** Burke's black and white portrait of a woman biting a vintage camera fills the hero edge to edge (`assets/hero-camera.jpg`, with a smaller `assets/hero-camera-900.jpg` for phones; give a new hero photo a new file name so browsers never show a cached old one). BRYANT CREATIVE in white Anton runs the full width across the bottom, on one line on wide screens and two on phones, over a soft dark fade. The crop keeps her eyes, the bite and the camera in view at every screen size.
- **Viewfinder:** on desktop (mouse only), the cursor over the hero turns into white focus brackets, a click flashes the hero white like a shutter, and the photo and the name drift at different speeds as the mouse moves. Touch screens skip all of it, and reduced-motion settings turn off the flash and the drift.
- **Fun bits:** two tilted ribbons that scroll in opposite directions, chapter names that tilt and highlight on hover, sticker cards, a spinning "Book a free call" badge, and pop-up shadows on buttons. Everything holds still for visitors who turn off motion.

## Home page sections

The home page is being rebuilt section by section. Right now it is the top menu, the hero, and the about section (`#about`): Burke's own words set in the hero's Anton, with each line sized by how loud it should be. CREATE. is the biggest, the three roles come next, and the connecting words are in medium grey.

The about section plays like a short film as you scroll. It pins to the screen and the scroll position drives the lines in and out (slide, wipe and zoom), in four beats: the roles, CREATE., the services, and the sign-off. Scrolling back up plays it in reverse. Each line's `data-in` and `data-out` set where in the scroll (0 to 1) it arrives and leaves. While CREATE. fills the screen, Burke's black and white portrait shows through the letters, framed on her eyes (`assets/create/pixie-right.jpg`). With reduced motion turned on, it shows as a still type poster instead. The old sections below the hero (ribbons, chapters, approach, process, proof, FAQ, contact form), the spinning badge and the footer were removed and can be brought back from git history.

After the story, a "A few brands I've worked with that you might recognize." section pins for a moment: the heading wipes in and the client logos rise in one by one as you scroll (Adventure Wagon, Fishpeople, Macy's, OROX, Portland Gear, Red Bull, Snow Peak, Peter Coppola, RAC, LA Fashion Week, VAYA; six then five on desktop, three across on phones). The logos live in `assets/brands/`, recolored to one black ink and trimmed, and each one's `--w` sets its width so they carry the same visual weight.

## Chapter pages

Each chapter page has a header with chapter dots, its own pair of ribbons, the work (case studies or a photo gallery), what is included, the steps, two questions, a call to action and links to the previous and next chapter. Every "Get a quote" button links to `/?service=<chapter>#contact`, which opens the home page form with that service already chosen.

## Still to do

- **Fill the portfolio slots.** Each chapter page has placeholder projects, shown with dashed underlines and marked in the code with `PORTFOLIO SLOT` comments. Swap in real project names, images (put them in `assets/work/`) and the three story beats: before, what we did, after.
- **Connect the contact form to an inbox.** It is in preview mode and sends nothing. The thank-you message says so.
- If the site moves to a custom domain, update the canonical and `og:` URLs marked `DEPLOY STEP` on every page, plus `sitemap.xml` and `robots.txt`.

The Silent Raven version of the site (the raven video hero) is in this repository's history.


The work section follows the logos. Websites: a deck that shows one site at a time in a browser frame with a phone beside it, while the site pans slowly inside both frames (it pauses on hover). A numbered row of site names above it jumps straight to any site, and the arrows, the left and right arrow keys and a swipe step through them, so the section stays one screen tall however many sites are added. To add a site, copy an `<article class="show">` block in `index.html` and add its desktop and phone screenshots to `assets/work/`; the index and numbers are built from the cards. No web addresses are shown, so mockups work the same way. Photography: a reel. The photos run in one row that you swipe, drag with a mouse, or step through with the arrows (the count sits beside the heading). The photo in the middle is in full color and its caption (the alt text) shows below with a progress line; the rest sit back in black and white. A click opens it full screen with arrow-key navigation. To add a photo, add an <li> to .photos in index.html with its images in assets/work/; the count and captions update themselves. Every photo is credited to Burke Bryant for search engines: file names start with burke-bryant-, the alt text ends with "photographed by Burke Bryant", the files carry Artist and Copyright metadata, the head has an ImageGallery structured-data block (id ld-photos) listing each photo with Burke as creator and copyright holder, and sitemap.xml lists the photos as images of the home page. Keep all of these in step when adding a photo.

## Process

After the work, "How we'd work together." shows four steps (01 Talk, 02 Plan, 03 Create, 04 Launch) with big Anton numbers. As the section scrolls up a line draws across (down, on phones) and each step fills in from grey to black in turn; with reduced motion they all show filled in. Under the steps, a "Your site. Your rules." callout says every website includes an advanced CMS. Classes are `p-steps` / `p-step` so they don't clash with the older `.steps` styles the service pages use.

## Contact page

`/contact/` has a numbered form: name, email, a "What's it about?" dropdown (AI transformation, Branding, UX, Custom web applications and development, Photography, General inquiry) and a message. The header's Contact link and every "Get a quote" button on the service pages point here, and `?topic=` picks the dropdown option (for example `/contact/?topic=Photography`).

Messages are sent with [Web3Forms](https://web3forms.com) (free, no server needed). To switch it on, get an access key there for the inbox that should receive messages and paste it into `FORM_KEY` near the top of the script in `contact/index.html`. The key is set, so the form sends for real; with an empty key it falls back to a "preview mode" note.

## Footer

Every page ends with the same black footer: a "Let's make something." call to action that links to the contact page, Site links (Home, The work, Contact), an "Elsewhere" column (Send a message and Instagram, @burkebryant), the copyright (the year updates itself) with a back-to-top link. Instagram is the only social profile; it is also listed as `sameAs` in the structured data. No phone number or address is shown, by choice. The footer markup is repeated in each page's HTML (home, contact, and the unused service pages), so a change needs to be made in each.

## Speed, browsers and SEO

- **Fonts** are self-hosted in `assets/fonts/` (latin subsets of Anton, Inter, Courier Prime and Bebas Neue) and preloaded, with metric-matched fallbacks so text doesn't jump when they load.
- **Images** are served as WebP: the hero at 640/900/1254 wide, photos at 800 (grid) and 1600 (full screen) wide, plus the screenshots and logos. The original JPG/PNG files stay in the repo as masters. `vercel.json` caches fonts and images for a year, so a changed image needs a new file name.
- **Safari**: `100vh` fallbacks before every `100svh`, and the CREATE photo uses a plain `url()` unless the browser understands `image-set()`.
- **SEO**: page titles and descriptions, canonical URLs, Open Graph and Twitter cards with `assets/og-bryant-creative.jpg` (1200x630), ProfessionalService and WebSite structured data (founder Burke Bryant, no address or phone), a favicon set (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192/512.png`, `site.webmanifest`), and a sitemap with only the home and contact pages. The old service pages are marked `noindex`.
- **Domain**: every canonical, og:url, sitemap, robots and structured-data URL uses `https://creative.burkebryant.com`. The domain is attached to the Vercel project and serves the production branch.
