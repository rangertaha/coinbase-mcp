# coinbase-mcp

[![CI](https://github.com/rangertaha/coinbase-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/rangertaha/coinbase-mcp/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/rangertaha/coinbase-mcp.svg)](https://pkg.go.dev/github.com/rangertaha/coinbase-mcp)

An [MCP](https://modelcontextprotocol.io) server written in Go for the Coinbase Advanced Trade API.
It runs over stdio so Claude Desktop, Claude Code, Cursor and other MCP clients can call it.

Market data is public, so it works with no credentials. Add a CDP API key to get accounts,
orders, portfolios, convert, fees, payments, futures and perpetuals.

* 46 tools in 10 toolsets, typed with JSON Schemas generated from Go structs
* `COINBASE_READONLY=true` hides every tool that places, edits or cancels anything
* A view-only key (`can_trade=false`) turns on read-only mode by itself
* `COINBASE_TOOLSETS` and `COINBASE_TOOLS` limit which tools are listed

Docs: https://rangertaha.github.io/coinbase-mcp/

## Requirements

* [Go](https://go.dev/doc/install) to build from source
* A [Coinbase Developer Platform](https://portal.cdp.coinbase.com/) API key (optional)

## Installation

```sh
go install github.com/rangertaha/coinbase-mcp/cmd/coinbase@latest
```

Or build from source, the binary ends up in `./bin/coinbase`

```sh
git clone https://github.com/rangertaha/coinbase-mcp
cd coinbase-mcp
make build
```

Prebuilt archives for macOS, Linux and Windows (amd64/arm64) are on the
[releases page](https://github.com/rangertaha/coinbase-mcp/releases).

## Configuration

Everything is read from the environment and every variable is optional. For local
development, copy `.env.example` to `.env` and the server loads it on startup.
Variables already set in the shell win.

| Variable              | Description |
| --------------------- | ----------- |
| `COINBASE_API_KEY`    | CDP API key name. Enables the authenticated toolsets |
| `COINBASE_API_SECRET` | CDP API private key (ECDSA PEM or base64 Ed25519) |
| `COINBASE_BASE_URL`   | API base URL (default `https://api.coinbase.com`) |
| `COINBASE_TOOLSETS`   | Comma-separated toolsets to enable, or `all` (default) |
| `COINBASE_TOOLS`      | Comma-separated tool names to allow within the enabled toolsets |
| `COINBASE_READONLY`   | `1`, `true`, `yes` or `on` to expose only read-only tools |

Set both the key and the secret, or neither. Setting only one fails at startup.
Each request is signed with a short-lived CDP JWT.

## Usage

Check that the API is reachable

```sh
$ coinbase test
OK  connected to https://api.coinbase.com (792 products available)
    authenticated=false read-only=false
```

Run the MCP server over stdio (this is also what a bare `coinbase` does)

```sh
coinbase mcp
```

Add it to Claude Code

```sh
claude mcp add coinbase -- coinbase mcp
```

Or Claude Desktop, with the `env` block only if you want the authenticated tools

```json
{
  "mcpServers": {
    "coinbase": {
      "command": "coinbase",
      "args": ["mcp"],
      "env": {
        "COINBASE_API_KEY": "organizations/.../apiKeys/...",
        "COINBASE_API_SECRET": "..."
      }
    }
  }
}
```

The repo also has a `.mcp.json` that runs the server with `go run`, so Claude Code
picks it up when opened in a checkout.

## Tools

Tools are named `<toolset>_<action>`. The ones marked (write) are hidden in read-only mode.
Everything except the public `products` tools needs an API key.

* `products`: `products_list`, `products_get`, `products_candles`, `products_ticker`,
  `products_book`, `products_time`, `products_best_bid_ask` (needs a key)
* `accounts`: `accounts_list`, `accounts_get`
* `orders`: `orders_create` (write), `orders_preview`, `orders_edit` (write), `orders_edit_preview`,
  `orders_cancel` (write), `orders_close_position` (write), `orders_list`, `orders_get`, `orders_fills`
* `portfolios`: `portfolios_list`, `portfolios_get`, `portfolios_create` (write), `portfolios_edit` (write),
  `portfolios_delete` (write), `portfolios_move_funds` (write)
* `convert`: `convert_quote` (write), `convert_commit` (write), `convert_get`
* `fees`: `fees_summary`
* `payments`: `payments_list`, `payments_get`
* `futures`: `futures_balance`, `futures_positions`, `futures_position`, `futures_sweeps`,
  `futures_sweep_schedule` (write), `futures_sweep_cancel` (write), `futures_margin_setting`,
  `futures_margin_setting_set` (write), `futures_margin_window`
* `perpetuals`: `perpetuals_portfolio`, `perpetuals_positions`, `perpetuals_position`,
  `perpetuals_balances`, `perpetuals_allocate` (write), `perpetuals_multi_asset_collateral` (write)
* `keys`: `keys_permissions`

`orders_create` supports `market`, `limit`, `limit_fok`, `sor_limit`, `stop_limit` and `bracket`
orders, and can attach a take-profit/stop-loss with `takeProfitPrice` and `stopLossPrice`.
It places real orders with real funds, so call `orders_preview` first.

There is one prompt, `market_snapshot`, which loads a product's price, 24h change and volume
and sums up the market.

See [Tools](https://rangertaha.github.io/coinbase-mcp/tools/) for each tool's inputs.

## Development

```sh
make test        # go test -race ./...
make lint        # golangci-lint
make all         # fmt-check, vet, lint, test and build
```

List the tools over stdio without an MCP client

```sh
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"s","version":"0"}}}' \
  '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' \
| ./bin/coinbase mcp
```

Or browse them with the [MCP Inspector](https://github.com/modelcontextprotocol/inspector)

```sh
npx @modelcontextprotocol/inspector ./bin/coinbase mcp
```

Releases are built by GoReleaser when a tag is pushed. `make bump` tags the next version
from the commit history. See [Development](https://rangertaha.github.io/coinbase-mcp/development/)
and [Architecture](https://rangertaha.github.io/coinbase-mcp/architecture/).

## License

[MIT](LICENSE)
