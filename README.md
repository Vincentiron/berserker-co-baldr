# Berserker Co. — Baldr Cologne one-pager

Single self-contained page: `index.html` (inline CSS/JS, rune font embedded) + `logo.jpg`. No build step.

## IMPORTANT: front-end demo only
The "units in stock" counter (starts at 20) is a **front-end demo counter only**. It lives in the visitor's own browser (localStorage key `baldrStock.v1`), so every visitor/phone sees their own count and it is not shared or real.
- Each click on "Add to cart / Order" takes 1 off the counter.
- At 0 the button becomes "On backorder" (still clickable, records a backorder in that browser only) and the message reads: "Sold out, on backorder. Estimated restock: 6–8 weeks (each batch is matured for 6–8 weeks)."
- Hidden reset: open `index.html?reset=1` (resets to 20 and clears backorders in that browser).
- **No real payments are taken and no orders are recorded anywhere.** Real stock, orders and payments need a shop backend (e.g. Square Online free plan) before launch.

## Facts on the page
Baldr Cologne for Men, 100 mL, eau de parfum strength (15% fragrance oil), $70 AUD, notes Saffron • Amber • Cedar, runes ᛒᚨᛚᛞᚱ. Gradient black flat glass bottle with gold sprayer and gold lid. Online only, Australia only, road freight, not to Tasmania. Flammable note included. Product photo is a placeholder box (TODO: swap in the real photo).
Coming-soon cards (no prices, no order buttons): body sprays Ragnar and Bjorn (gloss black glass, gold sprayer, real bottle photo); a second cologne Odin (blue flat gradient bottle concept); body butters Baldr and Odin (jars). Artwork is simple branded SVG, not photos. TODO: confirm scents/details for the body butter and swap in real photos when available.

## Test
`python3 test_baldr.py` (Playwright): counter 20 -> 0, backorder state, persistence, reset, 390px/1440px screenshots into `screenshots/`.
