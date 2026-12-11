# Changelog

## 0.1.4 (2026-11-26)


### Changes

* the README names the cTrader Remote MCP server the plugin connects to, describes the sign-in in words that hold for every host, and ends with the sections Learn more, Support, Releases, Contributing, Disclaimer, License and Security: Learn more links the Help Centre pages on the cTrader MCP servers and on market analysis, Support links the Troubleshoot page of the Help Centre, which lists the support channels, and Releases links the tags and the changelog
* the listing icon and the logos for a light and a dark background show the cTrader mark at the size of the ctrader.com favicon
* Antigravity installs the plugin with its MCP server and shows its name, logo and starter prompts
* the skill tells the agent that a candle's timestamp is its opening time and that a `D_1`, `W_1` or `MN_1` candle can be stamped on the evening of the previous UTC date, so the agent labels such a candle by the day, week or month it opens into, not by the UTC date of its timestamp; a window of one UTC calendar day can return two `D_1` candles, of which the candle of that date is the one stamped the evening before
* the skill tells the agent that a `get_symbols` answer can hold every symbol of the account also when `names` or `symbolIds` are passed, so the agent takes the rows it needs by `symbolId` or `symbolName`, never by their position in the answer, and reads no number of matches from the number of rows
* the skill tells the agent that a `get_symbols` row whose `enabled` is false is a symbol not enabled for trading, also in an answer to a call with `enabledOnly`, so the agent lists the rows whose `enabled` is true when the user asks which symbols can be traded, can still read and report a quote of such a symbol, and builds no new-order link for it
* the skill tells the agent that a deal's `tradeSide` is the side of that execution, so the deal that closes a long position reads `SELL`, and that `filledVolume` and `closedVolume` are in the raw unit of `volume`, so the agent takes the direction of a trade from its opening deal or from the position, never from a closing deal, also when it splits results into long and short trades, and divides those volumes by 100 for base-asset units
* the skill tells the agent that the closing deals of a position add up to its whole result only when the deals read hold its opening deal or deals and the `closedVolume` of its closing deals adds up to the `filledVolume` of those opening deals, so with less closed volume the agent presents the total as the result of the closes read and says so
* the skill tells the agent that a quote row's timestamp is the time of its quote, not of the read, and that the row of a closed market can come with prices and no `error`, so the agent gives each quote with its time and presents one whose time lies well before the current time or the newest quote of the read as the market's last quote, and that a read can end with the candle still in progress, so the agent gives the last candle with the period it holds and presents it as finished only once its period has ended by the current time or, without one, by the newest quote read with it; it answers a question that names an hour, day, week or month from the candle that holds that period, never from a candle picked by its place in the answer, and a last candle not shown finished still answers a question about the period it holds or about the latest candle: the agent reads the symbol's quote, gives the candle as the candle at the time of the read and says that it can still change or, for a closed market, that the market has had no quote since its last quote, and where the session gives no time of day that the current time would show whether the candle is finished; for a period's close or another value that must come from a finished candle it gives the candle before the last one as well, names both by their periods and says which is finished; in a figure over several candles it either includes a last candle not shown finished and says so or leaves it out and reads one candle more, naming the candle the figure ends with
* the skill tells the agent that a position carries no unrealised-profit field, so the agent gives the unrealised result of an open position as an estimate from the quote of its symbol, `entryPrice` and the volume, with the time of the quote, in the quote currency of the symbol unless that is the account's deposit currency or the agent converts it with a quote it names
* the skill tells the agent to read `get_session_status` when the user asks which account is connected or whether it is demo or live, and to report the account number, the environment and the profile it returns
* the skill tells the agent that a pending order whose stop loss and take profit were set as distances, for example in pips, can read back without `stopLoss` and `takeProfit`, so the agent says that the read shows none and never tells the user that the order has none
* the skill tells the agent that a `get_assets` answer can hold every asset also when `assetIds` or `names` are passed, so the agent takes the row it needs by `assetId`, never by its position in the answer
* the skill tells the agent that a period that ends now, such as the last 30 days, ends at the current time, so a `toTimestamp` at 00:00 of the current date does not cut that day off
* the manifests name the license as `LicenseRef-Spotware-EULA`, the SPDX reference that `ctrader-skills` uses for the same license text, in place of `Proprietary`
* the keywords add `trading`, `forex`, `fx`, `cfd` and `candles`
* the plugin's category in OpenAI's plugin directory is Finance
* the README tells how to install the plugin in ChatGPT and in Codex from OpenAI's plugin directory and links the plugin's listing
* the README installs the plugin in GitHub Copilot CLI through the repository's marketplace
* the `claude` branch of the repository holds the edition of the plugin that Claude's plugin directory lists

## 0.1.3 (2026-11-25)


### Changes

* the documentation page of the plugin is the market analysis guide of the cTrader Help Centre, which covers prices, historical candles, trade history and position analysis

## 0.1.2 (2026-11-25)


### Changes

* the Claude Code plugin manifest states the display name of the plugin, cTrader, and its documentation page in the cTrader Help Centre

## 0.1.1 (2026-11-25)


### Changes

* the Claude Code plugin manifest states the support page, the privacy policy and the terms of service of the plugin
* the repository carries the icon that Claude's plugin directory shows for the plugin

## 0.1.0 (2026-11-16)


### Features

* initial release of ctrader, a read-only plugin that gives AI assistants cTrader account and market data through the cTrader MCP server
