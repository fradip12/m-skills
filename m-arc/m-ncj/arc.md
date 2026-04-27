# m-ncj — Node Code: JavaScript

> Module: `automation/js`

Provides patterns, data access conventions, and error-avoidance rules for writing JavaScript inside n8n Code nodes.

## Core Data Access

```javascript
// All input items
const items = $input.all();

// First item
const item = $input.first();

// Current item (in item loop)
const data = $input.item.json;

// Access field
const email = items[0].json.email;

// Webhook data (always under .body)
const name = items[0].json.body.name;
```

## Return Format

```javascript
// ✅ Must return array of objects with json key
return items.map(item => ({
  json: {
    processed: true,
    value: item.json.field
  }
}));

// Single item
return [{ json: { result: 'done' } }];
```

## Common Patterns

### Transform all items
```javascript
const items = $input.all();
return items.map(item => ({
  json: {
    ...item.json,
    computed: item.json.price * 1.1
  }
}));
```

### Filter items
```javascript
return $input.all()
  .filter(item => item.json.status === 'active')
  .map(item => ({ json: item.json }));
```

### Aggregate
```javascript
const items = $input.all();
const total = items.reduce((sum, item) => sum + (item.json.amount || 0), 0);
return [{ json: { total, count: items.length } }];
```

### Error handling
```javascript
try {
  const items = $input.all();
  return items.map(item => ({ json: { result: process(item.json) } }));
} catch (error) {
  return [{ json: { error: error.message, success: false } }];
}
```

## Checklist
- [ ] Returns array of `{ json: {...} }` objects
- [ ] No `{{ }}` expressions inside Code node — use direct variable access
- [ ] Webhook data accessed via `.body`
- [ ] No external imports (built-ins only)
- [ ] Consistent return shape across all code paths
