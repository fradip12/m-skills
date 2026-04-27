# m-nes — Node Expression Syntax

> Module: `automation/expr`

Reference for writing correct n8n expressions in workflow node fields.

## Format

All dynamic content in node fields uses double curly braces:

```
{{expression}}
```

```
✅ {{$json.email}}
✅ {{$json.body.name}}
✅ {{$node["HTTP Request"].json.data}}
❌ $json.email         → treated as literal
❌ {$json.email}       → invalid
```

## Core Variables

| Variable | Use |
|----------|-----|
| `$json.field` | Current node output |
| `$json['field with spaces']` | Bracket notation |
| `$node["Node Name"].json.field` | Reference other nodes |
| `$now` | Current timestamp (Luxon) |
| `$env.KEY` | Environment variables |

## ⚠️ Webhook Data Structure

Webhook node wraps data under `.body`:

```javascript
// Node output structure
{
  "headers": {...},
  "params": {...},
  "query": {...},
  "body": { "name": "John", "email": "john@example.com" }  // ← HERE
}

❌ {{$json.name}}        → undefined
✅ {{$json.body.name}}   → "John"
```

## Common Patterns

```javascript
// Nested
{{$json.user.email}}
{{$json.data[0].name}}
{{$json['field name']}}

// Other nodes
{{$node["HTTP Request"].json.data}}
{{$node["Webhook"].json.body.email}}

// Combine
Hello {{$json.body.name}}!
https://api.example.com/users/{{$json.body.user_id}}

// Conditional
{{$json.status === 'active' ? 'Active' : 'Inactive'}}
{{$json.email || 'no-email@example.com'}}

// Date
{{$now.toFormat('yyyy-MM-dd')}}
{{$now.plus({days: 7}).toFormat('yyyy-MM-dd')}}
```

## Do NOT Use Expressions In

```javascript
// ❌ Code nodes — use direct access
const email = '={{$json.email}}';  // WRONG
const email = $json.email;          // CORRECT

// ❌ Webhook paths — static only
// ❌ Credential fields — use credential system
```

## Validation Rules

| Rule | Correct |
|------|---------|
| Always wrap in `{{ }}` | `{{$json.field}}` |
| Spaces → bracket notation | `{{$json['field name']}}` |
| Node names in quotes | `{{$node["HTTP Request"].json}}` |
| Case sensitive | Match exact node name |
| No nested `{{ }}` | `{{$json.field}}` not `{{{$json.field}}}` |

## String/Number/Array Methods

```javascript
// String
{{$json.email.toLowerCase()}}
{{$json.name.toUpperCase()}}
{{$json.message.replace('old', 'new')}}

// Number
{{$json.price * 1.1}}

// Array
{{$json.users[0].email}}
{{$json.users.length}}
{{$json.tags.split(',').join(', ')}}
```
