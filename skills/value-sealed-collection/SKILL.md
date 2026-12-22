---
name: value-sealed-collection
description: Value a collection or inventory of sealed Pokémon TCG products (booster boxes, Elite Trainer Boxes, bundles, tins, cases) from a CSV, spreadsheet, list or photo inventory, using verified eBay and TCGplayer sales from the Zardix MCP server. Use when someone wants a total for the sealed products they own, a value column added to an inventory file, a before and after comparison of an earlier valuation, or an estimate of what a collection would bring after selling fees. Not for single cards, graded cards or opened products.
---

# Value a sealed Pokémon collection

One total hides which lines rest on hundreds of sales and which rest on a handful. This workflow keeps them apart, so the person can see how much of the total is solid. It needs the Zardix MCP tools. If they are not available, stop and say so. Do not estimate prices from memory.

## 1. Read the inventory

Get one row per product: set, product type, language, edition or version, quantity and, if given, price paid.

- Set aside single cards, graded cards, opened boxes and empty boxes, and list them as not valued.
- Market prices are for sealed, undamaged products. If a row says dented, torn wrap or similar, value it but mark the figure as an undamaged price.
- For old sets, the edition (1st Edition or Unlimited) changes the product. If it is missing, ask.
- A row without a language is a question when the set exists in several. A Japanese box is a different product from the English one.
- Send the tools only set and product names. Names, addresses, quantities and prices paid stay in the local file.

## 2. Match rows by set

Make one `get_set_prices` call per set and match rows against the list it returns. It uses fewer calls than one search per row, and it shows whether the product exists. A search by name can return another product when the set does not have the one in the row, such as a tin or a case.

- Record the `product_id` and the exact `name` for each row.
- Put a row with no match under "not valued", with the reason. Do not use the nearest product as a stand-in.
- Match a case only to a "Case" product. If the case is not tracked, do not multiply the single product's price by the units. Cases and singles sell at different prices per unit.
- The server allows 300 tool calls per IP address per UTC day. If the inventory needs more, value the largest rows first and say which rows are left.

## 3. Choose one value per row

Take the first that exists, and record which one it was:

| Tier | Value | Where |
|---|---|---|
| A | Market price from verified sales | `market_price_usd`, when `market_price_basis` names verified sales |
| B | Market price from TCGplayer | `market_price_usd`, when the basis is TCGplayer's market price |
| C | 12-month median | `median_12m_usd`, with `verified_sales_12m`, `low_12m_usd` and `high_12m_usd` |
| None | Not valued | Mention the last verified sale and its date, if there is one, outside the total |

Do not use `lowest_verified_price_usd` as a value. It is what a seller asks. For a product that rarely sells it can be several times the price of any sale.

`get_set_prices` does not say whether a market price is tier A or B. Call `get_product_prices` for the rows with the largest quantity times price, until the checked rows make up about 80% of the total. Mark the rest "basis not checked".

## 4. Add up

- Give a subtotal for each tier, then the total.
- State the share of the total that comes from tier A.
- For each tier C row, show its low to high range. If one such row makes up most of the total, say so in the first sentence.
- With prices paid, compare only the rows that have both a value and a price paid, and say how many those are.

**After fees.** The total is what the products sell for, not what a seller keeps. If the person asks what they would receive, use the "Selling one at the market price" line in the text of `get_product_prices`. It gives the amount after fees on eBay and on TCGplayer, with no shipping charged and before sales tax. For rows without that line, use the rates in the [fee calculator](https://zardix.com/pokemon-fee-calculator). Show this as a second figure.

## 5. Write the result

Give the summary in chat. If the person supplied a file, write a new file next to it and leave theirs unchanged. Use these columns:

`product_id, name, quantity, unit_value_usd, line_value_usd, tier, basis, sales_count, valued_on, zardix_page_url`

Then list the rows not valued, each with its reason. Credit "Prices by Zardix" with a link to each product's page. Report the value as of its date. Do not forecast it, and do not advise what to sell or keep.

**Comparing with an earlier valuation.** Match rows on `product_id`. Count a price change only where the tier is the same on both dates. A row that moved from tier C to tier A changed its method, not only its price, so list it separately. Separate changes in quantity from changes in price.

## Example

"Value this: 2 Destined Rivals booster boxes, 1 Surging Sparks ETB, 1 Unlimited Base Set booster box, 1 Prismatic Evolutions booster box."

1. `get_set_prices` for `Destined Rivals`, `Surging Sparks`, `Base Set` and `Prismatic Evolutions`.
2. `get_product_prices` for the matched products, to read the basis.

Figures from the live server on December 22, 2026:

| Product | Quantity | Unit value | Line value | Tier and basis |
|---|---:|---:|---:|---|
| [Destined Rivals Booster Box](https://zardix.com/sets/destined-rivals/booster-box) | 2 | $358.82 | $717.64 | A: 150 sales in 30 days |
| [Surging Sparks Elite Trainer Box](https://zardix.com/sets/surging-sparks/elite-trainer-box) | 1 | $121.25 | $121.25 | A: 112 sales in 30 days |
| [Base Set Booster Box (Unlimited Edition)](https://zardix.com/sets/base-set/booster-box/unlimited-edition) | 1 | $36,343.18 | $36,343.18 | C: 30 sales in 12 months, $14,999.99 to $57,000.00 |

> The three products Zardix can value come to $37,182.07 as of December 22, 2026, but 98% of that is one Base Set box that sells rarely. Its sales in the last 12 months ran from $14,999.99 to $57,000.00. The other two products come to $838.89 and rest on more than 100 sales each. The Prismatic Evolutions booster box is not valued: Zardix lists 28 sealed products for that set and none is a booster box. Please check the name on the product. Prices by Zardix.

The Base Set box's only verified listing asked $100,009.99 that day. Using it as the value would have almost tripled the total.
