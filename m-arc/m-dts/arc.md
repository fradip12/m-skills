# m-dts — Dart Transform Shorthand

> Module: `lang/transform` | Scope: `sentec-membershipguest-app`
> Permit: `[Edit, Write, Bash]`

Migrate `.dart` sources under feature page/widget directories to leverage implicit static dispatch (dot-form access) on enum values, static members, and named constructors where the compiler can resolve the target type from context.

## Canonical Substitution Map

```dart
// Geometry
borderRadius: BorderRadius.only(...)          →  borderRadius: .only(...)
borderRadius: BorderRadius.all(Radius.circular(8)) →  borderRadius: .circular(8)
padding: EdgeInsets.all(ctx.spacingSm)        →  padding: .all(ctx.spacingSm)
padding: EdgeInsets.symmetric(horizontal: x)  →  padding: .symmetric(horizontal: x)
margin:  EdgeInsets.only(top: 8)              →  margin:  .only(top: 8)

// Enum dispatch
mainAxisSize: MainAxisSize.min                →  mainAxisSize: .min
mainAxisAlignment: MainAxisAlignment.center   →  mainAxisAlignment: .center
crossAxisAlignment: CrossAxisAlignment.end    →  crossAxisAlignment: .end
clipBehavior: Clip.none                       →  clipBehavior: .none
fontWeight: FontWeight.w500                   →  fontWeight: .w500
TextAlign.center (named arg)                  →  .center
Axis.horizontal (named arg)                   →  .horizontal

// Project-local sealed types
style: GlobalButtonStyle.filled               →  style: .filled
```

## Eligibility Criteria

Dot-shorthand binds when expected type is statically available from:
- Named parameter declaration
- Typed local / instance field
- Typed return site
- Collection literal with declared element type
- Constructor initializer list

**Do NOT apply** when:
- Context is `dynamic`, `Object`, or rhs-inferred (`var x = EdgeInsets.all(8)`)
- `final` without type annotation
- Unresolved generic call site
- Method chain whose intermediate type is not `Color` (keep `Colors.black.withAlpha(15)`)
- Positional record without typed sink

## SDK Requirement

Dart ≥ 3.10 / Flutter ≥ 3.38. Repo is on 3.38.3 (`.fvmrc`). Do not apply in files targeting older SDKs.

## Input

Prompt for:
- Feature name → scopes to `lib/src/features/<feat>/pages/` + `widgets/`
- Or explicit file list

## Execution Protocol

### 1 — Scan
Identify candidate patterns per the substitution map. Look for `: TypeName.member` in named-arg position, typed return sites, typed initializers.

### 2 — Verify
Per candidate: confirm LHS has an explicit concrete type the compiler can bind to. When uncertain, skip.

### 3 — Apply
Use targeted edit operations (old → new). Preserve trailing commas, indentation, param order.

### 4 — Trim unused imports
Run `fvm flutter analyze <file>` after edits. Remove any `unused_import` the analyzer surfaces. Do not speculatively remove.

### 5 — Verify
```bash
fvm flutter analyze <changed files>
```
All files must pass. Revert any shorthand that fails to resolve.

## Exclusions

- `Colors.*` chains where method follows immediately
- `ColorName.*` project tokens
- `Duration(...)` default constructor
- Test files (unless explicitly requested)

## `const` Handling
Preserve `const`. Write `const .all(8)` only if analyzer accepts; otherwise revert.

## Reference Files
- `lib/src/features/profile/pages/profile_page.dart`
- `lib/src/shared/components/interactive/global_button.dart`
- `.fvmrc` / `pubspec.yaml` (Dart version)
