# Obsidian MCP Server

Docker Compose setup for running [mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) as a streamable HTTP MCP server, connected to an Obsidian vault via the Local REST API plugin.

## Architecture

```
Claude/AI Client  →  supergateway (HTTP:27125)  →  mcp-obsidian (stdio)  →  Obsidian REST API (HTTP:27123)
```

## Services

| Service | Description | Port |
|---------|-------------|------|
| **obsidian** | Obsidian desktop via LinuxServer.io | 3080 (web UI), 27124 (REST API external) |
| **syncthing** | Vault sync across devices | 8384 (web UI), 22000 (sync) |
| **mcp-obsidian** | MCP server with supergateway | 27125 (streamable HTTP) |

## Setup

1. Copy `.env.example` to `.env` and set your Obsidian API key:
   ```bash
   cp .env.example .env
   # Edit .env with your OBSIDIAN_API_KEY
   ```

2. Make sure the `goclaw-compose_default` Docker network exists (or adjust `docker-compose.yml`).

3. Start services:
   ```bash
   docker compose up -d
   ```

4. Configure your AI client to connect to `http://127.0.0.1:27125/mcp` using `streamable-http` transport.

## Claude Code Configuration

Add to `~/.claude/settings.json`:
```json
{
  "mcpServers": {
    "obsidian": {
      "type": "streamable-http",
      "url": "http://127.0.0.1:27125/mcp"
    }
  }
}
```

## Notes

- The Dockerfile patches `mcp-obsidian` to support `OBSIDIAN_HOST`, `OBSIDIAN_PORT`, and `OBSIDIAN_PROTOCOL` environment variables for connecting to the Obsidian container by hostname instead of localhost.
- Syncthing is used to sync the vault between your VPS and local device.
