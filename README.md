# Shafeeque's website

My personal portfolio, live at https://shafeequeonline.github.io/me/

It's plain HTML, CSS and JavaScript with no build step.

## Run it locally

```sh
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Publish

GitHub Pages serves the `gh-pages` branch. After committing a change to `master`, copy the site files across:

```sh
git switch gh-pages
git checkout master -- index.html styles.css script.js assets
git commit -m "Publish site"
git push
git switch master
```
