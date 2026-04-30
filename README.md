# sasquatch-mcp

Public release artifacts for the [Sasquatch](https://sasquatchlabs.io) Model Context Protocol server. Source code lives in the private development repository; tagged releases publish here as installable artifacts.

## Install

```bash
# Homebrew (recommended on Mac):
brew tap sasquatchlabsio/sasquatch
brew install sasquatch-mcp

# Via cargo (Mac + Linux):
cargo install --git https://github.com/sasquatchlabsio/sasquatch-mcp sasquatch-mcp
```

## What it does

Wraps Sasquatch's Snowman query API as MCP tools so AI agents (Claude Desktop, Cursor, Continue, hosted bots) can run Loki / Tempo / Prometheus queries against compressed log/trace/metric archives in your own object storage.

Tools advertised:
- `query_logs` (LogQL over Loki API)
- `query_traces` (TraceQL over Tempo API)
- `query_metrics` (PromQL over Prometheus API)
- `get_release_manifest` (current Sasquatch release info)

## Configure with Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "sasquatch": {
      "command": "sasquatch-mcp",
      "args": ["--transport", "stdio"],
      "env": {
        "SASQUATCH_API_KEY": "sqk_<your-tenant-key>",
        "SASQUATCH_QUERY_URL": "https://query.sasquatchlabs.io"
      }
    }
  }
}
```

Restart Claude Desktop. The four tools appear under the slider in the input area.

## Releases

See the [Releases page](https://github.com/sasquatchlabsio/sasquatch-mcp/releases) for source tarballs + release notes per version.

## License

MIT.
