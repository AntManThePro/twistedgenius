# TwistedGenius.art — shop-ready site

Custom functional art and heirloom transformations by Twisted Genius, one artist in Celeste, Texas.

Live site: https://www.twistedgenius.art
Shop source of truth: https://www.twistedgenius.art/shop (Squarespace)

## What this is

A single-file static site (`index.html`, exported from the TwistedGenius Space, v4).
It opens on an interactive foil-cloth hero, then a Shop section with all 10 real
pieces, real names, real prices, and real photos from Squarespace.

Every piece has three ways to its Squarespace product page: the photo, a
See details button above Buy, and Buy itself. Checkout happens on Squarespace,
not here. The Azure Capstone is BUY NOW. Commissions link to the contact page.

## Shop (live-verified Nov 29, 2026)

- Dragon Claw to Arms — $1,500
- Majesty of Cobalt — $1,750
- Alter-Of-Machine — $475
- Original Mixed-Media Artifact (Title Forthcoming) — $80,000 sale, was $100,000
- The Noble Chairman — $22,550
- The Fourfold Court — $1,000
- The Azure Capstone — $8,995
- Steel Art Customs — $675
- Creative Birdhouses — $100
- Artifact Awaiting a Name — $0.00

## How to update

Edit the TwistedGenius Space, re-export it, replace `index.html` here, and push.
Prices and product links must match the live Squarespace shop — never invent them.

## Notes

- No `target="_blank"` on external links: in-app browsers like Messenger
  silently drop new-tab links, so all links navigate directly.
- The old Vite template files in this repo are unused leftovers from March 2026.
  The live site is served from `index.html` at the repo root, no build command.
