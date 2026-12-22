# Zardix

The `zardix` MCP server answers questions about prices of sealed Pokémon TCG products (booster boxes, Elite Trainer Boxes, collections, tins and more) in English, Japanese, Korean and Chinese.

- Use it when the user asks what a sealed product costs, whether a price is fair, how a price has moved, which products are priced below market, what a set costs, which sets are new or coming soon, or how the sealed market moved.
- Start with `search_products` when you only have a product name, then pass its `product_id` to the other product tools. `get_product_prices`, `evaluate_price` and `get_price_history` also accept the name as `query`.
- Prices are in US dollars. Listing prices include shipping. Sale prices and the market price have no shipping added: eBay sales count at the item price before shipping, and TCGplayer sales as sold. Say when the figures were last updated, as each answer reports.
- Link the Zardix page each figure comes from, so the user can check the listings.
- Zardix covers sealed products only. It has no prices for single cards or graded cards.
