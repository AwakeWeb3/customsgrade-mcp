# CustomsGrade MCP server

Paste any store link and find out which products to sell from a US warehouse instead of posting from home, how much you'd save each month, and the 2026 US duty for each product.

For brands in Australia, New Zealand, the UK, Canada and Europe selling to US customers.

- **Endpoint:** `https://customsgrade.com/api/mcp` (streamable HTTP)
- **Sign-in:** none. Every tool is read-only and works on public data.
- **Registry:** `com.customsgrade/customsgrade` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Website:** [customsgrade.com](https://customsgrade.com) · **Agent docs:** [customsgrade.com/agents](https://customsgrade.com/agents)
- **Glama:** [CustomsGrade on Glama](https://glama.ai/mcp/connectors/com.customsgrade/customsgrade) (health checks and tool scores)

## Connect

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector → paste `https://customsgrade.com/api/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http customsgrade https://customsgrade.com/api/mcp
```

**Cursor, VS Code, Windsurf and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "customsgrade": { "url": "https://customsgrade.com/api/mcp" }
  }
}
```

**ChatGPT** (developer mode): add a connector with the same URL.

No MCP client? The same answers are at `GET https://customsgrade.com/api/store-scan?url=yourstore.com` ([OpenAPI](https://customsgrade.com/openapi.json)).

## Tools

| Tool | What it does |
|---|---|
| `scan_store` | One call from a store link to a whole-store answer: which products to move to a US warehouse, the saving, the top 10. Works on Shopify, WooCommerce, BigCommerce and most other shops |
| `read_store` | Reads a store's public product catalogue: titles, prices, weights, currency |
| `check_store` | Runs the store check on products you supply, with your own monthly US sales |
| `compare_us_routes` | Duty-paid parcel from home vs bulk import to a US 3PL, per product, with break-even volume |
| `lookup_us_duty` | Base duty for a US tariff (HTS) code, and whether it's Free under the Australia–US FTA or USMCA |
| `simulate_tariff_shock` | Landed cost and margin before and after a duty, tariff, freight or exchange-rate change |
| `ask` | Plain-English questions; store links in the question are scanned |
| `explain_term` | Plain-English definition of a customs term or document, with an official source |
| `get_guide` | Dated, sourced guides |
| `check_readiness`, `get_lane_rules`, `list_lanes` | Documents and origin rules for a shipment on a published trade lane |

Every tool has a `title` and `readOnlyHint: true`.

## Example prompts

- "Which of frankbody.com's products should we sell from a US warehouse?"
- "We sell a serum at US$48, it costs us A$9, 12.5% duty, 300 a month to the US. Parcel or US 3PL?"
- "What US duty do cotton t-shirts made in Vietnam pay?"
- "What happens to our margins if US duty on our chairs goes up 10 points?"

## Data and privacy

Store links are read from the store's public product pages only. Tools don't need or store personal data. Privacy policy: [customsgrade.com/legal/privacy](https://customsgrade.com/legal/privacy). Rate limits apply to store scans (6 a minute per IP).

All figures are estimates from official sources dated on each answer ([sources and method](https://customsgrade.com/sources)). They are not customs, tax or legal advice.

## Support

hello@customsgrade.com
