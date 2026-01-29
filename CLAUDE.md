# CLAUDE.md — AI Assistant Guide for avito_assist

## Project Overview

**avito_assist** is a documentation-and-configuration repository for automating [Avito](https://avito.ru) marketplace operations using **n8n** workflow automation and **Claude Code** as the AI development interface. There is no traditional application source code — workflows are built and managed through n8n's MCP (Model Context Protocol) tools via natural language.

## Repository Structure

```
avito_assist/
├── CLAUDE.md          # This file — AI assistant guide
├── Claud.md           # Detailed project documentation (3,300+ lines, Russian)
├── README.md          # Quick-start guide (Russian)
├── .gitignore         # Ignores .env, credentials, node_modules, .n8n/, *.db
└── avito_assist       # Placeholder file
```

## Technology Stack

| Component | Purpose |
|-----------|---------|
| **n8n** | Visual workflow automation engine |
| **n8n-mcp** | MCP server exposing 1,084+ n8n nodes to Claude (via `npx n8n-mcp`) |
| **n8n-skills** | 7 Claude Code skills for n8n expertise |
| **Avito API** | OAuth 2.0 REST API for marketplace operations |
| **Claude Code** | AI assistant that builds workflows through natural language |

## How Development Works

This project does **not** follow a typical code-edit-test cycle. Instead:

1. User describes an automation need in natural language
2. Claude Code uses MCP tools (`search_nodes`, `n8n_create_workflow`, etc.) to build n8n workflows
3. Workflows are validated (`validate_workflow`), auto-fixed (`n8n_autofix_workflow`), and tested (`n8n_test_workflow`)
4. Activated workflows run on the connected n8n instance

### Key MCP Tools

- `search_nodes` / `get_node` — discover and inspect n8n nodes
- `search_templates` / `get_template` — find pre-built workflow templates
- `n8n_create_workflow` — create a new workflow
- `n8n_update_partial_workflow` — add/modify nodes and connections
- `validate_workflow` / `n8n_autofix_workflow` — validate and fix
- `n8n_test_workflow` — test with sample data
- `activateWorkflow` — enable in production

### Workflow Patterns

| Pattern | Trigger | Use Case |
|---------|---------|----------|
| Webhook | Event-driven | Incoming Avito messages, new orders |
| Scheduled | Cron/interval | Daily reports, periodic syncs |
| HTTP API | Polling | Checking for new listings |
| AI | Any | Smart message replies, content generation |
| Database | Any | Order persistence, analytics |

## Key Conventions

- **Language**: Documentation is primarily in Russian; code/configs use English
- **Credentials**: Never hardcode API keys — use n8n's credential system
- **Webhook security**: Always validate signatures and authenticate endpoints
- **Expressions**: Use n8n expression syntax (`{{$json.field}}`, `{{$now.toISO()}}`)
- **Error handling**: Every production workflow should include error trigger nodes
- **Testing**: Always run `validate_workflow` + `n8n_test_workflow` before activation

## Configuration

### Required External Setup (not stored in repo)

- **n8n instance** with API enabled and API key generated
- **Avito API credentials** from https://www.avito.ru/professionals/api
- **Claude Desktop config** (`~/.config/Claude/claude_desktop_config.json`) pointing to n8n-mcp server

### n8n-mcp Deployment Options

1. Hosted service at dashboard.n8n-mcp.com (quickest)
2. Local via `npx n8n-mcp`
3. Docker: `ghcr.io/czlonkowski/n8n-mcp:latest`
4. Railway one-click deploy

## Common Tasks

### Adding a new Avito automation
1. Identify trigger (webhook for real-time, schedule for periodic)
2. Use `search_nodes` to find relevant nodes
3. Create workflow with `n8n_create_workflow`
4. Add nodes iteratively with `n8n_update_partial_workflow`
5. Validate, test, activate

### Troubleshooting
- MCP connection issues → check `claude_desktop_config.json` and n8n API key
- Webhook not firing → verify n8n instance is publicly accessible
- API auth errors → check Avito OAuth2 credential expiry
- See `Claud.md` sections 9-10 for detailed troubleshooting

## Security Checklist

- [ ] API keys stored in n8n credential system only
- [ ] `.env` files listed in `.gitignore`
- [ ] Webhook endpoints authenticated
- [ ] No sensitive data in logs
- [ ] Credentials rotated quarterly
