# m-nve — Node Validation Expert

> Module: `automation/val`

Guide for interpreting and fixing n8n validation results.

## Validation Philosophy

Iterative by design: expect 2-3 validate → fix cycles (avg 23s thinking, 58s fixing).

## Profiles

| Profile | Use when |
|---------|---------|
| `minimal` | Quick editing checks |
| `runtime` | Pre-deployment (recommended) |
| `ai-friendly` | AI-generated configs, fewer false positives |
| `strict` | Production deployment |

## Error Types & Fixes

### missing_required
```javascript
// Error: "Channel name is required"
// Fix: add the missing field
config.channel = "#general";
```

### invalid_value
```javascript
// Error: "Operation must be one of: post, update, delete" (current: "send")
// Fix: use valid value
config.operation = "post";
```

### type_mismatch
```javascript
// Error: "Expected number, got string" (current: "100")
// Fix: correct type
config.limit = 100;  // number, not string
```

### invalid_expression
```javascript
// Error: "Invalid expression: $json.name"
// Fix: wrap in {{}}
config.text = "={{$json.name}}";
```

### invalid_reference
```javascript
// Error: "Node 'HTTP Requets' does not exist"
// Fix: correct node name
config.expression = "={{$node['HTTP Request'].json.data}}";
```

## Auto-Sanitization (Runs on Every Save)

**What it fixes automatically**:
- Binary operators (equals, contains, etc.) → removes `singleValue`
- Unary operators (isEmpty, isNotEmpty, true, false) → adds `singleValue: true`
- IF/Switch v2.2+/v3.2+ → adds `conditions.options` metadata

**What it cannot fix**:
- Broken connections (use `cleanStaleConnections` operation)
- Branch count mismatches
- Paradoxical corrupt states

## Result Structure

```javascript
{
  "valid": false,
  "errors": [{"type": "missing_required", "property": "channel", "message": "...", "fix": "..."}],
  "warnings": [{"type": "best_practice", "property": "errorHandling", "message": "..."}],
  "suggestions": [{"type": "optimization", "message": "..."}],
  "summary": {"hasErrors": true, "errorCount": 1, "warningCount": 1}
}
```

## Common False Positives (Warnings You Can Accept)

| Warning | When acceptable |
|---------|----------------|
| "Missing error handling" | Simple/dev workflows |
| "No retry logic" | APIs with own retry, idempotent ops |
| "Missing rate limiting" | Internal APIs, low-volume |
| "Unbounded query" | Small known datasets, aggregations |

Use `profile: "ai-friendly"` to reduce false positives.

## Recovery Strategies

| Strategy | When |
|----------|------|
| Start fresh (minimal config + iterate) | Severely broken config |
| Binary search (remove half, test) | Executes but wrong output |
| `cleanStaleConnections` operation | "Node not found" errors |
| `n8n_autofix_workflow` | Operator structure errors |

## Process

```
1. validate_node / validate_workflow
2. Read errors (not warnings first)
3. Fix one error at a time
4. Validate again
5. Repeat until valid
6. Review warnings → decide if acceptable
7. Deploy with confidence
```

## Checklist

- [ ] Fix errors first (mandatory)
- [ ] Review warnings (optional but important in production)
- [ ] Use `runtime` profile pre-deployment
- [ ] Always check `valid` field
- [ ] Validate after every significant change
