# Meridian — demo storefront

A small, single-page ecommerce store for a fictional coffee roaster. Built as a
self-contained `index.html` with plain HTML, CSS, and JavaScript — no build step,
no dependencies, no framework.

## Features

- Product roster rendered from a JS data array (swap in your own products in one place)
- Add to cart, adjust quantities, remove items
- Slide-out cart drawer with live subtotal and a free-shipping threshold
- Fully responsive (3 → 2 → 1 column), keyboard-accessible, respects reduced motion

## Run it

Just open `index.html` in a browser. That's it.

For a local server (optional):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customize

All products live in the `products` array near the top of the `<script>` block in
`index.html`. Each entry takes a name, origin, roast level (1–5), altitude, process,
price, and tasting notes. Edit that array and the page rebuilds itself.

## Deploy (GitHub Pages)

Push this repo to GitHub, then in **Settings → Pages**, set the source to the
`main` branch / root. Your store goes live at
`https://<your-username>.github.io/meridian-shop/`.

## License

MIT — do whatever you like with it.
