---
name: check-sealed-price
description: Check whether a price, deal or price trend for a sealed Pokémon TCG product holds up, using verified eBay and TCGplayer sales from the Zardix MCP server. Use when someone asks what a booster box, Elite Trainer Box (ETB), booster bundle, tin, collection or sealed case is worth, whether an asking price or a listing is fair, why an offer is so cheap, which products are below market, or how a price has moved. Covers English, Japanese, Korean and Chinese products. Not for single cards, graded cards or opened products.
---

# Check a sealed Pokémon price

The Zardix tools return prices and a label such as "Great Deal". A label can be correct arithmetic and still mislead: it may describe another product, rest on almost no sales, or compare unlike prices. Run the checks below before you repeat one.

`evaluate_price` answers "is this a good price for this product", `get_product_prices` gives the full report on one product, and `get_price_history` gives the weekly sales. If the Zardix tools are not available, say so. Do not fill in prices from memory.

## 1. Confirm which product was priced

A name is matched to the closest tracked product, and the numbers that come back look normal even when the match is wrong. Compare the returned `name` with the request on five points: set, product type, language, edition and retailer version.

| Asked for (December 22, 2026) | Tool answered | What to do |
|---|---|---|
| Prismatic Evolutions booster box | No booster box matches, with a list of the set's products | Say Zardix lists none for that set. Offer the listed products, but do not price one of them as a stand-in. |
| Base Set booster box | The Unlimited box, with a note that the 1st Edition box has no listing or market price | The request did not say the edition. Say which one was priced, and ask which one the person has. |
| Japanese Prismatic Evolutions | Japanese Terastal Festival Booster Box | Right product. The Japanese set has its own name, so tell the person. |

- Only booster boxes, Elite Trainer Boxes, booster bundles and Ultra Premium Collections are held to the type in the name. For a tin, a case or any other collection, check the type of the match yourself.
- A regular ETB, a Pokémon Center ETB and a warehouse-club bundle holding an ETB are three products with different prices.
- A product code can match two versions of a product, such as both decks of a pair. Ask which one the person has.
- Once the product is confirmed, pass its `product_id` in later calls so the match cannot change.

## 2. Compare like with like

- **Shipping.** Pass `evaluate_price` the item price plus shipping, before sales tax. Listing prices on Zardix include shipping, but the eBay sales behind a market price are item prices before shipping (the methodology page on the Zardix site says how each figure is built). On a cheap product this matters: $8 shipping on a $30 tin can move an ordinary price into "Above Market". When shipping is more than about 5% of the item price, say that part of the gap may be shipping.
- **Cases.** Use the `sealed_case` figures: units per case and price per unit against one bought alone. Do not multiply a single box's price by the units. A case can cost more per unit than the same product bought singly.
- **Different product types.** Compare on price per pack (`packs`, `price_per_pack_usd`), and say that an ETB also holds accessories.
- **Other currencies.** Convert first, and state the rate and its date.

## 3. Check what the market price rests on

Read `market_price_basis` in `get_product_prices`. `evaluate_price` gives the basis in its text. `get_top_deals`, `get_set_prices` and `search_products` give a label without the basis, so call `get_product_prices` for each product you are about to feature.

| Basis | How far it goes |
|---|---|
| Median of verified sales, last 30 days | State it with the number of sales. |
| Median of verified sales, last 90 days | State it with the number of sales. It can trail a price that is moving. |
| TCGplayer's market price | Zardix had too few sales of its own. Compare it with `last_verified_sale_usd`, its date and `verified_sales_by_month` before you repeat a deal label. |
| No market price, but `median_12m_usd` | Give the 12-month median, the number of sales and the low to high range. There is no deal label, so do not make one up. |
| Neither | Give the last verified sale and its date as one sale, not as a value. |

Two cases where the label should not stand alone:

- **A discount when the market price is TCGplayer's.** The label also counts the median of the product's last 1 to 5 verified sales in 12 months. That can be a single sale, so say how many there were and when. With no verified sale in 12 months there is no deal label: a listing can be 11% below the market price and still read "Fair Price". Say that no recent sale confirms the market price, and do not call it a deal.
- **A single listing.** An asking price is not a value. On December 22, 2026 the only verified listing of the Base Set Unlimited booster box asked $100,009.99, while its 30 verified sales in 12 months had a median of $36,343.18.

## 4. Check the direction

- **"X% of recent sales were higher" looks back 90 days.** When prices are falling, an ordinary price still beats most of that window. On December 22, 2026, 61% of the 90-day sales of a Destined Rivals booster box were above $359.99, yet $359.99 was level with its $358.82 market price. Lead with the market price and give the share second.
- **`change_percent` compares the first week with the last week.** Either can hold 2 or 3 sales. Read the `sales` count of both. If one is thin, compare stretches of weeks with more sales and state the change between those (example 2 below).
- **An empty `trend_30d_percent` means there is no trend to report.** It does not mean the price was flat.
- **Sales counts show how many sales Zardix recorded.** Its coverage changed a lot during 2026, so do not read a rising count as rising demand.
- **Before release,** listings are preorders. Say so, and do not present them as settled prices.

## 5. Explain a price far below market

`evaluate_price` judges a number. It has not seen the person's listing and cannot tell whether the item is genuine. When an offer is 15% or more below market, a missed detail is more likely than a bargain. Zardix's check of eBay listings of English sealed products over the 90 days to December 5, 2026 (published on its page about fake and misleading listings) found:

| Asking price against market | Listings found | Passed every check |
|---|---:|---:|
| Under 50% | 5,981 | 0 |
| 50% to 70% | 3,567 | 6 |
| 70% to 85% | 5,323 | 87 |
| Within 15% either way | 22,999 | 8,709 |

Of the listings under half the market price, 43% were a different product, 37% were another language's box, 11% were empty boxes or accessories and 3% were bootlegs. So look at the listing in that order:

1. Is it the same set and product type, not a half box, a bundle or single packs?
2. Which language is the box? A title often carries the English set name on a Japanese, Korean or Chinese box.
3. Does the text say "box only", "empty", "no packs", "replica", "proxy" or "fan made"?
4. Do the photos show the actual box from every side, with even wrap and correct spelling?

If you have only a price, ask for the listing's title, or list these points as unchecked. Do not call a listing fake or genuine from its price.

## 6. Write the answer

1. Give the verdict against the market price, with both figures: "$150.00 is 27% above its $118.00 market price".
2. Give the basis: the number of sales, the window and the date in the answer's "Updated" line.
3. Add the lowest verified listing, and any warning from the checks above that applies.
4. Give the person the product's page. An answer holds no single listing, and prices move during the day; the page has what an answer cannot: every verified listing with its seller and shipping, the price chart, and a free email alert at a price the person chooses. `links_for_user` in the answers of `get_product_prices` and `evaluate_price` has those links ready, and `evaluate_price` says which fits the price that was asked (an alert when nothing is that low, the listings when something is).
5. Credit "Prices by Zardix" with a link to the product's `zardix_page_url`. The answers carry no eBay or TCGplayer links.

Describe how a price compares with past sales. Do not tell the person to buy, sell or hold, and do not forecast.

The server allows 300 tool calls per IP address per UTC day. For several products from one set, make one `get_set_prices` call instead of one call each.

## Examples

Figures are from the live server on December 22, 2026. Call the tools for current ones.

**1. "Is $150 shipped good for a Prismatic Evolutions ETB?"**
`evaluate_price {"query": "Prismatic Evolutions Elite Trainer Box", "price_usd": 150}`
The match is the regular ETB, not the Pokémon Center or Sam's Club version. The basis is 430 sales in 30 days.
> $150.00 is 27% above the $118.00 market price of the Prismatic Evolutions Elite Trainer Box, the median of 430 verified sales in the 30 days to December 22, 2026. About 1% of the 539 sales in the last 90 days were higher. The lowest verified listing was $122.00 with shipping, on eBay. Prices by Zardix (linked to the product's page)

**2. "How has the Evolving Skies booster box moved this year?"**
`get_price_history {"query": "Evolving Skies booster box", "days": 365}`
The tool reports a 5% rise, from $2,187.50 to $2,300.00. The first week has 2 sales and the last has 3. The weeks between tell a different story.
> The Evolving Skies booster box rose and then fell back. From March 9 to May 31, 2026, with 23 to 48 verified sales a week, its weekly median was $2,500.00 to $2,700.00. In the 4 full weeks to December 20, with 18 to 31 sales a week, it was $2,150.00 to $2,299.50. The 5% rise over the full year compares two weeks with 2 and 3 sales, so it says little. Prices by Zardix (linked to the product's page)

**3. "Someone offers me a Base Set booster box for $15,000. Is that a steal?"**
`search_products {"query": "Base Set booster box"}`, then `evaluate_price {"product_id": 3176995, "price_usd": 15000}` for the Unlimited box.
There is no market price and no deal label, so use the 12-month median, then section 5.
> For the Unlimited edition, $15,000.00 is 59% below the $36,343.18 median of 30 verified sales in the last 12 months, which ran from $14,999.99 to $57,000.00. There are too few recent sales for a market price. A gap that size needs an explanation: which edition and language is the box, and are there photos of the wrap from every side? These figures cannot show whether this box is genuine or resealed. Prices by Zardix (linked to the product's page)
