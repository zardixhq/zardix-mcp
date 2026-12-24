# Zardix: sealed Pokémon TCG prices

This plugin connects Claude to the free Zardix price server and adds two skills that test a price before it is repeated.

Zardix tracks prices of sealed Pokémon Trading Card Game products: booster boxes, Elite Trainer Boxes, Pokémon Center ETBs, booster bundles, tins, collections and single booster packs, in English, Japanese, Korean and Chinese. It covers more than 1,000 products from more than 530 sets, with more than 135,000 verified sales and 47,000 verified live listings from eBay and TCGplayer (figures of December 2026).

Every listing and sale is checked before it counts: the right product, set and language (no fakes, graded or empty boxes), sealed and undamaged, not a lot, bundle, repack or accessory, and a seller with a solid reputation. Sale prices far from a product's other sales are held back for review. The checks reject 58% of live listings and 17% of sales, so the prices reflect what the product itself sells for.

## What you can ask

- What is a Destined Rivals booster box worth right now?
- Is $150 a good price for a Prismatic Evolutions Elite Trainer Box?
- How has the Evolving Skies booster box price changed over the last year?
- Which sealed products are priced furthest below their market price?
- Which Pokémon TCG sets are coming out in the next few months?
- How did the sealed market move last month?

## Tools

The server is read-only. It reports prices and never buys, sells or takes payments. It needs no account and no key.

| Tool | What it does |
|---|---|
| search_products | Finds sealed products by name, set code, product type, language or variant, with the lowest verified price, the market price and the deal score. |
| get_product_prices | The full price report for one product: lowest verified price and where, market price and how it was computed, 30-day trend, how many verified listings there are with a link to them on Zardix, and verified sales by month. Every lowest price comes with the time it was read. |
| get_set_prices | Every tracked sealed product of one set with its prices. |
| get_top_deals | Products whose lowest verified price is furthest below their market price, by language and product type. |
| evaluate_price | Judges a price for one product against verified sales of the last 90 days and the market price. |
| get_price_history | Weekly median, low and high of verified sales over 30 to 365 days. |
| get_releases | Sets released in the last 60 days or coming in the next 6 months, with release dates and prices. |
| get_market_report | The monthly Zardix Sealed Index: the median price change overall and by segment, the biggest risers and fallers, the most-sold products. |

## Skills

- **check-sealed-price** tests a price, deal or trend before it is repeated: whether the right product was matched, how many sales the market price rests on, whether shipping or a falling market distorts the comparison, and what an offer far below market usually turns out to be.
- **value-sealed-collection** values an inventory file or list. It gives a subtotal for each kind of evidence, lists the rows it cannot value and compares with an earlier valuation without mixing methods.

## What the numbers mean

- **Market price:** the median of verified eBay and TCGplayer sales from the last 30 days when there are at least 10, else the last 90 days, else TCGplayer's market price.
- **Deal score:** the lowest verified price is measured against the lowest of the market price, TCGplayer's recent market price and the median of the last 5 verified sales. Great Deal is 10% or more below, Good Price 5 to 10% below, Fair Price within 5%. Above Market is 5 to 15% above the market price, Far Above Market 15% or more above.
- Prices are in US dollars. Listing prices include shipping. Sale prices and the market price have no shipping added.
- Before a set is released, its verified listings are preorders.
- Every answer says when its product was last updated and names the Zardix page each figure comes from. The eBay and TCGplayer links on those pages are affiliate links: Zardix is paid a commission when someone buys through them, at no extra cost to the buyer.

## What leaves your machine

Each tool call goes to the Zardix server with what was asked: a product or set name, a product id or the address of a Zardix page, filters and, for a price check, the price. The server never receives your conversation. Zardix counts tool calls per IP address to apply its daily limit of 300 calls and keeps usage totals as aggregate statistics. The plugin runs no local code, starts no process and stores nothing on your machine. The value-sealed-collection skill has Claude read an inventory file you give it and write its result to a new file beside it; it tells Claude to send only set and product names.

## Limits

Sealed products only: no single cards and no graded cards. Prices are in US dollars only.

The links to the documentation, support, the privacy policy and the terms are on this plugin's listing.

Zardix is independent and not affiliated with The Pokémon Company, Nintendo, Creatures, GAME FREAK, eBay or TCGplayer.
