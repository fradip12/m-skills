# Stack: Frontend

Flutter web/mobile application conventions, architecture, and tools.

## Tech

- **Language:** Dart 3.x
- **Flutter Version:** 3.44.0 (locked via FVM)
- **Framework:** Flutter
- **Build:** `flutter build web` / `flutter build apk`
- **Dev Server:** `flutter run -d chrome --web-port 5174`
- **Test:** `flutter_test` (built-in)
- **Lint/format:** `dart format`, `flutter_lints`, `analysis_options.yaml`

## Formatting

- **Indentation:** 2 spaces
- **Trailing commas:** Always (Flutter convention — cleaner diffs)
- **Line length:** 80 characters (tight for readability)
- **Braces:** Always use `{}` even for single-line `if`/`for`
- **Enforced by:** `dart format`, `analysis_options.yaml`, pre-commit hooks

```bash
# Format on save
dart format lib/

# Analyze
flutter analyze
```

## Naming Conventions

### Files
- **Dart files:** snake_case.dart
- **Models:** `<name>_model.dart` (singular nouns)
- **Pages:** `<feature>_page.dart`
- **Components:** `c_<component>.dart` (single widget type)
- **Views:** `v_<section>.dart` (layout section/area)
- **BLoC/Cubit:** `<name>_bloc.dart`, `<name>_state.dart`, `<name>_event.dart`
- **Services:** `<domain>_service.dart`
- **Repositories:** `<domain>_repository.dart`, `<domain>_repository_impl.dart`

### Code
- **Classes:** PascalCase (`UserProfile`, `LoginBloc`)
- **Functions/methods:** camelCase (`getUser()`, `setEmail()`)
- **Variables:** camelCase (`userName`, `isActive`)
- **Constants:** camelCase (prefer `const` over `UPPER_SNAKE_CASE`)
- **Private members:** `_prefixed` (`_controller`, `_cache`)
- **Boolean names:** Always use prefix: `is`, `has`, `can`, `should` (`isActive`, `hasItems`)
- **BLoC Events:** Verb-based, private unions (`_Get`, `_Update`, `_LoginWithSso`)
- **BLoC States:** Private class names (`_Loading`, `_Loaded`, `_Error`)

## Types

- **Nullability:** Sound null safety enabled (strict checks)
- **Type inference:** Use `var` for obvious locals, explicit for public APIs
- **dynamic:** Never use (only at serialization boundaries with documentation)
- **Generics:** Prefer `Result<T>` over `Either<L,R>` for error handling
- **Enums:** Prefer sealed unions (Freezed) over plain enums

## Dart Dot Shorthands (SDK 3.10+)

**Principle:** Omit type names when the compiler already knows the expected type from context.

### Best Use Cases (✅ DO USE)

**1. Enum Assignments**
```dart
// ✅ Clear context from variable type
Status status = .idle;
State state = .loading;
```

**2. Flutter Widget Parameters**
```dart
// ✅ Type known from parameter
Column(
  mainAxisAlignment: .center,      // Instead of MainAxisAlignment.center
  crossAxisAlignment: .start,      // Instead of CrossAxisAlignment.start
  mainAxisSize: .min,              // Instead of MainAxisSize.min
)
```

**3. Named Constructors**
```dart
// ✅ Type known from assignment
EdgeInsets padding = .all(16);           // EdgeInsets.all(16)
BorderRadius radius = .circular(8);      // BorderRadius.circular(8)
```

**4. Switch Statements**
```dart
// ✅ Enum type clear from switch variable
switch (state) {
  case .loading:
    return CircularProgressIndicator();
  case .connected:
    return ContentWidget();
  case .error:
    return ErrorWidget();
}
```

**5. Static Members**
```dart
// ✅ Type known from context
int port = int.parse('8080');
Duration timeout = .zero;                // Duration.zero
DateTime now = .now();                   // DateTime.now()
List<int> empty = .empty();              // List.empty()
```

**6. Return Statements in Typed Functions**
```dart
// ✅ Type known from return type
Future<Status> fetchStatus() async {
  return .loaded;  // Status.loaded
}

Result<UserToken> handleAuth() {
  return .ok(token);  // Result.ok(token)
}
```

### Don't Use (❌ AVOID)

**With `var` (circular inference)**
```dart
// ❌ WRONG — compiler can't infer type
var status = .idle;  // Error: type unknown

// ✅ RIGHT
Status status = .idle;
```

**In Generic Type Arguments**
```dart
// ❌ WRONG
List<.idle> items = [];

// ✅ RIGHT
List<Status> items = [];
Status status = .idle;
```

**When Type is Genuinely Ambiguous**
```dart
// ❌ WRONG — readers shouldn't need to hover to understand
return .fromJson(json);  // Which factory? Which class?

// ✅ RIGHT
return UserResponse.fromJson(json);
```

**Nested Shorthands**
```dart
// ❌ WRONG
print(.center.name);

// ✅ RIGHT
MainAxisAlignment alignment = .center;
print(alignment.name);
```

### Consistency Rule

**Pick a convention and apply uniformly.** Mixing shorthand and full forms creates cognitive dissonance.

```dart
// ❌ INCONSISTENT
Column(
  mainAxisAlignment: .center,         // Shorthand
  crossAxisAlignment: CrossAxisAlignment.start,  // Full form
)

// ✅ CONSISTENT
Column(
  mainAxisAlignment: .center,
  crossAxisAlignment: .start,
)
```

### SDK Requirement

Enable in `pubspec.yaml`:
```yaml
environment:
  sdk: ^3.10.0
```

## Cascade Operator (..)

**Use cascade for multiple method calls on the same object.**

```dart
// ✅ Clean and readable
final controller = TextEditingController()
  ..text = 'Initial'
  ..addListener(() => print('Changed'));

// ✅ Widget tree with multiple properties
Container(
  child: Text('Hello')
    ..style = const TextStyle(fontSize: 16)
    ..overflow = TextOverflow.ellipsis,
)

// ❌ AVOID single cascade (use direct call instead)
controller..dispose();  // Just use: controller.dispose();
```

**Rule:** Use cascade only when chaining 2+ operations. Single call uses direct method.

---

## Widget Naming & Dependency Injection Pattern

**Critical:** Components and views must pull their own BLoC state via `context.read<BLoC>()` or `BlocBuilder`. NO manual state passing down from page.

### c_* (Component) — Single Component Only

**File:** `lib/src/features/auth/widgets/c_email_input_field.dart`

```dart
/// Self-contained component — handles ONE widget type/concept only
class EmailInputField extends StatelessWidget {
  const EmailInputField({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // Pull state directly from BLoC — NO manual prop passing
    return BlocBuilder<LoginFormsCubit, LoginFormsState>(
      builder: (context, state) {
        return TextFormField(
          initialValue: state.email,
          decoration: InputDecoration(
            labelText: 'Email',
            errorText: state.emailError,
          ),
          onChanged: (value) {
            // Push change back to BLoC
            context.read<LoginFormsCubit>().setEmail(value);
          },
        );
      },
    );
  }
}
```

**Key Rules for c_*:**
- ✅ Single responsibility: ONE widget type (`TextFormField`, `Image`, `Button`, etc)
- ✅ Wrap with `BlocBuilder` or `BlocListener` to read state
- ✅ NO manual parameters like `email`, `onEmailChanged` (use BLoC instead)
- ✅ Emit events to BLoC for user actions
- ❌ Do NOT pass BLoC/state manually: `EmailField(email: state.email, onChanged: ...)`
- ❌ Do NOT compose other c_* widgets (that's v_*'s job)

### v_* (View) — Layout Section/Area

**File:** `lib/src/features/auth/widgets/v_login_form.dart`

```dart
/// View: Composes multiple c_* components to form a section of the layout
class LoginFormView extends StatelessWidget {
  const LoginFormView({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    // Pull state for the entire form area
    return BlocBuilder<LoginFormsCubit, LoginFormsState>(
      builder: (context, state) {
        return Column(
          spacing: context.dimens.s,  // ✅ Use theme extension instead of hardcoded value
          children: [
            // Use multiple c_* components (no prop passing)
            const EmailInputField(),
            const PasswordInputField(),
            const PasswordVisibilityToggle(),
            // Submit button with complex logic
            BlocListener<LoginBloc, LoginState>(
              listener: (context, state) {
                if (state is LoginSuccess) {
                  ScaffoldMessenger.of(context).showSnackBar(
                    const SnackBar(content: Text('Login successful')),
                  );
                }
              },
              child: ElevatedButton(
                onPressed: state.isSubmittable
                    ? () => context.read<LoginBloc>().add(
                          LoginEvent.handleCallback(
                            code: state.authCode,
                            state: state.authState,
                          ),
                        )
                    : null,
                child: const Text('Sign In'),
              ),
            ),
          ],
        );
      },
    );
  }
}
```

**Key Rules for v_*:**
- ✅ Composes multiple c_* components + layout logic
- ✅ Represents ONE section/area of a page layout (form, sidebar, header section)
- ✅ Uses `BlocBuilder` to read state for the entire view
- ✅ NO manual parameter passing to c_* (c_* pull their own state)
- ✅ Can contain complex layout logic, spacing, conditional rendering
- ❌ Do NOT construct another v_* inside (views are leaf sections)
- ❌ Do NOT pass state manually down to c_*: `EmailField(email: state.email)`

### *_page (Page) — Layout Orchestrator

**File:** `lib/src/features/auth/pages/login_page.dart`

```dart
@RoutePage()
class LoginPage extends StatelessWidget {
  const LoginPage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sign In')),
      body: SingleChildScrollView(
        child: Padding(
          padding: EdgeInsets.all(context.dimens.s),  // ✅ Use theme extension
          child: Column(
            spacing: context.dimens.m,  // ✅ Use theme extension instead of hardcoded value
            children: [
              // NO state passed manually
              // Components/views pull their own state
              const LoginHeader(),          // v_* or c_*
              const LoginFormView(),        // v_* — form section
              const SignUpPrompt(),         // c_* — single component
            ],
          ),
        ),
      ),
    );
  }
}
```

**Key Rules for *_page:**
- ✅ Assemble layout from v_* and c_*
- ✅ No manual prop passing: `LoginForm(email: state.email, ...)`
- ✅ Let views/components pull their own state
- ✅ Handle page-level concerns: ScaffoldMessenger, navigation
- ❌ Do NOT pass BLoC/state down: `LoginFormView(cubit: cubit, state: state)`

### Folder Structure Example

```
lib/src/features/auth/
├── pages/
│   └── login_page.dart                 # Page: assembles layout
│
├── widgets/
│   ├── c_email_input_field.dart        # Component: just the field
│   ├── c_password_input_field.dart     # Component: just the field
│   ├── c_password_visibility_toggle.dart # Component: toggle button
│   │
│   ├── v_login_form.dart               # View: form section (email + password + button)
│   ├── v_login_header.dart             # View: header section
│   └── v_signup_prompt.dart            # View: signup CTA section
│
└── managers/
    ├── login_bloc.dart                 # Complex: async, repo-dependent
    ├── login_forms_cubit.dart          # Simple: form state only
    └── ...
```

### State Flow Diagram (No Prop Drilling)

```
Page (login_page.dart)
 ├── v_LoginFormView pulls LoginFormsCubit state directly
 │    ├── c_EmailInputField pulls LoginFormsCubit state
 │    ├── c_PasswordInputField pulls LoginFormsCubit state
 │    └── c_PasswordVisibilityToggle pulls LoginFormsCubit state
 │
 ├── v_LoginHeaderView pulls LoginBloc state directly
 │
 └── v_SignUpPromptView (no state needed)
```

**Key:** Each component/view uses `BlocBuilder` or `context.read()` to fetch the state it needs. The page does NOT manually pass state down.

---

## Architecture

### Layers (Clean Architecture)
- **Shared** (`lib/src/shared/`): DI, routing, theme, global components, utilities
- **Data** (`lib/src/data/`): Models, services, repositories, datasources
- **Features** (`lib/src/features/`): BLoC, pages, feature-specific widgets

### State Management

| Scenario | Use Pattern | Example |
|----------|------------|---------|
| Simple UI state (forms, toggles) | **Single State Cubit** | `LoginFormsCubit` — email, password fields |
| Data fetch with loading/error | **Multi State (BLoC)** | `ProfileBloc` — _Initial → _Loading → _Loaded \| _Error |
| Page stays visible, background action | **Multi State with Inner Action** | Update form section while keeping page loaded |
| Frequent/ordered events | **BLoC with Concurrency Control** | `sequential()`, `droppable()`, `restartable()` |

**Rule:** BLoC (complex, repository-dependent) vs Cubit (simple, local only).

### Navigation
- **Framework:** AutoRoute with code generation
- **Initial route:** `/auth` for unauthenticated
- **Nested routes:** Shell router for authenticated layout
- **Route parameters:** Type-safe via AutoRoute

### Data Flow
1. User interaction → BLoC event
2. BLoC → Repository call
3. Repository → Service (API/local storage)
4. Error via `Callbacks.executeWithTryCatch()` → `Result<T>`
5. BLoC matches `Result` → emit new state
6. UI rebuilds via `BlocBuilder`

## Error Handling

- **Strategy:** `Result<T>` sealed class (`Ok<T>` | `Error<T>`) — no exceptions in repositories
- **Callbacks:** `Callbacks.executeWithTryCatch()` with exception handlers
  - `remoteException` — Dio/API errors
  - `localException` — SharedPreferences/Hive errors
  - `repositoryException` — Generic fallback
- **BLoC level:** Pattern match `Result` to emit `_Loaded` or `_Error` state
- **User-facing:** SnackBar for toast, Dialog for blocking errors, Error widget for page-level

### Callbacks Pattern (Centralized Error Handling)

**File:** `lib/src/shared/utils/callbacks.dart`

```dart
import 'package:dio/dio.dart';
import '../models/base_results.dart';
import '../network/api_exception.dart';

/// Handler for converting exceptions to Result<T>
typedef ExceptionHandler<T> = Result<T> Function(Exception e);

class Callbacks {
  Callbacks._();

  /// Universal try/catch wrapper — NO manual try/catch in repositories
  static Future<Result<T>> executeWithTryCatch<T>({
    required Future<T> Function() operation,
    required ExceptionHandler<T> onException,
  }) async {
    try {
      final result = await operation();
      return Result.ok(result);
    } on Exception catch (e) {
      return onException(e);
    }
  }

  /// Handle API/network exceptions (Dio)
  static Result<T> remoteException<T>(Exception e) {
    if (e is DioException) {
      // API server error (400, 401, 403, 500, etc)
      if (e.error is ApiException) {
        return Result.error(e.error! as ApiException);
      }
      // Network error (timeout, no internet, etc)
      return Result.error(
        Exception(e.message ?? 'Network error. Please try again.'),
      );
    }
    return Result.error(e);
  }

  /// Handle local database exceptions
  static Result<T> localException<T>(Exception e) =>
      Result.error(Exception('LocalDB Error: $e'));

  /// Handle generic repository exceptions
  static Result<T> repositoryException<T>(Exception e) => Result.error(e);
}
```

**Key Points:**
- ✅ Centralized error handling — no manual try/catch in repositories
- ✅ Pre-built handlers for different exception types
- ✅ Consistent Result<T> wrapping across all repositories
- ✅ Easy to extend with new handlers
- ❌ Do NOT write try/catch in repositories — use `Callbacks.executeWithTryCatch()`

### Repository Examples (All Using Callbacks)

**Example 1: Remote API Repository**

```dart
@LazySingleton(as: UserRepository)
class UserRepositoryImpl implements UserRepository {
  UserRepositoryImpl(this._userService);

  final UserService _userService;

  @override
  Future<Result<UserResponse>> getMyProfile() {
    return Callbacks.executeWithTryCatch<UserResponse>(
      operation: () async {
        final response = await _userService.getMyProfile();
        if (response.result == null) {
          throw Exception('Profile not found');
        }
        return response.result!;
      },
      onException: Callbacks.remoteException,  // Dio/API errors
    );
  }

  @override
  Future<Result<void>> updateProfile({
    required String fullName,
    required String email,
  }) {
    return Callbacks.executeWithTryCatch<void>(
      operation: () async {
        // Validate before API call
        if (fullName.isEmpty) throw Exception('Name cannot be empty');
        if (email.isEmpty) throw Exception('Email cannot be empty');

        await _userService.updateProfile(
          fullName: fullName,
          email: email,
        );
      },
      onException: Callbacks.remoteException,
    );
  }
}
```

**Example 2: Local Storage Repository**

```dart
@LazySingleton(as: PreferencesRepository)
class PreferencesRepositoryImpl implements PreferencesRepository {
  PreferencesRepositoryImpl(this._localDataSource);

  final LocalDataSource _localDataSource;

  @override
  Future<Result<UserPreferences>> getPreferences() {
    return Callbacks.executeWithTryCatch<UserPreferences>(
      operation: () => _localDataSource.fetchPreferences(),
      onException: Callbacks.localException,  // SharedPreferences/HiveDB errors
    );
  }

  @override
  Future<Result<void>> savePreferences(UserPreferences prefs) {
    return Callbacks.executeWithTryCatch<void>(
      operation: () => _localDataSource.savePreferences(prefs),
      onException: Callbacks.localException,
    );
  }
}
```

**Example 3: Mixed (Remote + Local Fallback)**

```dart
@LazySingleton(as: DashboardRepository)
class DashboardRepositoryImpl implements DashboardRepository {
  DashboardRepositoryImpl(this._remoteService, this._localSource);

  final DashboardService _remoteService;
  final LocalDataSource _localSource;

  @override
  Future<Result<DashboardOverview>> getDashboard() {
    return Callbacks.executeWithTryCatch<DashboardOverview>(
      operation: () async {
        try {
          // Try remote first
          final response = await _remoteService.getDashboard();
          // Cache locally on success
          await _localSource.cacheDashboard(response);
          return response;
        } on DioException {
          // Fallback to local cache on network error
          final cached = await _localSource.getCachedDashboard();
          if (cached != null) {
            return cached;
          }
          rethrow;  // No cache available, propagate error
        }
      },
      onException: Callbacks.remoteException,
    );
  }
}
```

**BLoC: Switch on Result**

```dart
switch (result) {
  case Ok(value): emit(ProfileLoaded(profile: value));
  case Error(e): emit(ProfileError(message: e.toString()));
}
```

## Testing

- **Framework:** `flutter_test` (built-in)
- **Pattern:** group/test, widget tests, golden tests
- **Naming:** Descriptive scenario — `should_return_profile_when_user_exists`
- **Mocking:** `mocktail`, `mockito` for services/repositories
- **Location:** `test/` mirroring `lib/src/` structure
- **Coverage:** Aim for 100% on business logic (repositories, BLoCs)

```bash
flutter test
flutter test --coverage
lcov --list coverage/lcov.info
```

## E2E / Smoke Tests (web)

- **Framework:** Playwright, driving the web build. Covers the web target only — `flutter build apk` is out of scope for these.
- **Location:** `e2e/smoke/`, config at `e2e/playwright.config.ts`
- **Tag:** every smoke test carries `{ tag: '@smoke' }` and names the requirement it covers
- **Driven by:** the `ffrepo-smoke` skill (`.claude/skills/ffrepo-smoke/`)

### Why this needs a convention at all

Flutter web paints into a single `<canvas>` — the HTML renderer was removed in 3.29, so on
3.44 there is no DOM per widget and ordinary selectors find nothing. The only targetable
surface is the **semantics (accessibility) tree**, which Flutter builds on demand.

Two things must be true or every smoke test fails identically:

**1. Semantics forced on**, gated so it never ships to users:

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  if (const bool.fromEnvironment('E2E')) {
    SemanticsBinding.instance.ensureSemantics();
  }
  runApp(const App());
}
```

Run the app for tests with `--dart-define=E2E=true`.

**2. An identifier on every widget a smoke test touches:**

```dart
Semantics(
  identifier: 'signin_submit',   // <feature>_<element>, snake_case
  child: ElevatedButton(onPressed: _submit, child: const Text('Sign in')),
)
```

### Measured DOM behaviour

Verified against a real Flutter 3.44.4 web build — not inferred:

| Dart | Rendered DOM | Target with |
|------|--------------|-------------|
| `Semantics(identifier: 'k')` | `<flt-semantics flt-semantics-identifier="k">` | `getByTestId('k')` |
| `TextField` inside it | nested `<input data-semantics-role="text-field">` | `getByTestId('k').locator('input')` |
| `Text` inside it | nested `<span>` with the text | `toHaveText(...)` |
| any wrapped tappable | wrapper gets `pointer-events: none`; child node is `role="button"` | plain `.click()` — resolves through, no `force` |

The identifier lands on `flt-semantics-identifier`, **not** on `id`. The `id` is an
auto-generated `flt-semantic-node-N` and must never be used as a selector.

Configure this once so no spec spells the attribute out:

```ts
use: { testIdAttribute: 'flt-semantics-identifier' }
```

### Known hazards

- **Boot race.** The semantics tree appears after the first frame. Every spec needs
  `await page.waitForSelector('flt-semantics', { timeout: 30_000 })` before acting.
- **Off-screen nodes.** A semantics node may not exist until its widget scrolls into view.
  Use `scrollIntoViewIfNeeded()` for anything below the fold — this is the most likely
  source of flakes.
- **Browser.** `channel: 'msedge'` uses the system Edge and avoids a browser download.

## Complete Folder Structure

```
lib/
├── main.dart                                 # Entry point → DI init, locale setup
├── app.dart                                  # Root MaterialApp.router + theme
├── i18n/                                     # Localization (Slang)
│   ├── en.i18n.json                          # English translations
│   ├── es.i18n.json                          # Spanish translations
│   ├── strings.g.dart                        # Generated provider + locale setup
│   ├── strings_en.g.dart                     # Generated
│   └── strings_es.g.dart                     # Generated
│
└── src/
    ├── shared/                               # 🔧 SHARED UTILITIES
    │   ├── config/
    │   │   ├── app_module.dart               # DI module (Dio, SecureStorage, etc)
    │   │   ├── app_di.dart                   # GetIt locator + configureDependencies()
    │   │   ├── app_router.dart               # AutoRoute config + route definitions
    │   │   ├── app_config.dart               # Environment variables (envied)
    │   │   └── app_di.config.dart            # Generated by injectable
    │   │
    │   ├── models/
    │   │   ├── base_results.dart             # Result<T> = Ok<T> | Error<T>
    │   │   ├── base_response.dart            # API response wrapper
    │   │   ├── base_error.dart               # Shared error model
    │   │   └── base_pagination.dart          # Pagination wrapper
    │   │
    │   ├── components/
    │   │   ├── displays/                     # Non-interactive widgets
    │   │   │   ├── global_appbar.dart
    │   │   │   └── ...
    │   │   ├── interactive/                  # Interactive widgets
    │   │   │   ├── global_button.dart
    │   │   │   └── ...
    │   │   └── wrapper/                      # Decorators
    │   │       ├── global_dialog_wrapper.dart
    │   │       └── ...
    │   │
    │   ├── extensions/
    │   │   ├── ext_theme.dart                # Theme utilities (context.theme, context.textTheme)
    │   │   ├── ext_dimens.dart               # Spacing/sizing helpers
    │   │   └── ext_converters.dart           # Type conversions
    │   │
    │   ├── network/
    │   │   └── api_client.dart               # Dio + interceptors, singleton
    │   │
    │   ├── utils/
    │   │   ├── u_logger.dart
    │   │   ├── u_validators.dart
    │   │   ├── callbacks.dart                # Centralized error handling
    │   │   └── ...
    │   │
    │   ├── assets/
    │   │   ├── colors.gen.dart               # Generated by flutter_gen
    │   │   └── images.gen.dart               # Generated by flutter_gen
    │   │
    │   └── observers/
    │       └── app_bloc_observer.dart        # Global BLoC event logger
    │
    ├── data/                                 # 📦 DATA LAYER
    │   ├── auth/
    │   │   ├── models/
    │   │   │   └── user_token.dart           # Freezed model with extensions
    │   │   ├── services/
    │   │   │   └── entra_auth_service.dart   # @lazySingleton API/storage ops
    │   │   └── repositories/
    │   │       ├── entra_auth_repository.dart     # Abstract contract
    │   │       └── entra_auth_repository_impl.dart # Implements with @Injectable, uses Callbacks
    │   │
    │   ├── user/
    │   │   ├── models/
    │   │   │   └── user.dart                 # Freezed model + UserX extension
    │   │   ├── services/
    │   │   │   └── user_service.dart         # Retrofit API client
    │   │   └── repositories/
    │   │       └── user_repository_impl.dart # Remote API calls with Callbacks
    │   │
    │   ├── preferences/
    │   │   ├── models/
    │   │   │   └── user_preferences_model.dart
    │   │   ├── services/
    │   │   │   └── preferences_api.dart      # Local storage service
    │   │   └── repositories/
    │   │       └── preferences_repository_impl.dart # Local storage with Callbacks
    │   │
    │   └── [other-domains]/
    │       ├── models/
    │       ├── services/
    │       └── repositories/
    │
    └── features/                             # 🎨 PRESENTATION LAYER
        ├── auth/
        │   ├── managers/
        │   │   ├── login_bloc.dart           # Complex: async, repository-dependent
        │   │   ├── login_event.dart
        │   │   ├── login_state.dart
        │   │   ├── login_forms_cubit.dart    # Simple: local state only (NO repository)
        │   │   └── login_forms_state.dart
        │   ├── pages/
        │   │   └── login_page.dart           # Assembles layout (no state passed down)
        │   └── widgets/
        │       ├── c_email_input_field.dart           # Component: single field widget
        │       ├── c_password_input_field.dart        # Component: single field widget
        │       ├── c_password_visibility_toggle.dart  # Component: toggle button
        │       ├── v_login_form.dart                  # View: form section (email + password + submit)
        │       └── v_login_header.dart                # View: header section
        │
        ├── home/
        │   ├── managers/
        │   │   ├── home_bloc.dart
        │   │   ├── home_event.dart
        │   │   └── home_state.dart
        │   ├── pages/
        │   │   └── home_page.dart
        │   └── widgets/
        │       └── ...
        │
        └── [other-features]/
            ├── managers/
            ├── pages/
            └── widgets/
```

## Pubspec

Key dependencies (locked versions):
```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_bloc: ^9.0.0
  freezed_annotation: ^2.4.4
  injectable: ^2.5.0
  get_it: ^8.0.3
  auto_route: ^9.2.2
  dio: ^5.7.0
  retrofit: ^4.4.2
  slang: ^3.x.x
  slang_flutter: ^3.x.x
  flutter_secure_storage: ^9.2.4
  shared_preferences: ^2.3.5
  talker_flutter: ^4.x.x

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.14
  freezed: ^2.5.7
  injectable_generator: ^2.5.0
  auto_route_generator: ^9.0.0
  retrofit_generator: ^8.0.0
  slang_build_runner: ^3.x.x
```

## Code Generation

Order matters — run after changes:
```bash
# 1. Localization (Slang) — ALWAYS first
flutter pub run slang

# 2. DI, Routes, Freezed, Retrofit (build_runner)
flutter pub run build_runner build --delete-conflicting-outputs

# 3. Assets (flutter_gen)
flutter pub run flutter_gen_runner
```

**After changes to:**
- `.i18n.json` files → run step 1
- Models, Services, Repositories, BLoC → run step 2
- Asset files (images, colors, fonts) → run step 3

## Dependency Injection

- **Framework:** GetIt + Injectable (code generation)
- **Registration:** `@lazySingleton`, `@injectable` decorators
- **Module:** `AppModules` for shared singletons (Dio, SecureStorage, Logger)
- **Initialization:** `configureDependencies()` in `main()`
- **Usage:** `context.read<BLoC>()`, `locator<Service>()`

## Localization

- **Framework:** Slang (auto-generated from JSON)
- **Files:** `lib/i18n/en.i18n.json`, `lib/i18n/es.i18n.json`
- **Generated:** `lib/i18n/strings.g.dart` (auto by build_runner)
- **Usage:** `context.strings.auth.login_title`
- **Init:** `LocaleSettings.useDeviceLocale()` in `main()`

## Storage

- **Secure (credentials/tokens):** `FlutterSecureStorage` — encrypted per platform
- **Simple (preferences):** `SharedPreferences` — key-value store
- **Complex (cache):** Hive — embedded database

## Models & Extensions

- **Freezed:** `@freezed` classes for immutable data with JSON serialization
- **Defaults:** Always use `@Default(value)` for fields
- **Extensions:** Computed properties as model extensions, NOT in UI/BLoC/Repository
  ```dart
  extension UserX on User {
    String get fullName => '$firstName $lastName';
  }
  ```

## Code Style Guide Rules

### Error-Level Rules (MUST)

| Rule | Description | Example |
|------|-------------|---------|
| avoid_empty_else | Don't use empty `else` blocks | ❌ `if (ok) doThing(); else {}` |
| avoid_print | Use a logger instead of `print` | ✅ `logger.i('Message');` |
| avoid_types_as_parameter_names | Avoid naming parameters with Dart types | ❌ `void print(String String) {}` |
| comment_references | Use `[` and `]` for inline code references in docs | ✅ `/// Calls [fetchData].` |
| empty_statements | Avoid stray semicolons after conditionals | ❌ `if (ok);` |
| hash_and_equals | Always override both `==` and `hashCode` | ✅ Use Freezed or implement both |
| no_duplicate_case_values | Don't repeat `case` values in a `switch` | ❌ Two identical cases |
| use_key_in_widget_constructors | Widgets must define a `Key` parameter | ✅ `const MyWidget({Key? key})` |

### Style-Level Rules (Enforce)

| Rule | Description | Example |
|------|-------------|---------|
| always_declare_return_types | Explicitly define return types for functions | ✅ `String greet() => 'Hi';` |
| always_put_required_named_parameters_first | Place required named parameters before optional | ✅ `void login({required email, ...})` |
| annotate_overrides | Mark overridden methods with `@override` | ✅ `@override void initState() {}` |
| avoid_function_literals_in_foreach_calls | Use `for` loops over `forEach` with closures | ✅ `for (var item in list) {}` |
| avoid_init_to_null | Don't assign `= null` explicitly | ✅ `String? name;` |
| avoid_null_checks_in_equality_operators | Avoid redundant `== null` inside `==` | ✅ `if (x == other.x)` |
| avoid_redundant_argument_values | Don't pass default values explicitly | ❌ `Icon(Icons.home, color: Colors.black)` |
| cascade_invocations | Use cascading (`..`) for multiple calls | ✅ `controller..play()..setVolume(1.0);` |
| constant_identifier_names | Use `ALL_CAPS` for constants | ✅ `const MAX_RETRY = 3;` |
| curly_braces_in_flow_control_structures | Always use `{}` even for single-line `if` | ✅ `if (x) { doThing(); }` |
| directives_ordering | Order imports: Dart → Packages → Local | ✅ `import 'dart:io'; import 'package:...'; import '../...';` |
| empty_catches | Avoid silent catches; log or handle | ✅ `catch (e) { logger.e(e); }` |
| leading_newlines_in_multiline_strings | Avoid unnecessary leading newlines | Clean multiline strings |
| no_literal_bool_comparisons | Don't compare booleans to `true`/`false` | ✅ `if (isReady)` not `if (isReady == true)` |
| prefer_contains | Use `.contains()` instead of `indexOf() != -1` | ✅ `if (list.contains(x))` |
| prefer_final_fields | Make fields `final` unless reassigned | ✅ `final String name;` |
| prefer_int_literals | Use integer literals when possible | ✅ `const Duration(seconds: 2)` |
| prefer_relative_imports | Use relative imports for local files | ✅ `import '../core/utils.dart';` |
| require_trailing_commas | Use trailing commas for cleaner diffs | ✅ Flutter widget tree formatting |
| unawaited_futures | Explicitly mark unawaited futures | ✅ `unawaited(doSomething());` |

### Avoids

- ❌ **`print()`** → Use logger instead
- ❌ **`is` type-checking** → Use pattern matching (switch)
- ❌ **`part of`** → Use barrel files instead
- ❌ **`_` prefix for constants** → Use `UPPER_SNAKE_CASE`
- ❌ **Empty `else` blocks** → Remove them
- ❌ **Commented-out code** → Delete it
- ❌ **TODO without issue reference** → Use `// TODO PRJ-123`
- ❌ **Multiple declarations per line** → One variable per line
- ❌ **Unnecessary containers** → Use `Padding` or `SizedBox` directly
- ❌ **SizedBox for spacing in Column/Row** → Use `spacing` parameter or `Spacer()` instead

```dart
// ❌ WRONG — SizedBox as spacer
Column(
  children: [
    Text('Item 1'),
    SizedBox(height: 16),
    Text('Item 2'),
  ],
)

// ✅ RIGHT — Use spacing parameter (Dart 3.10+)
Column(
  spacing: 16,
  children: [
    Text('Item 1'),
    Text('Item 2'),
  ],
)

// ✅ RIGHT (fallback) — Use Spacer for flexible spacing
Column(
  children: [
    Text('Item 1'),
    Spacer(),
    Text('Item 2'),
  ],
)
```

## Global Components (Shared UI)

**Location:** `lib/src/shared/components/`

**Structure:**
```
components/
├── displays/                      # Non-interactive widgets
│   ├── global_appbar.dart
│   ├── global_header.dart
│   └── ...
├── interactive/                   # Interactive widgets
│   ├── global_button.dart
│   ├── global_input_field.dart
│   └── ...
└── wrapper/                       # Decorators & wrappers
    ├── global_dialog_wrapper.dart
    ├── global_bottom_sheet_wrapper.dart
    └── ...
```

**Naming Convention:**
- **`global_*`** prefix for global components (reused across features)
- **`c_*`** prefix for component implementations (if component logic is complex)
- **`v_*`** prefix for views (if combining multiple global components)

**Example:**
```dart
// lib/src/shared/components/displays/global_appbar.dart
class GlobalAppBar extends StatelessWidget {
  const GlobalAppBar({
    Key? key,
    required this.title,
    this.onBackPressed,
  }) : super(key: key);

  final String title;
  final VoidCallback? onBackPressed;

  @override
  Widget build(BuildContext context) {
    return AppBar(
      title: Text(title),
      titleSpacing: context.dimens.s,  // ✅ Use theme extension
      leading: onBackPressed != null
          ? IconButton(
              icon: const Icon(Icons.arrow_back),
              onPressed: onBackPressed,
              padding: EdgeInsets.all(context.dimens.xs),  // ✅ Use theme extension
            )
          : null,
    );
  }
}
```

**Usage in Features:**
```dart
// Feature page uses global component
class MyFeaturePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: const GlobalAppBar(title: 'My Feature'),
      body: Column(
        spacing: context.dimens.s,  // ✅ Use theme extension instead of hardcoded value
        children: [
          const GlobalButton(label: 'Click me'),
          // ... more content
        ],
      ),
    );
  }
}
```

## Widgets

- **c_* (Component):** Single widget type only (field, button, image)
  - Uses `BlocBuilder` to read state directly
  - No manual parameters passed from page
  - Example: `c_email_input_field.dart`

- **v_* (View):** Layout section/area composed of multiple c_*
  - Represents one section of the page
  - No prop drilling to c_* (c_* pull own state)
  - Example: `v_login_form.dart` (email + password + submit)

- ***_page:** Orchestrates v_* and c_*, no state passed down
  - Example: `login_page.dart`

## Detected Patterns

*Maintained by the develop phase.*

- All repositories use `Callbacks.executeWithTryCatch()` for error handling
- No manual try/catch in repositories
- c_* components pull their own BLoC state via `BlocBuilder`
- Models use extensions for computed properties
- Result<T> pattern (Ok/Error) for all async operations
- Freezed models with @Default for all required fields
- Global components prefixed with `global_*` for reusability
- Code style enforced by `dart format`, `flutter_lints`, and `analysis_options.yaml`

