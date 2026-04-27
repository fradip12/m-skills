# m-ncp — Node Code: Python

> Module: `automation/py`

Patterns and rules for Python in n8n Code nodes. Use JavaScript first — Python only when specifically needed.

## Core Data Access

```python
# All items
items = _input.all()

# First item
item = _input.first()

# Access field
email = items[0].json.get('email')

# Webhook data
name = items[0].json.get('body', {}).get('name')
```

## Return Format

```python
# ✅ Must return list of dicts with 'json' key
return [
  {'json': {'processed': True, 'value': item.json.get('field')}}
  for item in _input.all()
]

# Single item
return [{'json': {'result': 'done'}}]
```

## Common Patterns

### Transform
```python
result = []
for item in _input.all():
    result.append({
        'json': {
            **item.json,
            'computed': item.json.get('price', 0) * 1.1
        }
    })
return result
```

### Filter
```python
return [
    {'json': item.json}
    for item in _input.all()
    if item.json.get('status') == 'active'
]
```

### Date operations
```python
from datetime import datetime, timedelta
now = datetime.now()
future = now + timedelta(days=7)
return [{'json': {'date': future.isoformat()}}]
```

### JSON parsing
```python
import json
raw = _input.first().json.get('data', '{}')
parsed = json.loads(raw)
return [{'json': parsed}]
```

## Checklist
- [ ] Consider JavaScript first — use Python only when necessary
- [ ] Returns list of `{'json': {...}}` dicts
- [ ] Uses `.get()` for safe dict access
- [ ] Webhook data via `['body']`
- [ ] No external imports (standard library only)
- [ ] Mode: "All Items" for most cases
