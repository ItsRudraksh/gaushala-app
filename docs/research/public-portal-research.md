# UI Research: Surface A — Public Portal (Persuade Mode)

**Decision Question:** How should our multi-Gaushala public portal (`/web/` and `/register.html`) structure its first-viewport hero, cow sponsorship & farm-product cards, non-fabricated trust signals, sticky/mobile catalog navigation, and trust registration flow so donors, adopters, and shoppers act immediately without layout shift, overflow, or cognitive overload?

**Project Constraints (from `PRODUCT.md`):**
- Design-only deliverables, **English only**, **single Light theme mode only**, WCAG 2.1 AA (`>=4.5:1` text, `>=44×44px` tap targets, `>=16px` inputs, `<main>` landmark).
- Currency in `en-IN` (`₹`) with `tabular-nums`; multi-tenant subdomains `{slug}.gauteerath.org`; Android APK download link on `/web/`.
- **Zero fabricated claims:** No invented donor counts, `80G` tax badges, or fake customer quotes. Trust must come from real sanctuary data, live counts, locations, and care update timelines.
- **Must fix from Passes 1–3 audit:** `+577px` mobile overflow, `135px` mobile / `77px` desktop sticky-header anchor occlusion, `CLS = 0`, missing `<main>` landmark, and `/register.html` `3.32:1` contrast failure.

---

## 1. Recommendation

Structure Surface A around a **two-action hero** (**Adopt a Cow** primary + **Explore Gaushalas** secondary, with **Donate** and **Shop A2 & Farm Products** as top-level section anchors and **Register a Gaushala** / **Download APK** / **Operator Login** in utility/footer tiers) inside a single `<main>` landmark with a compact `<=64px` single-row sticky header and `scroll-margin-top` offset on every section anchor. Use **1:1 (`aspect-square`)** portraits for cow cards with **4 data points** (Name, Gaushala + City, Status badge, `₹/mo` recurring rate) and a single **`Sponsor [Name]`** CTA that opens a **Monthly-first** sponsorship drawer/flow with explicit recurring billing copy and unit-impact framing, while keeping farm products in a separate **1:1** catalog grid with `₹` variant pills (`250 ml`, `500 ml`, `1 L`). Ground trust in verifiable operational proof—live herd/Gaushala counts, sanctuary location, and a dated cow care-updates timeline—and keep `/register.html` to `<=8` visible fields using a single **Full Name** input and progressive disclosure for optional details.

---

## 2. Key Findings (Actionable Decisions)

| Finding | Who does it | How I know | For us |
| --- | --- | --- | --- |
| **1. Separate primary mission CTAs from utility/merchant actions in the header & hero** | [Best Friends](https://bestfriends.org/), [Farm Sanctuary](https://www.farmsanctuary.org/adopt/) | Read in source | Keep Hero to 1 primary CTA (**Sponsor a Cow**) + 1 secondary anchor (**Browse Gaushalas**), and place **Donate**, **Shop**, **Register Gaushala**, and **Android APK** in distinct nav/utility tiers so mobile header stays `<=64px` (fixing `135px` anchor occlusion). |
| **2. Grid cards show 1:1 photo + 3–4 scannable fields; full story lives on detail/drawer** | [Farm Sanctuary](https://www.farmsanctuary.org/adopt/), [Two Brothers Organic Farms](https://twobrothersindiashop.com/) | Read in source | Cow cards: `1:1` photo, top-left status badge (`Needs Sponsor` / `Sponsored` / `Special Care`), Name + Indigenous Breed, Gaushala location, `₹/mo` (`tabular-nums`), and **`Sponsor [Name]`**. Product cards: `1:1` photo, category badge, 2-tag process line (e.g., `Bilona-made \| Gir Cow`), variant pills, `₹` price, **`Add to Cart`**. |
| **3. Default sponsorship to Monthly with unit-impact math & explicit recurring notice** | [Charity: Water](https://www.charitywater.org/donate), [Farm Sanctuary](https://secure.farmsanctuary.org/adopt-a-farm-animal?resident=003UM00000KYTtpYAH) | Read in source | Default sponsorship toggle to **Monthly** (`Monthly` / `One-time`), show 4 preset `₹/mo` pills + `Custom ₹`, tie each tier to real care (e.g., fodder/vet care), and state recurring billing clearly before payment. |
| **4. Anchor trust in verifiable sanctuary proof adjacent to CTAs, not generic claims** | [Charity: Water](https://www.charitywater.org/donate), [Two Brothers](https://twobrothersindiashop.com/), [Akshayakalpa](https://akshayakalpa.org/) | Read in source | Replace fabricated badges with live DB counts (active Gaushalas, resident cows), sanctuary city/state, **Care Updates Timeline** (dated feeding/vet logs from Operator Desk), and a **Visit Gaushala** / **Lab & Care Transparency** block. |
| **5. Multi-location filter bar + horizontal-safe category tabs prevent mobile overflow** | [Best Friends /adopt](https://bestfriends.org/adopt), [Two Brothers](https://twobrothersindiashop.com/) | Read in source | Add a **Gaushala / City** filter selector above the cow grid and scrollable/wrapping category pills (`All`, `A2 Dairy`, `Bilona Ghee`, `Panchgavya`, `Fodder`) with `scroll-margin-top: 80px` on `#gaushalas`, `#cows`, `#products` to eliminate mobile overflow & header occlusion. |
| **6. Minimize visible form fields (`<=8`) and use a single "Full Name" field in registration** | [Baymard Institute](https://baymard.com/research-articles/checkout-flow-average-form-fields), [W3C WAI-ARIA APG](https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/) | Read in source, documented | Keep `/register.html` to `<=8` visible fields per step, use one **Full Name** input (`4%` hesitation vs `42%` error rate on split First/Last), collapse optional fields behind toggles, fix `>=4.5:1` contrast, and wrap all pages in `<header>`, `<nav aria-label="...">`, `<main>`, `<footer>` (`<=7` landmarks). |

---

## 3. Reference Breakdown (Observed Evidence)

### A. Animal Sanctuary & Donation UX
1. **Farm Sanctuary** ([`/adopt/`](https://www.farmsanctuary.org/adopt/), [`/adopt-a-farm-animal-indigo/`](https://www.farmsanctuary.org/adopt/adopt-a-farm-animal-indigo/), [Sponsorship Form](https://secure.farmsanctuary.org/adopt-a-farm-animal?resident=003UM00000KYTtpYAH))
   - **Hero & Anchors:** Eyebrow (`HOW TO HELP`) + `H1` (`Adopt a Farm Animal`) + immediate anchor links (`Meet the Animals`, `FAQs`).
   - **Card Anatomy:** `1:1` (`1600×1600`) portrait + Name + `Learn More`. Detail page uses structured 3-field metadata (`Name`, `Rescue Date`, `Location`), rescue narrative, secondary caregiver photo, and `Adopt Me` CTA.
   - **Sponsorship Flow:** 3-step indicator (`1 2 3`), **Annual / Monthly** toggle, explicit recurring disclosure, 4 preset pills (`$25/mo`, `$50/mo`, `$75/mo`, `$100/mo`) + `Other`, and `"Is this a gift?"` progressive disclosure.
2. **Best Friends Animal Society** ([`bestfriends.org`](https://bestfriends.org/), [`/adopt`](https://bestfriends.org/adopt))
   - **Navigation Separation:** Separates `Donations Menu` (`Donate`, `Monthly`, `In Memory`, `In Honor`) from `Header Menu` (`The Sanctuary`, `How You Can Help`, `Stories`, `Adopt`, `Ways to Give`, `Shop`, `Visit`).
   - **Above-the-fold Quick Donate:** Inline monthly pill group (`$10 | $25 | $50 | $85`) directly beneath the hero.
   - **Multi-Location Pattern:** Location-first cards with `Not located in ... ? Click here to update.` — directly transferable to our multi-Gaushala directory.
3. **Charity: Water** ([`/donate`](https://www.charitywater.org/donate))
   - **Recurring-First:** Defaults to `Monthly` over `Give once`; pairs amount selection with unit-impact copy (`"It only takes $40 to bring 1 person reliable access..."`).
   - **Adjacent Confidence Block:** Places `"You deserve to give with confidence"` + `"100% of your donation..."` + verifiable links (`See our financials`, `See our funded water projects and proof of impact`) directly below the payment form.

### B. Modern Indian Ethical Dairy & Farm-Direct Storefronts
4. **Two Brothers Organic Farms** ([`twobrothersindiashop.com`](https://twobrothersindiashop.com/))
   - **Catalog Navigation:** Top-level category links (`GHEE`, `ATTA`, `NEW LAUNCHES`, `SHOP BY CATEGORY`) + section tabs (`MOST LOVED`, `SPECIAL FARM PICKS`, `SPICES & SAUCES`).
   - **Product Card Anatomy:** Status badge (`Trending`, `New Launch`), `1:1` image, title (`A2 Desi Cow Ghee - Bilona Method`), 2-tag process line (`Bilona-made | Glyphosate-free`), variant pills (`250 ml`, `500 ml`, `1000 ml`, `5 litre`), `₹` price, `Add To Cart`.
   - **Operational Proof & App Link:** `Lab Reports`, `Our Sustainability Report '26`, and `Conscious Cattle Rearing` live in `FARM LIFE` / `Philosophy` nav; app download (`Get the TBIF App`) sits in utility/drawer rather than the hero.
5. **Akshayakalpa Organic** ([`akshayakalpa.org`](https://akshayakalpa.org/))
   - **Calm Daylight Messaging:** `"Pure, untouched, organic milk from cows raised with care"`, paired with concrete process claims (`"delivered fresh to your doorstep in 25-36 hours"`).
   - **Physical Trust Anchor:** Dedicated `Farm Visit` navigation (`Weekend Farm Visit in Bangalore / Chennai / Hyderabad`) alongside category icon cards showing variant counts (`Available in 7 variants`).

### C. Accessibility & Form Optimization Guidelines
6. **Baymard Institute** ([Checkout Optimization: Minimize Form Fields](https://baymard.com/research-articles/checkout-flow-average-form-fields))
   - **Observed Data:** Average checkout is `5.1` steps and `11.3` form fields (ideal is `8` fields); `17%` abandon due to complexity. Total form fields drive perceived effort more than step count.
   - **Single "Full Name" Rule:** `42%` of users typed their full name into `First Name` when split, vs `4%` brief hesitation with a single `Full Name` field.
7. **W3C WAI-ARIA APG** ([Landmarks Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/))
   - Keep landmark regions to `<=7` per page, use exactly one `<main>`, and give multiple `<nav>` elements unique `aria-label`s (e.g., `aria-label="Primary"`, `aria-label="Footer"`).

---

## 4. Skip List (What Looks Good Elsewhere, But Doesn't Fit Here)

- **Holiday/Promo Marquee Banners & Discount Popups** (Two Brothers' `"2 freebies above ₹3000"` ticker, Best Friends' `"Triple-Match"` seasonal splash): Undermines the calm, dignified seva tone and risks `CLS > 0` on load.
- **Mega-Menus with 20+ Icon Tiles** (Akshayakalpa's `Products` dropdown, Two Brothers' multi-column nav): Causes mobile horizontal overflow and header bloat; our public portal has 3 core catalog sections (`Gaushalas`, `Cows`, `Products`) that fit in a clean 4–5 link bar.
- **Third-Party Charity Seal Grids** (Charity: Water's BBB / CharityWatch / Candid badges): Our platform has no verified `80G` or external rating seals yet (`PRODUCT.md` forbids inventing tax/certification badges). Use real Gaushala locations, live counts, and dated operator care updates instead.
- **Multi-Row Sticky Headers** (Best Friends' stacked Donations + Header menus): Reproduces the exact `135px` mobile anchor occlusion bug flagged in Passes 1–3.
- **Hero-Dominating App Download Banners**: Keep the Android APK link in the utility/footer or a compact secondary strip so it never competes with `Sponsor a Cow`.
