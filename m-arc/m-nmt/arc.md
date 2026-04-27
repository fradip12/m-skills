# m-nmt — Node MCP Tools

> Module: `automation/mcp`

Master reference for using n8n-mcp MCP server tools to build and manage workflows.

## Tool Categories

1. **Node Discovery** — search_nodes, get_node
2. **Configuration Validation** — validate_node, validate_workflow
3. **Workflow Management** — n8n_create_workflow, n8n_update_partial_workflow
4. **Template Library** — search_templates, get_template, n8n_deploy_template
5. **Documentation** — tools_documentation, ai_agents_guide

## Quick Reference

| Tool | Use when | Speed |
|------|----------|-------|
| `search_nodes` | Finding nodes by keyword | <20ms |
| `get_node` | Understanding node operations | <10ms |
| `validate_node` | Checking configurations | <100ms |
| `n8n_create_workflow` | Creating workflows | 100-500ms |
| `n8n_update_partial_workflow` | Editing workflows | 50-200ms |
| `validate_workflow` | Checking complete workflow | 100-500ms |
| `n8n_deploy_template` | Deploy template | 200-500ms |

## nodeType Format (Critical)

Two different formats for different tools:

| Tools | Format |
|-------|--------|
| search_nodes, get_node, validate_node | `nodes-base.slack` |
| n8n_create_workflow, n8n_update_partial_workflow | `n8n-nodes-base.slack` |

`search_nodes` returns both: `nodeType` (for search/validate) and `workflowNodeType` (for workflow tools).

## Discovery Workflow

```javascript
// 1. Search
search_nodes({query: "slack"})
// → nodes-base.slack

// 2. Get details (standard = default, 1-2K tokens)
get_node({nodeType: "nodes-base.slack"})

// 3. Get docs
get_node({nodeType: "nodes-base.slack", mode: "docs"})

// 4. Find specific property
get_node({nodeType: "nodes-base.httpRequest", mode: "search_properties", propertyQuery: "auth"})
```

## Validation Workflow

```javascript
// Check required fields (fast)
validate_node({nodeType: "nodes-base.slack", config: {}, mode: "minimal"})

// Full validation (recommended before deploy)
validate_node({nodeType: "nodes-base.slack", config: {...}, profile: "runtime"})
```

## Workflow Management

```javascript
// Build iteratively (not one-shot)
n8n_create_workflow({name, nodes, connections})
n8n_update_partial_workflow({id, intent: "Add webhook", operations: [...]})
n8n_update_partial_workflow({id, intent: "Connect nodes", operations: [...]})

// Smart parameters for IF/Switch
{type: "addConnection", source: "IF", target: "Handler", branch: "true"}
{type: "addConnection", source: "Switch", target: "CaseA", case: 0}

// Activate
{type: "activateWorkflow"}
```

## Template Usage

```javascript
// Search
search_templates({query: "webhook slack", limit: 20})
search_templates({searchMode: "by_nodes", nodeTypes: ["n8n-nodes-base.httpRequest"]})
search_templates({searchMode: "by_metadata", complexity: "simple"})

// Get & Deploy
get_template({templateId: 2947, mode: "structure"})
n8n_deploy_template({templateId: 2947, name: "My Workflow", autoFix: true})
```

## get_node Detail Levels

| Level | Tokens | Use |
|-------|--------|-----|
| `standard` (default) | 1-2K | 95% of cases |
| `full` | 3-8K | Only when standard insufficient |
| `mode: "search_properties"` | Small | Finding specific field |
| `mode: "docs"` | Medium | Readable documentation |

## Validation Profiles

| Profile | Use |
|---------|-----|
| `minimal` | Quick checks |
| `runtime` | Pre-deployment (recommended) |
| `ai-friendly` | Reduced false positives |
| `strict` | Production |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `get_node({nodeType: "slack"})` | Add `nodes-base.` prefix |
| `detail: "full"` by default | Use `standard` first |
| No validation profile | Set `profile: "runtime"` |
| Building workflow in one shot | Iterate: avg 56s between edits |
| Wrong format in workflow tools | Use `n8n-nodes-base.*` not `nodes-base.*` |

## Always Available (no API key)
search_nodes, get_node, validate_node, validate_workflow, search_templates, get_template, tools_documentation, ai_agents_guide

## Requires n8n API
n8n_create_workflow, n8n_update_partial_workflow, n8n_validate_workflow, n8n_deploy_template, and all execution/management tools
