# katsuma0.github.io

## What this is

My personal site, served at katsuma.ca. Hand-written HTML pages, no blog engine.

Every page is a folder with an `index.html`, so URLs are clean: `/` (home), `/projects/`, `/tools/`, `/sewing/`, `/contact/`. All internal links and asset paths are root-absolute (`/assets/site.css`, `/images/...`, `/projects/`), never relative, so a page works at any folder depth.

`privacy.html`, `support.html`, and `terms.html` are deliberately unlinked from the site but must stay live: the On-Site and On-Wildlife apps link to them from inside the apps, and their App Store submissions use them as the privacy and support URLs. They point to `/contact/` instead of listing an email.

Project pages are being rolled out to every entry (November 2026). A detail page lives at `/projects/<repo-name>/` and follows one layout: backlink, h1, `.meta` line ("App · Month Year · Tools", the tools taken from the project's repo, never guessed), buttons (`.btn-open`: App Store, Open the web app, View the project, GitHub), an optional `.shots` row of screenshots from `/images/projects/<repo-name>/`, the description as `.lead` (the same text as the item note on `/projects/`), then `h2` sections "Why I made it", "What it does" and "What's next", each optional. The owner writes the copy; keep their wording and fix spelling only. Done so far: scrap-closet, mac-remote (shown as Couchpad; the folder and repo keep the old name), same-spot, nfc-editor, open-shutter, satellite-ai, on-site and unwrapped. on-wildlife and on-fishing keep their pages but are no longer listed on /projects/ (November 2026), like carbon-cycle; `wildlife.html` and `fishing.html` still point to them, so keep them. Service Log and Crown Land Map were removed from the site. Links to the owner's other project sites use katsuma.ca/<repo>/, never katsuma0.github.io. Buttons are labelled "App Store ↗", "Open the web app ↗" and "GitHub ↗". Every other entry on the projects page links straight to its destination, and its old folder (road-trip-2026, maritides, silly-spaces, used-car-take-two, used-car, dsa-cryptosystem) is now a redirect stub to that destination (November 2026). The used car price calculator and its technical write-up live at `/projects/linearregressioncarpriceanalysis/` (`index.html` and `technical.html`). They keep their own stylesheet and scripts (`assets/report.css`, `assets/predict.js`, `assets/pricer.js`, data in `data/predictor.json`) but carry the same header, footer, back link and sentence case as every other page, and no email (December 2026). The 2025 used car project is no longer listed on /projects/; the calculator page links it as "the 2025 version". They use a `backlink` to Projects, an `Open the app ↗` button for apps, and `h4` section headings. `/art-projects/` and `/sewing-projects/` are redirect stubs to `/sewing/` (renamed November 2026). The old flat filenames (`apps.html`, `sewing-projects.html`, `contact.html`, `wildlife.html`, `camp.html`, `tides.html`, and the rest) are now redirect stubs to the new folders. Keep them: app repos, App Store listings, and old bookmarks link to them.

Short-URL redirect stubs: `unwrapped.html` (to `/spotify-unwrapped/`) and `nb-tides.html` (to `/maritides/`).

`business/` is gitignored and must never be committed to this public repo. Never create a top-level page or folder named like one of my app repos (on-site, on-fishing, on-wildlife, maritides, spotify-unwrapped, rockies-road-trip, any-to-gif, paste-image-download, image-compressor), because it would shadow that repo's project site at katsuma.ca/<repo>/. Nesting under `/projects/` is safe.

## No build step

No static site generator, no npm, no `package.json`. Every file is hand-authored source and served exactly as committed. Do not introduce a build step, a framework, or a package manager.

To preview, open the `.html` file directly or run any throwaway static server (there is a `static-site` entry in `.claude/launch.json` for the preview tools).

## Deploy and domains

GitHub Pages user site from the root of `main`. Pushing to `main` is the deploy. The owner merges every PR by hand; that merge is the approval and the deploy, so nothing lands on the public site without the owner being the last one to push. Never merge to `main` yourself.

Custom domain is `katsuma.ca` via the `CNAME` file. Because of that, every project repo with Pages also serves under it automatically: katsuma.ca/maritides, /on-site, /on-fishing, /on-wildlife, /spotify-unwrapped. Old /on-camp/... addresses fall through to `404.html`, which forwards them to /on-site/... keeping path, search and hash. The other katsuma.* domains forward at GoDaddy. The old shop and life pages were removed in October 2026. The shop came back in November 2026 and was retired again the same month; its repo is deleted, so the .shop, .store and .life forwards should all point at katsuma.ca itself.

## Layout

```
index.html, 404.html         home and not-found
projects/<name>/index.html    projects page and project detail pages
tools/index.html              tools: links to the owner's small web tools at katsuma.ca/<repo>/
sewing/index.html             sewing
contact/index.html            contact
privacy.html, support.html, terms.html   app policy pages, unlinked, fixed URLs
*.html (other)                redirect stubs for old addresses
CNAME
sitemap.xml, robots.txt   for search engines: every listed page, by hand; add a new project page to sitemap.xml
favicon.ico, favicon-32.png, apple-touch-icon.png   the site icon (white KO on ink), linked from every page
assets/site.css           the only stylesheet: tokens at the top, the document components below
styleguide.html           the design contract page for the resume look, both colour schemes
images/sewing/<slug>/1.jpeg, 2.jpeg, ...        originals, shown by the lightbox
images/sewing/<slug>/1-thumb.jpeg, ...          700px grid thumbnails, made with sips
```

## Conventions

- The design is a plain document in the voice of a resume: one column at a 42rem measure, the system sans stack, quiet blue links, section names as small ruled `h2` labels, light and dark via `prefers-color-scheme`. Everything lives in `assets/site.css` (tokens at the top, components below); no hex outside the token block. `styleguide.html` is the contract; keep components matching it. No bars, no tiles, no glass, no app chrome of any kind.
- Normal sentence case and proper punctuation everywhere: names, nav, titles, descriptions, and body copy are written properly capitalized in the source. The old all-lowercase look was retired in October 2026; do not bring back `text-transform: lowercase`.
- Navigation is text: `header.top` carries a "Home" link on the left (the homepage's own `h1` is the name, December 2026) and four links (Projects, Tools, Sewing, Contact) on the right, on every page; the page it names gets `aria-current="page"`. No tab bar, nothing sticky. Redirect stubs carry no nav, just a single continue row. The homepage is just the bio, then the footer; projects live only on `/projects/`, in the owner's chosen order (featured projects were removed from the homepage in December 2026); the site does not link the shop (removed November 2026). Contact uses the same `.rows.plain` list, with each label in plain text and only the address as the link.
- Every page ends with the universal footer: name, then the manually maintained last-updated line. The footer is pinned to the viewport bottom on short pages (body is a flex column, footer has margin-top auto).
- Page titles are `Page Name · Katsuma Onishi` with a middle dot. `index.html` is just `Katsuma Onishi`.
- Every page has a `meta name="description"`. Listed pages also carry link-preview tags (`og:site_name` "Katsuma Onishi", `og:type`, `og:title` with just the page or project name, `og:description` matching the meta description, `og:url`, `og:image` with width, height and alt, and `twitter:card` "summary_large_image"), so a shared link shows a card. The image is `/images/og-card.png` (1200x630: the name, the homepage line and katsuma.ca), except the used car calculator pages, which use their own chart. The owner writes the descriptions; a new project page needs the same block (December 2026).
- Tools entries in `tools/index.html` (December 2026) use the same `div.item` layout as projects: the title links to the tool at katsuma.ca/<repo>/ in a new tab, the row carries `Tool · ` and the tools from its repo, then a one-line note. The tools share the site look through a `katsuma-theme.css` copied into each tool's repo. Current tools: Video to GIF (any-to-gif), Paste image to download (paste-image-download) and Image compressor (image-compressor).
- Sewing entries match the projects page: `div.item` with a `p.row` title row (title in ink, since it is not a link; no date, removed December 2026), the description as `p.item-note`, then the `div.photos` grid. Newest first, directly after the h1 (no lead paragraph, removed December 2026).
- Apps entries in `projects/index.html`: `div.item` with a title row (`div.row`, where only the title, `a.row-t`, is the link, so the empty space beside it isn't clickable) carrying the kind and the tools (`App · Swift, SwiftUI`, `Project · Python, pandas`; no date), then the summary. The tools must match what the repo actually uses. No More button; the title is the link, and items are spaced 2rem apart instead. The order is hand-picked by the owner for recruiters, not chronological (November 2026): ON site, Rockies Road Trip, Satellite AI Concept, Scrap Closet, Used Car Price Calculator, The Office (US) Analysis (Revised with AI), then the rest. Silly Spaces was removed from the list in December 2026; its old addresses still redirect to sillyspaces.com. Dates live on each project's own page, in its `.meta` line.
- Photo grids reference `-thumb.jpeg` files; the lightbox swaps `-thumb.jpeg` back to `.jpeg` for the original. A new photo needs both files. Thumbnail: `sips -Z 700 -s format jpeg -s formatOptions 55 N.jpeg --out N-thumb.jpeg`. The first project's photos load eagerly, everything below gets `loading="lazy"`.
- Apart from the used car calculator's own scripts, the only JavaScript is about forty lines of lightbox code inlined at the bottom of `sewing/index.html`. It makes grid images keyboard-focusable, opens on click or Enter/Space, closes on Escape, overlay click, or the Close button, and restores focus. It stays after the markup it operates on. Do not move it to a shared file.
- The only place an email appears is the top row of `contact/index.html`. No email or phone number anywhere else, footers included (October 2026 decision).

## Known issues, not urgent

Listed so you do not "discover" them at me every session. Do not fix these unless I ask.

- `.DS_Store` files are tracked. `.gitignore` exists but only covers `business/`; that is deliberate.
- The `hemsashiko` originals are only 240x320, smaller than every other project's photos, so their thumbs are just copies. Replace with higher-resolution exports when available and regenerate the thumbs.
- Project entries use `h3` titles directly under the page `h1`. Screen reader outline purists would prefer `h2`, but `h3` is the convention here.

## Do not

- Do not add a framework, bundler, or package manager.
- Do not extract the nav or footer into a templating system.
- Do not reformat or prettify the HTML wholesale. Diffs should be small and readable.
- Do not rewrite the copy into marketing voice. It is deliberately plain.
