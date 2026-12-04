# The Espresso Oracle

A one-page oracle. Press the button, a pen-drawn espresso machine pours a shot, and a cozy message appears on the mug.

Plain HTML, CSS and JavaScript in a single `index.html`. No build step, no dependencies. The handwriting font (Shadows Into Light) loads from Google Fonts and falls back to a system handwriting font if offline.

## Run locally

Open `index.html` in a browser.

## Publish on GitHub Pages

1. Push this folder to a GitHub repository (files at the repo root).
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-user>.github.io/<repo-name>/`.

## Change the messages

The 30 messages are the `Q` array near the bottom of `index.html`. Add, remove or rewrite lines there. Messages of about 40 characters or fewer fit on the mug best.

## Change the look

Colors are two variables, `--bg` and `--ink`, at the top of the `<style>` block (with a dark-mode pair below them). The machine is inline SVG in the `<svg id="stage">` element.
