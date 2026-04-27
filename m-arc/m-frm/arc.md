# m-frm — Freezed Record Model

> Module: `data/model` | Scope: `sentec-membershipguest-app`
> Permit: `[Write, Bash, Edit, Read]`

Generate an immutable `@freezed` data-transfer model with `json_serializable`, following conventions in `lib/src/data/**/models/`. Canonical reference: `lib/src/data/promotions/models/promotion_model.dart`.

## Inputs

| # | Field |
|---|-------|
| 1 | Feature / domain (folder: `lib/src/data/<feature>/models/`) |
| 2 | Model name in `PascalCase` (file: `<snake_case>.dart`) |
| 3 | Fields — JSON sample or `name: Type` list |

## Output
- File: `lib/src/data/<feature>/models/<snake_name>.dart`
- Do NOT write `.freezed.dart` / `.g.dart`

## Field Mapping Rules

### Naming
- JSON field already valid camelCase and matches Dart name → no `@JsonKey`
- Names differ → `@JsonKey(name: '<json_field>')`:
  - `cta_text` → `@JsonKey(name: 'cta_text') String? ctaText`

### Types
Use nullable (`?`) when server may omit field. Avoid `@Default` unless guaranteed present.

| JSON | Dart |
|------|------|
| string | `String?` |
| int | `int?` |
| number | `double?` |
| bool | `bool?` |
| ISO datetime | `DateTime?` |
| array of objects | `List<ChildModel>?` |
| nested object | `ChildModel?` (sibling class) |

### Project Converters (`ext_converters.dart`)

| Converter | Use case |
|-----------|---------|
| `@StringConverter()` | Any JSON value coerced to String |
| `@IntegerConverter()` | String `"42"` → `int` |
| `@NonEmptyStringConverter()` | `null` if empty string |
| `@DoubleConverter()` | String → `double` |

Import: `import '../../../shared/extensions/ext_converters.dart';`

Apply only when backend is known to be loose-typed for that field.

### Nested Models
Define sibling `@freezed abstract class` in the same file unless reused elsewhere.

### Enums
Plain Dart `enum` in `lib/src/data/<feature>/enums/` or inline.
Always add `@JsonKey(unknownEnumValue: MyEnum.unknown)` + `unknown` variant.

## File Template

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import '../../../shared/extensions/ext_converters.dart';

part '<snake_name>.freezed.dart';
part '<snake_name>.g.dart';

@freezed
abstract class <PascalName> with _$<PascalName> {
  const factory <PascalName>({
    String? title,
    String? description,
    @JsonKey(name: 'cta_text') String? ctaText,
    @StringConverter() String? id,
    @IntegerConverter() int? discount,
    <ChildModel>? child,
    List<<ChildModel>>? items,
  }) = _<PascalName>;

  factory <PascalName>.fromJson(Map<String, dynamic> json) =>
      _$<PascalName>FromJson(json);
}
```

### Private Constructor (for methods/getters)
```dart
@freezed
abstract class Foo with _$Foo {
  const Foo._();
  const factory Foo({String? name}) = _Foo;
  String get displayName => name ?? 'Unknown';
  factory Foo.fromJson(Map<String, dynamic> json) => _$FooFromJson(json);
}
```

## Freezed 3.x Syntax
- `abstract class X with _$X` (not `class X with _$X` or `@freezed class X`)
- `const factory` required for JSON support
- Union/sealed → separate skill; this is for DTOs only

## Workflow
1. Confirm feature, name, fields
2. Check `lib/src/data/<feature>/models/<snake_name>.dart` does not exist
3. Create `models/` dir if needed (`mkdir -p`)
4. Write file
5. For nested objects: sibling class in same file (unless reused)
6. Prompt user to run: `make generate` or `fvm flutter pub run build_runner build --delete-conflicting-outputs`

## Guardrails
- No converter if backend type is consistent
- No `@JsonKey` if Dart field name == JSON key
- No `@Default` unless guaranteed by API
- No business logic methods in DTO
- No `dart:convert` / manual `fromJson`
- Never write generated files

## Reference
- `lib/src/data/promotions/models/promotion_model.dart`
- `lib/src/shared/extensions/ext_converters.dart`
