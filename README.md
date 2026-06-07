# Ouray, Colorado
### An interactive fiction game in a single HTML file

A nine-room text adventure set in Ouray, Colorado — a real box canyon town
with Victorian storefronts, three parallel currency systems, a hot springs
economy, a sealed mine passage, and a roving ginger dog named Marmot.

---

## Playing the game

**Locally:** Double-click `ouray.html`. Opens in any modern browser.
No installation, no server, no internet connection required.

**Online:** Upload `ouray.html` to any static web host (see below).
The single file is the entire game.

---

## Deploying to the web

The game is one self-contained file. You only ever need `ouray.html`.

### Netlify Drop (easiest, free)
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag `ouray.html` onto the page
3. Your game is live at a `*.netlify.app` URL immediately

### GitHub Pages (free, version-controlled)
1. Create a new GitHub repository
2. Upload `ouray.html` and rename it `index.html`
   (or keep it as `ouray.html` — the URL will just include the filename)
3. Go to **Settings → Pages → Source → Deploy from branch → main**
4. Your game is live at `https://yourusername.github.io/reponame/`

### Itch.io (good for IF/games specifically, free)
1. Create an account at [itch.io](https://itch.io)
2. **Create new project → Kind: HTML**
3. Upload `ouray.html` as a ZIP (zip the single file)
4. Check "This file will be played in the browser"
5. Set viewport to 660×700 or larger

### Any other static host
Works on Vercel, Cloudflare Pages, Surge.sh, or any plain web server.
No build step. No dependencies. Drop the file and you're done.

---

## What's in the file

- Complete game engine (vanilla JS, no libraries)
- 16-bit pixel art canvas scenes — one per location, drawn procedurally
- Character sprites for all 8 NPCs + Marmot
- Three currency systems: Jeep Bucks, Old Scrip, Hot Tokens
- Secret passage: Museum ↔ Mine (unlocked via galena ore + Professor Hendricks)
- Roving dog mechanic: Marmot moves every 3 room visits

---

## Technical notes

- Pure HTML/CSS/JS — no frameworks, no external assets
- Canvas: 160×90 drawn, 320×180 displayed (2× pixel-crisp scaling)
- Works in all modern browsers including mobile
- No cookies, no localStorage, no network requests
- Restart button resets all state

---

*"The broken sign is still broken. It says: WELCOME TO OURAY, THE SWITZERLAND OF—"*
