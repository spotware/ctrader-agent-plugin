# cTrader plugin for Claude

The `ctrader` plugin connects Claude to [cTrader](<https://ctrader.com/>) by [Spotware Systems Ltd](<https://www.spotware.com/>). Claude reads account and market data through the cTrader Remote MCP server and answers with analytics.

With the plugin, Claude can:

- review balances, equity, open positions, pending orders and trade history;
- compare bid and ask prices, inspect historical candles and calculate summaries from your connected account;
- diagnose connection problems and find orders by their client identifiers.

The plugin does not place trades, sell products or process payments.

## What to ask

Ask Claude in your own words, for example:

- Summarise my cTrader account, open positions and pending orders.
- Compare the latest EURUSD and USDJPY bid and ask prices.
- Summarise EURUSD hourly candles for the last 24 hours.

## What the plugin connects to

The plugin declares one MCP server: the cTrader Remote MCP server at <https://mcp.ctrader.com/mcp>, reached over Streamable HTTP. The first time Claude connects, the server asks you to sign in to cTrader and grant access. Grant read-only data access. Claude then sends its tool calls, such as a request for a balance or for prices, to that server, and the server answers from your cTrader account.

The plugin contains no scripts and no hooks. Its skill, [`skills/ctrader-analytics/`](skills/ctrader-analytics/), tells Claude how to read the server's data and present it.

## Privacy

The [Spotware Privacy Policy](<https://www.spotware.com/privacy-policy/>) describes how Spotware handles the data of your cTrader account, and the [Spotware Terms of Service](<https://www.spotware.com/terms-of-service/>) apply to your use of cTrader.

## Learn more

For cTrader accounts and the cTrader Remote MCP server, see [cTrader MCP servers](<https://help.ctrader.com/ctrader-ai-agent-connect/>) and [Market analysis via the remote MCP server](<https://help.ctrader.com/ctrader-ai-agent-connect/remote-mcp/analysis/>) in the cTrader Help Centre.

## Support

The [Troubleshoot](<https://help.ctrader.com/ctrader/miscellaneous/troubleshoot/>) page of the cTrader Help Centre lists the support channels.

## Disclaimer

The cTrader MCP server does not provide financial, investment, legal or tax advice. You are solely responsible for verifying outputs, securing credentials and using this plugin at your own risk.

## License

This plugin is proprietary to Spotware Systems Ltd and forms part of the cTrader platform. The [Spotware End User License Agreement](<https://www.spotware.com/eula/>) governs its use. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md) for the full terms.

---

cTrader is a registered trademark of Spotware Systems Ltd.
