# CustomsGrade MCP server

Paste any store link and find out which products to sell from a US warehouse instead of posting from home, how much you'd save each month, and the 2026 US duty for each product.

For brands in Australia, New Zealand, the UK, Canada and Europe selling to US customers.

- **Endpoint:** `https://customsgrade.com/api/mcp` (streamable HTTP)
- **Sign-in:** none. Every tool is read-only and works on public data.
- **Registry:** `com.customsgrade/customsgrade` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Website:** [customsgrade.com](https://customsgrade.com) · **Agent docs:** [customsgrade.com/agents](https://customsgrade.com/agents)
- **Glama:** [CustomsGrade on Glama](https://glama.ai/mcp/connectors/com.customsgrade/customsgrade) (health checks and tool scores)

## Connect

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=customsgrade&config=eyJ1cmwiOiJodHRwczovL2N1c3RvbXNncmFkZS5jb20vYXBpL21jcCJ9) [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=customsgrade&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//customsgrade.com/api/mcp%22%7D)

**Claude** (web, desktop, mobile, Claude Code, Cowork): add CustomsGrade from the [Claude connectors directory](https://claude.ai/directory/cd448807-eadf-462c-bb41-5da6ac00a2f3).

**Claude Code:**

```bash
claude mcp add --transport http customsgrade https://customsgrade.com/api/mcp
```

**Cursor, Windsurf, Cline and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "customsgrade": { "url": "https://customsgrade.com/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "customsgrade": { "type": "http", "url": "https://customsgrade.com/api/mcp" }
  }
}
```

**Codex:** `codex mcp add customsgrade --url https://customsgrade.com/api/mcp`

**Gemini CLI:** `gemini extensions install https://github.com/AwakeWeb3/customsgrade-mcp`

**ChatGPT, Gemini, Perplexity and Le Chat:** add a custom connector (remote MCP server) and paste in `https://customsgrade.com/api/mcp`. No sign-in needed.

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
