# HyperTech

**An online store for PC parts in Algeria, with a builder that checks every part fits before you order.**

Buying parts one by one is risky: the wrong socket, a cooler too tall, a card too long. HyperTech lets customers build the whole PC on one page, refuses what doesn't fit and says why. Delivery is priced for each of the 58 wilayas, and customers pay on delivery.

![The HyperTech store](screenshots/store.jpg)

This repository presents the project. The source code is private; I'm happy to walk through it on a call.

**[Live demo](https://hypertech-dz.netlify.app)** · **[Try the PC builder](https://hypertech-dz.netlify.app/en/monter-mon-pc)** · [Project page](https://amarselmani.github.io/work/hypertech/) · [Contact me](https://amarselmani.github.io/#contact)

## The PC builder

![A complete build. The Intel processor is refused, with the reason: its socket doesn't match the motherboard](screenshots/builder.jpg)

Choose a case, then add the parts in eight steps. Each one drops into the drawing, and a complete PC powers on.

- **Seven compatibility rules:** motherboard size, socket, memory type, cooler height, radiator size, graphics card length and power supply.
- **A refused part stays visible, with the reason.** Customers learn what to change instead of wondering where it went.
- **Changing a part removes only what no longer fits.** The rest of the build stays.
- **One button** sends the whole build to the cart.

## What it does

| The store (French, Arabic, English) | The admin panel (French) |
|---|---|
| Shop with search, and filters by brand and specification | Products, with a live preview of the store's card |
| Cart and three-step checkout, cash on delivery | Orders, from received to delivered |
| Order tracking with a number and a phone | Home page, categories, brands and info pages |
| Light and dark themes, right to left in Arabic | Delivery prices, and team accounts with three roles |

<p>
  <img src="screenshots/phone.jpg" width="24%" alt="The home page on a phone">
  <img src="screenshots/shop.jpg" width="24%" alt="The shop on a phone">
  <img src="screenshots/arabic.jpg" width="24%" alt="The shop in Arabic, right to left">
  <img src="screenshots/checkout.jpg" width="24%" alt="Checkout with a complete build in the cart">
</p>

![The product editor, with a live preview of the card](screenshots/editor.jpg)

## The hard part: stock and prices you can trust

- **The database sets the price.** What the browser sends is never trusted.
- **The last piece is sold once,** because the database locks the product while it takes an order.
- **Cancelling gives back exactly what the order took.** A cancelled pre-order never adds stock that didn't exist.
- **Orders and tracking attempts are limited** per connection, which makes guessing order numbers impractical.
- **Visitors can't read orders.** The database itself enforces who sees what, through row level security.

24 automated tests check the compatibility and database rules at every change, the latter on a real PostgreSQL engine.

## Built with

Next.js · React · TypeScript · Supabase (PostgreSQL, Auth, Storage, Realtime) · Netlify

I also designed the brand: the logo, and the 13 category drawings that come alive under the pointer.

## Known limits

- **The live site is a demo.** It shows example products and doesn't save orders. Order tracking and the admin panel need a database, which isn't connected there.
- No online payment yet.
- The admin panel is in French only.

Product photos are left out of these screenshots, because they belong to the manufacturers.

---

Designed and built by [Mohamed Amar Selmani](https://amarselmani.github.io). © 2026, all rights reserved.
