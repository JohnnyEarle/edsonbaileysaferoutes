# Edson & Bailey Safe Routes

Source for edsonbaileysaferoutes.org, a one-page site for families asking for safe walking routes to Edson Elementary and Bailey Middle School in Kingston, NY.

- `public/` holds everything the site serves: `index.html`, the photos, and self-hosted Barlow fonts (SIL Open Font License, see `public/fonts/OFL-LICENSE.txt`).
- `wrangler.jsonc` tells Cloudflare to serve `public/` as a static site.
- Every push to `main` deploys automatically through Cloudflare.
