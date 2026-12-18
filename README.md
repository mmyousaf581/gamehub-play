# GameHub Play — 2000+ Free Online Games Website

A complete, ready-to-host HTML5 games portal with **2000 games** (racing, puzzle,
arcade, shooting, sports, adventure and more), search, categories and an
in-page game player. Pure static site — no database, no server code.

## Files
- `index.html` — the whole website (design + player + search)
- `games.json` — catalog of 2000 games (title, category, thumbnail, play URL)

Games are embedded from the GameMonetize HTML5 catalog, the same kind of
publisher feed gaming portals use. To earn revenue share from in-game ads,
create a free publisher account at gamemonetize.com and follow their
instructions to attach your publisher ID.

## Put it live on GitHub Pages (free)
1. Create a GitHub repository, e.g. `gamehub-play`.
2. Upload `index.html` and `games.json` to the repository root.
3. Repo → Settings → Pages → Source: `main` branch, `/ (root)` → Save.
4. Your site goes live at `https://YOUR-USERNAME.github.io/gamehub-play/`

## Earn money (Adsterra / AdSense)
- The page has clearly marked **ADVERTISEMENT** slots. Replace those boxes
  with your Adsterra banner code, or paste your AdSense script where marked
  in `index.html` after AdSense approval.
- Earnings depend on traffic — no income is guaranteed. Promote the site
  (Pinterest pins, YouTube Shorts, SEO blog posts) to grow visitors.

## Refresh the games catalog
Re-download the feed and rebuild `games.json`:
`https://gamemonetize.com/feed.php?format=0&num=2000`

## Customize
- Site name/logo: search `GameHub` in `index.html` and replace.
- Contact email: replace `your-email@example.com` in the footer.
