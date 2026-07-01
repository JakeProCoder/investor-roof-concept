# Investor Roof — concept

A mobile-first marketing concept for a roofing service aimed at real-estate investors. The pitch: convince a cost-focused owner in about ten seconds that these people run the same math they do and can do the roof cheap and fast, then capture the address(es) as a lead.

Single self-contained page. No build step, no dependencies.

## Run it

Serve the folder with any static server and open the page:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## What's here

- `index.html` — the full page (styles + script inline).
- `public/house/` — house-preview images used by the shingle-color / metal / tier viewer.
- `PRODUCT.md` — the locked brief (positioning, voice, design system, exclusions).

## Design system

- Palette: copper-on-slate ("G1B"). Copper is the only chromatic color, reframed as weathered roofing metal. Cool-neutral / slate grounds. Never gold, cyan, or blue.
- Type: Zilla Slab (heavy slab-serif display) + Inter (body).
- Corners: hard 90°, no rounding.
- One interactive centerpiece: a non-priced house viewer (shingle color swatches, a metal-accents toggle, and a 30- vs 50-year durability tier).

## Concept placeholders

Marked in-page and pending real assets: brand name / wordmark (`[BRAND]`), roof-count (`[N]`), service area (`[Metro]`), tap-to-call number (`[phone]`), GAF shingle line + color names, warranty backer, references, and the business entity name. No pricing figures are shown anywhere by design.
