# Updating the app hub

GitHub Pages serves the files directly. Keep the root `.nojekyll` file so the Markdown twins are published as raw text. Copy an existing page and edit it in place. No package install or build command is needed. **Analytics step: intentionally off.** Google Analytics and Microsoft Clarity are commented out (Sohan, 2026-12-22). Do not add them back to new pages.

## Add a live app

1. Open the public store listing for the exact Android `applicationId` or iOS bundle identifier. Match the name and publisher against the source project. For iPhone, check the listing that the app’s bundle actually resolves to. Leave an unverified release off the site and note it in APPS.md.
2. Cross-check the governed Google Play publisher profiles in [APPS.md](APPS.md) before adding the app. Record it in [APPS.md](APPS.md). Record the slug, category, Android and iOS identifiers, verified store URLs, current status, plain-language pitch, source folder and primary search terms. Use a stable lowercase slug made from words separated by hyphens.
3. Create `assets/images/<slug>/`. Export a 1024×500 `feature.webp` from the app’s real store feature graphic. If none exists, compose a banner with the app icon, verified feature bullets and real screenshots, then capture it in headless Chrome. Save the actual app icon as a 256×256 WebP and up to four real gallery screenshots as `screen-1.webp` through `screen-4.webp`. Keep their aspect ratios and resize within 720×1050. Use the matching public listing if the source folder has no release images. Record where each image came from in APPS.md.
4. Make `share.jpg` in the same folder at 1200×630. Use the app name, icon and an actual screenshot. Export an optimized JPEG for social previews.
5. Copy [pawse/index.html](pawse/index.html) to `<slug>/index.html`. Replace the title, description, canonical URL, Open Graph and Twitter fields, share image and its alt text. Keep the shared favicon, stylesheet and theme script links. Remove Pawse-specific text and references.
6. Update the page’s breadcrumbs, H1, lead, platform labels, feature descriptions, download buttons and FAQ. Check every feature against the public listing or released source. Set the exact intrinsic width and height of each image and write alt text describing what is visible. Keep the hero icon and first preview eager. Lazy-load later images. Use the existing scroll-snap gallery structure so the swipe and zoom controls apply. Include a trailer only when the Play listing links one, with a local thumbnail and an iframe created on activation.
7. Update all three objects in the page’s JSON-LD. Set the app name, canonical URL, platform, category, icon, screenshots, feature list and actual store links in the app object. Include an offer only when the store verifies the download price. Update each breadcrumb and copy the visible FAQ questions and answers verbatim into the FAQ object. Add a verified privacy policy link if available.
8. Add the original rich `article.card.tilt.reveal` under its category in [index.html](index.html) and [apps/index.html](apps/index.html). Include the feature banner, colour tag, next number, description, full-story link and verified store chips. List each app once on the homepage, either featured or in the shelf. Update the Apps menu on every HTML page and its count badge. Add it to the directory’s JSON-LD `ItemList` and keep the positions in displayed order. Link to related apps on the new page and add a link back from a relevant existing app. Add the app icon to the marquee strip under the hero. Related cards on app pages use the same card with the `feature.webp` banner.
9. Add a plain “What is …?” answer and a short facts table with creator/contributor, publisher, category, verified platforms, store links, pricing, privacy and any confirmed store update date. Update the visible portfolio date and JSON-LD `dateModified` together. Use the stable Person and publisher `@id` values already on the homepage.
10. Add the canonical URL and today’s ISO date to [sitemap.xml](sitemap.xml). Update the home and directory `lastmod` values. Keep the canonical site and sitemap host in [robots.txt](robots.txt).

11. Copy that app’s HTML content into `<slug>/index.md` in plain Markdown. Include the definition, facts, the same FAQs, privacy link, screenshot links and related apps. Use absolute production links. Link it from the HTML head with `<link rel="alternate" type="text/markdown" href="https://www.sohanmehta.com.np/<slug>/index.md">`.
12. Update the homepage and app directory Markdown twins. Add the app’s HTML and Markdown links under the corresponding heading in [llms.txt](llms.txt). Add the complete Markdown section to [llms-full.txt](llms-full.txt).
13. Add an entry to [feed.xml](feed.xml) using the canonical URL as its stable ID. Set the feed and entry `updated` values to an RFC 3339 UTC timestamp for this content update. Keep the Atom discovery link in every HTML head.

## Update an existing app

1. Start with its APPS.md row. Confirm newer platform links, availability and features against the actual release. If adding iOS, add the real App Store URL to both button rows, update the platform label and FAQ, and update `operatingSystem`, `sameAs` and `downloadUrl` in the app JSON-LD.
2. Update the detail page and its metadata, card text in both directories, affected related cards, screenshot alt text and image sizes. Update the FAQ JSON-LD whenever the visible FAQ changes. Refresh the share JPEG if the public name or artwork changes.
3. Update its Markdown twin, the matching section in `llms-full.txt`, any changed `llms.txt` summary, and its Atom entry. Keep the published slug and feed entry ID stable. Reflect content changes in the appropriate sitemap `lastmod` values and recheck links. If an app leaves a store, remove that store’s action and structured-data URL. Record the change in APPS.md.

## Verify before publishing

1. From the repo root, run `py -m http.server 8000 --bind 127.0.0.1` and visit `http://127.0.0.1:8000/`. Open the root, directory and all sitemap routes using the local server.
2. In Chrome, check 390 px mobile and 1440 px desktop. Confirm the nav, hub cards, breadcrumbs, store links, FAQ expanders, theme switch and related apps work. Check that screenshots and text fit within the viewport.
3. Open browser DevTools. Confirm each local link resolves, each local image loads, and `[...document.querySelectorAll('script[type="application/ld+json"]')].map(node => JSON.parse(node.textContent))` runs on every route. Compare the FAQ markup to the visible answers and the sitemap to the canonical URLs.
4. Open each edited store/privacy link and the social preview image. External site links use `target="_blank" rel="noopener"`. Internal links stay in the current tab. Stop the local server when finished.
5. Fetch each new Markdown twin over the local HTTP server and confirm it is raw Markdown. Check the corresponding HTML `rel="alternate"` URL, the entry in `llms.txt`, all URLs in the Atom feed, and XML parsing for both sitemap and feed. Dated app profile updates belong in the feed. Store release dates belong in the app facts when documented.

## App cards

Cards use `cards cards--compact`: banner, name, one-line pitch, one chip row. The home page shows 12 picks; the full category list lives on `/apps/`.

## Refresh stats

Open each public Play listing and read the download bucket and any star rating with its review count. Update the table in APPS.md, the `chip--stat` badges (app cards, the app page, its `index.md`, `llms-full.txt`). Badge only at 1K+, never round up. Add `aggregateRating` to the MobileApplication JSON-LD only when Play shows a rating with a count.

## Cache busting
After changing assets/css/style.css or assets/js/main.js, bump the `?v=` value on every page (e.g. `?v=YYYYMMDDx`) so visitors get the new file immediately.
