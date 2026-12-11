# cTrader plugin for AI agents

The `ctrader` plugin connects your AI agent to [cTrader](<https://ctrader.com/>) by [Spotware Systems Ltd](<https://www.spotware.com/>). Your agent reads account and market data through the cTrader Remote MCP server and answers with analytics, while every trading action stays with you in cTrader.

With the plugin, your agent can:

- review balances, equity, open positions, pending orders and trade history;
- compare bid and ask prices, inspect historical candles and calculate summaries from your connected account;
- diagnose connection problems and find orders by their client identifiers;
- prepare a link to a new-order form, or to an existing position or pending order.

A link opens cTrader, where you review the order, close the position, cancel the pending order or edit its settings yourself. Preparing a link executes nothing. The plugin does not place trades, sell products or process payments.

## What the plugin connects to

The plugin declares one MCP server: the cTrader Remote MCP server at <https://mcp.ctrader.com/mcp>, reached over Streamable HTTP. The first time your agent connects, the server asks you to sign in to cTrader and grant access. Grant read-only data access. Your agent then sends its tool calls, such as a request for a balance or for prices, to that server, and the server answers from your cTrader account.

The plugin contains no scripts and no hooks. Its skill, [`skills/ctrader-analytics/`](skills/ctrader-analytics/), tells your agent how to read the server's data and present it.

## Privacy

The [Spotware Privacy Policy](<https://www.spotware.com/privacy-policy/>) describes how Spotware handles the data of your cTrader account, and the [Spotware Terms of Service](<https://www.spotware.com/terms-of-service/>) apply to your use of cTrader.

## Install

### Antigravity

```bash
agy plugin install https://github.com/spotware/ctrader-agent-plugin
```

### ChatGPT

Open the [cTrader plugin](<https://chatgpt.com/plugins/plugin_asdk_app_6af726f67d8c819185e8fcffd0348766>) in OpenAI's plugin directory and select **Install plugin**. You can also find it under **Plugins** in the ChatGPT sidebar on the web, desktop or mobile. Select **Continue to cTrader**, sign in to cTrader if it asks, choose the trading account and select **Accept & connect**. When ChatGPT shows that the plugin is installed, select **Try in chat** on the plugin's page or start a new chat.

### Claude Code

```bash
claude plugin marketplace add spotware/ctrader-agent-plugin
claude plugin install ctrader@ctrader-agent-plugin
```

Grok Build reads the plugins you install for Claude Code, so the same two commands make the plugin available there.

### Codex

Codex uses the same plugin directory as ChatGPT. In the ChatGPT desktop app, open **Plugins**, find **cTrader** and install it. Then start a new Codex chat. The Codex IDE extension does not support plugins.

### Gemini CLI

```bash
gemini extensions install https://github.com/spotware/ctrader-agent-plugin
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add spotware/ctrader-agent-plugin
copilot plugin install ctrader@ctrader-agent-plugin
```

### Kiro

Open the Powers panel, choose **Add Custom Power**, and import the power from the repository URL `https://github.com/spotware/ctrader-agent-plugin`.

### Other agents

The repository root follows the [Agent Plugins](<https://agent-plugins.org/>) specification: `plugin.json` describes the plugin and `mcp.json` names its server. An agent that reads Agent Plugins loads the plugin from the repository root.

## Learn more

For cTrader accounts and the cTrader Remote MCP server, see [cTrader MCP servers](<https://help.ctrader.com/ctrader-ai-agent-connect/>) and [Market analysis via the remote MCP server](<https://help.ctrader.com/ctrader-ai-agent-connect/remote-mcp/analysis/>) in the cTrader Help Centre.

## Support

The [Troubleshoot](<https://help.ctrader.com/ctrader/miscellaneous/troubleshoot/>) page of the cTrader Help Centre lists the support channels.

## Releases

Each release is one commit on `main`, tagged `v<version>`, and `main` changes only at a release. The [tags](<https://github.com/spotware/ctrader-agent-plugin/tags>) list the releases, and [CHANGELOG.md](CHANGELOG.md) lists what each release changed.

## Contributing

Issues and pull requests are welcome as proposals. See [CONTRIBUTING.md](CONTRIBUTING.md) for how Spotware publishes this repository, how to report an issue, and how to propose a change. By participating, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Disclaimer

The cTrader MCP server is a tool for AI-assisted trading and does not provide financial, investment, legal or tax advice. You are solely responsible for verifying outputs, securing credentials and using this plugin at your own risk.

## License

This plugin is proprietary to Spotware Systems Ltd and forms part of the cTrader platform. The [Spotware End User License Agreement](<https://www.spotware.com/eula/>) governs its use. See [LICENSE](LICENSE) and [COPYRIGHT.md](COPYRIGHT.md) for the full terms.

## Security

To report a security vulnerability, follow [SECURITY.md](SECURITY.md). Do not open a public issue for a security report.

---

cTrader is a registered trademark of Spotware Systems Ltd.
