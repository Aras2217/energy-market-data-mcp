# Energy Market Data MCP: Türkiye & Mexico electricity and gas

[![M8ven Score](https://m8ven.ai/badge/mcp/aras2217-energy-market-data-mcp-gdzndp?v=5d0c5491a243fd9b639c3306ddc1ebfb)](https://m8ven.ai/mcp/aras2217-energy-market-data-mcp-gdzndp?s=readme)

Give Claude, ChatGPT, Cursor or any MCP client direct access to **official wholesale energy market data** from two markets that have almost no English-language tooling:

- **Türkiye (EPİAŞ):** hourly power prices (day-ahead, intraday, balancing), generation by source, consumption, load forecast, YEKDEM, per-power-plant generation for ~1,850 plants, and daily natural gas hub prices (GRF), spot, futures and storage.
- **Mexico (CENACE):** hourly nodal prices (PML) for ~2,600 nodes and zonal prices for ~100 load zones, day-ahead and real-time, split into energy, loss and congestion components. No account needed.

All data comes back as clean tables with English column names. The tools run on [Apify](https://apify.com/tr_energy_data) through Apify's hosted MCP server, so there is nothing to install or host.

## Ask your agent things like

- "What was the average Turkish day-ahead price (PTF) last week, and which hour peaked?"
- "Compare wind and solar generation in Türkiye for the first week of December."
- "How much did the Atatürk dam (ATATÜRK HES) generate yesterday, hour by hour?"
- "What's the Turkish gas reference price (GRF) in EUR/MWh this month?"
- "Show day-ahead vs real-time prices for the Monterrey load zone on Dec 21, and how much was congestion."
- "Which Mexican load zones had the highest real-time prices yesterday?"

## Tools

| Tool (Apify Actor) | Market | Datasets | Account |
|---|---|---|---|
| [`tr_energy_data/epias-turkey-electricity-market`](https://apify.com/tr_energy_data/epias-turkey-electricity-market) | Türkiye power | 13: PTF/MCP, SMF, intraday (GİP) price, real-time generation & consumption, load forecast, YEKDEM, production plan (KGÜP), UEVM, DAM volumes, YAL/YAT | Free EPİAŞ account |
| [`tr_energy_data/turkey-natural-gas-market-epias`](https://apify.com/tr_energy_data/turkey-natural-gas-market-epias) | Türkiye gas | 10: GRF (TRY, USD/MMBtu, EUR/MWh), spot, futures, balancing price, volumes, storage | Free EPİAŞ account |
| [`tr_energy_data/turkey-power-plant-generation-epias`](https://apify.com/tr_energy_data/turkey-power-plant-generation-epias) | Türkiye plants | 3: hourly generation per plant by source, plant list with EIC codes, available capacity (EAK) | Free EPİAŞ account |
| [`tr_energy_data/mexico-electricity-prices-cenace`](https://apify.com/tr_energy_data/mexico-electricity-prices-cenace) | Mexico power | 3: nodal prices (PML), zonal prices (PND), node catalog | None |

## Setup

You need a free [Apify account](https://console.apify.com/sign-up). Apify's hosted server signs you in with OAuth; clients that can't use OAuth can send an Apify API token instead (see below).

**Server URL (all four tools):**

```
https://mcp.apify.com?tools=tr_energy_data/epias-turkey-electricity-market,tr_energy_data/turkey-natural-gas-market-epias,tr_energy_data/turkey-power-plant-generation-epias,tr_energy_data/mexico-electricity-prices-cenace
```

Mexico only (no EPİAŞ account needed):

```
https://mcp.apify.com?tools=tr_energy_data/mexico-electricity-prices-cenace
```

### Claude Code

```bash
claude mcp add energy-data "https://mcp.apify.com?tools=tr_energy_data/epias-turkey-electricity-market,tr_energy_data/turkey-natural-gas-market-epias,tr_energy_data/turkey-power-plant-generation-epias,tr_energy_data/mexico-electricity-prices-cenace" -t http
```

### Claude.ai / Claude Desktop

Settings → Connectors → **Add custom connector**, name it `Energy data`, and paste the server URL above.

### Cursor, VS Code and other JSON-configured clients

See [`examples/mcp.json`](examples/mcp.json):

```json
{
  "mcpServers": {
    "energy-data": {
      "url": "https://mcp.apify.com?tools=tr_energy_data/epias-turkey-electricity-market,tr_energy_data/turkey-natural-gas-market-epias,tr_energy_data/turkey-power-plant-generation-epias,tr_energy_data/mexico-electricity-prices-cenace"
    }
  }
}
```

### Local (stdio) instead of hosted

See [`examples/mcp-local.json`](examples/mcp-local.json). It runs `npx @apify/actors-mcp-server` with your `APIFY_TOKEN` in the environment. Keep the token out of repositories.

## EPİAŞ credentials: keep them away from the model

The three Türkiye tools log in to EPİAŞ with **your own free account** (EPİAŞ has required login for its API since 2024; register at giris.epias.com.tr). Don't paste your EPİAŞ password into a chat. Instead:

1. In Apify Console, open the Actor and create a **saved task** with your EPİAŞ email and password filled in (the password field is stored encrypted).
2. Add `tasks` to the server URL, for example `https://mcp.apify.com?tools=tasks,tr_energy_data/mexico-electricity-prices-cenace`.
3. Ask the agent to run your saved task and change only `dataset`, `startDate` and `endDate`.

The Mexico tool needs no credentials.

## Pricing

Each tool is pay-per-result on Apify: you pay only for rows delivered (one plant or node for one day = 24 rows), plus Apify's free monthly credit covers small use. See each Actor's page for current prices.

## Notes

- Times: Türkiye in Europe/Istanbul; Mexico in CENACE market time with `hour_ending` 1–24.
- Türkiye UEVM (settlement) data lags 2–5 weeks; gas EUR prices are per MWh.
- Not affiliated with EPİAŞ or CENACE. Data © EPİAŞ (accessed with your own account under its terms) and CENACE (public information).

## License

MIT for the contents of this repository (configuration and docs).
