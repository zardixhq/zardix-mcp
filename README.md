# Zardix MCP server: sealed Pokémon TCG prices

[Zardix](https://zardix.com) tracks verified prices for sealed Pokémon TCG products (booster boxes, Elite Trainer Boxes, collections and more) in English, Japanese, Korean and Chinese. This repository explains how to connect AI assistants to the free Zardix MCP server, and holds its manifests (Agent Plugins `plugin.json` and `mcp.json`, Claude Code plugin, Open Plugins `.plugin/plugin.json` and `.mcp.json`, Gemini CLI extension, MCP Registry entry) and two agent skills.

- **URL:** `https://zardix.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Authentication:** none. No account or API key.
- **Read-only:** it reports prices; it never buys, sells or takes payments.
- **Rate limit:** 120 requests per minute and 300 tool calls per day (UTC) per IP address.
- **MCP Registry:** `com.zardix/prices`

The server runs at zardix.com. There is nothing to install or host yourself.

## What's in the data

Figures as of December 2026 (live figures: [zardix.com/agents](https://zardix.com/agents)):

- **1,000+ sealed products** from 530+ sets: 996 English, 151 Japanese, 49 Korean and 77 Chinese. Booster boxes, ETBs, Pokémon Center ETBs, bundles, collections and more.
- **135,000+ verified sales** from eBay (back to 2021) and TCGplayer (since July 2025), 37,000+ of them in the last 90 days, and **47,000+ verified live listings**.
- **Checked before it counts.** Every listing and sale is checked for the right product, set and language (no fakes, graded or empty boxes), sealed and undamaged, not a lot, bundle, repack or accessory, and a seller with a solid reputation; sale prices far from a product's other sales are held back for review. The checks reject 58% of live listings and 17% of sales, so the prices reflect what the product itself sells for.
- **Both marketplaces in one answer:** the lowest verified price across eBay and TCGplayer including shipping, the market price from real sales, and a deal score.
- **Fresh:** eBay sold searches run about every hour and listing syncs several times a day; every answer says when its product was last updated.
- **Searched names work:** "30th anniversary etb" finds the 30th Celebration ETB, and "japanese prismatic evolutions" finds Japanese Terastal Festival.

Every result carries its Zardix page (`url`) and, when it has verified listings, `listings_url`, which opens that page at its eBay and TCGplayer listings. The two product tools also return `links_for_user`: the page's listings, price chart and free price alert, ready to show to the person asking. The data is free to quote with a link to the Zardix page it comes from ([terms](https://zardix.com/terms)).

## What you can ask

- "What is a Destined Rivals booster box worth right now?"
- "Is $150 a good price for a Prismatic Evolutions Elite Trainer Box?"
- "How has the Evolving Skies booster box price changed over the last year?"
- "Which sealed products are priced furthest below their market price?"
- "Which Pokémon TCG sets are coming out in the next few months?"
- "How did the sealed market move last month?"

## Tools

| Tool | What it does |
|---|---|
| `search_products` | Find sealed products by name (including the names people search a set by), set code or abbreviation, product type, language or variant. Returns the product id, lowest verified price, market price, deal score, Zardix URL and listings URL. |
| `get_product_prices` | Full price report for one product: lowest verified price and where, market price and how it was computed, deal score, 30-day trend, how many verified listings there are with a link to them on Zardix, and verified sales by month. Every lowest price comes with the time it was read. |
| `get_set_prices` | Every tracked sealed product from one set with its lowest verified price, market price and deal score. |
| `get_top_deals` | Products whose lowest verified price is furthest below their market price right now, by language and product type. |
| `evaluate_price` | Judge a price for one product against verified sales from the last 90 days and the market price. |
| `get_price_history` | Weekly median, low and high of verified sales over 30 to 365 days. |
| `get_releases` | Sets released in the last 60 days or coming in the next 6 months, with release dates and prices of tracked products. |
| `get_market_report` | The monthly Zardix Sealed Index: median price change overall and by segment, biggest risers and fallers, most-sold products. |

## Skills

The plugin adds two [agent skills](https://agentskills.io) to the tools. They cover what the tool answers leave to the reader.

- **[check-sealed-price](skills/check-sealed-price/SKILL.md)** tests a price, deal or trend before it is repeated: whether the right product was matched, how many sales the market price rests on, whether shipping or a falling market distorts the comparison, and what an offer far below market usually turns out to be.
- **[value-sealed-collection](skills/value-sealed-collection/SKILL.md)** values an inventory file or list. It gives a subtotal for each kind of evidence, lists the rows it cannot value and compares with an earlier valuation without mixing methods.

Ask, for example, "Is $150 shipped a fair price for a Prismatic Evolutions ETB?" or "Value the sealed products in inventory.csv."

## Connect it

### Claude (claude.ai or the desktop app)

Zardix is in the [Claude connectors directory](https://claude.ai/directory/connectors/zardix). You can also add it under Settings → Connectors → Add custom connector, with the URL `https://zardix.com/mcp`.

### Claude Code

```sh
claude mcp add --transport http zardix https://zardix.com/mcp
```

### Claude Code plugin

This repository is also a Claude Code plugin that adds the same server and the two skills. Inside Claude Code, run:

```
/plugin marketplace add zardixhq/zardix-mcp
/plugin install zardix@zardix
```

Use the plugin or the `claude mcp add` command above, not both.

The folder `plugins/zardix` holds the same plugin on its own (manifest, server, the two skills and a short README), for Claude's plugin directory. Its skills are copies of the ones in `skills/`.

### GitHub Copilot CLI

This repository is also a plugin marketplace that GitHub Copilot CLI can read. Register it, then install the plugin:

```sh
copilot plugin marketplace add zardixhq/zardix-mcp
copilot plugin install zardix@zardix
```

This adds the server and the two skills.

### ChatGPT

With developer mode on: Settings → Apps and connectors → Create. Enter `https://zardix.com/mcp` with no authentication.

### Gemini CLI

```sh
gemini extensions install https://github.com/zardixhq/zardix-mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=zardix&config=eyJ1cmwiOiJodHRwczovL3phcmRpeC5jb20vbWNwIn0=), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zardix": { "url": "https://zardix.com/mcp" }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json` in your workspace, or to your user MCP configuration:

```json
{
  "servers": {
    "zardix": { "type": "http", "url": "https://zardix.com/mcp" }
  }
}
```

### OpenAI Codex CLI

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.zardix]
url = "https://zardix.com/mcp"
```

### Other clients

Any MCP client that supports Streamable HTTP can connect to `https://zardix.com/mcp` with no authentication.

## What the numbers mean

- **Verified listings** passed more than ten checks: right product, set and language; sealed and undamaged; not a bundle, repack or empty box; a seller with a solid reputation. Before a set is released, its verified listings are preorders. See [How we verify](https://zardix.com/about) and the [methodology](https://zardix.com/methodology).
- **Market price:** the median of verified eBay and TCGplayer sales from the last 30 days when there are at least 10, else the last 90 days, else TCGplayer's market price.
- **Deal score:** discounts are measured against the lowest of the market price, TCGplayer's recent market price and the median of the last 5 verified sales. Great Deal is 10% or more below, Good Price 5–10% below, Fair Price within 5%. Above Market is 5–15% above the market price, Far Above Market 15% or more above. When the market price is TCGplayer's, the last 1 to 5 verified sales in 12 months count, and without one there is no deal label.
- Prices are in US dollars. Listing prices include shipping. Sale prices and the market price have no shipping added: eBay sales count at the item price before shipping, and TCGplayer sales as sold.
- Prices refresh several times a day, and every answer says when it was last updated.
- Answers link to the Zardix page each figure comes from. The eBay and TCGplayer links on those pages are affiliate links: Zardix is paid a commission when someone buys through them, at no extra cost to the buyer.

## Other ways to read the data

- **Markdown:** every home, set, product and market report page has a Markdown version. Add `.md` to the URL, or request the page with `Accept: text/markdown`.
- **llms.txt:** [zardix.com/llms.txt](https://zardix.com/llms.txt) gives an overview with links to every set.
- **Agents page:** [zardix.com/agents](https://zardix.com/agents).

## Limits

Sealed products only: no single cards or graded cards. Prices are in US dollars only.

## Privacy, terms and support

The server needs no account and never receives your conversation, only the tool call itself. See the [privacy policy](https://zardix.com/privacy) and [terms](https://zardix.com/terms). Questions or problems: open an issue here or write to admin@zardix.com.

**What leaves your machine.** Each tool call goes to zardix.com with what was asked: a product or set name, a product id or Zardix page address, filters and, for a price check, the price. Zardix counts tool calls per IP address to apply its daily limit of 300 calls, and keeps usage totals as aggregate statistics. The plugin runs no local code, starts no process and stores nothing on your machine. The `value-sealed-collection` skill has the agent read an inventory file you give it and write its result to a new file beside it; it tells the agent to send only set and product names.

Zardix is independent and not affiliated with The Pokémon Company, Nintendo, Creatures, GAME FREAK, eBay or TCGplayer.
