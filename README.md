# Tacticians Arena: public site

Static product page for the Tacticians Arena tournament platform, served by GitHub Pages. It is the product URL for the Riot Developer Portal registration.

- `index.html`: what the platform is and how it uses Riot Games data
- `privacy.html`: privacy policy
- `terms.html`: terms of use

- `img/`: screens from the working platform (beta test accounts)
- `img/og.png`: the picture shown when a link to the site is shared (1200 x 630; same file as `apps/web/app/opengraph-image.png` in the main repo). To change it, replace the file
- `favicon.svg` and `img/apple-touch-icon.png`: the logo as browser tab and phone home screen icon (same files as `icon.svg` and `apple-icon.png` in `apps/web/app`). Logo source files: `docs/brand` in the main repo

Riot checklist covered by the site: what the product does, user-flow previews, links to the privacy policy and terms, Riot's legal notice visible on every page, free for players, no betting, no alternative ranked rating.

Custom domain: `CNAME` points GitHub Pages at https://tacticiansarena.net. DNS for the domain must point the apex at GitHub Pages (A records 185.199.108.153, .109.153, .110.153, .111.153) and `www` at `lockhaden.github.io`.

Riot verification: when Riot gives a verification string after a production application, put it in a file named `riot.txt` at the repo root (plain text, nothing else) so it is served at https://tacticiansarena.net/riot.txt. Remove it after verification.

The platform code lives in a separate private repository.

When `style.css` changes, bump the `?v=` number in the three pages so browsers and Cloudflare fetch the new file.

Styling matches the platform UI (`apps/web` in the main repo): same colour tokens, fonts, panels and button shapes. Fonts are self-hosted in `fonts/` (Barlow, Chakra Petch and Geist Mono, all SIL Open Font License) so the site loads nothing from Google.

## Keep this repository public

GitHub Pages serves the site from `main`. On a free GitHub plan, making this repository private takes tacticiansarena.net offline. After making it public again, check Settings > Pages (branch `main`, folder `/ (root)`, custom domain `tacticiansarena.net`). If no new publish starts, merge any change to `main`.
