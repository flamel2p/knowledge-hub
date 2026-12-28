---
title: Flutter - Code Generation with Freezed, json_serializable & build_runner
aliases: [Flutter codegen, Flutter build_runner, Freezed Flutter, Supabase row models Dart, JsonConverter, riverpod_generator build.yaml, generated files gitignore]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/codegen, lang/dart]
status: draft
created: 2026-12-28
updated: 2026-12-28
version_checked: "Flutter 3.50 · build_runner 2.15.x (AOT builders default) · freezed 3.2.5 · json_serializable 6.x · riverpod_generator 4.x · augmentations unshipped — 2026-12"
parent: "[[Flutter]]"
related: ["[[Dart - Code Generation with build_runner, freezed & json_serializable]]", "[[Flutter - Riverpod 3 Migration & Patterns]]", "[[Flutter - Supabase Integration, Auth & Realtime]]", "[[Flutter - State Management]]", "[[Flutter - Offline Storage & Sync]]", "[[Dart]]"]
---

# Flutter - Code Generation with Freezed, json_serializable & build_runner

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> In a Flutter app, codegen is a **pipeline of 3–6 builders** (freezed, json_serializable, riverpod_generator, drift, go_router_builder, mockito) run by one `build_runner`. Treat it as build infrastructure: scope each builder in `build.yaml`, pin the builders as one set, and check for stale output locally before every push.
> Basics (freezed 3 syntax, `when` → `switch`, field_rename) live in [[Dart - Code Generation with build_runner, freezed & json_serializable]]. This note covers the **app-level workflow**: Supabase row vs insert DTOs, converters, the riverpod_generator interplay, the commit-or-ignore decision, and build speed.
> The one thing to remember: **`toJson` on an insert must omit server-owned columns** (`id`, `created_at`). If it doesn't, you get NOT NULL errors or overwritten defaults.

## Concept
Which builder writes what in a typical ZP Flutter app:

| Builder | Annotation | Output | Combined into |
|---|---|---|---|
| `freezed` | `@freezed` | `x.freezed.dart` | Own part file (PartBuilder) |
| `json_serializable` | `@JsonSerializable` / implied by freezed `fromJson` | `x.g.dart` | Shared `.g.dart` (source_gen combining builder) |
| `riverpod_generator` | `@riverpod` | `x.g.dart` | Shared `.g.dart` |
| `drift_dev` | `@DriftDatabase` | `x.g.dart` | Shared `.g.dart` ([[Flutter - Offline Storage & Sync]]) |
| `go_router_builder` | `@TypedGoRoute` | `x.g.dart` | Shared `.g.dart` ([[Flutter - Navigation & Routing]]) |
| `mockito` | `@GenerateNiceMocks` | `x.mocks.dart` | Own file, `test/` only ([[Flutter - Testing]]) |

- **Not build_runner**: `flutter gen-l10n` (ARB → Dart, run by the Flutter tool, see [[Flutter - Internationalization & Localization]]), Pigeon (`dart run pigeon`) and ffigen/jnigen ([[Flutter - Platform Channels & FFI]]). They are separate commands, so keep them in the same `tool/codegen.sh`.
- **One `.g.dart` per source file**: json_serializable and riverpod_generator write into the same `part 'x.g.dart'`. A single file holding both a model and a provider needs only two `part` lines (`.freezed.dart` + `.g.dart`). Freezed's `fromJson` delegates to json_serializable's `_$XFromJson`, and freezed declares `runs_before: json_serializable`, so ordering is automatic.

## How It Works
```mermaid
flowchart LR
  PG["Postgres row (snake_case, timestamptz, numeric, jsonb)"] -->|PostgREST JSON| DTO["OrderRow DTO (freezed + json_serializable)"]
  DTO -->|"toDomain()"| DOM["Order domain model (freezed, sealed status)"]
  DOM --> PROV["@riverpod providers (.g.dart)"] --> UI["Widgets: switch on sealed state"]
  UI -->|form| INS["OrderInsert DTO (no id / created_at)"] -->|"toJson()"| PG
```

What `dart run build_runner build` does:
1. Generates `.dart_tool/build/entrypoint/build.dart` from every dependency's `build.yaml`, then **AOT-compiles it** (the default since 2.15). It falls back to JIT when a builder uses `dart:mirrors`, and `--force-jit` restores the old behaviour.
2. Loads the **asset graph** (`.dart_tool/build/<hash>/asset_graph.json`) and reruns only the builders whose inputs changed. Resolution goes through `analyzer`, so builders that resolve types (freezed, riverpod_generator) cost far more than purely syntactic ones.
3. Writes outputs next to the sources (`build_to: source`). With `-d` it deletes conflicting outputs it didn't create.

## Practical Usage

**Dev dependencies, pinned and upgraded together**:
```yaml
dependencies: { freezed_annotation: ^3.1.0, json_annotation: ^4.9.0, riverpod_annotation: ^4.0.0 }
dev_dependencies:
  build_runner: ^2.15.0        # see analyzer-conflict gotcha before bumping
  freezed: ^3.2.5
  json_serializable: ^6.9.0
  riverpod_generator: ^4.0.0
```

**Supabase: separate row and insert DTOs** (see [[Flutter - Supabase Integration, Auth & Realtime]]):
```dart
@freezed
abstract class OrderRow with _$OrderRow {
  const factory OrderRow({
    required String id,
    required String tenantId,
    required OrderStatus status,
    @NumericSenConverter() required int totalSen,   // numeric(12,2) → int sen
    @UtcDateTimeConverter() required DateTime createdAt,
    @Default(<String, dynamic>{}) Map<String, dynamic> meta, // jsonb
    @JsonKey(name: 'order_items') @Default([]) List<OrderItemRow> items, // embed: select('*, order_items(*)')
  }) = _OrderRow;
  factory OrderRow.fromJson(Map<String, dynamic> json) => _$OrderRowFromJson(json);
}

@freezed
abstract class OrderInsert with _$OrderInsert {
  @JsonSerializable(includeIfNull: false)            // server defaults win when null
  const factory OrderInsert({
    required String tenantId,
    @NumericSenConverter() required int totalSen,   // same converter as the row DTO
    String? note,
  }) = _OrderInsert;                                  // no id / created_at / status → DB defaults + RLS
  factory OrderInsert.fromJson(Map<String, dynamic> json) => _$OrderInsertFromJson(json);
}

await supabase.from('orders').insert(insert.toJson()).select().single().then(OrderRow.fromJson);
```

**Converters for Postgres types**:
```dart
class UtcDateTimeConverter implements JsonConverter<DateTime, String> {
  const UtcDateTimeConverter();
  @override DateTime fromJson(String v) => DateTime.parse(v).toUtc();
  @override String toJson(DateTime d) => d.toUtc().toIso8601String(); // always 'Z' suffix
}

class NumericSenConverter implements JsonConverter<int, Object> {
  const NumericSenConverter();               // PostgREST may send numeric as num or string
  @override int fromJson(Object v) => (num.parse(v.toString()) * 100).round();
  @override Object toJson(int sen) => (sen / 100).toStringAsFixed(2);
}
```

**Freezed 3 forms you'll actually use**:
```dart
// Plain class with a regular constructor (freezed 3 "mixed mode"): extra getters/methods, no factory
@freezed
class CartLine with _$CartLine {
  const CartLine({required this.sku, required this.qty, required this.unitSen});
  @override final String sku;
  @override final int qty;
  @override final int unitSen;
  int get subtotalSen => qty * unitSen;
}
// JSON union keyed by a server field
@Freezed(unionKey: 'type')
sealed class Notice with _$Notice {
  @FreezedUnionValue('promo') const factory Notice.promo(String title) = PromoNotice;
  @FreezedUnionValue('order') const factory Notice.order(String orderId) = OrderNotice;
  factory Notice.fromJson(Map<String, dynamic> json) => _$NoticeFromJson(json);
}
```
Migrate `when`/`maybeWhen` with `switch (n) { PromoNotice(:final title) => …, _ => … }`. Keep `_ =>` to a minimum, because it switches off exhaustiveness checks.

**riverpod_generator next to freezed**:
```dart
part 'orders_providers.freezed.dart';
part 'orders_providers.g.dart';

@freezed
abstract class OrderFilter with _$OrderFilter {          // family arg: needs value equality
  const factory OrderFilter({OrderStatus? status, @Default(0) int page}) = _OrderFilter;
}

@riverpod
Future<List<OrderRow>> orders(Ref ref, OrderFilter filter) async {   // Riverpod 3: plain Ref
  final rows = await ref.watch(supabaseProvider).from('orders').select()
      .eq('status', filter.status?.name ?? 'pending').range(filter.page * 20, filter.page * 20 + 19);
  return rows.map(OrderRow.fromJson).toList();
}
// ref.watch(ordersProvider(const OrderFilter(page: 0)))
```

**`build.yaml`: scope every builder** (see [[Flutter - Riverpod 3 Migration & Patterns]]):
```yaml
targets:
  $default:
    builders:
      freezed:
        generate_for: ["lib/**/data/**.dart", "lib/**/domain/**.dart", "lib/**/application/**.dart"]
      json_serializable:
        generate_for: ["lib/**/data/**.dart"]
        options: { field_rename: snake, explicit_to_json: true, checked: true }
      riverpod_generator:
        generate_for: ["lib/**/application/**.dart"]
      mockito|mockBuilder: { generate_for: ["test/**.dart"] }
```

**Commands**:
```bash
dart run build_runner watch -d                     # dev loop (flutter pub run is deprecated)
dart run build_runner clean && dart run build_runner build -d   # corrupted graph / after analyzer bump
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| `OrderRow` (read) + `OrderInsert`/`OrderPatch` (write) DTOs | Every Supabase table you write | One model whose `toJson` sends `id: null, created_at: …` |
| `JsonConverter` per Postgres type, applied globally where possible | timestamptz, numeric, int8 ids > 2^53 on web | Ad-hoc `DateTime.parse` in repositories |
| Freezed family args / `select` slices | Riverpod families, rebuild scoping | Map/List args without equality (cache misses, refetch loops) |
| `generate_for` per builder + feature folders | Apps > ~100 annotated files | Every builder scanning all of `lib/` and `test/` |
| One `tool/codegen.sh` (build_runner + gen-l10n + pigeon) | Onboarding and verification | Tribal knowledge of "which generator to run" |
| `.gitattributes` `*.g.dart linguist-generated=true` | Generated files committed | 3,000-line generated diffs in review |

## Performance & Trade-offs
| Lever | Effect |
|---|---|
| build_runner ≥ 2.13 | Changelog claims 1.4× (small initial) to 4× (large incremental) speedup |
| 2.15 AOT builders (default) | Faster startup + throughput, ~2× incremental (reported). A one-off compile cost when builder deps change |
| `generate_for` scoping | Fewer resolved libraries. Typically the biggest win for riverpod_generator |
| Split into packages (`packages/models`, pub workspaces/melos) | Model changes don't rebuild UI packages. Costs more `pubspec` maintenance |
| `watch` vs repeated `build` | `watch` keeps the graph warm. Repeated `build` re-reads it every run |

**Commit vs gitignore generated files**:

| | Commit `*.g.dart` / `*.freezed.dart` | Gitignore + generate |
|---|---|---|
| Fresh clone / `flutter run` | Works immediately | Must run codegen first |
| Review | Noisy diffs (mark generated) | Clean diffs |
| Staleness risk | Committed output out of sync with source → needs a diff check | None, but every machine and build must generate |
| Default for ZP | **Commit** in apps (client handover, fast onboarding) | Published packages |

## Tips & Reminders
> [!tip] In ZP's stack
> - **Local-first verification** (no hosted CI minutes): run `tool/verify.sh` = `dart run build_runner build -d && git diff --exit-code -- '*.g.dart' '*.freezed.dart' && flutter analyze && flutter test` as a pre-push hook. Paste the exit codes into the PR evidence ([[CI-CD - Deploy Pipelines for Coolify & Flutter Releases]]).
> - **Supabase schema → Dart**: after each migration ([[Supabase - Migrations, Branching & Local Development]]), update the row DTOs in the same PR and add a fixture test that parses a real `select('*')` response JSON.
> - **Malaysia timezone**: always serialize with `.toUtc()`. A local `DateTime` (UTC+8) serialized without an offset lands in `timestamptz` **8 hours off**.

- Exclude `**/*.g.dart` and `**/*.freezed.dart` in `analysis_options.yaml` `analyzer: exclude:` to silence lints. They're still type-checked through imports.
- IDE "Dart: Restart Analysis Server" fixes most phantom `_$X` errors after a `build -d`.
- With `checked: true`, `CheckedFromJsonException` names the failing key. Report it through your shared error helper ([[Flutter - Crash Reporting & Analytics with Sentry & Firebase]]).

## Version Notes
| Date / version | Change relevant here |
|---|---|
| 2025-01 | Dart **macros cancelled**. The team plans to ship **augmentations** (from the macros prototype) and to speed up build_runner instead |
| freezed 3.0 (2025) | `abstract`/`sealed` required, `when`/`map` removed, regular-constructor classes allowed |
| Riverpod 3 / riverpod_generator 3+ | Generated `XRef` types removed. Use plain `Ref` ([[Flutter - Riverpod 3 Migration & Patterns]]) |
| build_runner 2.13 (2026-03, reported) | 1.4×–4× speedups |
| build_runner 2.15 | AOT by default, JIT fallback for `dart:mirrors`, `--force-jit` / `--force-aot`, `--dart-aot-perf` replaces `--log-performance` |
| freezed 3.2.5 (2026-02) / 2026-07 | Latest freezed stable seen (3.2.6-dev exists). Augmentations still unreleased (dart-lang/language#4154 open) |

> [!warning] Unverified — check before relying on this
> The build_runner 2.13/2.15 speedup numbers and the 2.15 AOT default come from a changelog page plus secondary sources (a dependabot PR and a July 2026 review). The json_serializable 6.x / riverpod_generator 4.x / riverpod_lint 3.x pins and the freezed 3.2.5 analyzer cap weren't checked against pub.dev this month. Run `dart pub outdated` and read each changelog before bumping.

## Critical Issues & Gotchas
> [!danger] Analyzer version deadlock across builders
> All builders depend on `analyzer`. If freezed caps analyzer below what a newer build_runner, riverpod_generator or drift needs, `pub get` fails or silently holds everything back. Reports from 2026-08: freezed 3.2.5 caps analyzer below 11, while build_runner 2.16 needs ≥ 13.3. Upgrade the whole set in one branch, and never use `dependency_overrides` for analyzer in a client app.

> [!danger] Insert `toJson` overwrites server defaults
> A single model with `String? id` and `DateTime? createdAt` serializes `"id": null` → `null value in column "id" violates not-null constraint`, or it sends a client clock `created_at`. `upsert` with a stale model can also null out columns the app doesn't know about. Use write DTOs with `includeIfNull: false` and only the columns the user may set. RLS remains the real guard ([[Supabase - Row Level Security]]).

> [!danger] Stale committed generated code ships
> If someone edits a model without regenerating, the committed `.g.dart` still compiles against old fields, so tests pass while JSON keys are wrong. The local `build -d && git diff --exit-code` gate is mandatory when you commit generated files.

- **`-d` deletes outputs it didn't create**, including a hand-patched `.g.dart`. Fix the annotation, never the output.
- **Freezed default + missing key**: `@Default` covers a missing key, and a nullable field covers a `null` value. A required non-null field with a column removed by migration → `fromJson` throws in released app versions.

## Related
- [[Flutter]]
- [[Dart - Code Generation with build_runner, freezed & json_serializable]]: language-level basics and the freezed 2 → 3 diff
- [[Flutter - Riverpod 3 Migration & Patterns]]: `@riverpod` providers and family args
- [[Flutter - Supabase Integration, Auth & Realtime]]: repositories that consume these DTOs
- [[Flutter - Offline Storage & Sync]]: drift as another builder in the pipeline
- [[Dart]]: records and patterns as no-codegen alternatives

## References
- https://pub.dev/packages/freezed
- https://pub.dev/packages/json_serializable
- https://pub.dev/packages/build_runner/versions/2.15.2/changelog
- https://riverpod.dev/docs/concepts/about_code_generation
- https://dart.dev/go/macros
- https://github.com/dart-lang/language/issues/4154
- https://www.youngju.dev/blog/2026-07-17-dart-macros-cancellation-what-shipped-instead.en
