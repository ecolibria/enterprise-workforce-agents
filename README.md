# Enterprise Workforce Agents

Agent platform for HR, legal, payroll, and voice AI operations.

## Agents

| Agent | Domain | Industry |
|-------|--------|----------|
| HR Platform | https://hrops-ai-platform.io | Human Resources |
| Legal Assistant | https://legalhq-ai.io | Legal |
| Voice AI Platform | https://voiceops-platform.io | Voice AI |

## MCP Integration

See `.mcp/config.json` for Cursor/Claude Desktop configuration.

```json
{
  "mcpServers": {
    "hr-platform": {
      "url": "https://hrops-ai-platform.io/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## A2A Discovery

```bash
curl -s https://hrops-ai-platform.io/.well-known/agent.json | jq .
curl -s https://legalhq-ai.io/.well-known/agent.json | jq .
curl -s https://voiceops-platform.io/.well-known/agent.json | jq .
```

## Docker

```bash
docker compose up -d
```

See `docker-compose.yml` for the full stack configuration.
