---
title: Flutter - Printing, Bluetooth & POS Hardware
aliases: [Flutter thermal printer, ESC/POS Flutter, Bluetooth printer Flutter, receipt printing, Sunmi printer SDK, iMin POS, cash drawer, barcode scanner HID, network printer 9100, AirPrint Flutter, printing package, flutter_blue_plus, POS app Flutter]
type: deep-dive
domain: mobile
tags: [domain/mobile, type/deep-dive, topic/flutter, topic/pos, topic/hardware, lang/dart]
status: draft
created: 2026-12-17
updated: 2026-12-17
version_checked: "Flutter 3.50 · esc_pos_utils_plus · flutter_blue_plus (BLE) · printing (PDF/AirPrint) · Android 12+ Bluetooth permissions · vendor SDKs (Sunmi/iMin) — 2026-12"
parent: "[[Flutter]]"
related: ["[[Flutter - Platform Channels & FFI]]", "[[Flutter - Web Support, PWA & Desktop Trade-offs]]", "[[Flutter - Offline Storage & Sync]]", "[[Flutter - Build, Release & Store Compliance]]", "[[n8n - MyInvois e-Invoicing Integration]]", "[[Flutter - Camera, Image Picking & File Uploads]]"]
---

# Flutter - Printing, Bluetooth & POS Hardware

> [!info] Deep dive of [[Flutter]]

> [!abstract] TL;DR
> Malaysian F&B and retail clients expect POS-style features: **receipt/kitchen printing**, **cash drawer kick**, **barcode scanning**, sometimes **customer displays**.
> - Thermal printers speak **ESC/POS** over **Bluetooth Classic (SPP)**, **BLE**, **USB** or **Ethernet/Wi-Fi (TCP 9100)**. Generate bytes with an ESC/POS library and send them over the right transport.
> - **Android POS devices** (Sunmi, iMin and similar, popular locally) have **built-in printers with vendor SDKs**. Integrate via plugins or platform channels.
> - **iOS** doesn't allow generic Bluetooth Classic serial without MFi. Use **BLE printers**, **network printers**, or AirPrint/PDF via the `printing` package.
> - **Barcode scanners** mostly act as **HID keyboards**: capture fast keystrokes ending in Enter.
>
> Design for **offline**: orders must print and queue even when Wi-Fi/internet drops.

## Concept
| Hardware | Connection | Flutter approach |
|---|---|---|
| 58/80 mm thermal receipt printer | BT Classic (Android), BLE, USB, LAN 9100 | ESC/POS bytes + transport plugin |
| Kitchen printer (LAN) | TCP 9100 | `Socket.connect(ip, 9100)` + ESC/POS |
| Built-in POS printer (Sunmi/iMin) | Vendor service (AIDL) | Vendor Flutter plugin / platform channel |
| Cash drawer | Via printer RJ11 port | ESC/POS "pulse" command |
| Barcode scanner | USB/BT HID keyboard | `KeyboardListener` / hidden TextField |
| A4/label printers | AirPrint, Android print service | `printing` package (PDF) |
| Customer display | Secondary screen on POS device | Vendor SDK / Presentation API |

**Transport by platform**:

| Transport | Android | iOS | Notes |
|---|---|---|---|
| BT Classic (SPP) | Yes | No (MFi only) | Most cheap printers |
| BLE | Yes | Yes | Check printer supports BLE writes |
| LAN/Wi-Fi 9100 | Yes | Yes | Most reliable for kitchens |
| USB OTG | Yes (host mode) | Limited | POS terminals |

## How It Works
```mermaid
flowchart LR
  ORD["Order confirmed (local DB first)"] --> RENDER["ESC/POS generator: header, items, totals, QR"]
  RENDER --> Q[("Local print queue (Drift/Isar)")]
  Q -->|"LAN 9100"| KP["Kitchen printer"]
  Q -->|"BT/BLE"| RP["Receipt printer → cash drawer pulse"]
  Q -->|"vendor SDK"| BI["Built-in POS printer"]
  Q -->|"failure"| RETRY["Retry + staff alert 'printer offline'"]
```

## Practical Usage
**Generate an ESC/POS receipt**:
```dart
import 'package:esc_pos_utils_plus/esc_pos_utils_plus.dart';

Future<List<int>> buildReceipt(Order o) async {
  final profile = await CapabilityProfile.load();
  final g = Generator(PaperSize.mm58, profile);
  final b = <int>[];
  b.addAll(g.text('KEDAI ABC', styles: const PosStyles(align: PosAlign.center, bold: true, height: PosTextSize.size2)));
  b.addAll(g.text('No. 12, Jalan Padungan, Kuching', styles: const PosStyles(align: PosAlign.center)));
  b.addAll(g.hr());
  for (final i in o.items) {
    b.addAll(g.row([
      PosColumn(text: '${i.qty}x ${i.name}', width: 8),
      PosColumn(text: (i.totalCents / 100).toStringAsFixed(2), width: 4, styles: const PosStyles(align: PosAlign.right)),
    ]));
  }
  b.addAll(g.hr());
  b.addAll(g.text('TOTAL RM ${(o.totalCents / 100).toStringAsFixed(2)}', styles: const PosStyles(bold: true)));
  if (o.einvoiceUrl != null) b.addAll(g.qrcode(o.einvoiceUrl!));        // MyInvois validation link
  b.addAll(g.feed(2));
  b.addAll(g.cut());
  b.addAll(g.drawer());                                                  // cash drawer pulse
  return b;
}
```
**Network kitchen printer**:
```dart
Future<void> printLan(String ip, List<int> bytes) async {
  final s = await Socket.connect(ip, 9100, timeout: const Duration(seconds: 3));
  s.add(bytes);
  await s.flush();
  await s.close();
}
```
**BLE printer** (flutter_blue_plus, write to the printer's characteristic):
```dart
await device.connect(timeout: const Duration(seconds: 5));
final services = await device.discoverServices();
final ch = services.expand((s) => s.characteristics).firstWhere((c) => c.properties.write || c.properties.writeWithoutResponse);
for (var i = 0; i < bytes.length; i += 180) {                       // chunk to MTU-safe sizes
  await ch.write(bytes.sublist(i, (i + 180).clamp(0, bytes.length)), withoutResponse: ch.properties.writeWithoutResponse);
}
```
**Android 12+ Bluetooth permissions** (`AndroidManifest.xml`):
```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```
**Barcode scanner as HID keyboard**:
```dart
final buffer = StringBuffer();
KeyboardListener(
  focusNode: scannerFocus, autofocus: true,
  onKeyEvent: (e) {
    if (e is! KeyDownEvent) return;
    if (e.logicalKey == LogicalKeyboardKey.enter) { onBarcode(buffer.toString()); buffer.clear(); }
    else if (e.character != null) buffer.write(e.character);
  },
  child: const SizedBox.shrink(),
);
```
**Wrong way**:
```text
❌ Printing only after the server confirms the order   → internet drop = kitchen gets nothing
❌ Promising Bluetooth Classic printing on iPhones     → impossible without MFi; pick BLE/LAN printers
❌ Sending large ESC/POS payloads over BLE in one write → truncated receipts; chunk to MTU
❌ Hard-coding one printer model's codepage            → garbled Chinese/Malay characters on other printers
```

## Patterns & Anti-patterns
| Pattern | When | Anti-pattern to avoid |
|---|---|---|
| Local-first orders + print queue with retries | F&B/retail | Printing directly from network callbacks |
| LAN printers for kitchens, BT/BLE for counter | Multi-station | Bluetooth for distant kitchens |
| Hardware compatibility list per client | Procurement | "Any cheap printer from Shopee" |
| Printer abstraction (interface per transport) | Multiple models | Transport code spread through UI |
| Test pages + status checks on app start | Daily ops | Discovering offline printers at rush hour |
| Bitmap printing for Chinese text if codepages fail | ZH menus | Relying on unsupported codepages |

## Performance & Trade-offs
- **Bluetooth Classic** pairing is flaky with many devices nearby, and range is limited. LAN printers are more reliable for kitchens.
- **Bitmap vs text mode**: printing text as images supports any language/font (Chinese) but is slower and uses more data. Text mode is fast but codepage-dependent.
- **Built-in POS printers** (Sunmi/iMin) are reliable and fast, but lock you to vendor SDKs and Android POS hardware.
- **Desktop POS** (Windows) with Flutter desktop + USB/network printers is an alternative for counter setups ([[Flutter - Web Support, PWA & Desktop Trade-offs]]).

## Tips & Reminders
> [!tip] In ZP's stack
> - **Recommend a tested hardware bundle** to clients (e.g. one Android POS model with built-in printer + one LAN kitchen printer + HID scanner), and avoid supporting random printers. Put the bundle in the SOW.
> - **Offline-first**: orders saved locally (Drift/Isar), printed immediately, synced to Supabase when online ([[Flutter - Offline Storage & Sync]]).
> - **E-invoicing**: print the MyInvois validation QR on receipts where applicable ([[n8n - MyInvois e-Invoicing Integration]]).

- Keep a printer settings screen (IP, paper width, codepage, test print).
- Log print failures with device/printer IDs for support.
- Handle Bluetooth permission denial gracefully with instructions.
- Vendor SDKs often need platform channels if no maintained plugin exists ([[Flutter - Platform Channels & FFI]]).

## Version Notes
| Date / version | Change relevant here |
|---|---|
| Android 12 (API 31) | New Bluetooth runtime permissions (`BLUETOOTH_SCAN/CONNECT`) |
| Android 14–15 | Stricter background/foreground service rules for long-running connections |
| flutter_blue_plus 1.x | Maintained BLE plugin (successor to flutter_blue) |
| Flutter 3.50 (2026-11) | Re-check plugin compatibility after upgrade ([[Flutter - Migrating to 3.50 & Standalone Material Packages]]) |

> [!warning] Unverified — check before relying on this
> Current versions and API names of esc_pos_utils_plus, flutter_blue_plus, and availability/maintenance of Sunmi/iMin Flutter plugins weren't verified this run. Prototype with the exact printer models before quoting.

## Critical Issues & Gotchas
> [!danger] Lost kitchen orders during outages
> If printing depends on internet connectivity or a cloud round trip, a Wi-Fi drop during lunch rush means orders never reach the kitchen. Customers wait, and staff lose trust in the system. Save orders locally first, print from a local queue with retries, show a visible "printer offline" alert, and sync to the cloud separately.

> [!danger] Unsupported hardware bought before testing
> Clients often buy cheap Bluetooth Classic printers that don't work with iPhones, have flaky firmware, or garble Chinese text. That becomes "your app is broken". Specify supported models in the SOW, test them before go-live, and charge for supporting extra hardware.

- **Codepages**: Malay is fine in ASCII. Chinese needs GBK/Big5 support or bitmap printing.
- **Paper width** (58 vs 80 mm) changes layout. Make it configurable.
- **Cash drawer** opens only via the printer port. Test the pulse pin/timing per model.
- **Background printing** on Android may be killed by battery optimisation. Keep printing in the foreground app flow.

## Related
- [[Flutter]]
- [[Flutter - Platform Channels & FFI]] — vendor SDK integration
- [[Flutter - Web Support, PWA & Desktop Trade-offs]] — desktop POS option
- [[Flutter - Offline Storage & Sync]] — local-first orders and queues
- [[Flutter - Build, Release & Store Compliance]] — permissions and store review
- [[n8n - MyInvois e-Invoicing Integration]] — e-invoice QR on receipts

## References
- https://pub.dev/packages/esc_pos_utils_plus
- https://pub.dev/packages/flutter_blue_plus
- https://pub.dev/packages/printing
- https://developer.android.com/develop/connectivity/bluetooth/bt-permissions
- https://developer.sunmi.com/docs/en-US/
