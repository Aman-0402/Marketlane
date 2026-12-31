# Marketlane

A sample marketplace where small independent shops sell posters, watches and handmade things in one cart. It has a buyer side, a seller side and a marketplace team side, all running in the browser on made-up data. Shown to clients who want a site with many sellers.

- **Live:** https://aman-0402.github.io/Marketlane/
- **Part of:** the freelance portfolio at https://aman-0402.github.io/freelancer/ (Work page)

> The shops, sellers, products, prices, people and payments are made up. No real money moves and nothing is shipped. Every picture is original artwork drawn in code.

## What is inside

| Side | What it has |
|---|---|
| Buyer | Home as a lane of five shopfronts, search and filters across every shop, a themed page for each shop, product pages (size and frame, strap or glaze options, a to-scale "see it on your wall" preview, a live ticking watch, delivery date by PIN code), one cart split by shop, checkout with UPI, card or cash on delivery (a pretend payment screen that can fail on purpose), order tracking, cancel and return |
| Seller | Overview with a sales chart, orders to accept, pack and ship with a tracking number, return decisions, a product editor with a live picture, stock, payouts (held, due, paid) and a shop profile |
| Marketplace team | Approve or suspend shops, read every order, pay shops in batches, handle reports about copied listings (three strikes suspend a shop), change commission and fees, move a demo clock forward, reset the demo |

Sample logins are listed on the sign-in page. A reset link in the footer brings the sample data back.

## Run it

```
npm install
npm run dev      # http://localhost:5201
npm test         # logic, art and mock-server tests
npm run build
```

The data layer (`src/api/`) is a mock server that keeps its database in the browser. The pages only call it through `api`, so a real server can replace it later.

## Copyright and license

Copyright (c) 2026 Aman Raj (GitHub: Aman-0402). All rights reserved. This is a proprietary demo. You may view the live site, but the code, design and text may not be copied, reused or used to train or prompt AI tools without written permission. See [LICENSE](LICENSE). Libraries keep their own licenses. To ask for permission or a website like this: https://aman-0402.github.io/freelancer/contact/
