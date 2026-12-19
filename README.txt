# Sales Tracker — iPhone Home Screen icon fix

This patch adds a proper PWA manifest and Apple touch icon so iPhone can use the Sales Tracker growth-chart logo instead of the old “C”.

## Upload these files to the repository root

- `manifest.webmanifest`
- `icons/apple-touch-icon.png`
- `icons/icon-192.png`
- `icons/icon-512.png`

## Update `index.html`

Open `index.html` and add the contents of `index-head-snippet.html` inside the existing `<head> ... </head>` section. Do not replace the whole file.

Commit the changes to the `main` branch and wait for GitHub Pages to finish deploying.

## Important: refresh the iPhone Home Screen icon

iOS often caches a web app icon. After deployment:
1. Remove the old Sales Tracker shortcut from the iPhone Home Screen (this does not delete your website or GitHub files).
2. Open `https://kbeattie195.github.io/Sales-Tracker/` in Safari.
3. Tap Share → Add to Home Screen.
4. Add it again. The new icon should now be used.

If the icon is still old, wait a few minutes and repeat after clearing the old shortcut.

## Dashboard upgrade

This patch only fixes the Home Screen icon. To safely add revenue charts, product images, and a monthly leaderboard without overwriting your existing app or local data, provide the current `index.html`, `app.js`, and `styles.css` files (or upload a ZIP of the repository).
