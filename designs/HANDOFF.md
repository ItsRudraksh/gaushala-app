# Gaushala — Design-to-Engineering Handoff Specification

**Deliverable Scope:** Design-only complete end-to-end redesign (zero production code written). Single Light mode, English only.

> [!IMPORTANT]
> **Treat all screens and contracts in this folder as design references — not 1:1 literal specs.**
> - `designs/stitch/*.png` and `*.html` are **mockups populated with synthetic sample data**; recreate them cleanly in code inside the target repo's own architecture, components, and live data bindings (never copy raw Stitch HTML or hardcoded mock content).
> - `designs/API_CONTRACT.md` is a **derived point-in-time snapshot** from staging frontend JS; always verify every endpoint, payload, validation limit, CSRF requirement, and RBAC rule against the actual backend source before coding. Where real backend behavior differs from a mockup, adapt the UI honestly.

**Stitch Project:** `Gaushala — End-to-End Redesign` (`projects/1996772270591856295`)
- `Persuade` Design System: `assets/9901086713659265121` (`Bricolage Grotesque` + `Public Sans`)
- `Operate` Design System: `assets/2520291779306477531` (`Public Sans` + `JetBrains Mono`)

## Key Artifacts

- **Exact API, Payload & RBAC Contract:** [API_CONTRACT.md](API_CONTRACT.md) *(verbatim from live JS + `[EXISTS]` / `[CLIENT-DERIVED]` / `[NEEDS BACKEND]` tags)*
- **AI Agent Build Spec & Stitch Errata:** [AGENT_IMPLEMENTATION_SPEC.md](AGENT_IMPLEMENTATION_SPEC.md) *(copy-paste starter prompt, core JS/CSS helpers, Pass 3 automated acceptance gate)*
- **Expiring URL Audit:** [EXPIRED_LH3_AUDIT.md](EXPIRED_LH3_AUDIT.md) *(flags 45 expiring `lh3.googleusercontent.com` URLs in 7 Stitch HTML files)*
- **Canonical Design System:** [DESIGN.md](../DESIGN.md) (`@google/design.md lint`: `0 errors, 0 warnings`)
- **Product Truth:** [PRODUCT.md](../PRODUCT.md)
- **Exported Design Tokens (`designs/tokens/`):**
  - `tokens.dtcg.json` — W3C Design Tokens Format (Figma Variables / Style Dictionary ready)
  - `tokens.css` — CSS Custom Properties
  - `tailwind-v4.css` — Tailwind v4 `@theme` block
  - `tailwind-v3.json` — Tailwind v3 `theme.extend` JSON
- **Interactive Review Gallery:** `designs/gallery/index.html` (all **47** redesigned screens paired side-by-side against Pass 1–3 baseline captures + token swatches + editorial photography + asset provenance)
- **Editorial Photography (`designs/assets/`):**
  - `hero-courtyard.jpg` — Nano Banana synthetic courtyard photo (replace with real sanctuary photography before launch)
  - `cow-gir-portrait.jpg` — Nano Banana synthetic Gir cow portrait
  - `product-bilona-ghee.jpg` — Nano Banana synthetic bilona ghee still life
  - `stitch-cow-ganga-courtyard.jpg` — Stitch generated Ganga courtyard portrait
  - `stitch-product-ghee-jar.jpg` — Stitch generated ghee studio jar
  - `favicon.svg` — Courtyard-arch brand mark (`#0E3B3E` / `#9B5306`)
- **Research Reports (`docs/research/`):**
  - `public-portal-research.md` (7 references: Farm Sanctuary, Best Friends, Charity: Water, Two Brothers, Akshayakalpa, Baymard, W3C WAI-ARIA APG)
  - `operate-desk-research.md` (shadcn/ui, Khatabook, Stripe, Vercel, RazorpayX, WAI-ARIA APG)

## Pass 3 Defect → Redesign Resolution Matrix

| Pass 3 Finding | Severity | Redesign Resolution |
|---|---|---|
| 5 unescaped `htmlCells=true` XSS sites (`/admin/app.js`) | P0 | Escape every data cell explicitly before rendering action/badge HTML; keep `dir="auto"` on user strings. |
| `/super/app.js:277` Sign out skips `POST /logout` | P0 | Match `/admin/` `POST /logout` + explicit `Tenant Operator Desk ↔ Platform Console` switcher. |
| `GET /api/admin/audit` returns HTTP `200` for `VIEWER` | P0 | Backend team to gate `/api/admin/audit` per RBAC policy; UI displays clear role scope indicator. |
| `+577px` mobile horizontal overflow (`967px` on `390px`) | P0 | `min-width: 0` on all grid children, `minmax(0, 1fr)` tracks, table → stacked labeled cards below `768px`. |
| `844×390` landscape nav fills 100% viewport | P1 | `56px` single-row sticky top bar + off-canvas `18rem` grouped Teal drawer + 4-item bottom quick-bar (hidden in short landscape). |
| `.cred-box` clipped on mobile + `+255px` shift | P1 | Anchored dismissible side panel / card, `overflow-wrap: anywhere`, `Copy → Copied!` fixed-width grid buttons, `"Shown once"` banner. |
| `#tenantBanner` CLS `0.59597` & in-flow `.toast` `+54px` | P1 | Reserved/bottom-anchored banner slot; `position: fixed` bottom-right toast overlay; exact-height loading skeletons. |
| `15px` Windows scrollbar jump | P1 | `scrollbar-gutter: stable;` on `html`. |
| `Candara` digit jitter (`+14.78px`) & `₹-42,500.75` / `NaN` / `null` / `"nully"` | P1 | `font-variant-numeric: tabular-nums` + `Intl.NumberFormat('en-IN')` → `-₹42,500.75` & `—` for non-finite/null. |
| Hardcoded plurals (`1 gaushalas · 1 cows`) | P2 | `Intl.PluralRules('en')` singular/plural formatting. |
| Unreadable `#1a1a1a`-on-`#111111` expense chips | P1 | Dynamic luminance contrast switch (`#FFFFFF` when `L < 0.35`, `#122220` otherwise) + `10px` color dot. |
| `13.6px` inputs (iOS zoom) & `<44×44px` touch targets | P1 | All `input`/`select`/`textarea` `>=16px` + `inputmode`; all touch controls `>=44×44px`. |
| `135px` mobile / `77px` desktop anchor occlusion | P1 | Single-row header (`56px`/`64px`) + `scroll-margin-top: 88px` on `#gaushalas`, `#cows`, `#products`. |
| Spring Boot Whitelabel `403` | P1 | Branded `403 Access Denied` screen with role pill + `Return to Operator Desk` / `Sign out`. |
| Unpaginated 1,000-row Audit Log (`55,279px`) | P2 | Server/client `25`/`50`-row pagination + search/actor/action/entity filters. |
| Plain-text Excel import error string | P2 | Structured Row-Level Import Report table (`Row #`, `Sheet`, `Column`, `Provided Value`, `Error Reason`). |
| 4 blocking `window.confirm()` dialogs | P2 | Inline 2-step `Delete` → `Confirm delete | Cancel`. |
| `/register.html` `3.32:1` contrast fail & `<main>`/`<th>` a11y gaps | P1 | `--on-surface-muted: #455956` (`7.46:1`), `<main>` landmark, non-empty `<th>` headers, `0` `:focus-visible`/`:active`/`transition` fixed. |
| Missing `/favicon.ico` (`404`) | P2 | Crisp `designs/assets/favicon.svg` linked in `<head>`. |

## Open Implementation Items Before Launch

1. **Replace synthetic photos** in `designs/assets/` with real sanctuary photography (and keep real `alt` text + explicit `width`/`height` attributes to preserve `CLS = 0`).
2. **Backend parity confirmations:**
   - Gate `GET /api/admin/audit` for `VIEWER` if audit trail should remain Admin/Operator-only.
   - Add pagination query params (`?page=&size=&q=&action=&actor=`) on `/api/admin/audit`, `/api/donations`, `/api/orders`.
   - Confirm exact DB column max lengths for client-side `maxlength` attributes.
   - Return structured JSON row-errors (`{ row, sheet, column, value, reason }`) from `POST /api/admin/data/import`.
   - Ensure `/super/` logout invokes `POST /logout` to invalidate the server session.
3. **Real-hardware phone check (`mobile-native`):** Confirm sticky hover gating, 300ms delay removal, `100dvh`/`100svh` URL bar behavior, `16px` iOS non-zoom, `viewport-fit=cover` safe areas, and `interactive-widget=resizes-content` software keyboard on actual iOS Safari & Android Chrome devices.
4. **Minor Stitch reference notes (do NOT copy literally into code):**
   - Treat Stitch HTML strictly as **layout/visual reference** — production build must use our clean `DESIGN.md` tokens, real inline Lucide SVGs, strict XSS escaping, and live `en-IN` formatters (never copy hardcoded sample strings like `© 2025` — use current year `2026`).
   - Optional web-only Stitch export: if stakeholders need Figma frames or Stitch's clickable **Play** prototype, open project `Gaushala — End-to-End Redesign` directly at `https://stitch.withgoogle.com`.

## Recommended Production Stack (When Ready to Code)

Per Emil Kowalski's `pick-ui-library`:
- **Option A (Modern App):** Vite + React + TypeScript + Tailwind v4 (`designs/tokens/tailwind-v4.css`) + **Base UI** (accessible drawer/dialog/tabs/select) + **Sonner** (fixed overlay toasts) + **Recharts** (30-day cashflow & channel charts) + **Motion** (reduced-motion-safe drawer/press) + **lucide-react**.
- **Option B (Zero-Build Spring Boot Drop-in):** Semantic HTML/CSS/JS consuming `designs/tokens/tokens.css`, native `<dialog>`/`popover`, and inline Lucide SVGs.
