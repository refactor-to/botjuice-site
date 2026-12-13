# botjuice-site

The landing page for botjuice: one `index.html`, one `style.css`, no build step,
no JavaScript, no external fonts or trackers.

## Preview locally

    cd botjuice-site
    python3 -m http.server 8765

Then open http://localhost:8765/ and stop the server with Ctrl-C.

Open `index.html` and search for `OWNER: confirm` before publishing: each of those
comments marks a fact to check.

## Publish on GitHub Pages

1. Create the public repository `refactor-to/botjuice-site` on GitHub, empty
   (no README, license or .gitignore).
2. Push `main`:

       git remote add origin git@github.com:refactor-to/botjuice-site.git
       git push -u origin main

3. On GitHub, open the repository's Settings, then Pages. Under "Build and
   deployment", set Source to "Deploy from a branch", choose branch `main` and
   folder `/ (root)`, and save.
4. After the first deployment finishes, the site is at
   https://refactor-to.github.io/botjuice-site/.

The `.nojekyll` file tells GitHub Pages to serve the files as they are, without
running Jekyll.
