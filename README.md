# Zephyr Land and Sea Ventures — landing pages

Two coded landing pages for sister companies under **Zephyr Land and Sea
Ventures** (Squamish, BC), built from the concept mockups.

| Page | File | Theme |
|------|------|-------|
| Parent hub | `index.html` | Navy split screen linking both brands |
| Zephyr Sailing School | `sailing.html` | Deep navy / gold, nautical |
| Zephyr Construction | `construction.html` | Forest green / copper, earthy |

## Structure

```
index.html            Parent hub
sailing.html          Sailing School landing page
construction.html     Construction landing page
css/styles.css        Shared stylesheet, themed per brand
assets/               Image, logo, and icon assets (see ASSETS.md)
```

Both brand pages share one stylesheet (`css/styles.css`). The look is
switched entirely by the `theme-sailing` / `theme-construction` class on
`<body>`, which sets CSS custom properties (colors, hero overlay, button
styles). Sections are identical in structure, so copy and assets are the
only per-page differences.

## Viewing

Everything is static HTML/CSS with a touch of vanilla JS (the experience/
project carousel arrows). Open `index.html` in a browser, or serve locally:

```
python3 -m http.server 8000
# then open http://localhost:8000
```

## Assets

All assets from the mockup asset pack live under `assets/<brand>/`. See
[`ASSETS.md`](ASSETS.md) for the full manifest and notes. Icons and logo
marks were trimmed of transparent padding so they render centered; line
icons placed on dark bands are whitened via a CSS filter (`.i-invert`).
Wordmarks are rendered as styled text (using the `wind_mark` glyph) rather
than the faint raster wordmark PNGs, for crispness.

## Notes

- Fonts: Newsreader (headings), Inter (UI/body), Parisienne (signatures),
  loaded from Google Fonts.
- Responsive: cards collapse 4→2→1, the purpose band and about section
  stack, and the top nav hides on narrow screens.
- All links (nav, CTAs, footer) are placeholders (`#`) — these are landing
  pages, not a full multi-page site.
