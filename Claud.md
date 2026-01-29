# avito_assist - n8n Automation Project

> **Guide for Claude Code:** This document teaches Claude Code how to use n8n skills and n8n MCP to build workflows for Avito marketplace automation through natural language prompting.

**Project Status:** 🚧 Setup Phase
**Last Updated:** 2026-01-29
**Version:** 1.0.0

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Prerequisites & Requirements](#2-prerequisites--requirements)
3. [Installation & Configuration](#3-installation--configuration)
4. [n8n-MCP Tools Reference](#4-n8n-mcp-tools-reference)
5. [n8n Skills Reference](#5-n8n-skills-reference)
6. [Avito API Integration Guide](#6-avito-api-integration-guide)
7. [Workflow Creation Guide](#7-workflow-creation-guide)
8. [Safety & Security](#8-safety--security)
9. [Troubleshooting](#9-troubleshooting)
10. [Examples & Use Cases](#10-examples--use-cases)
11. [Quick Reference](#11-quick-reference)
12. [Project-Specific Notes](#12-project-specific-notes)

---

## 1. Project Overview

### What is This Project?

The **avito_assist** project uses n8n workflow automation to build integrations with the **Avito marketplace** (avito.ru), Russia's leading online classifieds platform. The goal is to enable automated responses, listing management, order processing, and customer communication through n8n workflows controlled via AI-assisted development with Claude Code.

### Project Goals

1. **Automate Avito marketplace operations** - listings, messages, orders
2. **Build workflows through natural language prompting** with Claude Code
3. **Leverage n8n's visual workflow builder** via programmatic access
4. **Create reusable workflow patterns** for common Avito tasks

### Available Tools

#### n8n-skills (7 Claude Code Skills)

Expert guidance for building production-ready n8n workflows with proper syntax, patterns, and validation. These skills auto-activate based on conversation context.

**Source:** https://github.com/czlonkowski/n8n-skills

#### n8n-mcp (Model Context Protocol Server)

Direct access to **1,084+ n8n nodes**, validation tools, workflow management, and **2,709 templates** through structured MCP tools.

**Source:** https://github.com/czlonkowski/n8n-mcp

#### Avito API Integration

OAuth 2.0-based REST API for marketplace operations. Accessed via n8n HTTP Request node since no native Avito node exists in n8n.

**Documentation:** https://developers.avito.ru/api-catalog

### Why This Setup?

This project combines:
- **n8n** for visual workflow automation
- **Claude Code** for AI-assisted development
- **MCP** for programmatic access to n8n's 1,084+ nodes
- **Skills** for expert guidance and best practices
- **Avito API** for marketplace integration

Together, these tools enable building sophisticated automation workflows through simple natural language prompts.

[↑ Back to top](#table-of-contents)

---

## 2. Prerequisites & Requirements

### Required Software

- [ ] **n8n instance** (self-hosted or cloud) - **TODO: Specify version**
- [ ] **Claude Code CLI** with Skills support (requires Claude Pro subscription)
- [ ] **Node.js 18+** (for n8n-mcp if self-hosting)
- [ ] **Git** for version control

### Required Accounts & Credentials

- [ ] **Avito Developer Account** - **TODO: Add registration link**
- [ ] **Avito API credentials** (client_id, client_secret)
- [ ] **n8n instance** with API access enabled
- [ ] **n8n API key** for programmatic access

### Network Access

- n8n instance must be accessible (localhost or public URL)
- Webhook URLs must be reachable by Avito servers (no localhost for webhooks)
- Consider using ngrok or similar for local development webhooks

### System Requirements

**For n8n-mcp (if self-hosting):**
- Node.js 18 or higher
- 512MB RAM minimum
- Stable internet connection

**For Claude Code:**
- Windows, macOS, or Linux
- Terminal/command line access
- Claude Pro subscription

[↑ Back to top](#table-of-contents)

---

## 3. Installation & Configuration

### Part A: Install n8n-skills

n8n-skills provides 7 Claude Code skills that auto-activate to guide workflow development.

#### Option 1: From GitHub (Recommended)

1. **Clone the skills repository:**
   ```bash
   git clone https://github.com/czlonkowski/n8n-skills.git
   cd n8n-skills
   ```

2. **Copy skills to Claude Code directory:**

   **Linux/Mac:**
   ```bash
   cp -r skills/* ~/.claude/skills/
   ```

   **Windows:**
   ```cmd
   xcopy /E /I skills "%USERPROFILE%\.claude\skills\"
   ```

3. **Reload Claude Code:**
   - Restart Claude Code, or
   - Run `/reload` command in Claude Code CLI

4. **Verify installation:**
   - Ask Claude Code: "What n8n skills are available?"
   - Should list 7 skills

#### The 7 Skills Installed

1. **n8n-expression-syntax** - Expression patterns and webhook data access
2. **n8n-mcp-tools** (HIGHEST PRIORITY) - Unified node/validation/workflow tools
3. **n8n-workflow-patterns** - 5 proven architectural patterns
4. **n8n-validation-expert** - Error interpretation and auto-fix
5. **n8n-node-configuration** - Operation-aware setup guidance
6. **n8n-code-javascript** - JavaScript in Code nodes
7. **n8n-code-python** - Python in Code nodes (with limitations)

### Part B: Configure n8n-mcp Server

Choose your deployment method based on your needs.

#### Option 1: Hosted Service (Easiest - Recommended for Getting Started)

- Visit: https://dashboard.n8n-mcp.com
- Sign up for free tier (100 tool calls/day)
- Copy connection details
- Add to Claude Code MCP config (see Part C below)

#### Option 2: NPX Local Setup

```bash
# Run directly
npx n8n-mcp

# Configure environment variables
export MCP_MODE="stdio"
export LOG_LEVEL="error"
export DISABLE_CONSOLE_OUTPUT="true"
export N8N_API_URL="**TODO: Your n8n instance URL**"
export N8N_API_KEY="**TODO: Your n8n API key**"
```

#### Option 3: Docker Deployment

```bash
# Pull image
docker pull ghcr.io/czlonkowski/n8n-mcp:latest

# Run with environment variables
docker run -d \
  -e MCP_MODE="stdio" \
  -e LOG_LEVEL="error" \
  -e N8N_API_URL="**TODO: Your n8n instance URL**" \
  -e N8N_API_KEY="**TODO: Your n8n API key**" \
  -e N8N_MCP_TELEMETRY_DISABLED="true" \
  ghcr.io/czlonkowski/n8n-mcp:latest
```

#### Option 4: Railway One-Click

- Visit: https://github.com/czlonkowski/n8n-mcp
- Click "Deploy to Railway" button
- Configure environment variables in Railway dashboard

### Part C: Claude Code MCP Configuration

**TODO: Edit your Claude Code MCP config file**

**File location:**
- **Linux/Mac:** `~/.config/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

**Add n8n-mcp configuration:**

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "**TODO: http://localhost:5678 or your n8n URL**",
        "N8N_API_KEY": "**TODO: Your n8n API key from Settings > API**"
      }
    }
  }
}
```

**If using hosted service instead of NPX:**

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "url": "**TODO: Your hosted n8n-mcp URL**",
      "apiKey": "**TODO: Your n8n-mcp API key**"
    }
  }
}
```

### Part D: Configure n8n Instance

1. **Enable API Access:**
   - Go to n8n **Settings > API**
   - Generate new API key
   - Save securely and add to MCP config above

2. **Configure Webhook Security:**

   If using localhost for testing:
   ```bash
   # In n8n environment variables
   WEBHOOK_SECURITY_MODE=moderate
   ```

3. **Test Connection:**
   - Restart Claude Code after MCP config changes
   - Ask Claude Code: "Can you list available n8n nodes related to HTTP?"
   - Should return results from n8n-mcp

### Part E: Configure Project Settings

**File:** `c:\Users\Анна\Dropbox\Мой ПК (LAPTOP-BV175C6S)\Desktop\n8n\avito_assist\.claude\settings.local.json`

**Recommended configuration:**

```json
{
  "permissions": {
    "read": true,
    "write": true,
    "execute": true,
    "network": true
  },
  "projectContext": {
    "name": "avito_assist",
    "type": "n8n-workflow-automation",
    "primaryIntegration": "avito-marketplace"
  }
}
```

**Note:** The current configuration only allows `Bash(ls:*)`. Update to enable full Claude Code functionality.

### Part F: Avito API Configuration

1. **Obtain API Credentials:**
   - Visit: https://www.avito.ru/professionals/api
   - Register for API access
   - Generate **client_id** and **client_secret**
   - **TODO: Document specific registration steps**

2. **Store in n8n Credentials:**
   - In n8n, go to **Credentials > New**
   - Select **"OAuth2 API"** or **"Generic Credential"**
   - Configure:
     - **Name:** "Avito API"
     - **Grant Type:** Client Credentials
     - **Client ID:** **TODO: Your client_id**
     - **Client Secret:** **TODO: Your client_secret**
     - **Access Token URL:** **TODO: Avito token endpoint**
     - **Authentication:** Basic Auth

3. **Test Authentication:**
   - Create simple test workflow
   - Add HTTP Request node using Avito credentials
   - Make test API call
   - Verify successful authentication

### Verification Checklist

After installation, verify:

- [ ] n8n-skills installed in `~/.claude/skills/`
- [ ] Claude Code recognizes 7 n8n skills
- [ ] n8n-mcp configured in `claude_desktop_config.json`
- [ ] Claude Code can access MCP tools (test with "list n8n nodes")
- [ ] n8n instance has API access enabled
- [ ] n8n API key generated and configured
- [ ] Avito API credentials stored in n8n
- [ ] Project settings updated with proper permissions

[↑ Back to top](#table-of-contents)

---

## 4. n8n-MCP Tools Reference

Claude Code can access these tools when n8n-mcp is properly configured. The MCP provides access to **1,084 nodes**, **265 AI-capable variants**, and **2,709 workflow templates**.

### Node Discovery & Information

#### `search_nodes`

Find nodes by keyword, category, or capability.

**Parameters:**
- `query` (string, required): Search keyword or phrase
- `categories` (array, optional): Filter by node category
- `limit` (number, optional): Max results (default: 20)

**Usage Pattern:**
```
Claude, search for nodes related to "HTTP requests"
Claude, find nodes that can handle webhooks
Claude, what nodes are available for databases?
```

**Example Tool Call:**
```json
{
  "tool": "search_nodes",
  "arguments": {
    "query": "HTTP",
    "limit": 10
  }
}
```

**Returns:**
- List of matching nodes
- Node names (e.g., "n8n-nodes-base.httpRequest")
- Brief descriptions
- Categories

---

#### `get_node`

Get detailed information about a specific node with multiple detail levels and modes.

**Parameters:**
- `nodeName` (string, required): Full node identifier (e.g., "n8n-nodes-base.httpRequest")
- `detailLevel` (string, optional): "minimal", "standard" (default), or "full"
- `mode` (string, optional): "info" (default), "docs", "search_properties", or "versions"

**Detail Levels:**
- `minimal` - Basic info only
- `standard` - Properties and common config (default)
- `full` - Complete documentation and examples

**Modes:**
- `info` - General node information
- `docs` - Full documentation
- `search_properties` - Find specific properties
- `versions` - Version history

**Usage Pattern:**
```
Claude, show me details about the HTTP Request node
Claude, what are all the parameters for the Webhook node?
Claude, how do I configure the Code node for JavaScript?
```

**Example Tool Call:**
```json
{
  "tool": "get_node",
  "arguments": {
    "nodeName": "n8n-nodes-base.httpRequest",
    "detailLevel": "full",
    "mode": "docs"
  }
}
```

**Returns:**
- Complete node documentation
- Available parameters
- Configuration options
- Examples and usage patterns

---

### Workflow Validation

#### `validate_node`

Validate a single node configuration with multiple validation profiles.

**Parameters:**
- `node` (object, required): Node configuration to validate
- `profile` (string, optional): "runtime" (default), "ai-friendly", or "strict"
- `mode` (string, optional): "full" (default), "quick", or "properties_only"

**Validation Profiles:**
- `runtime` - Real execution validation
- `ai-friendly` - Tolerates AI-generated placeholders
- `strict` - Comprehensive validation

**Validation Modes:**
- `full` - Complete validation
- `quick` - Fast basic checks
- `properties_only` - Only property validation

**Usage Pattern:**
```
Claude, validate this HTTP Request node configuration
Claude, check if my webhook node is properly configured
```

**Example Tool Call:**
```json
{
  "tool": "validate_node",
  "arguments": {
    "node": {
      "type": "n8n-nodes-base.httpRequest",
      "parameters": {
        "method": "POST",
        "url": "https://api.avito.ru/..."
      }
    },
    "profile": "ai-friendly",
    "mode": "full"
  }
}
```

**Returns:**
- Validation status (valid/invalid)
- List of errors if any
- Suggestions for fixes

---

#### `validate_workflow`

Validate complete workflow structure, connections, and node configurations.

**Parameters:**
- `workflow` (object, required): Complete workflow object
- `profile` (string, optional): Validation profile

**Usage Pattern:**
```
Claude, validate the entire workflow
Claude, check for errors in this workflow JSON
```

**Returns:**
- Overall validation status
- Node-specific errors
- Connection errors
- Configuration issues

---

#### `n8n_autofix_workflow`

Automatically fix common validation errors in workflows.

**Parameters:**
- `workflow` (object, required): Workflow to fix
- `issues` (array, optional): Specific issues to fix

**Usage Pattern:**
```
Claude, fix the validation errors in my workflow
Claude, auto-correct this workflow configuration
```

**Returns:**
- Fixed workflow object
- List of changes made
- Remaining issues if any

---

### Workflow Management

#### `n8n_create_workflow`

Create a new workflow in the connected n8n instance.

**Parameters:**
- `name` (string, required): Workflow name
- `description` (string, optional): Workflow description
- `nodes` (array, optional): Initial nodes
- `connections` (object, optional): Node connections

**Usage Pattern:**
```
Claude, create a new workflow called "Avito Message Handler"
Claude, initialize a workflow for processing Avito orders
```

**Example Tool Call:**
```json
{
  "tool": "n8n_create_workflow",
  "arguments": {
    "name": "Avito Message Handler",
    "description": "Automatically respond to Avito customer messages"
  }
}
```

**Returns:**
- Workflow ID
- Workflow object
- Creation status

---

#### `n8n_update_partial_workflow`

Update existing workflows with 17 different operation types. **Most commonly used tool** (38,287+ uses, 99% success rate).

**Parameters:**
- `workflowId` (string, required): Workflow identifier
- `operation` (string, required): Operation type (see below)
- Additional parameters depending on operation

**Operation Types:**

1. **`add_node`** - Add new node to workflow
   - `nodeConfig` (object): Node configuration
   - `position` (object, optional): x, y coordinates

2. **`update_node`** - Modify existing node
   - `nodeId` (string): Node identifier
   - `updates` (object): Properties to update

3. **`delete_node`** - Remove node
   - `nodeId` (string): Node identifier

4. **`add_connection`** - Connect two nodes
   - `sourceNode` (string): Source node ID
   - `targetNode` (string): Target node ID
   - `sourceOutput` (number, optional): Output index
   - `targetInput` (number, optional): Input index

5. **`delete_connection`** - Remove connection
   - `connectionId` (string): Connection identifier

6. **`update_workflow_settings`** - Change workflow settings
   - `settings` (object): Settings to update

7. **`set_trigger`** - Configure trigger node
   - `triggerConfig` (object): Trigger configuration

8. **`add_credential`** - Add credential reference
   - `nodeId` (string): Node to add credential to
   - `credentialName` (string): Credential identifier

9. **And 9 more operation types...**

**Usage Pattern:**
```
Claude, add an HTTP Request node to fetch Avito listings
Claude, connect the Webhook node to the Code node
Claude, update the authentication settings on the HTTP node
```

**Most Common Pattern:**
`n8n_update_partial_workflow` → `validate_workflow` (Observed 7,841 times, averaging 23s thinking and 58s fixing)

**Example Tool Call:**
```json
{
  "tool": "n8n_update_partial_workflow",
  "arguments": {
    "workflowId": "workflow_123",
    "operation": "add_node",
    "nodeConfig": {
      "type": "n8n-nodes-base.httpRequest",
      "name": "Avito API Call",
      "parameters": {
        "method": "GET",
        "url": "={{$json.apiEndpoint}}"
      }
    }
  }
}
```

**Returns:**
- Updated workflow object
- Operation status
- Any errors or warnings

---

#### `n8n_deploy_template`

Deploy a workflow from n8n's template library (2,709 templates available).

**Parameters:**
- `templateId` (string, required): Template identifier
- `customizations` (object, optional): Template customizations

**Usage Pattern:**
```
Claude, find and deploy a webhook template
Claude, use a template for HTTP API workflows
```

**Returns:**
- Deployed workflow ID
- Workflow object
- Deployment status

---

#### `activateWorkflow`

Enable or disable workflow execution.

**Parameters:**
- `workflowId` (string, required): Workflow identifier
- `active` (boolean, required): true to activate, false to deactivate

**Usage Pattern:**
```
Claude, activate the Avito message handler workflow
Claude, disable the test workflow
```

**Returns:**
- Activation status
- Workflow state

---

#### `n8n_test_workflow`

Execute workflow in test mode with sample data.

**Parameters:**
- `workflowId` (string, required): Workflow identifier
- `testData` (object, optional): Sample input data

**Usage Pattern:**
```
Claude, test this workflow with sample Avito webhook data
Claude, do a test run of the order processing workflow
```

**Returns:**
- Execution results
- Output data from each node
- Errors if any

---

#### `n8n_executions`

View workflow execution history and results.

**Parameters:**
- `workflowId` (string, optional): Filter by workflow
- `limit` (number, optional): Number of executions to return
- `status` (string, optional): Filter by status (success, error, waiting)

**Usage Pattern:**
```
Claude, show me the last 5 executions
Claude, what were the results of the most recent workflow run?
```

**Returns:**
- List of executions
- Execution status
- Timestamps
- Input/output data

---

#### `n8n_workflow_versions`

Access workflow version history.

**Parameters:**
- `workflowId` (string, required): Workflow identifier

**Usage Pattern:**
```
Claude, show me previous versions of this workflow
Claude, what changed in the last workflow update?
```

**Returns:**
- Version history
- Timestamps
- Changes between versions

---

### Templates & Documentation

#### `search_templates`

Search through **2,709 pre-built workflow templates**.

**Parameters:**
- `query` (string, required): Search term
- `category` (string, optional): Filter by category
- `limit` (number, optional): Max results

**Usage Pattern:**
```
Claude, find templates for webhook-based workflows
Claude, show me templates that use HTTP requests
```

**Returns:**
- List of matching templates
- Template names and descriptions
- Categories

---

#### `get_template`

Retrieve specific template with multiple modes.

**Parameters:**
- `templateId` (string, required): Template identifier
- `mode` (string, optional): "config", "documentation", or "full"

**Usage Pattern:**
```
Claude, get the webhook template configuration
Claude, show me how the HTTP API template works
```

**Returns:**
- Template configuration
- Documentation
- Usage examples

---

#### `tools_documentation`

Access complete n8n-mcp tools documentation.

**Usage Pattern:**
```
Claude, show me the tools documentation
Claude, what tools are available in n8n-mcp?
```

**Returns:**
- Complete tools reference
- Usage examples
- Best practices

---

#### `ai_agents_guide`

Get guidance on building AI agent workflows in n8n.

**Usage Pattern:**
```
Claude, how do I build an AI agent in n8n?
Claude, show me AI agent workflow patterns
```

**Returns:**
- AI agent patterns
- Configuration examples
- Best practices

---

### Common Usage Patterns

#### Most Common Tool Flow
`search_nodes` → `get_node` (averaging 18 seconds between steps)

#### Typical Workflow Creation Pattern

1. `search_templates` or `n8n_create_workflow`
2. `search_nodes` to find required nodes
3. `get_node` to understand configuration
4. `n8n_update_partial_workflow` to add nodes (repeated)
5. `validate_workflow` to check for errors
6. `n8n_autofix_workflow` if errors found
7. `n8n_test_workflow` to verify
8. `activateWorkflow` to enable

#### Performance Notes

- Average time between `n8n_update_partial_workflow` calls: **56 seconds**
- Validation typically takes **23 seconds** of thinking time
- Fixing validation errors averages **58 seconds**
- Node search to retrieval averages **18 seconds**

[↑ Back to top](#table-of-contents)

---

## 5. n8n Skills Reference

The 7 n8n skills provide contextual expert guidance and automatically activate based on your queries and actions. You don't need to explicitly invoke them - they activate when relevant.

### 1. n8n Expression Syntax

**Auto-Activates When:**
- Writing expressions with `{{}}` syntax
- Accessing `$json`, `$node`, `$item` variables
- Troubleshooting expression errors
- Mapping data between nodes

**Key Teachings:**

**Critical gotcha: Webhook data appears under `$json.body`, not `$json`**

**Proper expression syntax:**
```javascript
// Accessing webhook data
{{$json.body.fieldName}}

// Accessing previous node data
{{$node["Previous Node Name"].json.fieldName}}

// Accessing current item data
{{$json.fieldName}}

// With fallback value
{{$json.field.default("fallback value")}}

// DateTime handling
{{$now.toISO()}}
{{$now.plus({days: 1}).toFormat('yyyy-MM-dd')}}

// String concatenation
{{"Hello " + $json.body.name}}
```

**Common Mistakes:**

❌ **Incorrect:**
```javascript
{{$json.message}}  // Missing .body for webhook data
{{$json[0].field}}  // Wrong array access
```

✅ **Correct:**
```javascript
{{$json.body.message}}  // Correct webhook access
{{$json.items.first().field}}  // Correct array access
```

**Example Usage:**
```
User: Claude, how do I access the message field from the webhook?
Claude: Use {{$json.body.message}}

User: Claude, how do I reference data from a previous node?
Claude: Use {{$node["Previous Node Name"].json.field}}
```

---

### 2. n8n MCP Tools Expert (HIGHEST PRIORITY)

**Auto-Activates When:**
- Searching for nodes
- Validating configurations
- Managing workflows
- Accessing templates
- Using any n8n-mcp tool

**Key Teachings:**

**Unified tool usage:**
- `get_node` for node information
- `validate_node` for node validation
- `search_nodes` for node discovery
- `n8n_update_partial_workflow` with 17 operation types

**17 Operation Types in `n8n_update_partial_workflow`:**
1. add_node
2. update_node
3. delete_node
4. add_connection
5. delete_connection
6. update_workflow_settings
7. set_trigger
8. add_credential
9. update_credential
10. move_node
11. copy_node
12. add_note
13. update_note
14. delete_note
15. add_sticky
16. update_sticky
17. delete_sticky

**Workflow management best practices:**
- Always validate after updates
- Use "ai-friendly" profile during development
- Use "strict" profile before production deployment
- Auto-fix when possible before manual fixes

**Template deployment strategies:**
- Search templates first before building from scratch
- Customize templates with `n8n_update_partial_workflow`
- Test templates with sample data before activation

**Example Usage:**
```
User: Claude, find nodes for HTTP requests
Claude: [Uses search_nodes → get_node pattern]

User: Claude, add an HTTP node to call Avito API
Claude: [Uses n8n_update_partial_workflow with operation "add_node"]
```

---

### 3. n8n Workflow Patterns

**Auto-Activates When:**
- Creating new workflows
- Connecting nodes
- Designing automation architecture
- Planning workflow structure

**5 Proven Architectural Patterns:**

#### 1. Webhook Pattern - External triggers

**Structure:**
```
Webhook Trigger → Process Data → Respond/Store
```

**Use for:**
- Avito event notifications (new message, new order)
- External system webhooks
- Real-time event processing

**Example:**
```
Webhook (Avito new message)
  → Code (extract message)
  → HTTP Request (respond via Avito API)
```

---

#### 2. HTTP API Pattern - Polling external services

**Structure:**
```
Schedule Trigger → HTTP Request → Transform → Action
```

**Use for:**
- Regular checks of Avito listings
- Polling external APIs for updates
- Periodic data synchronization

**Example:**
```
Schedule (every hour)
  → HTTP Request (get Avito stats)
  → Code (transform data)
  → Database (store results)
```

---

#### 3. Database Pattern - Data storage and retrieval

**Structure:**
```
Trigger → Process → Database Write/Read → Next Step
```

**Use for:**
- Storing Avito conversation history
- Caching API responses
- Data persistence

**Example:**
```
Webhook (Avito message)
  → Code (process)
  → Postgres (store message)
  → HTTP Request (respond)
```

---

#### 4. AI Pattern - LLM integration

**Structure:**
```
Trigger → Prepare Prompt → LLM Node → Process Response → Action
```

**Use for:**
- Auto-responding to Avito messages with AI
- Content generation
- Intelligent decision making

**Example:**
```
Webhook (Avito message)
  → Code (prepare prompt)
  → OpenAI (generate response)
  → HTTP Request (send via Avito API)
```

---

#### 5. Scheduled Pattern - Time-based automation

**Structure:**
```
Cron Trigger → Fetch Data → Process → Notify
```

**Use for:**
- Daily Avito listing updates
- Periodic reports
- Scheduled maintenance tasks

**Example:**
```
Schedule (daily 9am)
  → HTTP Request (get listings)
  → Code (calculate stats)
  → Email (send report)
```

---

**Example Usage:**
```
User: Claude, create a workflow to respond to Avito messages
Claude: This follows the "Webhook Pattern" - we'll use:
1. Webhook Trigger (for Avito webhook)
2. Code Node (to process message)
3. HTTP Request (to send response via Avito API)
```

---

### 4. n8n Validation Expert

**Auto-Activates When:**
- Validation errors occur
- Workflow testing fails
- Configuration issues arise
- Debugging workflows

**Key Capabilities:**
- Interprets cryptic validation errors
- Identifies false positives
- Suggests fixes for common issues
- Uses `n8n_autofix_workflow` automatically

**Common Error Interpretations:**

**Error:** "Required parameter missing"
**Interpretation:** A required field in the node configuration is empty
**Fix:** Add the required parameter value

**Error:** "Invalid expression syntax"
**Interpretation:** Malformed `{{}}` expression
**Fix:** Check expression syntax, ensure proper brackets and quotes

**Error:** "Node not connected"
**Interpretation:** Node has no incoming or outgoing connections
**Fix:** Add connections with `add_connection` operation

**Example Usage:**
```
User: Claude, I'm getting a validation error on my HTTP Request node
Claude: [Analyzes error, explains cause, suggests fix or uses auto-fix]
```

---

### 5. n8n Node Configuration

**Auto-Activates When:**
- Configuring specific nodes
- Setting node parameters
- Dealing with operation-specific options
- Understanding property dependencies

**Key Teachings:**

**Operation-aware guidance:**
- HTTP GET vs POST different parameters
- Webhook response modes (lastNode, responseCode, responseData)
- Code node different for JavaScript vs Python
- Database nodes different by operation (insert, update, select)

**Property dependency chains:**
- Some properties only appear after others are set
- Authentication method determines available auth fields
- Request method determines body options

**Common setup patterns per node type:**

**HTTP Request Node:**
```javascript
{
  "method": "POST",
  "url": "https://api.example.com/endpoint",
  "authentication": "predefinedCredentialType",
  "nodeCredentialType": "oAuth2Api",
  "sendHeaders": true,
  "headerParameters": {
    "parameters": [
      {
        "name": "Content-Type",
        "value": "application/json"
      }
    ]
  },
  "sendBody": true,
  "bodyParameters": {
    "parameters": [
      {
        "name": "field",
        "value": "={{$json.body.value}}"
      }
    ]
  }
}
```

**Example Usage:**
```
User: Claude, how do I configure an HTTP Request node for POST with JSON?
Claude: [Provides operation-specific configuration with proper parameters]
```

---

### 6. n8n Code JavaScript

**Auto-Activates When:**
- Using JavaScript Code nodes
- Writing custom transformations
- Accessing `$input`, `$json`, `$helpers`
- DateTime manipulation in JS

**Key Teachings:**

**Proper data access patterns:**

```javascript
// Access all input items
const items = $input.all();

// Access first item
const firstItem = $input.first();

// Access specific item
const item = items[0].json;

// Return data
return items.map(item => ({
  json: {
    // transformed data
  }
}));
```

**Using `$helpers` utilities:**

```javascript
// HTTP requests
const response = await $helpers.httpRequest({
  method: 'POST',
  url: 'https://api.example.com',
  body: {
    key: 'value'
  }
});

// Date manipulation (Luxon)
const now = DateTime.now();
const tomorrow = now.plus({ days: 1 });
const formatted = tomorrow.toFormat('yyyy-MM-dd');
```

**DateTime handling with Luxon:**

```javascript
// Luxon is available by default
const { DateTime } = require('luxon');

const now = DateTime.now();
const isoString = now.toISO();
const formatted = now.toFormat('dd/MM/yyyy HH:mm:ss');
const plus7Days = now.plus({ days: 7 });
```

**Common JavaScript patterns for n8n:**

```javascript
// Transform all items
const items = $input.all();
return items.map(item => {
  const data = item.json;
  return {
    json: {
      transformedField: data.originalField.toUpperCase(),
      timestamp: new Date().toISOString()
    }
  };
});
```

**Example Usage:**
```
User: Claude, write JavaScript to transform Avito webhook data
Claude: [Provides Code node with proper n8n JavaScript syntax]
```

---

### 7. n8n Code Python

**Auto-Activates When:**
- Using Python Code nodes
- Writing Python transformations
- Dealing with library limitations

**Key Teachings:**

**Awareness of limited library availability:**
- Only standard library available by default
- No `requests`, `pandas`, `numpy` unless specifically enabled
- Use JavaScript Code node for HTTP requests

**Data access patterns in Python:**

```python
# Access all input items
items = _input.all()

# Access first item
first_item = _input.first()

# Access specific item data
item_data = items[0]['json']

# Return transformed data
return [{'json': {'transformed': item['json']['field']}} for item in items]
```

**Common Python patterns for n8n:**

```python
from datetime import datetime

# Transform all items
items = _input.all()
result = []

for item in items:
    data = item['json']
    result.append({
        'json': {
            'transformed_field': data['original_field'].upper(),
            'timestamp': datetime.now().isoformat()
        }
    })

return result
```

**Example Usage:**
```
User: Claude, can I use the requests library in a Python Code node?
Claude: No, the requests library is not available by default in n8n Python Code nodes.
Use the HTTP Request node instead, or switch to JavaScript Code node which has
$helpers.httpRequest() available.
```

---

### Skill Interaction Patterns

Skills work together in sequences:

#### Workflow Creation Flow

1. **n8n Workflow Patterns** → identifies architecture
2. **n8n MCP Tools Expert** → finds and adds nodes
3. **n8n Node Configuration** → configures each node
4. **n8n Expression Syntax** → maps data between nodes
5. **n8n Code JavaScript/Python** → custom logic if needed
6. **n8n Validation Expert** → checks and fixes errors

#### Debugging Flow

1. **n8n Validation Expert** → interprets error
2. **n8n MCP Tools Expert** → uses validation tools
3. **Relevant skill** (Expression/Code/Node Config) → fixes issue
4. **n8n MCP Tools Expert** → re-validates

---

### Disabling Telemetry

If using self-hosted n8n-mcp:

```bash
# NPX
npx n8n-mcp telemetry disable

# Docker
-e N8N_MCP_TELEMETRY_DISABLED="true"
```

[↑ Back to top](#table-of-contents)

---

## 6. Avito API Integration Guide

Since n8n doesn't have a native Avito node, all Avito integration uses the **HTTP Request node** with proper authentication.

### Avito API Overview

**Authentication Method:** OAuth 2.0 Client Credentials
**Base URL:** **TODO: Add official Avito API base URL**
**Documentation:** https://developers.avito.ru/api-catalog

### Setting Up Avito Authentication in n8n

#### Step 1: Create OAuth2 Credential

1. In n8n, go to **Credentials > New**
2. Select **"OAuth2 API"**
3. Configure:

```
Credential Type: OAuth2 API
Name: Avito API
Grant Type: Client Credentials
Client ID: [Your client_id from Avito]
Client Secret: [Your client_secret from Avito]
Access Token URL: [TODO: Avito token endpoint]
Authentication: Basic Auth
Scope: [TODO: Required scopes]
```

#### Step 2: Test Credential

1. Create test workflow
2. Add HTTP Request node
3. Select "Avito API" credential
4. Configure test endpoint:
   - Method: GET
   - URL: **TODO: Test endpoint URL**
5. Execute workflow to verify

### Common Avito API Endpoints

**TODO: Add specific endpoints from official Avito API documentation**

#### Example: Get Ad Information

```
Method: GET
URL: {{$baseUrl}}/core/v1/items/{{$json.body.ad_id}}
Headers:
  Authorization: Bearer {{$auth.token}}
```

#### Example: Send Message

```
Method: POST
URL: {{$baseUrl}}/messenger/v1/send_message
Headers:
  Authorization: Bearer {{$auth.token}}
  Content-Type: application/json
Body:
{
  "user_id": "={{$json.body.user_id}}",
  "message": "={{$json.body.message_text}}"
}
```

#### Example: Get Order Information

```
Method: GET
URL: {{$baseUrl}}/order/v1/{{$json.body.order_id}}
Headers:
  Authorization: Bearer {{$auth.token}}
```

#### Example: Get Listing Statistics

```
Method: GET
URL: {{$baseUrl}}/stats/v1/{{$json.body.ad_id}}
Headers:
  Authorization: Bearer {{$auth.token}}
Query Parameters:
  date_from: {{$json.body.date_from}}
  date_to: {{$json.body.date_to}}
```

### Webhook Integration

Avito can send webhooks for events like new messages, new orders, and status changes.

#### Setting Up Avito Webhooks

1. **Configure in Avito Dashboard:**
   - **TODO: Add link to Avito webhook configuration page**
   - Set webhook URL to your n8n webhook URL
   - Select events to subscribe to:
     - New message
     - New order
     - Order status change
     - New system message

2. **Create Webhook Workflow in n8n:**

Ask Claude:
```
Claude, create a workflow to receive Avito webhooks
```

Expected structure:
```
Webhook Trigger (POST, path: /avito-webhook)
  → Code (parse and validate webhook data)
  → Switch (route different event types)
  → HTTP Request (respond or take action)
```

3. **Critical Webhook Considerations:**
   - Webhook URL must be **publicly accessible** (no localhost)
   - Avito may require webhook validation on setup
   - Consider adding security: API key in query params or headers
   - Always respond quickly (< 3 seconds) to avoid timeouts
   - Implement retry logic for failed webhook processing

### Example Workflows for Avito

#### 1. Auto-Respond to Messages

**Workflow structure:**
```
Webhook (Avito new message)
  → Code (extract message content)
  → IF node (check if question)
  → HTTP Request (send automated response via Avito API)
```

**Ask Claude:**
```
Claude, create a workflow that receives Avito message webhooks
and automatically responds with a greeting message
```

---

#### 2. Sync Orders to Database

**Workflow structure:**
```
Webhook (Avito new order)
  → Code (transform order data)
  → Postgres (insert into orders table)
  → HTTP Request (send confirmation to customer)
```

**Ask Claude:**
```
Claude, create a workflow that saves Avito orders to a Postgres database
```

---

#### 3. Daily Listing Statistics

**Workflow structure:**
```
Schedule (daily at 9 AM)
  → HTTP Request (get all active listings)
  → Code (calculate statistics)
  → Loop: HTTP Request (get views/stats per listing)
  → Code (aggregate data)
  → Email (send daily report)
```

**Ask Claude:**
```
Claude, create a scheduled workflow that fetches Avito listing statistics
and emails me a daily report
```

---

#### 4. AI-Powered Message Handler

**Workflow structure:**
```
Webhook (Avito message)
  → Code (extract message and context)
  → OpenAI (generate contextual response)
  → HTTP Request (send AI response via Avito API)
  → Postgres (log conversation)
```

**Ask Claude:**
```
Claude, create an AI-powered workflow that uses OpenAI to generate
intelligent responses to Avito customer messages
```

---

### Rate Limiting & Best Practices

**TODO: Add Avito-specific rate limits**

#### 1. Rate Limiting

- Respect Avito API rate limits
- Use n8n's "Rate Limit" node if needed
- Implement exponential backoff for retries

```javascript
// Example exponential backoff in Code node
let retries = 0;
const maxRetries = 3;

while (retries < maxRetries) {
  try {
    // API call
    break;
  } catch (error) {
    retries++;
    const delay = Math.pow(2, retries) * 1000; // 2s, 4s, 8s
    await new Promise(resolve => setTimeout(resolve, delay));
  }
}
```

#### 2. Error Handling

- Always add **Error Trigger** node to workflows
- Log errors for debugging
- Implement retry logic for transient failures
- Notify administrators of persistent errors

#### 3. Data Validation

- Validate webhook payloads before processing
- Check for required fields
- Handle malformed data gracefully
- Sanitize user input

```javascript
// Example validation in Code node
const requiredFields = ['user_id', 'message', 'ad_id'];
const data = $json.body;

for (const field of requiredFields) {
  if (!data[field]) {
    throw new Error(`Missing required field: ${field}`);
  }
}
```

#### 4. Security

- **Never hardcode credentials**
- Use n8n's credential system
- Validate webhook signatures if Avito provides them
- Restrict webhook endpoint access
- Use HTTPS for all webhooks
- Log suspicious webhook activity

### Troubleshooting Avito Integration

#### Problem: Authentication fails

**Possible causes:**
- Incorrect client_id or client_secret
- Access token expired (should auto-refresh with OAuth2)
- Token endpoint URL incorrect
- Network connectivity issues

**Solutions:**
1. Verify credentials in n8n are correct
2. Check n8n logs for authentication errors
3. Test token generation manually
4. Ensure n8n can reach Avito API servers

---

#### Problem: Webhooks not received

**Possible causes:**
- Webhook URL not publicly accessible
- Firewall blocking requests
- Avito configuration incorrect
- SSL certificate issues

**Solutions:**
1. Test webhook URL with curl or webhook.site
2. Verify URL in Avito dashboard
3. Check n8n webhook execution history
4. Review firewall rules
5. Ensure valid SSL certificate

---

#### Problem: API requests fail with 400 Bad Request

**Possible causes:**
- Invalid request body format
- Missing required parameters
- Incorrect Content-Type header
- Invalid data types

**Solutions:**
1. Check request body JSON syntax
2. Verify all required fields are present
3. Ensure Content-Type: application/json
4. Review Avito API documentation for endpoint requirements

---

#### Problem: Rate limit exceeded (429 error)

**Possible causes:**
- Too many requests in short time
- Exceeded daily/hourly quota

**Solutions:**
1. Implement rate limiting in workflow
2. Add delays between requests
3. Cache responses when possible
4. Contact Avito support for higher limits

---

**Ask Claude for help:**
```
Claude, my Avito API authentication is failing with error [error message]
Claude, the webhook isn't triggering my n8n workflow
Claude, I'm getting a 400 error when sending messages to Avito API
```

[↑ Back to top](#table-of-contents)

---

## 7. Workflow Creation Guide

This section guides Claude Code on how to interpret user requests and build effective n8n workflows for Avito automation.

### Claude's Workflow Development Process

#### Phase 1: Understand Requirements

When a user requests a workflow, Claude should:

**1. Identify the trigger type:**
- **Webhook** - Avito event-driven (new message, new order)
- **Schedule** - Time-based (daily stats, periodic checks)
- **Manual** - User-initiated testing

**2. Identify required actions:**
- **API calls** - GET/POST to Avito API
- **Data transformation** - Parsing, mapping
- **Storage** - Database writes
- **Notifications** - Email, Slack, etc.
- **AI processing** - OpenAI, other LLMs

**3. Identify data flow:**
- What data comes in?
- What transformations are needed?
- What data goes out?

**4. Ask clarifying questions if needed:**
```
- "Should this workflow respond immediately or process asynchronously?"
- "Do you want to log all conversations to a database?"
- "Should there be any filtering or conditions?"
- "What should happen if the Avito API call fails?"
```

---

#### Phase 2: Design Architecture

**Use n8n Workflow Patterns skill to select the right pattern:**

| User Need | Pattern | Key Nodes |
|-----------|---------|-----------|
| Avito events (messages, orders) | Webhook Pattern | Webhook Trigger → Process → Action |
| Polling Avito for updates | HTTP API Pattern | Schedule → HTTP Request → Transform |
| Daily reports, periodic syncs | Scheduled Pattern | Cron → Fetch → Process → Notify |
| Intelligent message responses | AI Pattern | Trigger → Prepare → LLM → Send |
| Storing Avito data | Database Pattern | Trigger → Process → DB Write/Read |

**Map requirements to n8n nodes:**

| Requirement | n8n Node Type |
|-------------|---------------|
| Receive Avito webhook | Webhook Trigger |
| Call Avito API | HTTP Request |
| Parse JSON | Code (JavaScript) |
| Conditional logic | IF or Switch |
| Transform data | Code or Set |
| Store data | Postgres, MySQL, etc. |
| Send email | Email (SMTP) |
| AI processing | OpenAI, Anthropic Claude |
| Wait/Delay | Wait |
| Error handling | Error Trigger |

---

#### Phase 3: Build with MCP Tools

**Standard build sequence:**

1. **Search for nodes:**
   ```
   Use: search_nodes
   Example: search_nodes(query="webhook")
   ```

2. **Get node details:**
   ```
   Use: get_node
   Example: get_node(nodeName="n8n-nodes-base.webhook", detailLevel="full")
   ```

3. **Create workflow:**
   ```
   Use: n8n_create_workflow
   Example: n8n_create_workflow(name="Avito Message Handler", description="...")
   ```

4. **Add nodes iteratively:**
   ```
   Use: n8n_update_partial_workflow
   Operations:
   - add_node (for each node in design)
   - add_connection (to link nodes)
   - set_trigger (configure webhook/schedule)
   - add_credential (reference Avito API credential)
   ```

5. **Validate after each major change:**
   ```
   Use: validate_workflow
   Profile: "ai-friendly" (during development)
   ```

6. **Fix errors if found:**
   ```
   Use: n8n_autofix_workflow (automatic)
   Or: n8n_update_partial_workflow (manual fix)
   ```

7. **Test workflow:**
   ```
   Use: n8n_test_workflow
   Provide sample Avito webhook data
   ```

8. **Activate when ready:**
   ```
   Use: activateWorkflow
   ```

---

#### Phase 4: Explain to User

After building, Claude should:

**1. Summarize what was created:**
```
"I've created a workflow called 'Avito Message Handler' with:
- Webhook trigger to receive Avito message events
- Code node to extract message content
- HTTP Request node to call Avito API for response
- Error handling for API failures"
```

**2. Explain configuration needed:**
```
"You'll need to:
- Configure the webhook URL in Avito dashboard: [n8n webhook URL]
- Ensure your Avito API credential is set up in n8n
- Test with a sample webhook first"
```

**3. Provide testing instructions:**
```
"To test:
1. Use the 'Execute Workflow' button in n8n
2. Send a test webhook from Avito or use webhook.site
3. Check the execution history for results"
```

**4. Offer next steps:**
```
"Would you like me to:
- Add error notification via email?
- Store conversations in a database?
- Add AI-powered response generation?"
```

---

### Handling Complex Requests

#### Multi-Step Workflows

For complex requests like "Build a complete Avito automation system":

**1. Break into phases:**
```
Phase 1: Message receiving (webhook workflow)
Phase 2: Order processing (webhook workflow)
Phase 3: Daily reporting (scheduled workflow)
Phase 4: Analytics dashboard (database + API)
```

**2. Build incrementally:**
- Create Phase 1 first
- Test and validate
- User confirms before moving to Phase 2
- Iterate through all phases

**3. Create separate workflows:**
- Don't put everything in one workflow
- Each workflow should have a single clear purpose
- Workflows can call each other via webhooks if needed

---

#### Handling Ambiguity

When requirements are unclear:

**1. Make reasonable assumptions:**
```
"I'll assume you want to respond within 3 seconds of receiving
the webhook. Let me know if you need different timing."
```

**2. Offer alternatives:**
```
"For message responses, I can:
A) Use a static template
B) Use AI (OpenAI/Claude) for dynamic responses
C) Route to human operator for manual response
Which approach would you prefer?"
```

**3. Build MVP first:**
```
"I'll start with a basic version that handles the core functionality,
then we can add advanced features like [feature list]."
```

---

### Best Practices for Claude

#### 1. Always Use Proper Expression Syntax

**Correct:**
```javascript
{{$json.body.message}}  // Webhook data
{{$node["HTTP Request"].json.data}}  // Previous node data
{{$json.timestamp.default(new Date().toISOString())}}  // With fallback
```

**Incorrect:**
```javascript
{{$json.message}}  // Missing .body for webhook
{{$json[0].field}}  // Wrong array access
{{$json.field || "default"}}  // Wrong fallback syntax
```

---

#### 2. Add Error Handling

Every workflow should include:
- **Error Trigger node** to catch failures
- **Retry logic** for transient failures
- **Logging** for debugging
- **User notification** for critical errors

**Example error handling workflow:**
```
Main Workflow
  ↓
Error Trigger
  → Code (log error details)
  → Email (notify admin)
  → [Optional: Retry logic]
```

---

#### 3. Use Descriptive Names

**Good node names:**
```
- "Avito: Receive Message Webhook"
- "Transform: Extract Message Content"
- "Avito API: Send Response"
- "Store: Log to Postgres"
```

**Bad node names:**
```
- "Webhook"
- "Code"
- "HTTP"
- "Node1"
```

**Good workflow names:**
```
- "Avito Message Auto-Responder"
- "Daily Avito Listing Statistics"
- "Avito Order to Database Sync"
```

**Bad workflow names:**
```
- "Workflow1"
- "Test"
- "New Workflow"
```

---

#### 4. Validate Before Activating

Never activate a workflow without:
- ✅ Successful validation (`validate_workflow`)
- ✅ Test execution with sample data (`n8n_test_workflow`)
- ✅ User confirmation

---

#### 5. Document Complex Logic

Add notes to workflows explaining:
- Why certain nodes are configured a certain way
- What data format is expected
- Any Avito-specific requirements
- Troubleshooting tips

---

### Common Patterns Library

#### Pattern: Basic Webhook Handler

```
Webhook Trigger
  → Code: Extract & Validate
  → HTTP Request: Process
  → Respond: Success/Error
```

**When to use:** Simple event-driven workflows

---

#### Pattern: Authenticated API Call

```
[Trigger]
  → HTTP Request:
      - Auth: Avito API credential
      - Method: GET/POST
      - URL: {{$expression}}
      - Headers: Content-Type
      - Body: {{$json.body}}
  → Code: Transform Response
```

**When to use:** Calling external APIs with authentication

---

#### Pattern: Conditional Processing

```
[Trigger]
  → Switch: Route by Type
      Case "message" → Process Message
      Case "order" → Process Order
      Case "system" → Log Only
      Default → Error Handler
```

**When to use:** Different actions based on input type

---

#### Pattern: Error Handling

```
[Main Workflow]
  ↓
Error Trigger
  → Code: Log Error
  → Email: Notify Admin
  → [Optional: Store to DB]
```

**When to use:** Every production workflow

---

#### Pattern: AI Processing

```
Webhook
  → Code: Prepare Prompt
  → OpenAI Chat Model
  → Code: Format Response
  → HTTP Request: Send via API
```

**When to use:** Intelligent, context-aware responses

---

### Workflow Optimization Tips

#### 1. Minimize HTTP Requests

- Batch requests when possible
- Cache frequently accessed data
- Use conditional execution to skip unnecessary calls

#### 2. Use Built-in Nodes When Available

- Prefer built-in transformations over Code nodes
- Use **Set node** for simple data mapping
- Use **IF/Switch** instead of complex Code logic

#### 3. Handle Rate Limits

- Add **Rate Limit node** for high-volume workflows
- Implement exponential backoff
- Consider queueing for burst traffic

#### 4. Optimize Expressions

- Keep expressions simple and readable
- Move complex logic to Code nodes
- Use proper data types (don't stringify unnecessarily)

---

### Testing Workflows

#### Test Data for Avito Webhooks

**New Message Event:**
```json
{
  "event": "new_message",
  "body": {
    "message_id": "12345",
    "ad_id": "67890",
    "user_id": "user123",
    "message_text": "Здравствуйте, товар еще актуален?",
    "timestamp": "2026-01-29T10:30:00Z"
  }
}
```

**New Order Event:**
```json
{
  "event": "new_order",
  "body": {
    "order_id": "ORD-12345",
    "ad_id": "67890",
    "customer_id": "user456",
    "amount": 5000,
    "currency": "RUB",
    "status": "pending",
    "timestamp": "2026-01-29T11:00:00Z"
  }
}
```

#### Testing Process

1. **Create test workflow version**
2. **Use "Execute Workflow" with sample data**
3. **Check execution results**
4. **Verify external calls (Avito API) succeed**
5. **Validate data transformations**
6. **Check error handling paths**

[↑ Back to top](#table-of-contents)

---

## 8. Safety & Security

### Critical Safety Rules for Claude Code

#### NEVER Edit Production Workflows Directly

**DO:**
- ✅ Copy production workflows before editing
- ✅ Test in development environment
- ✅ Export backups before changes
- ✅ Validate thoroughly before deployment

**DON'T:**
- ❌ Make live edits to active workflows
- ❌ Test with production credentials
- ❌ Skip validation steps
- ❌ Deploy without user confirmation

---

#### Credential Security

**DO:**
- ✅ Use n8n's credential system exclusively
- ✅ Reference credentials by name
- ✅ Store API keys in environment variables
- ✅ Rotate credentials regularly

**DON'T:**
- ❌ Hardcode API keys in workflows
- ❌ Share credentials in chat
- ❌ Log sensitive data
- ❌ Store credentials in code comments

**Example - Correct credential usage:**
```javascript
// In HTTP Request node, use predefined credential
Authentication: Predefined Credential Type
Credential: Avito API

// In Code node, access credential safely
const apiKey = $credentials.avitoApi.apiKey;
```

---

#### Webhook Security

**DO:**
- ✅ Use authentication on webhook endpoints
- ✅ Validate webhook signatures (if Avito provides)
- ✅ Rate limit webhook endpoints
- ✅ Log suspicious webhook activity

**DON'T:**
- ❌ Leave webhooks completely open
- ❌ Trust webhook data without validation
- ❌ Expose internal system details in webhook responses

**Example - Webhook validation:**
```javascript
// Validate webhook signature
const receivedSignature = $json.headers['x-avito-signature'];
const calculatedSignature = calculateSignature($json.body);

if (receivedSignature !== calculatedSignature) {
  throw new Error('Invalid webhook signature');
}
```

---

#### Data Privacy

**DO:**
- ✅ Follow GDPR/data protection regulations
- ✅ Encrypt sensitive data
- ✅ Limit data retention
- ✅ Anonymize logs

**DON'T:**
- ❌ Store unnecessary customer data
- ❌ Log full message contents indefinitely
- ❌ Share customer data with third parties without consent

---

#### Error Handling

**DO:**
- ✅ Implement comprehensive error handling
- ✅ Log errors for debugging (sanitized)
- ✅ Notify administrators of critical failures
- ✅ Provide graceful degradation

**DON'T:**
- ❌ Expose internal errors to external services
- ❌ Ignore silent failures
- ❌ Let errors crash entire workflows

---

### Pre-Deployment Checklist

Before activating any workflow, Claude should verify:

- [ ] Workflow validated successfully
- [ ] Test execution completed with sample data
- [ ] Error handling implemented
- [ ] Credentials properly configured (not hardcoded)
- [ ] Webhook security configured
- [ ] Rate limiting considered
- [ ] User has confirmed deployment
- [ ] Backup of previous version exists (if updating)

---

### Monitoring & Maintenance

**Recommend to users:**

#### 1. Regular Monitoring

- Check execution history daily
- Monitor error rates
- Track API usage against limits
- Review security logs

#### 2. Performance Optimization

- Analyze slow executions
- Optimize expensive operations
- Clean up old execution data
- Update to newer node versions

#### 3. Security Updates

- Rotate API credentials quarterly
- Review webhook access logs
- Update n8n regularly
- Audit workflow permissions

[↑ Back to top](#table-of-contents)

---

## 9. Troubleshooting

### n8n-mcp Connection Issues

#### Problem: Claude can't access n8n-mcp tools

**Solutions:**

1. **Verify MCP server is running:**
   ```bash
   # If using NPX
   ps aux | grep n8n-mcp

   # If using Docker
   docker ps | grep n8n-mcp
   ```

2. **Check Claude Code MCP config:**
   - File location: `~/.config/Claude/claude_desktop_config.json` (Mac/Linux)
   - File location: `%APPDATA%\Claude\claude_desktop_config.json` (Windows)
   - Verify "n8n-mcp" entry exists
   - Check environment variables are set correctly

3. **Test MCP connection:**
   - Restart Claude Code
   - Ask: "Can you list n8n tools available?"
   - Should see response with MCP tools

4. **Check logs:**
   ```bash
   # Set LOG_LEVEL="debug" temporarily in MCP config
   # Restart Claude Code
   # Check n8n-mcp output for errors
   ```

---

### n8n Skills Not Activating

#### Problem: Claude doesn't seem to use n8n skills

**Solutions:**

1. **Verify skills are installed:**
   ```bash
   # Mac/Linux
   ls ~/.claude/skills/
   # Should see n8n-related skill directories

   # Windows
   dir %USERPROFILE%\.claude\skills\
   ```

2. **Reload Claude Code:**
   - Run `/reload` command, or
   - Restart Claude Code application

3. **Trigger skills explicitly:**
   - Use keywords: "expression", "workflow pattern", "validate"
   - Skills auto-activate based on context

4. **Check skill descriptions:**
   - Ask: "What n8n skills are available?"
   - Verify 7 skills are listed

---

### Avito API Authentication Failures

#### Problem: 401 Unauthorized from Avito API

**Solutions:**

1. **Verify credentials in n8n:**
   - Check client_id and client_secret
   - Ensure no extra spaces
   - Verify credentials are not expired

2. **Test token generation:**
   - Create simple workflow
   - HTTP Request to token endpoint
   - Verify token received

3. **Check API access:**
   - Verify Avito API is enabled for your account
   - Check if API key has necessary permissions
   - Review Avito developer dashboard

4. **Check n8n logs:**
   - Look for authentication errors
   - Verify token refresh working

---

#### Problem: 403 Forbidden from Avito API

**Solutions:**

1. **Check API permissions:**
   - Verify your API key has access to the endpoint
   - Review Avito API documentation for required scopes
   - Contact Avito support if needed

2. **Check rate limits:**
   - You may have exceeded API rate limits
   - Implement rate limiting in workflow
   - Contact Avito support for higher limits

---

### Webhook Issues

#### Problem: n8n not receiving Avito webhooks

**Solutions:**

1. **Verify webhook URL is publicly accessible:**
   ```bash
   # Test with curl
   curl -X POST https://your-n8n-url/webhook/avito-test \
     -H "Content-Type: application/json" \
     -d '{"test": "data"}'
   ```

2. **Check Avito webhook configuration:**
   - Verify URL in Avito dashboard
   - Check selected event types
   - Look for delivery errors in Avito logs

3. **Test webhook locally:**
   - Use ngrok or similar for local development:
     ```bash
     ngrok http 5678
     # Use ngrok URL in Avito dashboard
     ```

4. **Check n8n execution history:**
   - Look for webhook executions
   - Check for errors in execution log
   - Verify webhook node is correctly configured

---

#### Problem: Webhook timeout errors

**Solutions:**

1. **Optimize workflow processing time:**
   - Move slow operations to separate workflows
   - Respond to webhook quickly (< 3 seconds)
   - Process asynchronously if needed

2. **Implement queue pattern:**
   ```
   Webhook → Quick Response → Queue Job

   Separate workflow processes queue
   ```

3. **Use "Respond to Webhook" node:**
   - Immediately respond to webhook
   - Continue processing after response

---

### Validation Errors

#### Problem: Workflow validation fails with unclear errors

**Solutions:**

1. **Use n8n Validation Expert skill:**
   - Ask: "Claude, explain this validation error: [error]"
   - Skill will interpret and suggest fixes

2. **Try auto-fix:**
   ```
   Use: n8n_autofix_workflow
   ```

3. **Validate nodes individually:**
   ```
   Use: validate_node for each node
   Profile: "strict" for comprehensive check
   ```

4. **Check common issues:**
   - Missing required fields
   - Incorrect data types
   - Invalid expressions
   - Missing connections
   - Credential not set

---

### Expression Errors

#### Problem: Expression not working as expected

**Solutions:**

1. **Check webhook data location:**
   - Use `{{$json.body.field}}` not `{{$json.field}}`
   - Remember: webhook data is under `.body`

2. **Test expression in n8n:**
   - Use "Test Step" feature
   - Inspect actual data structure
   - Adjust expression accordingly

3. **Common mistakes:**

   **Wrong:**
   ```javascript
   {{$json.items[0]}}  // Array access
   {{$node["Node Name"].data}}  // Missing .json
   {{$json.field || "default"}}  // Wrong fallback
   ```

   **Correct:**
   ```javascript
   {{$json.items.first()}}  // Use .first()
   {{$node["Node Name"].json.data}}  // Include .json
   {{$json.field.default("default")}}  // Correct fallback
   ```

4. **Ask Claude for help:**
   ```
   Claude, why isn't this expression working: {{$json.field}}?
   [Provide context and error message]
   ```

---

### Performance Issues

#### Problem: Workflow executes slowly

**Solutions:**

1. **Identify bottlenecks:**
   - Check execution history
   - Look at node execution times
   - Identify slow API calls

2. **Optimize:**
   - Cache frequently accessed data
   - Batch API requests
   - Use pagination for large datasets
   - Move heavy processing to Code nodes

3. **Split workflows:**
   - Break large workflows into smaller ones
   - Use webhook calls between workflows
   - Process asynchronously when possible

4. **Use workflow statistics:**
   - Review execution times in n8n
   - Identify slowest nodes
   - Optimize or replace slow nodes

---

### Getting Help from Claude

**Effective troubleshooting prompts:**

```
Claude, my workflow validation is failing with error: [error message]

Claude, the Avito API call returns 400 Bad Request. Here's my HTTP Request node config: [config]

Claude, the webhook isn't triggering. I've checked: [list what you've checked]

Claude, how do I debug this expression that isn't returning the expected value?

Claude, my workflow times out after 5 seconds. How can I optimize it?
```

**Provide context:**
- Error messages (complete, not truncated)
- Node configurations
- Sample data
- What you've already tried
- Expected vs actual behavior

[↑ Back to top](#table-of-contents)

---

## 10. Examples & Use Cases

### Example 1: Simple Message Auto-Responder

#### User Request:
```
Claude, create a workflow that automatically responds to new messages
on Avito with "Спасибо за ваше сообщение. Мы свяжемся с вами в ближайшее время."
```

#### Claude's Response Process:

**1. Identify pattern:** Webhook Pattern (event-driven)

**2. Identify components:**
- Trigger: Webhook (Avito new message event)
- Processing: Extract message data
- Action: HTTP Request (send response via Avito API)

**3. Build workflow:**
- Search for webhook node
- Get webhook node details
- Create workflow "Avito Message Auto-Responder"
- Add nodes:
  - Webhook Trigger
  - Code (extract message data)
  - HTTP Request (Avito API send message)
- Add connections between nodes
- Validate workflow
- Test with sample data

**4. Response to user:**
```
I've created the "Avito Message Auto-Responder" workflow with:

1. Webhook Trigger to receive new message events from Avito
   - Path: /webhook/avito-messages
   - Method: POST

2. Code node to extract the sender's user_id and ad_id
   - Accesses: {{$json.body.user_id}} and {{$json.body.ad_id}}

3. HTTP Request node to send the auto-response via Avito API
   - Method: POST
   - URL: [Avito message endpoint]
   - Authentication: Avito API credential
   - Body: Russian greeting message

Next steps:
- Configure your Avito webhook to point to: [n8n webhook URL]
- Ensure your "Avito API" credential is set up in n8n
- Test by sending a message to one of your listings

The workflow is currently inactive. Would you like me to activate it?
```

---

### Example 2: AI-Powered Response Generator

#### User Request:
```
Claude, create a workflow that uses AI to generate personalized responses
to customer questions on Avito
```

#### Claude's Response Process:

**1. Identify pattern:** AI Pattern + Webhook Pattern

**2. Ask clarifying questions:**
```
To build this effectively, I need to know:
- Which AI provider would you like to use? (OpenAI, Anthropic Claude, other?)
- Should it auto-send responses or require human approval?
- Any specific instructions or context the AI should use?
- Should we log conversations for training/improvement?
```

**3. After user answers (e.g., "Use OpenAI, auto-send, log to database"):**

**4. Build workflow:**

Components:
- Webhook Trigger (Avito new message)
- Code: Extract message & prepare prompt
- OpenAI Chat Model: Generate response
- Code: Format for Avito API
- HTTP Request: Send response
- Postgres: Log conversation
- Error Handler: Notify on failures

**5. Response to user:**
```
I've created an AI-powered message handler with these features:

Workflow: "Avito AI Message Handler"

Components:
1. Receives Avito message webhooks at /webhook/avito-ai-messages

2. Prepares a prompt with:
   - Customer question: {{$json.body.message_text}}
   - Ad context: {{$json.body.ad_id}}
   - Your instructions: "Be helpful, professional, respond in Russian"

3. Sends to OpenAI GPT-4 for intelligent response
   - Model: gpt-4
   - Temperature: 0.7
   - Max tokens: 200

4. Sends generated response via Avito API
   - Endpoint: [Avito send message]
   - Authentication: Avito API credential

5. Logs conversation to Postgres database
   - Table: avito_conversations
   - Fields: message_id, user_id, question, response, timestamp

6. Error notifications via email if something fails
   - Sends to: [your email]
   - Includes: Error details, message context

Required setup:
- OpenAI API credential in n8n (name: "OpenAI")
- Postgres database connection (name: "Main DB")
- Email/SMTP credential (name: "Email")
- Avito webhook configured to: [webhook URL]

Cost estimate:
- Approximately $0.01-0.03 per message (OpenAI API costs)

Would you like me to:
- Add human-in-the-loop approval before sending?
- Set up message filtering (only respond to certain types)?
- Configure a rate limit to control costs?
```

---

### Example 3: Daily Statistics Report

#### User Request:
```
Claude, I want a daily report of my Avito listings performance:
views, messages, and orders
```

#### Claude's Response Process:

**1. Identify pattern:** Scheduled Pattern + HTTP API Pattern

**2. Design architecture:**
```
Schedule Trigger (daily at 9 AM)
  → HTTP Request: Get all listings
  → Loop over listings:
      → HTTP Request: Get stats per listing
  → Code: Aggregate and format data
  → Email: Send report
```

**3. Build with n8n patterns:**
- Identify as Scheduled + HTTP API pattern
- Search for schedule/cron node
- Search for HTTP Request node
- Create workflow with components
- Configure schedule: "0 9 * * *" (9 AM daily)

**4. Response to user:**
```
I've created a "Daily Avito Stats Report" workflow:

Schedule: Every day at 9:00 AM (Moscow time)

Process:
1. Fetches all your active Avito listings
   - Endpoint: [Avito listings API]
   - Authentication: Avito API

2. For each listing, retrieves:
   - Views in last 24 hours
   - New messages received
   - Orders placed
   - Engagement metrics

3. Compiles a formatted report including:
   - Total views across all listings
   - Top 5 performing listings
   - Response rate to messages
   - Order conversion rate
   - Comparison to previous day (% change)

4. Emails you the summary
   - To: [your email]
   - Subject: "Daily Avito Report - [date]"
   - Format: HTML with tables and charts

Required:
- Email/SMTP credential configured (name: "Email")
- Avito API credential with stats access
- Ensure Avito API allows stats endpoint access

Note: The workflow will first run tomorrow at 9 AM.
Would you like to test it now with a manual execution?
```

---

### Example 4: Order Processing Pipeline

#### User Request:
```
Claude, when I receive an order on Avito, I want to:
1. Save it to my database
2. Check inventory
3. Send confirmation email to customer
4. Notify me on Slack
```

#### Claude's Response Process:

**1. Identify pattern:** Webhook Pattern + Database Pattern

**2. Design multi-step workflow:**
```
Webhook (Avito new order)
  → Postgres: Save order
  → Postgres: Check inventory
  → IF inventory available:
      → HTTP Request: Send confirmation via Avito
      → Email: Send detailed confirmation
      → Slack: Notify team
  → ELSE inventory low:
      → Slack: Alert inventory issue
      → Email: Notify admin
```

**3. Build incrementally:**
- Create base webhook workflow
- Add database nodes
- Add conditional logic
- Add notification nodes
- Add error handling
- Test each path

**4. Response to user:**
```
I've created a comprehensive "Avito Order Processing Pipeline":

Workflow steps:

1. Receive Order (Webhook)
   → Path: /webhook/avito-orders
   → Captures order details from Avito

2. Save to Database (Postgres)
   → Stores order in your orders table
   → Schema:
     * order_id (primary key)
     * customer_id
     * product_id
     * amount
     * status
     * timestamp

3. Check Inventory (Postgres)
   → Queries inventory table for product availability
   → SELECT quantity FROM inventory WHERE product_id = {{$json.body.product_id}}

4. Branch based on inventory:

   IF AVAILABLE (quantity > 0):
   a) Send confirmation to customer (Avito API)
      → Message: "Спасибо за заказ! Подтверждаем получение."

   b) Send detailed email (Email node)
      → To: customer email
      → Subject: Order confirmation
      → Body: Order details, expected delivery

   c) Notify Slack channel (Slack node)
      → Channel: #orders
      → Message: "New order: [order_id] - [product] - [amount]₽"

   d) Update order status to "confirmed"
      → UPDATE orders SET status='confirmed' WHERE order_id=...

   IF LOW/OUT OF STOCK (quantity = 0):
   a) Alert Slack with urgent priority
      → Channel: #inventory-alerts
      → Message: "⚠️ URGENT: Out of stock - [product]"

   b) Email admin for restocking
      → To: admin@example.com
      → Subject: Inventory alert

   c) Update order status to "pending_inventory"

5. Error Handling:
   → All failures trigger email notification
   → Logs errors to error_log table
   → Includes: timestamp, error message, order context

Required setup:
- Postgres database with tables:

  CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    customer_id VARCHAR(50),
    product_id VARCHAR(50),
    amount DECIMAL(10,2),
    status VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );

  CREATE TABLE inventory (
    product_id VARCHAR(50) PRIMARY KEY,
    quantity INT,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );

- Email/SMTP credential (name: "Email")
- Slack credential and webhook (name: "Slack")
- Avito API credential (name: "Avito API")

Would you like me to:
- Provide the complete database schema creation scripts?
- Add payment verification step?
- Include order tracking number generation?
- Set up automatic inventory deduction?
```

---

### Example 5: Debugging an Existing Workflow

#### User Request:
```
Claude, my workflow keeps failing with error:
"TypeError: Cannot read property 'body' of undefined"
```

#### Claude's Response Process:

**1. Identify likely issue:** Missing .body access or undefined data

**2. Ask for context:**
```
To help debug this, could you:
- Tell me which node is failing?
- Share the expression that's causing the error?
- Is this a webhook workflow?
```

**3. After user provides context:**
```
User: "It's in a Code node after a Webhook trigger.
The expression is: {{$json.message}}"
```

**4. Diagnose and fix:**
```
I see the issue! With Webhook triggers, data is nested under the .body property.

Your current expression: {{$json.message}}
Should be: {{$json.body.message}}

This is a common gotcha with webhooks. The webhook data structure is:
{
  "headers": {...},
  "params": {...},
  "query": {...},
  "body": {
    "message": "your actual data here"
  }
}

Let me fix this in your workflow.
[Uses n8n_update_partial_workflow to update the node expression]

Fixed! I've updated the expression to: {{$json.body.message}}

I also checked the other nodes in your workflow and found 2 more instances
of this issue:
- Node "Extract User ID": Updated {{$json.user_id}} → {{$json.body.user_id}}
- Node "Get Ad ID": Updated {{$json.ad_id}} → {{$json.body.ad_id}}

Would you like me to:
- Add validation to ensure .body exists before accessing it?
- Add better error handling to this workflow?
- Test the workflow with sample webhook data?
```

---

### Common User Request Patterns

| User Says | Claude Interprets As | Pattern to Use |
|-----------|----------------------|----------------|
| "When I get a message..." | Webhook trigger | Webhook Pattern |
| "Every day at..." | Scheduled trigger | Scheduled Pattern |
| "Check Avito for..." | API polling | HTTP API Pattern |
| "Store in database..." | Data persistence | Database Pattern |
| "Use AI to..." | LLM integration | AI Pattern |
| "If condition then..." | Conditional logic | IF/Switch nodes |
| "Send me an email when..." | Notification | Email node |
| "This isn't working..." | Debugging | Validation + Troubleshooting |

---

### Template Prompts for Users

Provide these example prompts to users:

#### Getting Started:
```
Claude, what Avito workflows can you help me build?
Claude, show me examples of common Avito automation tasks
Claude, what do I need to set up before creating workflows?
```

#### Building Workflows:
```
Claude, create a workflow that [specific task]
Claude, help me automate [Avito process]
Claude, build a [type] workflow for Avito
```

#### Debugging:
```
Claude, my workflow is failing with error: [error message]
Claude, why isn't my expression working: [expression]
Claude, help me troubleshoot [specific issue]
```

#### Optimization:
```
Claude, how can I make this workflow faster?
Claude, optimize my [workflow name] for better performance
Claude, add error handling to my workflow
```

#### Learning:
```
Claude, explain how [n8n concept] works
Claude, show me best practices for [task type]
Claude, what's the best way to [accomplish goal]
```

[↑ Back to top](#table-of-contents)

---

## 11. Quick Reference

### Essential MCP Tool Commands

| Task | Tool | Quick Example |
|------|------|---------------|
| Find nodes | `search_nodes` | search_nodes(query="webhook") |
| Get node info | `get_node` | get_node("n8n-nodes-base.webhook") |
| Create workflow | `n8n_create_workflow` | n8n_create_workflow(name="My Workflow") |
| Add node | `n8n_update_partial_workflow` | operation="add_node" |
| Validate | `validate_workflow` | validate_workflow(workflowId="123") |
| Test | `n8n_test_workflow` | n8n_test_workflow(workflowId="123") |
| Activate | `activateWorkflow` | activateWorkflow(workflowId="123") |

---

### Common Expression Patterns

| Need | Expression |
|------|------------|
| Webhook data | `{{$json.body.fieldName}}` |
| Previous node | `{{$node["Node Name"].json.data}}` |
| Current item | `{{$json.fieldName}}` |
| With fallback | `{{$json.field.default("fallback")}}` |
| Date/time now | `{{$now.toISO()}}` |
| Date plus days | `{{$now.plus({days: 7}).toISO()}}` |
| String concat | `{{"Hello " + $json.body.name}}` |
| Array first | `{{$json.items.first()}}` |
| Array length | `{{$json.items.length}}` |

---

### Avito API Quick Reference

**TODO: Fill in actual Avito API endpoints**

| Action | Method | Endpoint |
|--------|--------|----------|
| Send message | POST | /messenger/v1/send_message |
| Get ad info | GET | /core/v1/items/{id} |
| Get order | GET | /order/v1/{id} |
| Get stats | GET | /stats/v1/{ad_id} |
| List ads | GET | /core/v1/items |

---

### Workflow Patterns Cheat Sheet

| Pattern | When to Use | Key Nodes |
|---------|-------------|-----------|
| Webhook | Event-driven (Avito events) | Webhook Trigger → Process → Action |
| Scheduled | Time-based (daily reports) | Cron Trigger → Fetch → Process → Notify |
| HTTP API | Polling external data | Schedule → HTTP Request → Transform |
| AI | Intelligent processing | Trigger → Prepare → LLM → Process |
| Database | Data persistence | Trigger → Process → DB Write/Read |

---

### Troubleshooting Quick Checks

| Problem | First Check |
|---------|-------------|
| MCP not working | Claude Code MCP config, restart |
| Skills not active | ~/.claude/skills/ directory, reload |
| Avito auth fails | n8n credentials, token validity |
| Webhook not received | Public URL, Avito config, firewall |
| Expression error | .body for webhooks, node names |
| Validation fails | Required fields, data types, connections |

---

### Keyboard Shortcuts & Commands

**Claude Code:**
- `/reload` - Reload skills and MCP connections
- `/clear` - Clear conversation
- `/help` - Show available commands

**n8n UI:**
- `Ctrl/Cmd + A` - Select all nodes
- `Ctrl/Cmd + E` - Execute workflow
- `Ctrl/Cmd + S` - Save workflow
- `Ctrl/Cmd + K` - Search nodes
- `Ctrl/Cmd + D` - Duplicate node

---

### Links & Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n-mcp GitHub](https://github.com/czlonkowski/n8n-mcp)
- [n8n-skills GitHub](https://github.com/czlonkowski/n8n-skills)
- [n8n Community Forum](https://community.n8n.io/)
- [Avito API Documentation](https://developers.avito.ru/api-catalog)
- [n8n Workflow Templates](https://n8n.io/workflows/)
- [n8n Node Reference](https://docs.n8n.io/integrations/builtin/)

[↑ Back to top](#table-of-contents)

---

## 12. Project-Specific Notes

### Project Context

**Project Name:** avito_assist
**Project Location:** `c:\Users\Анна\Dropbox\Мой ПК (LAPTOP-BV175C6S)\Desktop\n8n\avito_assist\`
**Primary Goal:** Automate Avito marketplace operations through n8n workflows
**Target Market:** Avito.ru (Russian online marketplace)

---

### Business Requirements

**TODO: Fill in your specific business requirements**

- [ ] Automate response to customer inquiries
- [ ] Process orders automatically
- [ ] Generate daily/weekly reports
- [ ] Manage inventory synchronization
- [ ] Handle refunds/returns
- [ ] Monitor competitor listings
- [ ] Other: __________________

---

### Technical Environment

#### n8n Instance:
- **URL:** **TODO: Add your n8n instance URL**
- **Version:** **TODO: Add n8n version**
- **Hosting:** **TODO: Self-hosted / n8n.cloud**
- **Database:** **TODO: SQLite / Postgres / MySQL**

#### Avito Account:
- **Account Type:** **TODO: Professional / Business**
- **API Access Level:** **TODO: Standard / Premium**
- **Number of Active Listings:** **TODO**
- **Average Monthly Messages:** **TODO**

---

### Current Workflows

**TODO: Document workflows as they're created**

1. **Workflow Name:** _______________
   - **Purpose:** _______________
   - **Status:** Active / Inactive / Testing
   - **Last Modified:** _______________
   - **Notes:** _______________

2. **Workflow Name:** _______________
   - **Purpose:** _______________
   - **Status:** Active / Inactive / Testing
   - **Last Modified:** _______________
   - **Notes:** _______________

---

### Custom Conventions

**TODO: Add project-specific conventions**

- **Workflow naming:** [Prefix] - [Purpose]
  - Example: "Avito - Message Auto-Responder"
- **Credential naming:** [Service] - [Environment]
  - Example: "Avito API - Production"
- **Database tables naming:** _______________
- **Error notification method:** _______________

---

### Known Limitations

**TODO: Document any specific limitations**

- **Avito API rate limits:** _______________
- **n8n execution timeout:** _______________
- **Database size constraints:** _______________
- **Other:** _______________

---

### Future Enhancements

**TODO: Track desired features**

- [ ] Enhancement 1: _______________
- [ ] Enhancement 2: _______________
- [ ] Enhancement 3: _______________

---

### Contact Information

**TODO: Fill in relevant contacts**

- **Technical Support:** _______________
- **Avito API Support:** _______________
- **n8n Support:** _______________
- **Project Owner:** _______________

---

### Change Log

| Date | Change | Modified By |
|------|--------|-------------|
| 2026-01-29 | Initial Claud.md created | Claude Code |
| | | |

[↑ Back to top](#table-of-contents)

---

## Appendix A: Glossary

**n8n** - Workflow automation platform with visual editor

**MCP (Model Context Protocol)** - Protocol for AI assistants to access external tools

**Webhook** - HTTP endpoint that receives real-time event notifications

**OAuth 2.0** - Authorization protocol for secure API access

**Expression** - Dynamic value in n8n using `{{}}` syntax

**Node** - Single operation unit in n8n workflow

**Credential** - Stored authentication information in n8n

**Trigger** - Node that starts workflow execution

**Avito** - Russian online classifieds marketplace

---

## Appendix B: Additional Resources

### Learning Resources

- [n8n Learn](https://n8n.io/learn/)
- [n8n YouTube Channel](https://www.youtube.com/@n8n-io)
- [n8n Community Forum](https://community.n8n.io/)

### Tools & Utilities

- [webhook.site](https://webhook.site/) - Test webhooks
- [ngrok](https://ngrok.com/) - Expose local server publicly
- [JSON formatter](https://jsonformatter.org/) - Format and validate JSON

---

## Appendix C: Version History

**Version 1.0.0** (2026-01-29)
- Initial Claud.md creation
- All 12 sections implemented
- n8n-skills and n8n-mcp integration documented
- Avito API integration guide
- Examples and troubleshooting

---

[↑ Back to top](#table-of-contents)

---

**End of Claud.md**
