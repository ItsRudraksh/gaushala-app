# Gaushala — Post-Redesign Audit & Remaining Fixes (Agent Prompt)

> Follow-up report from auditing the live redesigned staging app (`2026-12-25`).
> **~88% of Pass 1–3 defects are already fixed** (XSS `5 → 0`, `/super/` `POST /logout`, branded `403`, 50/page `Audit log` pagination, `0px` mobile/`320px`/landscape overflows, fixed `.toast`, `scrollbar-gutter: stable`, desktop `.cred-box` zero push, `tabular-nums`, `window.confirm()` `4 → 0`, `favicon` `200`, `<16px` inputs `0`, anchor clearance `+56px`, `0` ungated `:hover`, `0` `100vh`, `Bricolage Grotesque` + `Public Sans` loaded, `axe-core` `14/17` views clean, `0` console errors).
>
> Evidence screenshots live in `screenshots-after/` (**258 PNGs**: `desktop/` 97, `tablet/` 55, `mobile/` 87, `edge/` 19).

---

## Copy-Paste Prompt for Your AI Coding Agent

```text
Inspect the actual Gaushala repository first and apply the remaining post-redesign
audit fixes below (single Light mode, English only). Do NOT blindly rewrite working
parts of the redesign — keep everything that already passed (XSS escaping, 50/page
audit pagination, fixed toast, branded 403, POST /logout, mobile drawer, fonts,
tabular-nums, anchor scroll-margin-top, focus-visible, active press feedback,
gated :hover).

Verify every file path, CSS selector, DTO, and Spring Security rule in the real
repo before editing. Fix items in priority order:

=== P0 — MUST FIX (SECURITY / RBAC) ===
1. #superLink ("Platform Console") visibly leaks to VIEWER, OPERATOR, and ADMIN.
   - Cause: `.side-link { display: flex; }` overrides the HTML `hidden` attribute
     set by `loadMe()` in `/admin/app.js`.
   - Fix: Add `[hidden] { display: none !important; }` globally in shared/tokens CSS
     (and verify `viewer`, `operator`, and `admin` do NOT see Platform Console;
     only `SUPER_ADMIN` sees it).
   - Evidence: `screenshots-after/desktop/after__viewer__overview.png`.

2. `GET /api/admin/audit` still returns HTTP 200 for VIEWER and OPERATOR (and
   "Audit log" remains visible in their sidebar).
   - Fix: Confirm intended RBAC policy with the team/backend config. If audit trail
     should be ADMIN / SUPER_ADMIN only, restrict `/api/admin/audit` in Spring
     Security to ADMIN/SUPER_ADMIN and hide the `Audit log` nav item when the user
     lacks permission (keep try/catch on fetch returning [] on 403).

=== P1 — HIGH PRIORITY (CLS, CONTRAST, CLIPPING, OVERFLOW, DATA/MEDIA) ===
3. `/web/` `#tenantSlot` causes CLS 0.94 desktop / 0.93 mobile on late banner load,
   and `footer.site-foot` shifts on cold load (CLS 0.086 desktop / 0.201 mobile).
   - Cause: `#tenantSlot` has `min-height: 0` and expands above `<main id="app">`,
     pushing it down +53px desktop / +74px mobile.
   - Fix: Render the tenant banner as a fixed bottom/top overlay OR reserve banner
     height before load; also render sized skeleton placeholders inside
     `#gaushalaGrid`, `#cowGrid`, and `#productGrid` during cold load so the footer
     stays put. Target CLS < 0.01 on load and 0 on banner arrival.

4. `QA Temp Cat` expense chip (`#2a9d8f`) fails WCAG AA contrast (3.32:1).
   - Cause: The earlier `L < 0.35` heuristic picked `#FFFFFF` (3.32:1) instead of
     `#122220` (4.86:1).
   - Fix: Update `chipInk(hex)` to compute actual WCAG relative-luminance contrast
     ratio against BOTH `#FFFFFF` and `#122220`, and return whichever ratio is
     higher (guaranteeing >= 4.5:1 on every valid hex color).

5. `Reports` KPI cards clip digits on large INR amounts and wrap `-` onto its own line.
   - Observed: `₹1,25,000.00` (`Day expenses`) and `₹1,25,450.00` (`All expenses`)
     clip their trailing digit at 1920px desktop; `Net (in − all exp)` breaks `-`
     above `₹1,25,450.00`.
   - Fix: Widen `.cards` minmax (e.g. `repeat(auto-fit, minmax(200px, 1fr))`), use
     `font-size: clamp(1.2rem, 1.8vw, 1.55rem)` or tighter responsive sizing, and
     add `white-space: nowrap` (or `overflow-wrap: normal` with enough width) on
     currency values so `-₹1,25,450.00` stays on one line without clipping.
   - Evidence: `screenshots-after/desktop/after__admin__reports.png`.

6. Mobile/Tablet (<1100px) `.cred-box` renders off-screen below the Tenants list.
   - Observed: On desktop `1920px` `#credPanel` opens cleanly in a sticky 320px
     right column (0px push), but on `<1100px` it stacks after `<section id="content">`,
     hiding the one-time password below all 9 tenants while the toast overlaps
     "Tenants (9)".
   - Fix: On `<1100px`, render `#credPanel` above the list OR open it inside a
     focused `<dialog>`/drawer and ensure fixed toasts never overlap headings.
   - Evidence: `screenshots-after/mobile/after__super__cred-box.png`.

7. `Day expenses` worst-case overflow & mobile chip stretching.
   - Observed: Unbreakable long category name (`Benachrichtigungseinstellungen`)
     causes +11px overflow (`401px` on `390px`) in `.exp-head` beside `.exp-total`
     `-₹42,500.75`; desktop `160px` rail chip clips ~4 chars; on mobile `.exp-rail`
     stretches the last chip (`QA Temp Cat`) vertically next to `#newCatForm`.
   - Fix: Add `min-width: 0; overflow-wrap: anywhere;` on `.exp-head` text and
     `.exp-chip` (desktop & mobile), and move `#newCatForm` outside the flex-wrap
     `.exp-rail` row on mobile so chips keep their natural 44px height.
   - Evidence: `screenshots-after/mobile/after__break__admin-dayexp-worst.png`.

8. Stray `"-"` city filter chip on `/web/` and `"Gauvan Seva Dham (-)"` in `#/donate`.
   - Cause: `Gauvan Seva Dham` has `city: "-"`, and `cities()` only uses
     `.filter(Boolean)`.
   - Fix: Filter out empty/whitespace/`"-"` values when building city filter chips
     and dropdown labels (omit `(-)` suffix when city is missing or `"-"`).

9. Repeated synthetic placeholder photos across every `/web/` card.
   - Observed: All 9 Gaushala cards repeat `hero-courtyard.jpg`; all 15 Cows
     alternate 2 images; all 14 Products alternate 2 images.
   - Fix: Replace with real per-entity sanctuary photos when backend supports
     `imageUrl` (keep explicit `width`/`height`, `object-fit: cover`, `onerror`
     fallback). Until real photos exist, consider clean neutral typographic/icon
     cards or distinct assets so cards aren't identical clones.

=== P2 — QUICK POLISH ===
10. Mobile `/web/` top `#0E3B3E` header shows a small white strip on the right edge
    (caused by `scrollbar-gutter: stable` on narrow mobile viewports). Use
    `scrollbar-gutter: auto` on `@media (max-width: 900px)` (keep `stable` on
    desktop) or extend header background full-bleed cleanly.
11. `/super/` `#tenantSearch` input sits outside `.form`, rendering with
    browser-default styling, clipped placeholder, and 0px gap before the dark
    table header. Apply the standard input styling (`min-height: 44px`,
    `font-size: 16px`, border/radius/padding), shorten placeholder to fit, and
    add `margin-bottom: 12px`.
12. `/super/` `#actForm` ("Activate / renew") and `#provForm` ("Issue admin")
    have no `Cancel` button to close `#actionPanel`. Add a ghost `Cancel` button
    that hides/clears `#actionPanel` cleanly.
13. `/admin/` `Orders` `#slipForm` still uses `<input name="orderId" type="number">`
    instead of a `<select>` populated from `state.orders` (`#id · Product · Customer`).
14. `/admin/` `Import Excel` `<label class="btn ghost">` lacks
    `display: inline-flex; align-items: center;`, making it sit taller and
    top-aligned beside `Export Excel`.
15. `/admin/` `Labour`: when `payType` switches to `CONTRACTUAL`, disable or hide
    `dailyWageInr` (and vice versa for `contractAmountInr` on `DAILY_WAGE`) so
    operators don't enter the wrong pay field.
16. A11y / micro-polish:
    - Wrap `.auth-foot` in `<footer>` on `/login.html` and `/register.html`
      (clears the last 2 `axe-core` `region` warnings -> 17/17 clean!).
    - Raise `"Sign in"` link tap target on `/register.html` from `48×21px` to
      `>= 44px` height (and `"-"`, if ever kept, should never be `<44px`).
    - Pluralize `Cows`, `Products`, and `Adoptions` on `/web/` (`1 Cow`,
      `1 Product`, `1 Adoption` — currently only `Gaushala` uses `UI.plural()`).
    - Format huge `Overview` integer counts with `.toLocaleString('en-IN')`.
    - Guard direct `/web/#/products/:id` loads before the catalog fetch completes
      (show a loading state instead of `"— /"` and empty `<h1>`).
    - Remove `border-left: 4px` `side-tab` styling on `admin/index.html:37` and
      `super/index.html:37` notices to clear the 2 `impeccable detect` warnings.
    - Optional: convert remaining fixed `px` font sizes in `/admin/` to `rem` so
      200% OS/root text-size zoom scales properly.

=== VERIFICATION GATE BEFORE CALLING DONE ===
Re-run headless verification across 1920x1080, 768x1024, 390x844, 320x568,
844x390 landscape, dir="rtl", and --hide-scrollbars false:
- Confirm `viewer`, `operator`, `admin` CANNOT see `#superLink` and check
  `/api/admin/audit` status matches intended RBAC.
- Confirm XSS check stays at 0 injected `<b>`/`<em>` nodes across all surfaces.
- Confirm CLS < 0.01 on `/web/` cold load AND `#tenantSlot` arrival, 0px on
  `.toast`, scrollbar switch, and desktop `.cred-box`.
- Confirm `Reports` KPIs show full `-₹1,25,450.00` without clipping or break.
- Confirm `dayexp` worst-case German word has 0px overflow at 390px and
  `QA Temp Cat` (`#2a9d8f`) passes WCAG AA >= 4.5:1.
- Confirm `axe-core` = 0 violations on ALL 17/17 audited views,
  `impeccable detect --json` = 0 errors & 0 warnings, and 0 console/404 errors.
- Smoke-test sticky hover, tap delay, iOS 16px non-zoom, safe areas, and
  software keyboard on a real phone before final release.
```

---

## Remaining Summary Table

| # | Priority | Area | Status to Verify |
|---|---|---|---|
| 1 | P0 | `#superLink` CSS `[hidden]` leak | Hidden for `viewer`, `operator`, `admin` |
| 2 | P0 | `GET /api/admin/audit` RBAC | `403` (or documented policy) for `viewer`/`operator` |
| 3 | P1 | `/web/` `#tenantSlot` & footer CLS | `CLS < 0.01` on cold load & banner arrival |
| 4 | P1 | `QA Temp Cat` chip contrast | `>= 4.5:1` via dual contrast-ratio check (`#122220` = `4.86:1`) |
| 5 | P1 | `Reports` KPI clipping & `-` wrap | Full `-₹1,25,450.00` on one line |
| 6 | P1 | Mobile/tablet `.cred-box` placement | Visible immediately above list or in modal/drawer |
| 7 | P1 | `Day expenses` German word & chip stretch | `0px` overflow at `390px`, natural chip height |
| 8 | P1 | `"-"` city filter chip & `Gauvan Seva Dham (-)` | Filtered out / clean fallback |
| 9 | P1 | Repeated synthetic `/web/` photos | Real photography or neutral fallback cards |
| 10–16 | P2 | Mobile header gutter, `#tenantSearch`, `/super/` `Cancel`, `Orders` select, `Import Excel` align, `CONTRACTUAL` toggle, `.auth-foot`, `44px` link, plurals, `#/products/1` load guard, `side-tab` warnings | All clean; `axe-core` `17/17` |
