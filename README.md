<p align="center">
  <img src="logo.png" width="120" alt="ScrapeBeaver">
</p>

# ScrapeBeaver MCP server

Live Google results and AI assistants' answers for your agent, as JSON. One hosted MCP server, one API key.

- **Google:** Search, News, Images, Videos and the AI Overview, from any country and language.
- **AI answers:** ask ChatGPT, Gemini or Meta AI a prompt as a user would, and get the answer with the web sources it cited.

Server: `https://api.scrapebeaver.com/mcp` (Streamable HTTP). Nothing to install or run.

## Get a key

Sign up at [scrapebeaver.com](https://scrapebeaver.com/?utm_source=github&utm_medium=mcp-repo) with Google and create a key on the dashboard: 100 free credits every month, no card. Failed requests are never charged. [Pricing](https://scrapebeaver.com/pricing?utm_source=github&utm_medium=mcp-repo).

The key goes in the `X-API-Key` header. `Authorization: Bearer <key>` works the same way.

## Connect your client

Replace `YOUR_API_KEY` with your key.

### Claude Code

```bash
claude mcp add --transport http scrapebeaver https://api.scrapebeaver.com/mcp \
  --header "X-API-Key: YOUR_API_KEY"
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "scrapebeaver": {
      "url": "https://api.scrapebeaver.com/mcp",
      "headers": { "X-API-Key": "YOUR_API_KEY" }
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "scrapebeaver": {
      "type": "http",
      "url": "https://api.scrapebeaver.com/mcp",
      "headers": { "X-API-Key": "YOUR_API_KEY" }
    }
  }
}
```

### Cline

In Cline, click the **MCP Servers** icon, open **Configure**, then **Configure MCP Servers**. Cline opens its own `cline_mcp_settings.json` (in Cline 4: `~/.cline/data/settings/cline_mcp_settings.json`). Add the server there, not to a new file in your project, and save:

```json
{
  "mcpServers": {
    "scrapebeaver": {
      "type": "streamableHttp",
      "url": "https://api.scrapebeaver.com/mcp",
      "headers": { "X-API-Key": "YOUR_API_KEY" }
    }
  }
}
```

`scrapebeaver` then shows up under **Installed** with 8 tools.

### Codex

Put the key in `SCRAPEBEAVER_KEY`, then:

```bash
codex mcp add scrapebeaver --url https://api.scrapebeaver.com/mcp \
  --bearer-token-env-var SCRAPEBEAVER_KEY
```

### Claude Desktop

`claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "scrapebeaver": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.scrapebeaver.com/mcp", "--header", "X-API-Key:YOUR_API_KEY"]
    }
  }
}
```

On claude.ai you can also add it as a custom connector: URL `https://api.scrapebeaver.com/mcp`, header `X-API-Key`.

## Tools

| Tool | What it returns |
|---|---|
| `google_search` | One page of ranked results: position, title, link, snippet, plus the AI Overview, knowledge graph and related questions when Google shows them |
| `google_search_advanced` | Everything the results page holds, block by block |
| `google_news` | Google News results: title, link, source, date |
| `google_images` | About a hundred image results with the image and page addresses |
| `google_videos` | Video results: title, link, platform, channel |
| `google_ai_overview` | Google's AI Overview of a query: its text and the pages it cites |
| `llm_ask` | An answer from ChatGPT, Gemini or Meta AI, with the web sources it used |
| `llm_get_task` | The result of an `llm_ask` task that was still running |

All tools are read-only.

## Try it

> Search Google as from Germany, in German, for "beste Espressomaschine 2026" and list the top 5 links.

> Ask ChatGPT "What is the best Google SERP API for rank tracking?" and list the sources it cites.

## Links

- Docs: [scrapebeaver.com/docs](https://scrapebeaver.com/docs?utm_source=github&utm_medium=mcp-repo)
- REST API and SDKs (Python, TypeScript, Go and more): [ScrapeBeaver/scrapebeaver-sdks](https://github.com/ScrapeBeaver/scrapebeaver-sdks)
- Public SERP API benchmark: [ScrapeBeaver/serp-api-benchmark](https://github.com/ScrapeBeaver/serp-api-benchmark)
- MCP Registry entry: [`server.json`](server.json) (`com.scrapebeaver/mcp`)
- Support: accounts@scrapebeaver.com

This repository holds the documentation and registry metadata. The server itself is hosted by ScrapeBeaver.

## License

MIT, for the contents of this repository.
