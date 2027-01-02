---
title: "Flutter - Responsive & Adaptive Layouts for Phone, Tablet & POS"
aliases: ["Flutter adaptive layouts", "Flutter tablet layouts"]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, lang/dart]
status: draft
created: 2027-01-02
updated: 2027-01-02
version_checked: "Flutter 3.50 · Android API 36/37 large-screen rules — 2027-01"
parent: "[[Flutter]]"
related: ["[[Dart]]", "[[Flutter - Printing, Bluetooth & POS Hardware]]"]
---

# Flutter - Responsive & Adaptive Layouts for Phone, Tablet & POS

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> Branch on the **available width**, not on the device type.
> On Android screens of 600 dp or more, apps targeting API 36+ cannot rely on orientation locks, so every screen must work in any shape.

## Concept
- **Responsive:** the same layout reflows (flex, wrap, grid columns).
- **Adaptive:** the structure or input model changes (bottom bar → rail, list → list + detail, touch → mouse and scanner).

Window width classes (Material):

| Class | Width (dp) | Typical device | Navigation |
|---|---|---|---|
| Compact | < 600 | Phone, handheld POS | Bottom bar |
| Medium | 600–839 | Small tablet, unfolded | Rail |
| Expanded | 840+ | Tablet landscape, counter POS | Rail or drawer, two panes |

## How It Works
Constraints go down, sizes go up, the parent sets the position. Two tools answer different questions:
- `LayoutBuilder` — how much space does **this widget** get?
- `MediaQuery.sizeOf(context)` — how big is the **window**? It rebuilds only when the size changes, unlike `MediaQuery.of`.

Resizing, rotation, split screen and folding all just change constraints. Keep state above the layout switch so it survives.

## Practical Usage
Adaptive scaffold:

```dart
class Shell extends StatelessWidget {
  const Shell({super.key, required this.index, required this.onSelect, required this.body});
  final int index;
  final ValueChanged<int> onSelect;
  final Widget body;

  @override
  Widget build(BuildContext context) {
    final wide = MediaQuery.sizeOf(context).width >= 600;
    return Scaffold(
      body: SafeArea(
        child: Row(children: [
          if (wide)
            NavigationRail(
              selectedIndex: index,
              onDestinationSelected: onSelect,
              labelType: NavigationRailLabelType.all,
              destinations: const [
                NavigationRailDestination(icon: Icon(Icons.point_of_sale), label: Text('Sell')),
                NavigationRailDestination(icon: Icon(Icons.receipt_long), label: Text('Orders')),
              ],
            ),
          Expanded(child: body),
        ]),
      ),
      bottomNavigationBar: wide
          ? null
          : NavigationBar(
              selectedIndex: index,
              onDestinationSelected: onSelect,
              destinations: const [
                NavigationDestination(icon: Icon(Icons.point_of_sale), label: 'Sell'),
                NavigationDestination(icon: Icon(Icons.receipt_long), label: 'Orders'),
              ],
            ),
    );
  }
}
```

POS split view that adapts to its own box:

```dart
LayoutBuilder(
  builder: (context, c) {
    final wide = c.maxWidth >= 840;        // narrow: cart opens as a sheet
    return Row(children: [
      const Expanded(child: ProductGrid()), // same tree position, so scroll state survives
      if (wide) const SizedBox(width: 360, child: CartPanel()),
    ]);
  },
)
```

Columns from tile size, not a hard-coded count:

```dart
GridView.builder(
  gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
    maxCrossAxisExtent: 180,
    mainAxisExtent: 160,
    mainAxisSpacing: 8,
    crossAxisSpacing: 8,
  ),
  itemCount: products.length,
  itemBuilder: (_, i) => ProductTile(products[i]),
)
```

Widget test across shapes:

```dart
for (final size in const [Size(360, 640), Size(800, 1280), Size(1280, 800)]) {
  testWidgets('no overflow at $size', (tester) async {
    tester.view.physicalSize = size;
    tester.view.devicePixelRatio = 1;
    addTearDown(tester.view.reset);
    await tester.pumpWidget(const App());
    expect(tester.takeException(), isNull);
  });
}
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Width breakpoints | Always | `Platform.isAndroid` or "isTablet" checks for layout |
| Max content width (~600–720 dp) for forms | Large screens | Text fields stretched across 1280 dp |
| List/detail with one selected-ID state | Orders, products | Two unrelated screens that lose selection on rotate |
| Let text wrap and scroll | Large font settings | Fixed-height rows that clip |
| Scale spacing by breakpoint | Dense POS | Scaling the whole UI by screen width |

## Performance & Trade-offs
- `GridView.builder` keeps large catalogs lazy. Avoid `shrinkWrap: true` inside scroll views.
- `LayoutBuilder` rebuilds during resize animations; keep the subtree cheap and `const`.
- Two-pane layouts double what is on screen: watch image decode size with `cacheWidth`.
- One adaptive codebase is cheaper than separate phone and POS apps until workflows truly diverge.

## Tips & Reminders
> [!tip]
> - Counter POS: touch targets at least 48 dp, primary action in a fixed position, readable at arm's length.
> - Hardware scanners act as keyboards: keep focus handling explicit and test with the on-screen keyboard hidden.
> - Small handheld terminals can be narrower or shorter than phones: test 320 dp wide and with the keyboard open.
> - Check text scale 1.5–2.0 and Chinese/Malay strings, which change line lengths.

## Version Notes
- **Android 16 (API 36):** orientation, resizability and aspect-ratio restrictions are ignored on displays with smallest width ≥ 600 dp for apps targeting it. `SystemChrome.setPreferredOrientations` is ineffective there.
- **Android 17 (API 37):** the temporary opt-out is removed for apps targeting it.
- Apps on fixed-purpose hardware that is sideloaded may target older levels, but Play distribution forces target upgrades.

## Critical Issues & Gotchas
> [!danger]
> - A portrait-only app updated to target API 36 can suddenly show stretched or off-screen controls on tablets and POS screens. Test landscape **before** raising `targetSdk`.
> - Rotation or folding recreates layout branches. Controllers created inside a branch lose typed input and scroll position.
> - `Expanded` or `ListView` inside an unbounded parent throws layout errors that only appear at one breakpoint.
> - Custom POS Android builds vary in density and reported size. Log `MediaQuery` values on the real unit instead of trusting the spec sheet.

## Related
- [[Flutter]]
- [[Flutter - Rendering & Widget Lifecycle]]
- [[Flutter - Accessibility & Semantics]]
- [[Flutter - Printing, Bluetooth & POS Hardware]]
- [[Flutter - Web Support, PWA & Desktop Trade-offs]]

## References
- https://docs.flutter.dev/ui/adaptive-responsive
- https://developer.android.com/about/versions/16/behavior-changes-16
- https://m3.material.io/foundations/layout/applying-layout/window-size-classes
