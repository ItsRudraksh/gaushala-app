# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

design-only: Stitch MCP screens (desktop, tablet, mobile) + Nano Banana bespoke comps/plates + DESIGN.md / W3C & Tailwind design tokens + static HTML visual review gallery. No production application code is implemented in this workspace.

## Users

1. **Public Donors, Adopters & Shoppers** *(inferred from `/web/` audit)*: Individuals browsing indigenous cows for monthly adoption/sponsorship, purchasing farm products (A2 milk, desi bilona ghee, panchgavya, gobarya incense, fodder sponsorships), and exploring verified Gaushalas.
2. **Gaushala Field Operators (`OPERATOR`)** *(inferred from `/admin/` audit)*: Daily sanctuary staff recording cow health/feeding care updates, day-to-day expenses (fodder, vet, transport, utilities, labour cash), worker attendance (daily wage / contractual), kind donations, shop order slips, and evening cash batch closes — often on phones in bright daylight.
3. **Trust / Sanctuary Viewers (`VIEWER`)** *(inferred from `/admin/` audit)*: Read-only auditors, trustees, or donors reviewing counts, ledgers, reports, expenses, SMS logs, and audit trails without edit/delete rights.
4. **Gaushala Admins (`ADMIN`)** *(inferred from `/admin/` audit)*: Sanctuary managers with full tenant CRUD, delete permissions, Excel catalog import/export, financial reporting, and tenant RBAC user management.
5. **Platform Super Admins (`SUPER_ADMIN`)** *(inferred from `/super/` audit)*: Multi-tenant operators creating organizations, onboarding Gaushalas under subdomains (`{slug}.gauteerath.org`), activating/renewing subscription periods, and issuing one-time tenant admin credentials.

## Product Purpose

An end-to-end digital platform uniting public seva (cow adoption, donations, and direct Gaushala farm-product ordering) with day-to-day multi-tenant Gaushala operations, cash/expense accounting, labour attendance, reporting, and platform subscription administration. Success means donors trust and act immediately on `/web/`, operators finish daily logs cleanly on a phone in seconds without mis-taps or lost data, and admins/super-admins govern finances and tenants with zero ambiguity.

## Positioning

Combines a transparent, live multi-Gaushala public catalog with a dedicated, role-gated sanctuary operator desk (including POS-style day-expense tracking tied directly to active labour records and evening cash batch reconciliation) and multi-tenant SaaS onboarding — all under one calm, trustworthy system.

## Operating Context

- **Public browsing:** Desktop and mobile web visitors comparing Gaushalas, cows, and monthly subscriptions/products, plus trust managers submitting new organization registrations (`/register.html`).
- **Field & desk operations:** Used daily on mobile phones (`320–390px`, portrait and landscape, often outdoors in daylight) and desktop workstations (`1280–1920px+`, including Windows visible scrollbars).
- **Financial rituals:** Evening cash batch reconciliation, monthly order slips, donor receipt notifications (SMS log stub), Excel (`.xlsx`) catalog import/export, date-range financial summaries (`₹` INR, Indian grouping `en-IN`).
- **Language & Theme (user-confirmed):** **English only**, **single Light theme mode only** for this redesign pass.

## Capabilities and Constraints

- **Confirmed constraints:** Design deliverables only (no production coding). English only. Single Light mode only. Must account for real multi-role permissions (`VIEWER`, `OPERATOR`, `ADMIN`, `SUPER_ADMIN`), subdomain pattern `{slug}.gauteerath.org`, `en-IN` INR currency, and Android APK download link on `/web/`.
- **Real entities & modules preserved:** Public (`Gaushalas`, `Cows for adoption`, `Products`, `Register`, `Operator login`, `Download Android APK`), Auth (`/login.html`, `/register.html`, `403` guard), Operator Desk (17 views: `Overview`, `Gaushalas`, `Cows`, `Products` + `Categories`, `Donations`, `Cash batches`, `Kind donations`, `Orders` + slips, `Adoptions`, `Day expenses` + custom color categories + `Labour cash` mapping, `Labour` + `Attendance`, `Sponsor expenses`, `Reports`, `SMS log`, `Import / Export`, `Audit log`, `Users`), Platform Console (`Tenants`, `Organizations`, `Subscriptions`, one-time `.cred-box` credential issuance).
- **Must fix in design (from Passes 1–3 audit):** Horizontal overflow up to `+577px` on mobile, landscape `844×390` nav crowding, clipped `.cred-box`, `13.6px` inputs (raise to `>=16px`), touch targets `<44×44px`, `135px` mobile / `77px` desktop sticky-header anchor occlusion, in-flow `.toast` & `#tenantBanner` & `.cred-box` layout shifts (target `CLS = 0`), missing `scrollbar-gutter: stable` & `tabular-nums`, hardcoded plurals, unreadable custom dark expense chips, `null`/`NaN` currency rendering, unpaginated 1,000-row audit log, 4 blocking `window.confirm()` dialogs, `/super/` logout & switcher gaps, Spring Whitelabel `403`, `/register.html` `3.32:1` contrast fail, missing `<main>` landmark & empty `<th>` headers, and missing favicon.
- **Explicitly noted assumptions (delegated autonomy):** Brand name stays **"Gaushala"**; no real logo/photography supplied yet (synthetic bespoke imagery generated for design comps will carry explicit provenance tags and be replaceable).

## Brand Commitments

- Keep the name **"Gaushala"** and domain pattern `{slug}.gauteerath.org`.
- Preserve honest, dignified, grounded tone — no hype, no gamification, no exaggerated charity guilt.

## Evidence on Hand

- **970 baseline screenshots** (Passes 1–3) in `screenshots/{desktop,tablet,mobile,edge}/` covering every role, view, empty/error/loading/validation/toast state, `break-ui` worst-case data, environment matrix, CLS flashes, mobile anchor occlusion, and focus/a11y checks.
- **Complete frontend architecture & API contract** observed during live read-only inspection across `/web/`, `/login.html`, `/register.html`, `/admin/`, and `/super/`.
- **No supplied photography, logos, or verified impact testimonials:** Any hero/cow/product photography generated during redesign is clearly labeled synthetic placeholder imagery; zero fabricated donor counts, tax-exemption claims (`80G`, etc.), or customer quotes will be invented.

## Product Principles

1. **Trust through transparency:** Show real sanctuary details, cow care updates, transparent pricing (`₹`), and honest states — never invent claims or tax badges.
2. **Sunlight-clear field usability:** Light-mode-only, high-contrast legibility, `>=16px` inputs, `>=44px` tap targets, and calm one-handed mobile workflows.
3. **Zero surprises in money and permissions:** `tabular-nums` INR formatting, safe `—` for missing values, clear RBAC state cues, non-shifting overlays, and inline confirmation before destructive actions.
4. **Resilient under real data:** Gracefully handle long names/emails/slugs, Devanagari/non-Latin user data, dark custom category hexes, empty states, single items, and 1,000+ row ledgers.
5. **One system, two registers:** Public showcase earns emotional trust and action; authenticated operator/platform desks maximize clarity, consistency, and speed.

## Accessibility & Inclusion

- Target **WCAG 2.1 AA** across all surfaces (`>=4.5:1` normal text, `>=3:1` large text and UI controls, automated luminance-safe text on dynamic expense chips).
- Full keyboard operability with high-contrast `:focus-visible` rings, semantic landmarks (`<main>`, `<nav>`), labeled table headers, and `>=44×44px` touch targets on mobile.
- English UI copy, while rendering arbitrary user-entered Unicode (Devanagari, diacritics, CJK, RTL) gracefully.
