# C³ Coffee & More Website

Version: **1.0.0**  
Platform: **GitHub Pages**, static HTML

## About

Official story-focused homepage for C³ Coffee & More, a division of Boardeaux, LLC. It documents Carmy's journey from her inspiration and early vehicle research through the BrightDrop purchase, conversion, exterior graphics, and the scheduled January 15, 2027 delivery. It also describes the battery-first, solar-assisted electrical design.

## Features

- Responsive single-page homepage with anchored navigation.
- C³ branding and copper/espresso/cream styling.
- Original inspiration image, logo, and the chronological photo story.
- Technical highlights: 12 kW inverter, 36.9 kWh batteries, 120/240 V, 1,760 W solar, A/C soft starter.
- All images bundled locally; no CDN, fonts, libraries, APIs, or build tools required.
- Small inline CSS and JavaScript (copyright-year update).

## Repository structure

- `index.html`: live homepage.
- `index-v1.0.0.html`: recoverable exact release backup of the homepage (uses the same `assets/` files).
- `assets/images/`: local photos, logo and inspiration artwork.
- `README.md`: documentation and maintenance.
- `CHANGELOG.md`: version history.
- `VERSION`: current release number.
- `.nojekyll`: tells GitHub Pages to serve static files without Jekyll processing.

## Publish to GitHub Pages

1. Create a **public** repository on GitHub (for example, `c3-coffee-and-more`).
2. Extract `website-v1.0.0-release.zip` on your computer.
3. In the repository choose **Add file → Upload files** and upload **the contents of the extracted folder**, not the ZIP itself. Preserve `assets/images/` folder structure. Commit to `main`.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**; choose **main** and **/(root)**, then **Save**.
6. Wait for publication, then open the URL shown under Pages. The usual project-site URL format is `https://YOUR-USERNAME.github.io/c3-coffee-and-more/`.
7. Check navigation, all images, mobile layout, and text on the live site.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Maintenance and future releases

1. Make changes to `index.html` and any relevant files under `assets/`.
2. Update `CHANGELOG.md` with a dated entry and a concise list of changes.
3. Increment `VERSION` using semantic versioning: patch for fixes (1.0.1), minor for backward-compatible features (1.1.0), major for substantial incompatible changes (2.0.0).
4. Before replacing the published homepage, save a matching `index-vX.Y.Z.html` backup and retain the assets it references. For a completely recoverable release, archive a full ZIP of each release, not only the HTML backup.
5. Upload and commit the updated files. Confirm GitHub Pages redeploys and test the live site.
6. Tag the commit `vX.Y.Z` and attach the full ZIP under a GitHub Release if desired.

## Important publication notes

- The site currently displays the publicly visible phone number and QR codes printed on the truck photographs. Confirm that these are intended for public display.
- The January 15, 2027 completion/delivery date is **scheduled**, not guaranteed; update it when confirmed.
- Image rights, names, logos, and any photographed individuals should be cleared for public use by the site owner.
- No form, booking backend, analytics, or online payments are included.
- Keep image filenames and relative paths unchanged unless you also update their references in `index.html` and all backups.


## Power specification refresh
This package retains the original 1.0.0 website, changing only the four power specification cards in `index.html`. The `index-v1.0.0.html` file is the untouched original backup.
