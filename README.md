# JMO Plot Web App

Hosted GitHub Pages build for JMO Plot.

URL: https://jvmisxn.github.io/jmo-plot/

## How to run

This branch holds only the built web app (`index.html` plus the bundled files in `assets/`). The source code isn't in this repo.

- **Online:** open https://jvmisxn.github.io/jmo-plot/ (GitHub Pages serves this branch).
- **On your computer:** the page loads its files from `/jmo-plot/`, so serve the folder that contains this repo folder (it must be named `jmo-plot`), then open http://localhost:8000/jmo-plot/. Opening `index.html` straight from disk won't load.

```
cd ..   # the folder that contains jmo-plot/
python3 -m http.server 8000
```
