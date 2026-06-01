# Illinois Meats — Website

A 3-page static site for the Illinois Meats grass-fed beef farm. Plain HTML + CSS + a
little vanilla JS — no build step. Just open `index.html` in a browser (or drop the whole
folder on any web host).

## Pages (all three design directions integrated into one site)

The Claude Design handoff had three visual directions. Rather than pick one, each became
the page its style fits best, all sharing one nav (Home · Our Story · Shop):

| Page             | File             | Design direction       | Why it fits |
|------------------|------------------|------------------------|-------------|
| **Home**         | `index.html`     | C · Warm & Bold        | Punchiest — best front door. Bodoni display, sage band, rounded cards, rotating "1962" badge. |
| **Our Story**    | `our-story.html` | A · Editorial Heritage | Calm, magazine feel suits the farm narrative. Cormorant serif, cream + dark green. |
| **Shop**         | `shop.html`      | B · Modern Butcher     | The butcher-paper grid is a natural product page. Libre Caslon, full 12-cut grid, cart. |

> These role assignments are easy to change — say the word and I'll re-map which direction
> is the front page.

## Images

`images/` holds the 10 steak photos (renamed by cut). Cards were matched to the cuts you
actually photographed:

`ribeye · ny-strip · sirloin · tenderloin · tbone · porterhouse · flank · skirt ·
flat-iron · tomahawk`

To swap any photo, just replace the file in `images/` keeping the same name.

### Image notes / stand-ins
- **Heroes** use steak photos as stand-ins. There's no pasture/herd photography yet — when
  you get a prairie or "rancher in the field" shot, replace the hero `<img>` on
  `our-story.html` (currently `porterhouse.png`) and the right-column image on `shop.html`.
- **Ground Beef** (shop page) currently reuses `ribeye.png` — no ground-beef photo exists yet.
- **Quarter Share** is an intentional striped tile (no single photo represents a share box).

## Pricing — IMPORTANT
Real prices from the handoff: **Ribeye $28, NY Strip $26, Sirloin $22, Quarter Share $995.**
All **other prices are placeholders** (Tenderloin, T-Bone, Porterhouse, Flank, Skirt,
Flat Iron, Tomahawk, Ground Beef). Edit the price text directly in each page's cut card.

## What works now
- Responsive: desktop / tablet / mobile, with a hamburger menu under 768px.
- Hover states on buttons, links, and cut cards.
- "Add to box" / "Add to cart" increments a live counter (demo only — in-memory).
- Smooth-scroll anchor links; cross-page nav + footer links.

## Not wired yet (needs a decision)
- **Checkout / cart** is front-end only. Hook the Add buttons to a real backend
  (Shopify, Stripe, Snipcart, etc.) when you choose one.
- Product data is hardcoded in the HTML. If the client wants to edit cuts/prices without
  touching code, we'd move it to a small CMS or a JSON file.

## Source
`_source/` contains the original Claude Design handoff (the three `.jsx` references,
`ds.jsx` tokens, README, and the canvas HTML) — kept for reference, not used at runtime.
