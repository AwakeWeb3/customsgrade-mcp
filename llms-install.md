# Installing the CustomsGrade MCP server

CustomsGrade is a hosted (remote) MCP server. There is nothing to clone, build or run, and no API key.

Add this to the MCP settings file:

```json
{
  "mcpServers": {
    "customsgrade": {
      "type": "streamableHttp",
      "url": "https://customsgrade.com/api/mcp"
    }
  }
}
```

To check it works, call the `lookup_us_duty` tool with `{"code": "3406.00.00"}`. It returns the US duty rate for candles with a source URL.
