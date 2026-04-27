# m-i18n — Internationalization Extractor

> Module: `i18n/localization` | Scope: `sentec-membershipguest-app`
> Permit: `[Write, Bash, Edit]`

Extract hardcoded user-facing strings from feature pages/widgets into slang i18n JSON files, add translations for all supported locales, and rewrite call sites.

## Project i18n Layout

| Item | Path |
|------|------|
| Locale files | `lib/i18n/` |
| Source of truth | `en.i18n.json` |
| Generated classes | `lib/i18n/strings*.g.dart` |
| Regenerate | `fvm dart run slang` (or `make slang`) |
| Access | `context.slang.<section>.<key>` |

Supported locales: `en`, `fr`, `id`, `ja`, `ko`, `my`, `ru`, `zh-CN`

## Input

Prompt for:
- Feature name → scopes to `pages/` + `widgets/` under that feature
- Or explicit file list

## Extraction Candidates

Target:
- `Text('...')`, `SelectableText('...')`, `TextSpan(text: '...')`
- `hintText`, `labelText`, `helperText`, `errorText`, `tooltip`
- `title: Text(...)`, `subtitle: Text(...)`, `SnackBar(content: Text(...))`
- Any user-visible string arg to a widget constructor

**Do NOT extract**:
- Asset paths, debug/log strings, route names, keys, identifiers
- Empty strings, single whitespace, format-only placeholders
- Already using `context.slang.*` or `Translations.of`
- Regex, URLs, MIME types

Parameterised strings → slang named-arg syntax: `"OTP sent to {email}"` → `context.slang.auth.otpSentTo(email: email)`.

## Protocol

### 1 — Scan & Collect
Read each target file. Collect all extraction candidates.

### 2 — Section & Keys
- Section = camelCase feature name. Reuse existing section if one matches.
- Keys = camelCase, descriptive, short.
- Reuse existing key if near-identical string already exists in `en.i18n.json`.

### 3 — Update `en.i18n.json`
Add keys under section. Preserve grouping style and `@____SECTION__` dividers. Do not delete or reshape existing keys.

### 4 — Translate All Locales

| Code | Language | Register |
|------|----------|----------|
| `fr` | French | Formal "vous" |
| `id` | Bahasa Indonesia | Neutral/polite |
| `ja` | Japanese | です/ます |
| `ko` | Korean | 합쇼체 |
| `my` | Burmese | Polite |
| `ru` | Russian | Formal "Вы" |
| `zh-CN` | Simplified Chinese | Full-width punctuation |

Every language file must have every new key. Preserve `{named}` placeholders verbatim.

### 5 — Replace Call Sites
```dart
// before
Text('Sign In')

// after
Text(context.slang.auth.signIn)
```
Parameterised:
```dart
Text(context.slang.auth.otpSentTo(email: email))
```
Use `context.slang.*` (prefer over `Translations.of(context)`).

For non-widget classes (cubits, validators): do NOT inject translations. Return error key/enum → translate in widget layer.

### 6 — Regenerate
```bash
fvm dart run slang
# or:
make slang
```

### 7 — Verify
```bash
fvm flutter analyze <changed files>
```
Confirm no English literals remain in touched files.

## Guardrails
- Add only, never delete or reshape existing keys
- High-quality translations only — ask if term-of-art uncertain
- JSON: valid UTF-8, no trailing commas, 2-space indent
- Preserve `@____SECTION__` markers in every language file
- Do not touch `.g.dart` files
- Multi-variable interpolations → single slang entry with placeholders

## Reference
- `lib/i18n/en.i18n.json`
- `lib/src/shared/extensions/ext_theme.dart` (context.slang extension)
- `lib/src/features/auth/pages/auth_signup_page.dart`
- `lib/src/features/profile/widget/language/v_profile_languages.dart`
