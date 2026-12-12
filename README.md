# ShockyWiki

The source for the Shocky wiki. Read it at **https://wiki.shocky.app**, not here.

Each `.md` page is plain Markdown. `index.md` is the home page. The front matter of each page sets its place in the sidebar: `parent` puts it under a section page (one with `has_children: true`). GitHub Pages builds the site with Jekyll from `main` on every push, and links between `.md` pages are rewritten to work on the site.

The screenshots in `images/` come from the real web app, running locally with a throwaway database and a simulated ESP32, and from the real Shocky OSC app connected to it (`osc-*.png`).

The look comes from the app: `_sass/color_schemes/shocky.scss` holds its colours (from ShockServer's `ui.css`), `_sass/custom/custom.scss` the extra styling, and `assets/logo.svg` is the app's logo.
