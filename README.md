# gaushala-app

UI/UX audit suite, design system, tokens, and complete end-to-end redesign deliverables (**design-only** — single Light mode, English only) for the Gaushala web platform.

## Start Here

- **Interactive Before / After Gallery:** Open [designs/gallery/index.html](designs/gallery/index.html) to browse all **36 redesigned Stitch screens** side-by-side against the **970 Pass 1–3 baseline captures**, copy verified WCAG AA hex tokens, and view bespoke editorial imagery.
- **Design System:** [DESIGN.md](DESIGN.md) (`@google/design.md lint`: `0 errors, 0 warnings`)
- **Product Truth:** [PRODUCT.md](PRODUCT.md)
- **Engineering Handoff Spec:** [designs/HANDOFF.md](designs/HANDOFF.md) (full Pass 3 defect → fix matrix + backend checklist + recommended production stack)

## Structure

- `DESIGN.md` & `PRODUCT.md` — Canonical Impeccable + `@google/design.md` specifications.
- `designs/tokens/` — Exported tokens in 4 formats (`tokens.dtcg.json`, `tokens.css`, `tailwind-v4.css`, `tailwind-v3.json`).
- `designs/stitch/` — **36** Google Stitch screen renders (PNG + HTML) + `manifest.json` (`projects/1996772270591856295`):
  - **Public Portal (`Persuade`, 8):** Homepage (`desktop`, `tablet`, `mobile`), Cow Adoption Detail (`desktop`, `mobile`), Sanctuary Profile, Product Detail, Inactive Tenant & Empty Catalog state
  - **Auth & System States (6):** Operator Sign In (`desktop`, `mobile`), Management Registration (`desktop`, `mobile`), Branded `403 Access Denied` (`desktop`, `mobile`)
  - **Operator Desk (`Operate`, 18):** Overview (`desktop`, `tablet`, `mobile`), Open Mobile Navigation Drawer, Day Expenses POS (`desktop`, `mobile`), Labour & Attendance (`desktop`, `mobile`), Cows CRUD (`desktop`, `mobile`), Products & Categories, Cash Batches & Donations, Orders & Monthly Slips, Reports & Charts, Audit Log (`desktop` paginated 50/page, `mobile` stacked cards), Excel Import/Export w/ Row-Level Error Report, Users & RBAC
  - **Platform Console (`Operate`, 3):** Tenants + One-Time `.cred-box` (`desktop`, `mobile`), Organizations & Subscriptions
  - **System Reference (1):** UI States & Edge-Cases Reference Sheet
- `designs/assets/` — Bespoke synthetic editorial photography (Nano Banana + Stitch) & `favicon.svg`. *(Replace synthetic photos with real sanctuary photography before launch.)*
- `designs/gallery/` — Zero-dependency interactive Before/After review gallery (`0` axe-core WCAG violations, `0` Impeccable detector warnings).
- `docs/research/` — Live `ui-research` reports (Public Portal + Operate Desk).
- `screenshots/` — **970** headless Pass 1–3 baseline PNG captures (`desktop/` 220, `tablet/` 307, `mobile/` 412, `edge/` 31).
- `.agent/skills/impeccable/` & `.agents/hooks.json` — [Impeccable](https://github.com/pbakaus/impeccable) (`4.13.20`).
- `.agents/skills/` & `skills-lock.json` — [emilkowalski/skills](https://github.com/emilkowalski/skills) (23) + 7 [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills).

> No credentials, passwords, API keys, or auth states are stored in this repository.
