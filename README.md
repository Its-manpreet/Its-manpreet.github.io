# msdhaliwal.in

Source for [msdhaliwal.in](https://msdhaliwal.in), the portfolio of Manpreet Singh Dhaliwal: a computer engineering student at Thapar Institute of Engineering and Technology, Patiala.

It's a single page you scroll through, written by hand in HTML, CSS and JavaScript. There's no framework and no build step. GitHub Pages serves `master` as it is.

## Stack

- **Motion**: GSAP with ScrollTrigger and Draggable, and Lenis for smooth scrolling
- **3D sky**: three.js. Stars fly past as you scroll, and a point mesh changes shape for each chapter.
- **Type**: Bricolage Grotesque and Inter, self-hosted as woff2
- **Live stats**: a Python stdlib script plus a daily GitHub Action that pulls Hackatime and GitHub figures

Every vendor script is self-hosted in `assets/vendor/`. The page loads nothing from a third-party origin unless three.js fails to load locally.

## Layout

```
index.html                  the page: hero → Quoter → CloudKeep → Sensory Shield → also built → now → contact
resume.html                 printable résumé, one A4 page
404.html
assets/css/site.css         design tokens and every style for the page
assets/css/resume.css       résumé, screen and print
assets/js/site.js           chapters, guide line, name animation, chips, cursor, live stats, three.js sky
assets/vendor/              gsap, ScrollTrigger, Draggable, lenis, three.module
assets/fonts/               woff2, latin + latin-ext
assets/img/og.png           1200×630 social card
data/live.json              generated, don't edit
scripts/fetch_stats.py      writes data/live.json
.github/workflows/stats.yml runs the script daily at 02:17 UTC, commits only if the numbers changed
favicon.*, icon-*.png, apple-touch-icon.png, site.webmanifest
sitemap.xml, robots.txt, CNAME, .nojekyll
```

## How it fits together

**Chapters.** Each `<section class="ch" id="cN">` in `index.html` has a matching entry in the `CH` array at the top of `site.js`:

```js
{ bg: '#12071d', ac: '#c58bff', sh: 3, sd: -1, n: 'Sensory Shield' }
//  background   accent        shape  side     label on the guide dot
```

ScrollTrigger watches every section. When a section reaches the middle of the screen, the background and the `--ac` accent tween to its values and the sky morphs into shape `sh`. That shape sits on side `sd`: `1` is right, `-1` is left.

**Sky shapes.** `startSky()` builds seven point clouds of 160 points each in `S[0..6]`:

| # | Chapter | Shape |
|---|---|---|
| 0 | Hello | trefoil knot |
| 1 | Quoter | Möbius strip |
| 2 | CloudKeep | stacked rings (a bucket) |
| 3 | Sensory Shield | domed shield with a check mark; it sways instead of spinning |
| 4 | Also built | jittered lattice |
| 5 | Now | double helix |
| 6 | Contact | orrery, three tilted rings |

Points ease toward the active shape every frame. Lines join any pair closer than about 1.75× the shape's median neighbour spacing, measured once per shape. To add a shape, push exactly 160 points into a new `S[n]`.

**Guide line.** `route()` lays a spline through the gutter between text columns. Text stops at 46vw on the left and starts at 54vw on the right. Scroll progress maps onto the spline, and the dot labels whichever chapter it is passing.

**Live numbers.** On load, `site.js` shows a snapshot (`SNAP`) embedded in the file, then fetches `data/live.json` and replaces it. `fetch_stats.py` reads Hackatime user `MSDhaliwal` and GitHub user `Its-manpreet`. It needs no secret; in Actions, `GITHUB_TOKEN` only raises the rate limit.

**Fallbacks.**
- With JavaScript off, every word is still in the HTML.
- `prefers-reduced-motion` turns off smooth scrolling, the sky, the guide animation and the name animation.
- Without WebGL, a CSS starfield replaces the sky.

## SEO

- One `<h1>` carrying the full name, in the raw HTML. The JS splits "Dhaliwal" into letters without duplicating the text.
- A JSON-LD `@graph` in `index.html`: `WebSite`, `ProfilePage`, a `Person` (birthplace, schools, `sameAs`), and an `ItemList` of projects. `resume.html` points back to the same `#person`.
- Open Graph and Twitter tags, plus favicon files Google can crawl. Search results ignore data-URI icons.
- `sitemap.xml` with `lastmod`. **Update the dates whenever the page content changes.**

## Run it locally

`fetch` doesn't work from `file://`, so serve the folder:

```bash
python3 -m http.server 8080
```

To refresh the numbers by hand:

```bash
python3 scripts/fetch_stats.py
```

## Licence

The code is free to read and learn from. The copy, résumé and images are mine.
