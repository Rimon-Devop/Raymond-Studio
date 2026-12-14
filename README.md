# Raymond Studio — Living Architecture

Raymond Studio is the independent digital practice of Noor Sikder Rimon. English and Bengali homepages, five individual project pages in both languages, anonymized commercial experience, capabilities, and direct professional contacts. Static HTML/CSS/JavaScript, no build tool or npm dependencies. Original parametric WebGL sculpture with a static rendered poster fallback. No commercial client identifiers or private assets are included.

## Preview locally

Extract the ZIP. Open `index.html` in a browser, or from the extracted directory run `python -m http.server 8000` and visit `http://localhost:8000`. The latter is recommended. The Bengali homepage is `bn/index.html`. All internal URLs are relative.

## Publish via GitHub Pages

1. Create a repository named `raymond-studio` under your GitHub account (if available).
2. Extract the ZIP and upload the contents at the repository root, so `index.html`, `assets/`, `work/`, `bn/` and `.nojekyll` are at the top level.
3. In repository Settings > Pages, select Deploy from a branch, choose `main` and `/ (root)`, then save.
4. Open the URL shown by GitHub Pages after the deployment completes. For the proposed repository name, the expected URL is `https://rimon-devop.github.io/raymond-studio/` (not yet deployed).

Use GitHub Pages for portfolio review subject to its usage terms; Cloudflare Pages is the preferred production host for a site primarily intended for commercial activity.

## Publish via Cloudflare Pages

**Direct upload:** Sign into Cloudflare, open Workers & Pages, create a Pages project using Direct Upload, choose a project name (for example `raymond-studio`, if available), and upload the folder containing `index.html`, or upload the provided ZIP. Review the deployment URL that Cloudflare assigns. No domain purchase is required.

**Git-connected deployment (recommended for ongoing changes):** Create a new repository in your GitHub account, upload the extracted files at repository root, and in Cloudflare Workers & Pages create a Pages project connected to that repository. Choose no framework preset, leave the build command blank and set the build output directory to the repository root (`/` or `.` as accepted by the current dashboard). Deploy the main branch. A direct-upload project cannot be converted to Git integration, so choose this route first if ongoing automatic deployment is desired.

Official documentation: https://developers.cloudflare.com/pages/get-started/direct-upload/ and https://developers.cloudflare.com/pages/get-started/git-integration/

## Design and editing

- `index.html` and `bn/index.html`: the complete homepages.
- `work/` and `bn/work/`: five project detail pages for each language.
- `assets/style.css`: layout, palette, responsive rules, reduced-motion handling.
- `assets/sculpture.js`: procedural 3D geometry, metallic shading, animation and motion control.
- `assets/sculpture.webp`: fallback artwork; `project-01.jpg`–`project-03.jpg`: supplied original portfolio thumbnails.
- NOÉR and Nexora use editorial typographic project covers (V1.1 removes the simulated bottle and abstract Nexora shape), clearly marked as not screenshots. Replace with real project media when available.
- No contact backend is configured; the site links directly to the supplied email, WhatsApp, GitHub and LinkedIn. No personal details are sent to an external form service.

## V1.1 changes

NOÉR and Nexora now use type-only editorial layouts; ShopShuru retains its actual thumbnail and has a more neutral charcoal background. No other project visuals or content have been redesigned.

## Branding update (V1.2)

Raymond Studio replaces the former display brand in navigation, page titles, homepage labels and copyright. The owner's real name, existing contact links and project credits remain accurate. The design and project ordering from V1.1 are unchanged.

## Validation and remaining release checks

In the preceding V1.1 release, the static links and anchors were checked locally, JS syntax checked, and all 12 pages rendered at 1440px and 390px with no detected horizontal overflow or JS exceptions in isolated Chromium content rendering. Mobile menu open/close and Escape were checked. Browser navigation and network access were blocked in the environment, so external URL availability, normal HTTP deployment, real-time WebGL execution, Safari/Firefox, accessibility audits, Core Web Vitals and actual device performance are not certified. The static fallback was visually inspected. Review Bengali copy with the owner and replace any remaining illustrative covers with verified project assets before the final commercial launch. No trademark clearance or subdomain reservation has been performed.
