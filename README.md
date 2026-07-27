# indiancivilengineer.com

Single-page site for the **Water Supply Handbook** and the **Sewerage Handbook**
by Er. C.D. Gupta and Er. V.K. Gupta.

## Structure

```
index.html      the entire site — inline CSS and JS, no dependencies
images/         book cover artwork
netlify.toml    publish directory and cache headers
site-data.json  site content as structured data (reference, not used at runtime)
```

There is no build step, no framework and no external requests — no CDN scripts,
no web fonts, no analytics. Opening `index.html` in a browser renders the
finished site.

## Local preview

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening the file directly with `file://` also works.

## Deployment

Hosted on Netlify, publishing the repo root. Pushing to `main` deploys.
The domain `indiancivilengineer.com` is registered with GoDaddy and points at
Netlify.

## Editing notes

- Section anchors (`#home`, `#publications`, `#about`, `#contact`) are used by
  the nav, the scroll-spy and the footer — keep the `id` attributes if you move
  markup around.
- Cover images carry `width`/`height` attributes matching their real pixel
  dimensions so the browser reserves space before they load. If you replace an
  image, update those attributes to match.
- Both covers share a 1.375 height:width ratio so they sit consistently side by
  side. Keep that ratio when swapping artwork.
- The copyright year is filled in at runtime by JS — no yearly edit needed.
