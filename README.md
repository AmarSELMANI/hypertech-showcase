# HyperTech

**An online store for PC parts, with a builder that checks every part fits before the customer orders.**

A PC part that doesn't fit often comes back as a return: the wrong socket, a cooler too tall, a card too long. In HyperTech, customers build the whole PC on one page, and the store refuses what doesn't fit and says why. The same idea suits any store whose products have to work together.

The demo store delivers to Italy's 20 regions, to the door or to a pickup point. Customers see the delivery price before they order, and pay when the parcel arrives.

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
| Three-step checkout, with a delivery price for each region | Orders, from received to delivered |
| Order tracking with the order number and a phone number from any country | Home page, categories, brands and info pages |
| Light and dark themes, right to left in Arabic | Delivery prices and times by region, and team accounts with three roles |

<p>
  <img src="screenshots/phone.jpg" width="24%" alt="The home page on a phone">
  <img src="screenshots/shop.jpg" width="24%" alt="The shop on a phone">
  <img src="screenshots/arabic.jpg" width="24%" alt="The shop in Arabic, right to left">
  <img src="screenshots/checkout.jpg" width="24%" alt="Checkout: a complete build in the cart, with the delivery price for Sicily">
</p>

![The product editor, with a live preview of the card](screenshots/editor.jpg)

## The hard part: stock and prices you can trust

- **The database sets the price.** What the browser sends is never trusted.
- **The last piece is sold once,** because the database locks the product while it takes an order.
- **Cancelling gives back exactly what the order took.** A cancelled pre-order never adds stock that didn't exist.
- **Orders and tracking attempts are limited** per connection, which makes guessing order numbers impractical.
- **Visitors can't read orders.** The database itself enforces who sees what, through row level security.

30 automated tests run at every change. They check the compatibility rules, the phone numbers and the database, which is tested on a real PostgreSQL engine.

## Built with

Next.js · React · TypeScript · Supabase (PostgreSQL, Auth, Storage, Realtime) · Netlify

I also designed the brand: the logo, and the 13 category drawings that come alive under the pointer.

## Known limits

- **The live site is a demo.** It shows example products and prices, and doesn't save orders. Order tracking and the admin panel need a database, which isn't connected there.
- No online payment yet.
- The admin panel is in French only.

Product photos are left out of these screenshots, because they belong to the manufacturers.

---

Designed and built by [Mohamed Amar Selmani](https://amarselmani.github.io). © 2026, all rights reserved.
