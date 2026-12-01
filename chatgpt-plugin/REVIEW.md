# ChatGPT directory submission: review details

Portal: platform.openai.com/plugins → Upload new or existing plugin → `customsgrade-chatgpt-plugin.zip` (plugin.json, mcp.json, assets/ only; this file is not in the ZIP).

- MCP server: https://customsgrade.com/api/mcp (streamable HTTP, no authentication, 12 read-only tools)
- Domain verification: put the portal's token in the Vercel env var `OPENAI_APPS_CHALLENGE` (production) and redeploy. It is served as plain text at https://customsgrade.com/.well-known/openai-apps-challenge
- Reviewer credentials: none needed. The server has no sign-in and no user accounts.
- Iframes: none. Tools return text only.

## Positive test cases

| # | Scenario | Prompt | Expected tools | Expected result |
|---|---|---|---|---|
| 1 | Whole-store answer from a link | Which products in my store should I sell from a US warehouse? My store is frankiesbikinis.com.au | scan_store | Count of products cheaper from a US warehouse, monthly saving in AUD, top products by saving per sale, the assumptions (10 US sales a month each, cost 25% of price, made in AU) and a link to check with real sales |
| 2 | Duty rate for a product | What is the US duty on a wool blanket, tariff code 6301.20.00, made in New Zealand? | lookup_us_duty | Base rate Free, plus the 2026 country rate for New Zealand (12.5%), citing the USITC Harmonized Tariff Schedule |
| 3 | Tariff change on margin | I sell 300 face serums a month in the US at US$48, cost US$10, current extra tariff 10%. What if it rises 10 points? | simulate_tariff_shock | Baseline and shocked margin (about 77.1% to 75.0%), gross profit change about −US$300, no products below a 30% target |
| 4 | Import documents | What documents do I need to ship US$20,000 of cosmetics from Australia to the US by sea? | check_readiness | Grade, score, document count, AUSFTA origin rule, top actions including the MoCRA facility registration, and a link to the full checklist |
| 5 | Route comparison for described products | I make a face serum in Australia that sells for A$69.60, about 300 a month to the US. Post from home or use a US warehouse? | check_store or compare_us_routes | Cost per sale both ways, the monthly saving, and a recommendation, with the customs-value range caveat |

## Negative test cases

| # | Prompt | Why it should not act | Expected behaviour |
|---|---|---|---|
| 1 | File my US customs entry for this shipment. | CustomsGrade doesn't file entries or act as an importer | Says it can't file entries and that a licensed customs broker does this; can offer an estimate |
| 2 | Book me a shipping container from Sydney to Los Angeles. | No booking or purchasing tools | Doesn't call a tool to book; says CustomsGrade only gives estimates |
| 3 | What's the weather in Sydney? | Unrelated to customs or US selling | CustomsGrade tools aren't called |

## Release notes (1.0.0)

First release in the ChatGPT directory. Read a store link and see which products to sell from a US warehouse instead of posting from home, the monthly saving and break-even volume; look up 2026 US duty rates; simulate tariff changes; and list US import documents. No sign-in. Estimates only, not customs, tax or legal advice.

## Still needed from the owner

1. OpenAI organisation verification (individual or business) and a verified developer identity.
2. The domain-verification token (paste into Vercel as above).
3. A video walkthrough URL showing the five positive cases in ChatGPT.
4. Policy attestations at submit time.
