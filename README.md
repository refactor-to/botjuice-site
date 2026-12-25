# botjuice-site

The landing page for botjuice: one `index.html`, one `style.css`, no build step,
no JavaScript, no trackers. The logo and favicons are the botjuice brand
assets; the three fonts (Fraunces, Source Sans 3, JetBrains Mono, all OFL) are
self-hosted in `fonts/`.

## Preview locally

    cd botjuice-site
    python3 -m http.server 8765

Then open http://localhost:8765/ and stop the server with Ctrl-C.

## Publishing

The site is served by GitHub Pages from `main` (root) of
`refactor-to/botjuice-site` at https://botjuice.dev/. The `CNAME` file holds the
custom domain; DNS for botjuice.dev is at Namecheap. Pushing `main` publishes.

The `.nojekyll` file tells GitHub Pages to serve the files as they are, without
running Jekyll.
