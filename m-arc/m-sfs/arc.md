# m-sfs — Sentec Feature Scaffold

> Module: `scaffold/project` | Scope: `sentec-membershipguest-app`
> Permit: `[Write, Bash]`

Scaffold a new Clean-Architecture feature in `sentec-membershipguest-app`, mirroring the `chat` feature layout.

## Inputs

Ask for `feature_name` in `snake_case`. Derive `snake_case`, `PascalCase`, `camelCase`.

## Folder Structure

```
lib/src/data/<feature>/
├── models/
├── repositories/<feature>_repository.dart
└── services/<feature>_service.dart

lib/src/features/<feature>/
├── managers/<feature>_bloc.dart, _event.dart, _state.dart
├── pages/<feature>_page.dart
└── widgets/c_<feature>_placeholder.dart
```

## Templates

### Service
```dart
import 'package:dio/dio.dart';
import 'package:injectable/injectable.dart';
import 'package:retrofit/retrofit.dart';
import '../../../shared/models/base_response.dart';
part '<feature>_service.g.dart';

@lazySingleton @RestApi()
abstract class <Feature>Service {
  @factoryMethod
  factory <Feature>Service(@Named('apiClient') Dio dio) = _<Feature>Service;
}
```

### Repository
```dart
import 'package:injectable/injectable.dart';
import '../../../shared/models/base_results.dart';
import '../../../shared/utils/u_callbacks.dart';
import '../services/<feature>_service.dart';

abstract class <Feature>Repository {}

@LazySingleton(as: <Feature>Repository)
class <Feature>RepositoryImpl implements <Feature>Repository {
  <Feature>RepositoryImpl(this._service);
  // ignore: unused_field
  final <Feature>Service _service;
}
```

### BLoC
```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:injectable/injectable.dart';
import '../../../data/<feature>/repositories/<feature>_repository.dart';
import '../../../shared/models/base_results.dart';

part '<feature>_event.dart';
part '<feature>_state.dart';
part '<feature>_bloc.freezed.dart';

@injectable
class <Feature>Bloc extends Bloc<<Feature>Event, <Feature>State> {
  <Feature>Bloc(this._repository) : super(const _Initial()) {
    on<_Get>((event, emit) async { emit(const _Loading()); });
  }
  // ignore: unused_field
  final <Feature>Repository _repository;
}
```

### Event
```dart
part of '<feature>_bloc.dart';
@freezed abstract class <Feature>Event with _$<Feature>Event {
  const factory <Feature>Event.get() = _Get;
}
```

### State
```dart
part of '<feature>_bloc.dart';
@freezed abstract class <Feature>State with _$<Feature>State {
  const factory <Feature>State.initial() = _Initial;
  const factory <Feature>State.loading() = _Loading;
  const factory <Feature>State.error([Exception? exception]) = _Error;
  const factory <Feature>State.loaded({@Default(<dynamic>[]) List<dynamic> data}) = _Loaded;
}
```

### Page
```dart
import 'package:auto_route/auto_route.dart';
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import '../../../shared/config/app_di.dart';
import '../managers/<feature>_bloc.dart';
import '../widgets/c_<feature>_placeholder.dart';

@RoutePage()
class <Feature>Page extends StatelessWidget {
  const <Feature>Page({super.key});
  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => locator<<Feature>Bloc>()..add(const <Feature>Event.get()),
      child: Scaffold(
        appBar: AppBar(title: const Text('<Feature>')),
        body: BlocBuilder<<Feature>Bloc, <Feature>State>(
          builder: (context, state) => state.map(
            initial: (_) => const <Feature>Placeholder(),
            loading: (_) => const Center(child: CircularProgressIndicator()),
            loaded: (_) => const <Feature>Placeholder(),
            error: (s) => Center(child: Text('Error: \${s.exception}')),
          ),
        ),
      ),
    );
  }
}
```

### Placeholder
```dart
import 'package:flutter/material.dart';
class <Feature>Placeholder extends StatelessWidget {
  const <Feature>Placeholder({super.key});
  @override Widget build(BuildContext context) =>
      const Center(child: Text('<Feature> — coming soon'));
}
```

## Post-Generation
1. `make generate`
2. Register route in `lib/src/shared/config/app_router.dart`
3. Do not create `.g.dart` / `.freezed.dart`

## Guardrails
- Never overwrite existing files
- No speculative business logic
- CLAUDE.md conventions: `v_` layout, `c_` atoms, `u_` utils, `Result<T>` repos
