# m-glc — Global Component Library

> Module: `ui/shared` | Scope: `sentec-membershipguest-app`
> Permit: `[Write, Bash, Edit]`

Add a new reusable widget to `lib/src/shared/components/` using the `global_*` / `Global*` naming convention.

## Categories

### `displays/`
Non-interactive visual output. No callbacks. Examples: `global_appbar`, `global_loading`, `global_cached_image`, `global_rating`, `global_empty_placeholder`.

### `interactive/`
User inputs and controls. Has callbacks. Examples: `global_button`, `global_textfield`, `global_popup`, `global_otp_field`.

### `wrapper/`
Accepts `Widget child`, decorates or constrains it. Examples: `global_dialog_wrapper`, `global_bottom_sheet_wrapper`, `global_label_wrapper`.

## Inputs

| # | Field |
|---|-------|
| 1 | Component name (snake_case, without `global_` prefix) |
| 2 | Category: `displays` \| `interactive` \| `wrapper` |
| 3 | Description of what it renders + key props |

Derive:
- File: `lib/src/shared/components/<category>/global_<name>.dart`
- Class: `Global<PascalName>`

## Conventions

### Imports
```dart
import '../../assets/colors.gen.dart';
import '../../extensions/ext_dimens.dart';
import '../../extensions/ext_theme.dart';
```

### Styling
- Colors: `ColorName.*` — never hardcode hex
- Spacing: `context.spacingXs / Sm / Md / Lg / Xlg / Xxlg`
- Typography: `context.textTheme.*` or `context.body.medium.main`
- Border radius: `context.spacingSm.borderRadius` helpers

### Class Shape
- `StatelessWidget` default; `StatefulWidget` only if local state needed
- `const` constructor, `super.key` last
- `required` for required fields, nullable `?` for optional
- Multiple styles → named constructors (`.filled`, `.outlined`) with internal enum
- Minimal public API; expose color/padding as optional overrides

### Naming
- File: `global_<thing>.dart`
- Class: `Global<PascalThing>`
- Variants: `Global<Thing>Style` or `Global<Thing>Variant`

## File Template

```dart
import 'package:flutter/material.dart';
import '../../assets/colors.gen.dart';
import '../../extensions/ext_dimens.dart';
import '../../extensions/ext_theme.dart';

class Global<PascalName> extends StatelessWidget {
  const Global<PascalName>({
    required this.<requiredProp>,
    this.<optionalProp>,
    super.key,
  });

  final <Type> <requiredProp>;
  final <Type>? <optionalProp>;

  @override
  Widget build(BuildContext context) {
    return <root widget>;
  }
}
```

Wrappers: add `final Widget child;`
Interactive: callbacks last before `super.key`: `final VoidCallback onTap;`

## Workflow
1. Confirm name + category + props
2. Check file does not already exist — stop and ask if it does
3. Write file using template
4. `fvm flutter analyze lib/src/shared/components/<category>/global_<name>.dart`
5. Tell user how to import

## Guardrails
- No business logic, network calls, BLoC, or DI in global components
- No hardcoded hex — extend `colors.gen.dart` first
- No hardcoded pixel spacing
- No string localisation inside component — accept `String` prop
- One-file; split helpers only if externally reused

## Reference
- `lib/src/shared/components/displays/global_empty_placeholder.dart`
- `lib/src/shared/components/interactive/global_button.dart`
- `lib/src/shared/components/wrapper/global_dialog_wrapper.dart`
- `lib/src/shared/assets/colors.gen.dart`
- `lib/src/shared/extensions/ext_dimens.dart`
