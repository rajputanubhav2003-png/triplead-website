# TripLead website

Static site: no build step, no dependencies.

## Files
- `index.html` : whole site (HTML, CSS, JS). Edit text, prices and the `CONFIG` block at the bottom.
- `privacy.html` : template, fill the [brackets] and have it reviewed.
- `images/` : responsive WebP photography (see `images/CREDITS.md`).
- `netlify.toml`, `package.json`, `robots.txt`.

## Edit first
In `index.html`, find `const CONFIG` and set: WhatsApp number (e.g. 919876543210), email, Instagram URL, optional `formEndpoint` (Formspree URL). Review the FAQ launch-time placeholder before publishing.

## Add a case study
In `index.html`, under `id="results"`, duplicate the `.case` article for each published campaign. Fill in the campaign facts, reporting period, verified metrics and observations, and update the introductory status. Replace each `.shot-body` with an `<img>` and keep its `<figcaption>`. Add descriptive alt text, intrinsic dimensions and `loading="lazy"`. Remove client or lead information that is not approved for publication. Screenshots use `object-fit: contain` so that reports and creatives are not cropped.

Image filenames are cached immutably. Use new filenames and update the matching `src` and `srcset` when replacing photography or published screenshots.

## Run locally
Open `index.html` in a browser, or run `npm start` and visit http://localhost:3000.

## Deploy: GitHub + Netlify
1. Create a GitHub repo and push this folder (`index.html` at the repo root).
2. Netlify > Add new site > Import an existing project > pick the repo.
3. Build command: leave empty. Publish directory: `.` (already set in netlify.toml). Deploy.
Alternative: drag this folder onto https://app.netlify.com/drop.

## Custom domain
Netlify > Domain management > Add a domain. Either use Netlify DNS (change nameservers at your registrar) or add the A/CNAME records Netlify shows. HTTPS enables automatically once DNS resolves.
