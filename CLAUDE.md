# Repository guidance

Echo is a Flutter prototype for receiving, storing, and relaying emergency alerts over BLE. Read [README.md](README.md) for setup and current status, and [docs/protocol.md](docs/protocol.md) before changing any BLE packet or advertisement behavior.

## Project boundaries

- The mobile UI is named Echo. The Flutter package and several native identifiers still use `beconnect`.
- Android requires API 26 or newer, compiles against SDK 36, targets SDK 35, and uses Java 17.
- The iOS Podfile currently sets the platform to iOS 18.0.
- The NWS client uses the public active-alert GeoJSON endpoint and has no API key.
- The repository has no deployment or CI configuration.

## Verification commands

```bash
flutter pub get
flutter analyze
flutter test

cd pi_sender
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"
python -m pytest -q
```

Run BLE checks only on physical hardware. Simulators and emulators do not establish that advertising, GATT transfer, or multi-hop relay works.

`lib/data/alert_packet.g.dart` is generated from `lib/data/alert_packet.dart`:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Architecture constraints

`GattServer` uses the platform channel `com.beconnect.beconnect/ble`, which is registered in the main Flutter engine by `MainActivity` or `AppDelegate`. Do not call it from the `flutter_background_service` engine. The background service emits `meshAlert`; `HomeScreen` receives the event and restarts the GATT server in the main engine.

IPC events:

| Direction | Event | Payload |
|---|---|---|
| background to main | `serviceStarted` | empty |
| background to main | `meshAlert` | `alertJson` |
| main to background | `notifyAlert` | `alertJson` |

The transfer frame is `[index:2 BE][total:2 BE][payload]`. Phone servers send gzip-compressed JSON; Python servers send raw JSON; the Flutter client detects either form.

Do not describe automatic background relay as interoperable until advertisement metadata is normalized and tested. Current sender behavior differs:

- Android phones advertise severity only.
- iOS phones and `beacon_cli` advertise no manufacturer metadata.
- `pi_sender` advertises a Java hash and uses a different severity mapping.
- The background scanner requires four alert ID bytes and compares their hex form directly with the database `alertId`.

## Data behavior

- `AlertParser` keeps NWS alerts with `Extreme`, `Severe`, `Moderate`, or `Minor` severity.
- `alertId` is the first eight hex characters of SHA-1 over `headline + expires`.
- `AlertDao.insert` prunes to the 20 most recent `fetchedAt` values. The current SQL does not exempt pinned alerts.
- `verified` is unauthenticated payload metadata, not proof of origin.
- `GattClient` increments `hopCount`, but currently drops `sentAt` when it reconstructs the received object.

## Source map

```text
lib/ble/             scanning, GATT client, frame utilities, platform bridge
lib/data/            AlertPacket and SQLite access
lib/network/         NWS fetch and parsing
lib/service/         background service and main-engine IPC
lib/services/        translation platform channel
lib/ui/              home, settings, detail, theme, and widgets
android/             Android native BLE and ML Kit implementation
ios/                 iOS native BLE and Translation implementation
pi_sender/           BlueZ sender, Streamlit UI, and Python tests
beacon_cli/           bless-based macOS and Windows sender
```
