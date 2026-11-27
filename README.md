# Oswin Wenlock

A simple personal website, written as a letter. Plain HTML and CSS, with no dependencies or build step.

Open [index.html](./index.html) directly in a browser, or serve this directory:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

The colour theme follows the device’s light or dark appearance preference. A subtle, tiled SVG grain gives both themes a paper texture.

Crimson Pro Regular and Italic are self-hosted in [fonts/](./fonts/), under the included [SIL Open Font License](./fonts/OFL.txt). No external font service is used.

To publish, upload [index.html](./index.html), [style.css](./style.css), [monogram.svg](./monogram.svg), [paper-texture.svg](./paper-texture.svg), [social-preview.png](./social-preview.png), and the [fonts/](./fonts/) directory to any static web host.

The monogram and X logo are inline SVGs in [index.html](./index.html). The favicon and paper texture remain separate SVG files.

The canonical URL and social sharing metadata use https://owenlock.com/. The sharing preview is a 1200 × 630 PNG matching the letter design.
