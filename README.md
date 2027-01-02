# harshitsharma-stayup-site
StayUp Marketing Agency Website

The live website for StayUp Social: Home, Services, Work and DM pages.

## Layout

- `site/` is the website itself. Only this folder is published.
- `site/index.html` holds the whole site (layout, styles and scripts). It is the only page file to edit.
- `site/services.html`, `site/work.html` and `site/contact.html` are made from it by `python3 tools/build_pages.py`. Run that after every change to `index.html`. Each copy opens on its own view with its own title, description and canonical address, taken from the `#routes` block in `index.html`.
- `site/logo`, `site/services`, `site/reels`, `site/bg`, `site/clients`, `site/founder` hold the media.
- `site/vendor/three.min.js` is the 3D library, served from the site itself.
- `site/_headers` and `site/_redirects` set caching, security headers and the `/dm` redirect on Cloudflare Pages.
- `netlify.toml` holds the same rules for Netlify (the old host), kept as a fallback.

## Publishing

Cloudflare Pages (project linked to this GitHub repo) deploys automatically every time `main` changes. Settings: no build command, build output directory `site`. Every deploy is kept, so any earlier version can be restored from **Workers & Pages → the project → Deployments → Rollback**.

## Domain

The site lives at https://stayupsocial.com (registered at GoDaddy). DNS is on Cloudflare (nameservers changed at GoDaddy). `www.stayupsocial.com` redirects there through a Cloudflare Redirect Rule (**Rules → Redirect Rules**). The canonical link, link-preview tags, `robots.txt` and `sitemap.xml` all use this address.

## Work page

The Work page is one masonry feed (the `WORK` list in `index.html`): a sticky glass filter bar (All, Posts, Reels, Websites, Branding, Campaigns, AI), Reels that play on hover, websites that scroll on hover, columns that drift at different speeds, and a full-screen viewer.

## Search and AI visibility

- Every view has a real address: `/`, `/services`, `/work`, `/contact` (`/dm` redirects to `/contact`). Moving between views updates the address bar, title and canonical link, and Back/Forward work.
- `index.html` carries the business details (ProfessionalService with the nine services) as structured data (JSON-LD). The services list is read from the `SERVICES` array, so update both together.
- FAQ structured data is rebuilt by `tools/build_pages.py` from the visible questions: `#faq-home` for the home page and `#faq-svc` for Services. Edit the questions in the page, then run the script.
- `sitemap.xml` lists the four pages. `robots.txt` allows every crawler, including AI search crawlers.
- `llms.txt` is a plain-text summary of the business for AI assistants.
- `404.html` is shown for any address that doesn't exist.

## Performance

Every device gets the same full look (3D sky, moving gallery wall, glass). The heavy effects are built to be cheap to draw:

- The 3D sky uses dynamic resolution: on a weaker graphics chip it renders a little softer instead of dropping frames, then sharpens again. It redraws at 30 fps while nothing is moving and at 60 fps while scrolling.
- The gallery wall moves with CSS animations, which run off the main thread, and fades its centre columns with per-column opacity instead of full-screen masks.
- Glass blur radii are moderate, and the film grain uses a normal blend.
- The home hero is editorial (MotionSites style): a centred headline with a serif-italic accent word (Instrument Serif), words that blur into focus once on load, a glass pill badge and a liquid-glass button, over the moving background grid.
- Client logos glide in two rows (opposite directions) under Our Clients. Each row holds three identical sets and moves one set per loop, so it never jumps; it pauses on hover and off screen.
- Three.js loads after the page's own pictures (on the window `load` event), so content shows first on slow 4G.
- Pictures in views that are not showing never download: hero images and logos are lazy, and video posters are set only when the video nears the screen (`lazyPosters`).
- The Services grid and the Work feed reserve their height before they are built, so nothing jumps while loading.

## Contact form

The DM page emails leads to stayupsocial@gmail.com through **Web3Forms** (same key as the personal branding form). Netlify Forms (form `contact`) is tried only if Web3Forms fails, and only works on Netlify. If a send fails, the chat offers a pre-filled WhatsApp message instead.

## Personal branding requests

The personal branding section (on Home and Services) has three buttons, Start with Presence, Start with Authority and Get my free audit. Each opens a short request form (`#pbf` in `index.html`).

- Requests are emailed to stayupsocial@gmail.com by **Web3Forms** (free plan, 250 a month). The access key is in `W3F_KEY`. It is public by design and only says where to send. Manage it at web3forms.com with stayupsocial@gmail.com.
- If Web3Forms fails, the form tries Netlify Forms (form `personal-brand`). That route only works once **Forms → Enable form detection** is on in Netlify.
- The visitor sees "Request sent" only after one of the two routes accepts the request. Otherwise they see "Not sent yet" with Try again, and the request is kept on their device and resent in the background.
- Web3Forms rejects requests from servers, so test the form from a real phone or laptop.

## Blog

- `site/blog/` is a separate set of plain pages (not views inside `index.html`): `/blog/` and one folder per article, styled by `blog/blog.css`. Edit those files directly; `tools/build_pages.py` does not touch them.
- The Blog link in the top menu, the phone tab bar and the footers is a normal link to `/blog/`, not a `data-go` button.
- New articles go in `sitemap.xml` and `llms.txt` too.
- `site/4fd9db3a65e536e384c0795ae48e262e.txt` is the IndexNow key. After adding or changing pages, announce them to Bing with a POST to https://www.bing.com/indexnow (host stayupsocial.com, this key, and the page addresses). Google is told through Search Console.

## Google Analytics

- Google tag `GTM-P4P8ZHG6` (sends to Analytics property `G-LC8TLE9YMM`) sits right after `<head>` on every page: `index.html` (copied into services, work and contact by `tools/build_pages.py`), `404.html` and each blog page. A new blog article needs the same block.
- Key events sent by the site: `whatsapp_click`, `calendly_click`, and `generate_lead` when a personal branding request is sent (package name only, never name, email or phone).
- No cookie consent banner yet: decide with a lawyer whether one is needed.
