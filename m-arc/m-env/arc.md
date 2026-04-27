# m-env — Env Variable Provisioner

> Module: `config/runtime` | Scope: `sentec-membershipguest-app`
> Permit: `[Edit, Write, Bash, Read]`

Add a compile-time environment variable to the app via `envied` with obfuscation. Appends to `.env`, registers in `app_env.dart`, and triggers code generation.

## Inputs Required

| # | Field | Detail |
|---|-------|--------|
| 1 | `VAR_NAME` | `SCREAMING_SNAKE_CASE` — exact `.env` key |
| 2 | Value | Actual secret. Never echo back. |
| 3 | Obfuscate | Default `true`. Set `false` only on explicit request. |
| 4 | Type | Default `String`. Others: `int`, `double`, `bool`. |

Dart field name = camelCase of key. Acronym rules: `URL→Url`, `ID→Id`, `API→Api`, `WSS→Wss`.

**`varName:` must be character-for-character identical to the `.env` key.**

## Protocol

### Step 1 — Append `.env`
```bash
printf '\n%s=%s\n' 'NEW_KEY' '<value>' >> .env
```
If key already exists → stop and ask. Never overwrite silently.

### Step 2 — Register in `app_env.dart`
Add inside `abstract class Env { ... }`:
```dart
@EnviedField(varName: 'NEW_KEY', obfuscate: true)
static final String newKey = _Env.newKey;
```
For non-String:
```dart
@EnviedField(varName: 'FEATURE_FLAG_X', obfuscate: true)
static final bool featureFlagX = _Env.featureFlagX;

@EnviedField(varName: 'MAX_RETRIES', obfuscate: true)
static final int maxRetries = _Env.maxRetries;
```

### Step 3 — Run codegen
```bash
make generate
# fallback:
fvm flutter pub run build_runner build --delete-conflicting-outputs
```
Do NOT hand-edit `app_env.g.dart`.

### Step 4 — Verify
```bash
fvm flutter analyze lib/src/shared/config/app_env.dart
```

### Step 5 — Gitignore audit
- `.env` must be in `.gitignore` — flag if not.
- `app_env.g.dart` must be in `.gitignore` — flag if not. Do not commit.

## Usage
```dart
import 'package:<pkg>/src/shared/config/app_env.dart';
final key = Env.newKey;
```

## Guardrails
- Never overwrite existing `.env` key
- Never echo the secret value
- `varName:` = exact `.env` key, no abbreviation
- Obfuscation default: `true`
- Do not hand-write generated files
- If variable differs per env (dev/staging/prod) → remind about build flavors + multiple `.env.<env>` files

## Reference
- `lib/src/shared/config/app_env.dart`
- https://pub.dev/packages/envied
