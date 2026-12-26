# Paper & Paste

Wallpaper drawn to order. Pick a motif, tune the repeat, and hang it in a room before you commit the walls.

**Live site:** https://vadym-rogynskyi.github.io/paper-and-paste/

![Screenshot of Paper & Paste](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Eight original motifs with seamless repeats
- Live room with lamp, sofa and time of day
- Color, scale, offset and mirror controls
- Roll calculator with pattern match waste
- Print-ready tile export

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
