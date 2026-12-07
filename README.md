# timverlaan.github.io

Source of my personal research website: **https://timverlaan.github.io**

Plain HTML and CSS: no framework, no build step, no trackers, no external fonts.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | All content (research, journalism, media, talks, CV) |
| `style.css` | Layout and typography, including dark mode and print styles |
| `favicon.svg` | Browser tab icon |
| `404.html` | "Page not found" page |
| `.github/workflows/pages.yml` | Publishes the site to GitHub Pages on every push to `main` |

## Updating

1. Edit `index.html`. Each item is one `<li>` in a list. Copy an existing one and change the text and links.
2. Commit and push to `main`. The site updates within a minute or two.
3. If you changed `style.css`, also change the `?v=...` date after `style.css` in `index.html` and `404.html`, so browsers load the new styles instead of an old saved copy.

To preview locally, open `index.html` in a browser.

## Setup note

In the repository **Settings → Pages**, *Source* must be set to **GitHub Actions**.
