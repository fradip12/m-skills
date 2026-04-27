# m-eaw — Extract Atomic Widgets

> Module: `ui/refactor` | Scope: `sentec-membershipguest-app`
> Permit: `[Edit, Write, Bash, Read]`

Decompose a monolithic page file into the project's two-tier widget model. Canonical reference: the `profile` feature under `lib/src/features/profile/`.

## Widget Tiers

| Prefix | Class suffix | Role |
|--------|-------------|------|
| `v_*.dart` | `<Name>View` | Layout section — owns scaffold chunk, sliver, form block |
| `c_*.dart` | `<Name>` | Atomic element — card, row, chip, avatar, single tile |

When ambiguous → prefer `c_` (atoms compose upward into views).

## The Anti-Pattern to Eliminate

`_buildFoo()` methods on `StatelessWidget` / `StatefulWidget` must all be promoted to their own classes:

```dart
// ❌ Before
class ProfilePage extends StatelessWidget {
  Widget _buildMemberCard(UserModel p) => Row(...);
}

// ✅ After — c_profile_member_card.dart
class ProfileMemberCard extends StatelessWidget {
  const ProfileMemberCard({required this.profile, super.key});
  final UserModel profile;
  @override Widget build(BuildContext context) => Row(...);
}
```

Benefits: `const` constructors, Skeletonizer support, independent key assignment, testability.

## Decision Heuristic

| Signal | Classification |
|--------|---------------|
| Owns `Scaffold`, `CustomScrollView`, distinct page section | `v_` |
| Self-contained visual atom (card, row+icon, chip, avatar) | `c_` |
| Reused or likely reused across app | `c_` |
| Single-use but ≥25 lines or has local state | extract anyway |
| Accepts `Widget child` and decorates it | consider shared wrapper |

## File Placement
Target: `lib/src/features/<feature>/widgets/` (plural; existing `widget/` singular is acceptable for existing features).

- View: `v_<snake>.dart` → class `<Pascal>View` (or bare `<Pascal>` if feature uses that)
- Component: `c_<snake>.dart` → class `<Pascal>`

Multi-section features: group into subfolders (e.g. `widgets/information/`, `widgets/language/`).

## Execution Protocol

### 1 — Read & Map
Read full page. Identify scaffold (stays), view candidates, component candidates, `_buildXxx` methods.
For pages > 150 lines: sketch extraction plan and confirm with user before writing.

### 2 — Extract
For each candidate:
1. New file under `widgets/` with correct prefix
2. `StatelessWidget` (or `StatefulWidget` if local state existed)
3. Typed `final` fields; `required` / nullable as appropriate
4. `const` constructor, `super.key` last
5. Callbacks: `VoidCallback` / `ValueChanged<T>` — never raw `Function()`
6. No reaching into parent `State` — inject via constructor

### 3 — Update Page
Replace lifted code with new widget. Remove `_buildXxx`. Page focuses on: route annotation, scaffold, BLoC wiring, composition.

### 4 — Imports
Relative imports. Remove stale imports from page.

### 5 — Preserve Behavior
Do not change layout, spacing, colors, logic.
Do not extract i18n here (→ `m-i18n`).
Do not apply dot-shorthand here (→ `m-dts`).

### 6 — Verify
```bash
fvm flutter analyze lib/src/features/<feature>/
```

## File Templates

### Component (`c_*.dart`)
```dart
import 'package:flutter/material.dart';
import '../../../shared/assets/colors.gen.dart';
import '../../../shared/extensions/ext_dimens.dart';
import '../../../shared/extensions/ext_theme.dart';

class <Pascal> extends StatelessWidget {
  const <Pascal>({required this.<req>, this.<opt>, super.key});
  final <Type> <req>;
  final <Type>? <opt>;
  @override Widget build(BuildContext context) => <subtree>;
}
```

### View (`v_*.dart`)
```dart
import 'package:flutter/material.dart';
import '../../../shared/assets/colors.gen.dart';
import '../../../shared/extensions/ext_dimens.dart';
import '../../../shared/extensions/ext_theme.dart';

class <Pascal>View extends StatelessWidget {
  const <Pascal>View({required this.<inputs>, super.key});
  final <Type> <inputs>;
  @override Widget build(BuildContext context) => <section>;
}
```

## Guardrails
- No `_buildXxx()` on any Widget subclass
- No business logic in widgets (keep in BLoCs)
- No new global components here (→ `m-glc`)
- Rename only if wrong prefix; update all call sites
- One page per invocation

## Reference
- `lib/src/features/profile/pages/profile_page.dart`
- `lib/src/features/profile/widget/information/v_profile_information.dart`
- `lib/src/features/profile/widget/c_profile_button.dart`
