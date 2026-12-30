---
title: "Flutter - Code Generation with Freezed, json_serializable & build_runner"
aliases: [Freezed, json_serializable, build_runner, Dart codegen]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/codegen, lang/dart]
status: draft
created: 2026-12-29
updated: 2026-12-30
version_checked: "freezed 4.0.3 · freezed_annotation 3.1.0 · json_serializable 6.15.2 · json_annotation 4.12.0 · build_runner 2.17.2 (pub.dev, 2026-12-30)"
parent: "[[Flutter]]"
related: ["[[Dart - Type System, Null Safety & Mixins]]", "[[Flutter - State Management]]", "[[Flutter - Riverpod 3 Migration & Patterns]]"]
---

# Flutter - Code Generation with Freezed, json_serializable & build_runner

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> `build_runner` runs generators; `json_serializable` writes `fromJson`/`toJson`; Freezed adds value equality, `copyWith` and sealed unions. Generated code only checks shape at runtime, so treat every decode of external data as something that can throw.

## Concept
- Dart has no runtime reflection in Flutter AOT builds (`dart:mirrors` is unavailable), so serialization is generated at build time.
- Three layers:

| Package | Role | Dependency type |
|---|---|---|
| `freezed_annotation`, `json_annotation` | Annotations used in source | `dependencies` |
| `freezed`, `json_serializable` | Generators | `dev_dependencies` |
| `build_runner` | Orchestrates builders, caches incremental output | `dev_dependencies` |

- Outputs: `x.freezed.dart` (Freezed) and `x.g.dart` (JSON, Riverpod, Drift and others), joined to the source by `part` directives.
- Dart 3 already gives `sealed` classes, pattern matching and records; Dart 3.13 adds stable primary constructors. Freezed is now mainly for `copyWith`, `==`/`hashCode` and JSON unions.

## How It Works
1. `build_runner` scans the package for inputs matching each builder.
2. Builders are compiled (AOT by default since build_runner 2.14, JIT fallback when a builder uses `dart:mirrors`).
3. The analyzer resolves annotated classes; each builder emits its part file.
4. A dependency graph is cached, so the next run only rebuilds affected outputs.
5. `watch` keeps the process alive and rebuilds on save.

```mermaid
flowchart LR
  S[order.dart + annotations] --> BR[build_runner]
  BR --> F[order.freezed.dart]
  BR --> G[order.g.dart]
  F --> C[Dart compiler]
  G --> C
```

## Practical Usage
Setup:

```bash
flutter pub add freezed_annotation json_annotation
flutter pub add --dev build_runner freezed json_serializable
dart run build_runner build      # one-off
dart run build_runner watch      # during development
dart run build_runner clean      # when the cache looks wrong
```

Model (Freezed 3+ requires `abstract`, `sealed`, or a manual `_$Class` implementation):

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'order.freezed.dart';
part 'order.g.dart';

@freezed
abstract class Order with _$Order {
  const factory Order({
    required String id,
    @JsonKey(name: 'total_sen') required int totalSen,
    @Default(OrderStatus.pending)
    @JsonKey(unknownEnumValue: OrderStatus.unknown)
    OrderStatus status,
    DateTime? paidAt,
  }) = _Order;

  factory Order.fromJson(Map<String, dynamic> json) => _$OrderFromJson(json);
}

enum OrderStatus { pending, paid, cancelled, unknown }
```

Sealed union with exhaustive matching (`map`/`when` were removed in 3.0 and restored in 3.1; prefer Dart `switch`):

```dart
@Freezed(unionKey: 'type')
sealed class PaymentResult with _$PaymentResult {
  const factory PaymentResult.success(String receiptId) = PaymentSuccess;
  const factory PaymentResult.failed(String code) = PaymentFailed;

  factory PaymentResult.fromJson(Map<String, dynamic> json) =>
      _$PaymentResultFromJson(json);
}

String label(PaymentResult r) => switch (r) {
  PaymentSuccess(:final receiptId) => 'Paid $receiptId',
  PaymentFailed(:final code) => 'Failed $code',
};
```

Package-wide options in `build.yaml` (snake_case APIs such as [[Supabase]] rows). The file applies only to the package that contains it; in a multi-package repo each package needs its own:

```yaml
targets:
  $default:
    builders:
      json_serializable:
        options:
          field_rename: snake
          explicit_to_json: true
          checked: true
```

- `field_rename: snake` applies to every JSON class in the package, unions included; override one field with `@JsonKey(name: ...)`.
- `checked: true` turns a bare cast failure into `CheckedFromJsonException` naming the key.
- `explicit_to_json: true` makes nested objects call `toJson()` instead of being stored as instances.

Common wrong way:

```dart
// Unchecked decode at the call site: throws far from the cause
final orders = (res as List).map((e) => Order.fromJson(e)).toList();
```

Better: decode inside the repository, catch there, and report through the shared error logger (`logWarning` here) with the table name and error type, never the row values:

```dart
List<Order> decodeOrders(List<Map<String, dynamic>> rows) {
  try {
    return rows.map(Order.fromJson).toList();
  } catch (e) {
    logWarning('orders:decode', e.runtimeType.toString());
    rethrow;
  }
}
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| DTO in `data/`, domain model separate | API shape differs from UI needs | UI widgets reading raw `Map<String, dynamic>` |
| Store money as `int` sen | Any currency field | `double` for totals |
| `unknownEnumValue` on server enums | Backend can add values before app updates | Crash on an old app after a new status ships |
| Sealed union for UI/result states | Loading, data, error variants | Several nullable fields and booleans |
| Plain Dart class | Tiny value used once | Freezed on every class "for consistency" |
| `JsonConverter` for custom types | Decimal, `Duration`, enums with codes | Hand-editing generated files |

## Performance & Trade-offs
- **Build time** grows with annotated files and analyzer work. Scope builders with `generate_for` in `build.yaml`:

```yaml
targets:
  $default:
    builders:
      freezed:
        generate_for: [lib/**/data/*.dart, lib/**/domain/*.dart]
      json_serializable:
        generate_for: [lib/**/data/*.dart, lib/**/domain/*.dart]
```

  These globs are an allow-list, matched on the file's direct parent folder. An annotated file outside them gets no output, so the package stops compiling. Every Freezed class with `fromJson` must match **both** lists. Merge this with the `options` block above; one `build.yaml` holds both.

- **Commit generated files or not:**

| Choice | Gain | Cost |
|---|---|---|
| Commit | Fresh clone builds immediately, diffs show schema changes | Noisy PRs, merge conflicts |
| Ignore | Clean diffs | Every CI/dev machine must run `build_runner` first |

- **Runtime:** generated code is plain Dart, no reflection, tree-shakeable. Large list decoding still blocks the UI isolate; move multi-MB parsing to `Isolate.run`.
- **Pub workspaces:** `dart run build_runner build --workspace` builds every package in the workspace (flag added in 2.11).

## Tips & Reminders
> [!tip]
> - **In ZP's stack:** keep [[Supabase]] row DTOs in `data/` with `field_rename: snake`, so column renames surface in one place.
> - Local pre-merge check when generated files are committed: `dart run build_runner build --only-check` (2.16+). It writes nothing and exits non-zero if any output is missing or stale. `git diff --exit-code` alone ignores **untracked** files, so it passes when a new generated file was never added; on older versions, build and then require empty `git status --porcelain`.
> - Add `"**/*.g.dart"` and `"**/*.freezed.dart"` to `analyzer.exclude` in `analysis_options.yaml` to quiet lints.
> - Upgrade `freezed`, `json_serializable`, `riverpod_generator` and `drift_dev` together: all four depend on `analyzer`, so one lagging package blocks version solving.
> - Test one real captured JSON fixture per DTO, including nulls and an unknown enum value.

## Version Notes
| Version | Change |
|---|---|
| Freezed 3.x | `map`/`when` removed in 3.0, restored in 3.1; classes must be `abstract`, `sealed` or implement `_$Class`; mixed/normal-constructor classes supported |
| Freezed 4.0.0 (2026-08) | Primary constructor support (Dart 3.13+); `final` inside constructor parameters no longer accepted (Dart 3.13 syntax) |
| Freezed 4.0.2 (2026-09) | Requires analyzer 14 |
| build_runner 2.14.0 | AOT-compiled builders by default for commands other than `run` |
| build_runner 2.15.0 | `--low-resources-mode`, `--log-performance` and `--track-performance` removed (ignored with a warning) |
| build_runner 2.16.0 | `--only-check`; hand edits to generated files are now overwritten (`--keep-modified-outputs` restores the old behaviour) |
| Freezed 4.0.3 (2026-10) | Supports `build` 5; needs Dart SDK ≥ 3.13 |

Older guides use `flutter pub run build_runner build --delete-conflicting-outputs`; use `dart run build_runner build`. On 2.17.2 `--delete-conflicting-outputs` is a removed option, ignored with a warning.

## Critical Issues & Gotchas
> [!danger]
> - **Schema drift crashes old apps.** A renamed or newly nullable column breaks `fromJson` in installed versions. Change APIs additively and gate breaking changes with [[Flutter - Feature Flags, Remote Config & Forced Updates|a minimum version]].
> - **Stale generated files** are only sometimes caught by the compiler. Adding a field to a Freezed factory without rebuilding is a compile error. Changing a `@JsonKey` name, or adding an optional field to a plain `@JsonSerializable` class, still compiles and keeps the old JSON mapping.
> - **Collections are wrapped, not copied:** Freezed exposes an unmodifiable view, so mutating the source list you passed in changes the "immutable" state (and every `copyWith` result sharing it) and can bypass rebuild detection in [[Flutter - State Management|state management]].
> - **`toJson` includes null keys by default**; a PostgREST update then overwrites columns with `NULL`. Send an explicit patch map, or set `include_if_null: false` (which then cannot clear a column).

## Related
- [[Flutter]]
- [[Dart - Type System, Null Safety & Mixins]]
- [[Flutter - Riverpod 3 Migration & Patterns]]

## References
- https://pub.dev/packages/freezed
- https://pub.dev/packages/freezed/changelog
- https://pub.dev/packages/json_serializable
- https://pub.dev/packages/build_runner/changelog
