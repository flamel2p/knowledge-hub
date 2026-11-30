---
title: Flutter - Riverpod 3 Migration & Patterns
aliases: [Riverpod 3, Riverpod migration, Riverpod 2 to 3, Notifier, AsyncNotifier, riverpod_generator, riverpod_lint, ProviderException, automatic retry Riverpod, legacy providers, StateNotifierProvider legacy, Riverpod mutations, offline persistence Riverpod]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/riverpod, topic/state-management, lang/dart]
status: draft
created: 2026-11-30
updated: 2026-11-30
version_checked: "Riverpod 3.0 (2025-09-10) → flutter_riverpod 3.4.x / hooks_riverpod 3.3.x · riverpod_annotation 4.0 · Flutter 3.50 — 2026-11"
parent: "[[Flutter]]"
related: ["[[Flutter - State Management]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Flutter - Testing]]", "[[Dart - Code Generation with build_runner, freezed & json_serializable]]", "[[Flutter - Offline Storage & Sync]]", "[[Flutter - Migrating to 3.50 & Standalone Material Packages]]"]
---

# Flutter - Riverpod 3 Migration & Patterns

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> **Riverpod 3** (stable since 2025-09) unifies the API around **`Notifier`/`AsyncNotifier`** and functional providers, and moves `StateProvider`, `StateNotifierProvider` and `ChangeNotifierProvider` to a **`legacy` import**.
> - **Automatic retry** for providers that fail during initialization.
> - **Pauses listeners** of off-screen widgets.
> - **`ProviderException`** wraps errors on imperative reads.
> - **Experimental offline persistence and mutations**.
>
> **Migration path**:
> 1. upgrade packages;
> 2. run `riverpod_lint`/`dart fix` rules;
> 3. switch legacy providers to `Notifier`;
> 4. handle `ProviderException`;
> 5. review lifecycle changes (auto-dispose, retry) with tests.
>
> Upgrade carefully: the official notes warn about subtle lifecycle changes.

## Concept
| Area | Riverpod 2.x | Riverpod 3 |
|---|---|---|
| Mutable state | `StateNotifierProvider`, `StateProvider` | `NotifierProvider` / `@riverpod class` (legacy import for old ones) |
| Async state | `FutureProvider`, `AsyncNotifier` | Same, plus automatic retry on init failure |
| Errors on `ref.read` | Original exception rethrown | `ProviderException` wrapping original |
| Off-screen widgets | Listeners active | Paused automatically |
| Codegen | `riverpod_generator` 2.x | `riverpod_annotation` 4.x / generator updated |
| Offline/mutations | Manual | Experimental built-in support |

**Provider choice (Riverpod 3)**:

| Need | Use |
|---|---|
| Computed/derived value | `@riverpod` function (`Provider`) |
| Async fetch (Supabase query) | `@riverpod Future<T>` function or `AsyncNotifier` with methods |
| Mutable UI/app state with methods | `@riverpod class X extends _$X` (`Notifier`) |
| Streams (Realtime) | `@riverpod Stream<T>` |
| Parameters (id, tenant) | Function/notifier arguments (family) |

## How It Works
```mermaid
flowchart LR
  UP["pubspec: flutter_riverpod 3.x, riverpod_annotation 4.x, generator, lint"] --> FIX["dart fix / riverpod_lint migrations"]
  FIX --> LEG["Replace legacy StateNotifier/StateProvider with Notifier"]
  LEG --> ERR["Update error handling (ProviderException, AsyncValue)"]
  ERR --> LIFE["Review retry/pause/auto-dispose behaviour in tests"]
  LIFE --> SHIP["Staged release + crash monitoring"]
```

## Practical Usage
**Dependencies**:
```yaml
dependencies:
  flutter_riverpod: ^3.4.0
  riverpod_annotation: ^4.0.0
dev_dependencies:
  riverpod_generator: ^4.0.0     # check pub.dev for the version matching riverpod_annotation
  build_runner: ^2.4.0
  riverpod_lint: ^3.0.0
```
**Before (2.x StateNotifier) → after (3.x Notifier)**:
```dart
// before
class CartNotifier extends StateNotifier<List<CartItem>> {
  CartNotifier() : super([]);
  void add(CartItem i) => state = [...state, i];
}
final cartProvider = StateNotifierProvider<CartNotifier, List<CartItem>>((ref) => CartNotifier());

// after (codegen)
@riverpod
class Cart extends _$Cart {
  @override
  List<CartItem> build() => [];
  void add(CartItem i) => state = [...state, i];
  int get totalCents => state.fold(0, (s, i) => s + i.priceCents * i.qty);
}
```
**Async data with Supabase + parameter**:
```dart
@riverpod
Future<List<Order>> recentOrders(Ref ref, String tenantId) async {
  final rows = await Supabase.instance.client.from('orders')
      .select('id,status,total_cents,created_at')
      .eq('tenant_id', tenantId).order('created_at', ascending: false).limit(20);
  return rows.map(Order.fromJson).toList();
}

// UI
final orders = ref.watch(recentOrdersProvider(tenantId));
return switch (orders) {
  AsyncData(:final value) => OrderList(value),
  AsyncError(:final error) => ErrorView(error),
  _ => const LoadingView(),
};
```
**Mutations in an AsyncNotifier** (optimistic update + rollback):
```dart
@riverpod
class Bookings extends _$Bookings {
  @override
  Future<List<Booking>> build(String outletId) => repo.list(outletId);

  Future<void> cancel(String id) async {
    final previous = state;
    state = AsyncData([...?state.value?.where((b) => b.id != id)]);
    try { await repo.cancel(id); } catch (e, st) { state = previous; Error.throwWithStackTrace(e, st); }
  }
}
```
**Handling `ProviderException` on imperative reads**:
```dart
try {
  final user = await ref.read(currentUserProvider.future);
} on ProviderException catch (e) {
  final cause = e.exception;            // original error (verify property name in your version)
  showError(cause);
}
```
**Controlling retry** (avoid retrying non-transient errors):
```dart
ProviderScope(
  retry: (retryCount, error) => error is AuthException || retryCount > 3 ? null : Duration(seconds: 1 << retryCount),
  child: const App(),
);
```
**Wrong way**:
```text
❌ Keeping legacy StateNotifierProvider everywhere "because it works" → stuck on legacy API, harder upgrades
❌ catch (e) is MyException after ref.read in 3.x                    → never matches; error is wrapped
❌ Infinite retries on 401/permission errors                          → hammering the backend, battery drain
❌ Business logic inside widgets instead of notifiers                 → untestable state
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Codegen (`@riverpod`) for all new providers | New code | Mixing styles randomly |
| Repository layer injected via providers | Data access | Supabase calls in widgets |
| `AsyncValue` pattern matching in UI | Async screens | Manual loading booleans |
| Custom retry policy (transient errors only) | Network calls | Default retry for auth/validation errors |
| Overrides in tests (`ProviderContainer(overrides: …)`) | Unit/widget tests | Hitting real backends ([[Flutter - Testing]]) |
| Incremental migration per feature | Large apps | Big-bang rewrite |

## Performance & Trade-offs
- **Paused listeners** reduce work for off-screen widgets, but code relying on background updates of hidden screens must move to explicit providers that stay alive (`keepAlive`).
- **Automatic retry** improves resilience on flaky mobile networks, but can mask failures and add load. Tune per error type.
- **Codegen** adds build_runner steps. Keep generation fast with targeted builders ([[Dart - Code Generation with build_runner, freezed & json_serializable]]).
- **Offline persistence (experimental)**: useful for caching provider state, but don't replace a proper local DB/sync design for critical data yet ([[Flutter - Offline Storage & Sync]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Sequence with other upgrades**: do Riverpod 3 as its own commit/PR within the Flutter 3.50 maintenance release, after toolchain and before UI package migrations ([[Flutter - Migrating to 3.50 & Standalone Material Packages]]).
> - **Supabase auth state**: expose `onAuthStateChange` as a stream provider, and make data providers depend on it so they reset on sign-out ([[Flutter - Supabase Integration, Auth & Realtime]]).
> - **Starter template**: update your Flutter starter to Riverpod 3 codegen patterns first, so new client apps start current.

- Enable `riverpod_lint` in `analysis_options.yaml` to catch misuse early.
- Use `ref.listen` for side effects (snackbars, navigation), not `ref.watch`.
- Keep providers small and composable. Avoid god-notifiers.
- Test retry/error paths explicitly after migration.

## Version Notes
| Version | Released | Change |
|---|---|---|
| Riverpod 2.0 | 2022 | `Notifier`/`AsyncNotifier`, codegen |
| **Riverpod 3.0** | 2025-09-10 | Legacy providers moved, automatic retry, paused listeners, `ProviderException`, experimental offline/mutations |
| flutter_riverpod 3.4.x | 2026 | Current line at writing |
| riverpod_annotation 4.0 | 2026 | Current codegen annotations |

> [!warning] Unverified — check before relying on this
> The `ProviderScope(retry:)` signature, the `ProviderException` property names, matching riverpod_generator/lint versions, and the status of offline persistence/mutations weren't verified against current docs. Read https://riverpod.dev/docs/3.0_migration.

## Critical Issues & Gotchas
> [!danger] Subtle lifecycle changes break behaviour silently
> Paused listeners, automatic retries and changed disposal timing can alter when data reloads, when side effects run, or whether errors surface. Examples: duplicate API calls, missing refresh after resume, error screens never shown. Cover critical flows (auth, checkout, sync) with tests before and after migrating, and roll out in stages with crash monitoring ([[Flutter - Crash Reporting & Analytics with Sentry & Firebase]]).

> [!danger] Wrapped exceptions bypass error handling
> Code catching specific exception types after `ref.read(provider.future)` stops matching because errors arrive wrapped in `ProviderException`. Auth or payment errors then fall into generic handlers, or go unhandled. Search the codebase for these patterns, and unwrap explicitly during migration.

- **Legacy import** keeps old providers compiling. Don't let it become permanent.
- **Family parameters** must have stable equality (use primitives/freezed classes).
- **Global singletons** outside Riverpod defeat testing and overrides.
- **Generated files** must be regenerated after upgrading generator versions.

## Related
- [[Flutter]]
- [[Flutter - State Management]] — choosing state management approaches
- [[Flutter - Supabase Integration, Auth & Realtime]] — async data and auth providers
- [[Flutter - Testing]] — provider overrides in tests
- [[Dart - Code Generation with build_runner, freezed & json_serializable]] — codegen pipeline
- [[Flutter - Offline Storage & Sync]] — offline data beyond provider caching

## References
- https://riverpod.dev/docs/whats_new
- https://riverpod.dev/docs/3.0_migration
- https://pub.dev/packages/flutter_riverpod/changelog
- https://pub.dev/packages/riverpod_annotation/changelog
- https://pub.dev/packages/riverpod_lint
