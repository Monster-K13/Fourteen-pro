# KnightsWatch

Chess.com recap app. Enter a username, get an AI-analyzed recap of your last 25 games, plus a puzzle trained from your own blunders.

## Files
- `index.html` — landing page (intro animation + chess.com/lichess connect form)
- `styles.css`, `intro.js` — landing page styles & script
- `watch.html` — the analysis app
- `watch.css`, `watch.js`, `board.js`, `engine.js` — analysis app styles & scripts
- `assets/` — knight images

## Lichess
Not yet supported. The connect form returns an inline error and does not redirect.

## Deploying to GitHub Pages
1. Push this folder to GitHub.
2. Settings → Pages → Source: **Deploy from a branch** → `main` / `root`.
3. Landing page: `https://<user>.github.io/<repo>/`
4. Analysis app: `https://<user>.github.io/<repo>/watch.html`

## Local testing
