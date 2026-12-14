# meetops.app

The MeetOps website, served by GitHub Pages at https://meetops.app/.
A static site (no build step): `index.html`, `privacy.html`, `support.html`, `style.css`, the fonts
and `assets/`. Open `index.html` in a browser to see it. This repo is the site's only home: edit it here.

- **Videos:** `assets/meetops-companion.mp4` and `meetops-standalone.mp4` are the how-it-works
  cartoons (project files `meetops/how-it-works/`); the posters are their title cards
  (`ffmpeg -ss 2 -i X.mp4 -frames:v 1 -vf scale=1280:-1 poster-X.jpg`).
- **Screenshots** are the store ones (`branding/out/play/` in the MeetOps repo, made-up swimmers),
  shrunk to 540 px wide. The logo and icon are `branding/out/meetops-mark.svg` / `meetops-icon.svg`.

Fonts: Chakra Petch (SIL Open Font Licence, `fonts/ChakraPetch-OFL.txt`).
