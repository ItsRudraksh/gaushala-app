# Expiring External Image URL Audit (Stitch HTML References)

> **WARNING FOR AI AGENTS & DEVELOPERS:** Google Stitch HTML exports embed signed `lh3.googleusercontent.com` URLs that **expire**. Never copy these URLs into production code. Treat `designs/stitch/*.html` strictly as structural/layout reference and use local assets from `designs/assets/` (or real sanctuary photography once the backend adds `imageUrl`).

## Affected Files (45 URLs across 7 files)

| File | Expiring URLs | Required Replacement |
|---|---:|---|
| `desk-cows-desktop.html` | 6 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `desk-cows-mobile.html` | 4 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `pub-cow-detail-desktop.html` | 1 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `pub-gaushala-detail-desktop.html` | 6 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `pub-home-desktop.html` | 13 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `pub-home-tablet.html` | 11 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |
| `pub-product-detail-desktop.html` | 4 | Replace with local `designs/assets/*` or backend `imageUrl` with `onerror` fallback |

## Already Clean (Local Assets Bundled)

- `pub-home-mobile.html` — patched to `../assets/hero-courtyard.jpg`, `../assets/stitch-cow-ganga-courtyard.jpg`, `../assets/product-bilona-ghee.jpg`
- `pub-cow-detail-mobile.html` — patched to `../assets/cow-gir-portrait.jpg`
- `desk-products-desktop.html` — uses crisp inline SVG category icon badges (no external images)
- All remaining 37+ Stitch HTML files contain **0** external image URLs.

## Clean Local Replacement Assets (`designs/assets/`)

- `hero-courtyard.jpg` — 16:9 morning Gaushala courtyard (synthetic, Nano Banana)
- `cow-gir-portrait.jpg` — 4:3 Gir cow portrait (synthetic, Nano Banana)
- `product-bilona-ghee.jpg` — 4:3 desi bilona ghee jar (synthetic, Nano Banana)
- `stitch-cow-ganga-courtyard.jpg` — full-body Gir cow courtyard (synthetic, Stitch)
- `stitch-product-ghee-jar.jpg` — alternate ghee studio jar (synthetic, Stitch)
- `favicon.svg` — courtyard-arch SVG brand mark (`#0E3B3E` / `#9B5306`)
