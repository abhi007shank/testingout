# WiPay Flutter

Offline-first P2P token payment app built in Flutter — pixel-faithful conversion from the HTML/Tailwind design system.

## Screens

| Tab | Screen | Key features |
|-----|--------|-------------|
| Vault | Dashboard | Balance card, Send-via-WiFi CTA, animated network mesh, activity feed |
| Send | Offline Transfer | Rotating radar animation, peer device discovery, transfer bottom sheet |
| Sync | Token Vault | Multi-currency asset list, network health meters, node distribution |
| History | Ledger Analytics | Stats overview, filterable transaction log, insights banner |

## Quick start

```bash
# 1. Install dependencies
flutter pub get

# 2. Run on device / simulator
flutter run

# 3. Build release APK
flutter build apk --release

# 4. Build iOS archive (macOS only)
flutter build ipa
```

## Requirements

- Flutter ≥ 3.22 / Dart ≥ 3.3
- `google_fonts: ^6.2.1`  (auto-fetched by `pub get`)

## Project structure

```
lib/
├── main.dart                    # Entry point
├── theme/
│   └── app_theme.dart           # WiPayColors + ThemeData
├── screens/
│   ├── home_screen.dart         # Bottom nav shell
│   ├── dashboard_screen.dart    # Vault tab
│   ├── send_screen.dart         # Send tab (radar animation)
│   ├── vault_screen.dart        # Sync tab (token assets)
│   └── history_screen.dart      # History tab (ledger)
└── widgets/
    ├── wipay_app_bar.dart        # Shared frosted app bar
    ├── radar_painter.dart        # Rotating sweep CustomPainter
    └── network_mesh_painter.dart # Pulsing node mesh CustomPainter
```

## Design tokens

All colours are defined in `WiPayColors` (`lib/theme/app_theme.dart`) and match the original HTML design system exactly:

- **Primary**: `#765B00` (amber gold)
- **Secondary**: `#4B6457` (forest green)
- **Primary Container**: `#F5CB5C` (warm yellow)
- **Background / Surface**: `#FCF8F8` (warm white)
- **Typography**: Noto Serif (headlines) + Work Sans (body/label)

## Extending

- Add real peer-discovery logic inside `SendScreen._buildRadarSection()` and wire up platform channels for WiFi Direct / Nearby Connections.
- Replace placeholder balance/transaction data in each screen with a state-management layer (Riverpod / Bloc recommended).
- Add `flutter_secure_storage` for key management and `sqflite` for local ledger persistence.
