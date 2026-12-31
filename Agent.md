# Agent.md: Marketlane

A sample multi-seller marketplace, one of the demo sites of Aman Raj's freelance portfolio (https://aman-0402.github.io/freelancer/). Read this file, then open only the files your task touches.

- **Live:** https://aman-0402.github.io/Marketlane/ (GitHub Pages, deployed by `.github/workflows/pages.yml` on every push to `main`: `npm ci`, `npm test`, `npm run check`, `npm run build`).
- **Stack:** React 19, TypeScript, Vite 8, plain CSS, hash routes. No Tailwind, no router library, no state library.

## Rules

1. Commit and push after every change. Conventional commits, no Co-Authored-By trailer.
2. Keep `noindex`. Everything is made up: shops, people, prices, payments. No real names, brands, photos or reviews. No online payment, ever (the pretend payment screen takes nothing).
3. Every source file keeps the `/*! ... */` copyright block (HTML: a comment). Put it on new files.
4. Content width at most 1450px. A menu and tab bar on phones, no sideways scroll from 320 to 2560px, touch targets 44px or more, contrast 4.5:1 or more, reduced motion respected.
5. No status pills, glow, gradient text or identical card grids. Status is a plain coloured word. Each kind of thing has its own card look (`cards.css`).
6. Never fade text or an overlay with `opacity` in the opening or the page change (Lighthouse samples mid-fade). Use `clip-path` and `transform`.
7. No em dashes in copy.
8. The footer ends with the domain line (it is in `Shell.tsx`). Keep it.
9. Fonts are self-hosted (`@fontsource`). The platform font loads at once; each shop's own font loads only when that shop is on screen (`src/ui/shopfonts.ts`).
10. Money is whole paise. Format with `fmt`, never with floats.

## Map

- `src/lib/`: pure logic, tested. `money` (parcel split, commission, refunds), `orders` (the parcel state machine), `cart`, `search`, `validate`, `wall` (to-scale poster preview), `eta`.
- `src/art/`: every picture is drawn in code from a spec `{kind, style, pal, seed, text}` (`artSvg`). Seller text goes through `esc()`. Posters, wall art, watches (live time), pottery, woven goods.
- `src/data/`: the five live shops, two pending applications, about 41 products and what a seller may choose for each kind.
- `src/api/db.js`: the database in localStorage (in-memory in Node), the seed (orders in many states, a fortnight of sales, a paid batch, open reports). `src/api/service.js`: the mock server. It is the only code that reads or writes the database. It checks session, role and ownership on every call and re-validates every input. Pages only call `api`.
- `src/ui/`: `Shell` (header, phone tab bar with a More sheet, footer, opening, error guard), `PageFlow` (page change reveal), `hooks`, `Art`, `ProductCard`, `Skin` (dresses a page in one shop's colours), `Dash` (dashboard frame, bars), `Parcel`, `Confirm`.
- `src/pages/`: buyer pages. `src/seller/`, `src/admin/`: dashboards (lazy chunks).
- `test/`: `node --test`. Logic, art (every style and palette draws clean markup), and the mock server (IDOR, mass assignment, idempotency, lockout, payouts, strikes).

## Commands

| Task | Command |
|---|---|
| Dev | `npm run dev` (port 5201) |
| Tests | `npm test` |
| Types | `npm run check` |
| Build | `npm run build` |
| Preview | `npx vite preview --port 4173 --strictPort --base /Marketlane/` (the base must be given; under Git Bash set `MSYS_NO_PATHCONV=1` or the base is mangled) |

## Gotchas

- A later positioned sibling paints over an earlier one: give an interactive layer its own `z-index`.
- A grid column written `1fr` grows to its content; write `minmax(0, 1fr)` wherever a form, strip or table sits inside.
- `.sr` (screen-reader text) is `position: absolute`: inside a scrolling strip, make the strip `position: relative` or the text adds page width.
- Hooks must not come after an early `return`. The checkout once crashed when the cart emptied after paying.
- Settings (commission, fees, return days) apply to new orders only; an order keeps the numbers it was placed with.
- Earning formula: `total - commission - payFee`. Cancel: refund the total. Approved return: refund items, reverse commission, shop keeps shipping and cash fee.
- The footer renders only after the first page has mounted (`markReady` in the `Ready` component of `PageFlow.tsx`, `useReady` in `Layout`), and `section.loading` and `.loading` are a screen tall. Without both, the footer sat under a short loading block and jumped on every cold load (layout shift 0.25).
- Do not put `content-visibility: auto` on `.foot`: Lighthouse's snapshot then reads its muted text against the wrong background and accessibility drops to 96. It is fine on `.sect` and `.sellband`.
- An `aria-label` on a link must contain the link's visible text, or Lighthouse flags `label-content-name-mismatch`. The shop fronts on Home use their visible text as the name.

## Progress

- 2027-01-01: first version built and deployed. Buyer, seller and admin sides, five themed shops, 42 tests.
- 2027-01-01: checks run on the live site. 42 tests, tsc and build clean; buy, failed payment, cancel, seller and admin flow in Chromium; no sideways scroll 320 to 2560 on buyer, seller and admin routes; Playwright WebKit iPhone 14 and SE (not real iOS Safari). Lighthouse mobile, three runs each on Home, Browse, Cart and a shop page: accessibility 100 and best practices 100 on every run, performance 87 to 99, layout shift 0 to 0.027 (SEO is 60 on purpose: `noindex`).
- 2027-01-01: added to the portfolio Work page (freelancer repo, `/work/marketlane/` and its start page, plan PDF `online-marketplace-website-plans.pdf`, commit 0375186) and to the leads dashboard as the `online-marketplace` plan (business repo, commit 3991a83). The Work page screenshot and poster were captured from the live site: if the look changes, retake them (`marketlane-desktop.webp`, `posters/marketlane.webp` in the freelancer repo).
