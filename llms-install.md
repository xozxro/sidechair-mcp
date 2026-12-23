# Install Sidechair in Cline

Sidechair is a hosted server. There's nothing to download or build.

1. Ask the user for their Sidechair key. They create it at https://sidechair.trading/account under Settings, "Create key".
2. Add this to `cline_mcp_settings.json`, replacing YOUR_KEY:

```json
{ "mcpServers": { "sidechair": {
  "type": "streamableHttp",
  "url": "https://sidechair.trading/edu-api/mcp",
  "headers": { "Authorization": "Bearer YOUR_KEY" }
} } }
```

3. Call `whoami` to check the connection. It returns the plan and calls left today.
