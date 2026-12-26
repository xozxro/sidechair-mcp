# Sidechair MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-xozxro-sidechair-mcp-f3f20594/badge.svg)](https://www.tensorblock.co/mcp/servers/github-xozxro-sidechair-mcp-f3f20594)

Ask Claude, Cursor or ChatGPT about the market. Answers come from your Sidechair account.
It's read-only, so it can't trade. Education only, not advice.

Server: `https://sidechair.trading/edu-api/mcp` (Streamable HTTP) Â· [Setup page](https://sidechair.trading/mcp?ref=mcp-github)

## Three jobs it does

**"Where are SPY's options walls?"** (Pro) `get_levels` returns call wall, put wall, gamma flip and expected move.
At the Dec 22, 2026 open: call wall 733, put wall 730, flip 726.2, expected move 3.43.

**"Give me the rules for an ES opening range trade."** `get_strategy` returns the lesson, rules and backtest.
ES 8 AM Opening Range: trade a close beyond the 8:00â€“8:15 range, stop at its midpoint.

**"Show SPY's last five-minute bars."** `get_bars` returns open, high, low, close and volume.
Live on Pro. Delayed 15 minutes on Free.

## Get a key

[Sign up free](https://sidechair.trading/mcp?ref=mcp-github), open Settings and press **Create key**.
New accounts get 7 days of Pro, no card. Free allows 100 calls a day, Pro 1,000.

## Connect

Cursor (`mcp.json`), Cline (`cline_mcp_settings.json`, use `"type": "streamableHttp"`) and others:

```json
{ "mcpServers": { "sidechair": {
  "type": "http",
  "url": "https://sidechair.trading/edu-api/mcp",
  "headers": { "Authorization": "Bearer YOUR_KEY" }
} } }
```

Claude Code:

```sh
claude mcp add --transport http --scope user sidechair "https://sidechair.trading/edu-api/mcp" --header "Authorization: Bearer YOUR_KEY"
```

## Tools

| Tool | What it returns |
|---|---|
| `whoami` | Your plan and calls left today |
| `search_symbols` | Symbols by name or ticker |
| `get_bars` | Recent price bars |
| `get_watchlist` | Your watchlist |
| `list_courses` | Lessons you can open and have finished |
| `get_lesson` | One lesson's text |
| `glossary` | Plain-English trading terms |
| `explain` | Definitions and lessons on a topic |
| `list_strategies` | The strategy library with backtest results |
| `get_strategy` | One strategy's rules and backtest |
| `get_levels` | Daily options levels (Pro) |
| `get_book` | Resting bids and asks by price (Pro) |

[Privacy](https://sidechair.trading/privacy) Â· [Terms](https://sidechair.trading/terms)
