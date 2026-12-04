# yoavellinson.github.io

Personal academic website, served by GitHub Pages as plain HTML/CSS (no build step).

## Editing
- `index.html` — all content. Search for `TODO` to find placeholders.
- `style.css` — styling (supports light/dark mode automatically).
- `assets/` — put `profile.jpg` (then update the `<img>` src) and `cv.pdf` here.

## Preview locally
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish
Push to `main`; GitHub Pages deploys automatically to https://yoavellinson.github.io.
