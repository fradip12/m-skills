# m-nwp — Node Workflow Patterns

> Module: `automation/arch`

Proven architectural patterns for building n8n workflows.

## The 5 Core Patterns

### 1. Webhook Processing (Most Common)
Receive HTTP → Validate → Transform → Respond/Notify
```
Webhook → Set (validate/transform) → Slack/Email/DB → Respond to Webhook
```

### 2. HTTP API Integration
Trigger → HTTP Request → Transform → Action → Error Handler
```
Schedule/Manual → HTTP Request → Set → DB Write → Error Trigger → Slack
```

### 3. Database Operations
Schedule → Query → Transform → Write → Verify
```
Schedule → Postgres (query) → IF (check) → MySQL (insert) → Postgres (update timestamp)
```

### 4. AI Agent Workflow
Trigger → AI Agent (Model + Tools + Memory) → Output
```
Webhook → AI Agent[OpenAI + HTTP Tool + DB Tool + Buffer Memory] → Webhook Response
```

### 5. Scheduled Tasks
Schedule → Fetch → Process → Deliver → Log
```
Schedule → HTTP Request (data) → Code (aggregate) → Email → Error Trigger → Slack
```

## Pattern Selection Guide

| Use case | Pattern |
|----------|---------|
| Receiving events from external systems | Webhook Processing |
| Fetching & transforming API data | HTTP API Integration |
| Database sync / ETL | Database Operations |
| Conversational AI, multi-step reasoning | AI Agent Workflow |
| Reports, maintenance, recurring tasks | Scheduled Tasks |

## Data Flow Patterns

```
Linear:    Trigger → Transform → Action → End

Branching: Trigger → IF → [True Path]
                       └→ [False Path]

Parallel:  Trigger → [Branch A] → Merge
                  └→ [Branch B] ↗

Loop:      Trigger → Split in Batches → Process → Loop

Error:     Main Flow → [Success]
                    └→ [Error Trigger → Handler]
```

## Common Gotchas

| Problem | Solution |
|---------|----------|
| Can't access webhook payload | Data is under `$json.body`, not root |
| Want only first of many input items | Use "Execute Once" or `$json[0]` |
| API 401/403 | Configure credentials properly, test before activating |
| Unexpected execution order | Check workflow settings → Execution Order (use v1) |
| Expression shows as text | Missing `{{}}` around expression |

## Workflow Creation Checklist

### Planning
- [ ] Identify pattern
- [ ] List required nodes
- [ ] Plan data flow
- [ ] Plan error handling

### Build
- [ ] Create with appropriate trigger
- [ ] Add data sources
- [ ] Configure auth/credentials
- [ ] Add transform nodes (Set, Code, IF)
- [ ] Add output nodes
- [ ] Add error handling

### Validate & Deploy
- [ ] validate_node for each node
- [ ] validate_workflow for full structure
- [ ] Test with sample data
- [ ] Activate with `activateWorkflow` operation
- [ ] Monitor first executions

## Common Building Blocks

**Triggers**: Webhook (instant), Schedule (cron), Manual (test), Polling
**Transform**: Set (map fields), Code (complex logic), IF/Switch (routing), Merge
**Outputs**: HTTP Request, DB nodes, Slack, Email, Storage
**Error**: Error Trigger, IF (condition check), Stop and Error, Continue On Fail

## Quick Examples

```
Form Webhook → Slack:
  Webhook(POST) → Set(map fields) → Slack(post to #notifications)

Daily Report:
  Schedule(9AM) → HTTP Request(analytics) → Code(aggregate) → Email(report)
  ↕ Error Trigger → Slack(alert)

AI Chat:
  Webhook → AI Agent[OpenAI + HTTP Tool + DB Tool + WindowBufferMemory] → Webhook Response
```

## Integration Chain
- **m-nmt** (MCP Tools) — find nodes, create/update workflows
- **m-nes** (Expression Syntax) — write expressions correctly
- **m-nnc** (Node Configuration) — configure specific operations
- **m-nve** (Validation) — validate before deploy
