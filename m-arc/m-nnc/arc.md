# m-nnc — Node Configuration

> Module: `automation/cfg`

Operation-aware guidance for configuring n8n nodes with property dependency awareness.

## Core Principle: Operation-Aware Configuration

Different operations on the same node require different fields:

```javascript
// Slack — message/post: needs channel + text
{resource: "message", operation: "post", channel: "#general", text: "Hello!"}

// Slack — message/update: needs messageId + text (different!)
{resource: "message", operation: "update", messageId: "123", text: "Updated!"}

// Slack — channel/create: needs name only
{resource: "channel", operation: "create", name: "new-channel"}
```

## Property Dependencies

Fields appear/disappear based on other field values:

```javascript
// HTTP Request: body only available for POST/PUT/PATCH + sendBody=true
{method: "GET", url: "..."}           // no body
{method: "POST", url: "...", sendBody: true, body: {...}}  // body required

// IF node: binary operators need value2; unary don't
{operation: "equals", value1: "x", value2: "y"}  // binary
{operation: "isEmpty", value1: "x", singleValue: true}  // unary (auto-added)
```

## Discovery Workflow

```
Start → get_node (standard detail, default)
      → Configure required fields
      → validate_node (profile: "runtime")
      → Fix errors (avg 2-3 cycles)
      → If stuck → get_node (mode: "search_properties", propertyQuery: "...")
      → If still unclear → get_node (detail: "full")
```

## Common Node Patterns

### Resource/Operation Nodes (Slack, Sheets, Airtable)
```javascript
{resource: "<entity>", operation: "<action>", ...operation-specific-fields}
```

### HTTP-Based Nodes
```javascript
{
  method: "POST",
  url: "...",
  authentication: "none",
  sendBody: true,
  body: {contentType: "json", content: {key: "={{$json.val}}"}}
}
```

### Database Nodes (Postgres, MySQL)
```javascript
{operation: "executeQuery", query: "SELECT * FROM users WHERE id = $1"}
{operation: "insert", table: "users", values: {name: "={{$json.name}}"}}
```

### IF/Switch Conditions
```javascript
// String equals (binary)
{conditions: {string: [{value1: "={{$json.status}}", operation: "equals", value2: "active"}]}}

// Is empty (unary) — singleValue auto-added by sanitizer
{conditions: {string: [{value1: "={{$json.email}}", operation: "isEmpty"}]}}
```

## Anti-Patterns

```javascript
// ❌ Over-configuring upfront
{method: "GET", url: "...", sendQuery: false, sendHeaders: false, sendBody: false, timeout: 10000}

// ✅ Start minimal, add as needed
{method: "GET", url: "...", authentication: "none"}

// ❌ Skip validation before deploy
// ✅ Always validate before activating

// ❌ Copy config without adjusting for new operation
// ✅ Run get_node when changing operation
```

## Best Practices

- Start with `get_node` (standard, default)
- Configure required fields for specific operation
- Validate (expect 2-3 cycles)
- Search properties if field unclear
- Trust auto-sanitization for IF/Switch operator structure
- Don't jump to `detail: "full"` — try `standard` first
