# Bazergaana Football League

Two single-file web apps for running a seven-team football league. No install and no build: open the HTML files in a browser.

- **Auction Desk** (`auction-desk.html`): put a player on the block, set any bid (minimum 40), tap the winning team. Tracks every team's purse, squad size and maximum bid, with analytics.
- **Match Centre** (`match-centre.html`): 14 league fixtures ordered for even rest breaks, live scores with goals, cards and man of the match, a points table, top scorers and a playoff bracket through to the final.

## Use it
Open `index.html` (or either app) in a browser. Data is saved in that browser's local storage, so use one device on auction or match day.

Host it free with GitHub Pages: Settings, Pages, deploy from the `main` branch.

## Change it for your league
Team names, squads, purse and minimum bid are plain values near the top of each file's script. The auction rules (purse, minimum bid, squad size) can also be changed in the app's Settings tab.

## Live view (Match Centre, read-only)

`live.html` shows the league table and stats for viewers. It reads `data.json` and refreshes every 30 seconds. Viewers cannot edit anything.
Open it at `https://moidumuhammed.github.io/bazergaana-football-league/live.html` once the repo is public and GitHub Pages is on (Settings → Pages → Deploy from branch `main`, root).
`data.json` is refreshed from the organiser's Match Centre on request.
