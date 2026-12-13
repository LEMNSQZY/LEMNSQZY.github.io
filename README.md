# LEMNSQZY.github.io

Privacy, support and marketing pages for every game, served by GitHub Pages at https://lemnsqzy.github.io/.

- Each game gets its own folder: `/<game>/` (marketing), `/<game>/privacy/` and `/<game>/support/`, and a line in `index.html`.
  The folder name is the game's slug, the same one `asc init` writes into `appstore/metadata/*/privacy_url.txt` and `support_url.txt`.
- `app-ads.txt` sits at the root (AdMob reads it from the domain root). One line per ad network account, shared by every game.
- Plain HTML and one stylesheet. No build step, no tracking, no cookies.
