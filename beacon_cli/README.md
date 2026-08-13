# Echo desktop relay CLI

`beacon` is a Python 3.10+ utility that stores alert packets and exposes one selected packet through a BLE GATT server built with [`bless`](https://github.com/kevincar/bless). The package targets macOS and Windows.

> **Status:** editable installation and local CLI state operations are verified. A physical BLE transfer was not exercised during the documentation review. The server does not configure Echo manufacturer metadata, so the Flutter foreground scan can attempt a download by service or device name, while its automatic background receive path skips this advertiser. See [docs/protocol.md](../docs/protocol.md).

Linux and Raspberry Pi users should use [`pi_sender`](../pi_sender/), which registers its service directly with BlueZ D-Bus.

## Install

```bash
cd beacon_cli
python3 -m venv .venv

# macOS or Linux shell
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -e .
beacon --help
```

macOS may request Bluetooth permission when broadcasting starts. Windows requires an enabled BLE adapter that supports peripheral mode.

## Workflow

Create an alert:

```bash
beacon new \
  --headline "Test weather alert" \
  --severity Severe \
  --expires 1893456000 \
  --instructions "Move indoors and monitor official guidance." \
  --source-url "local://operator" \
  --verified false
```

`--expires` accepts Unix seconds or an ISO 8601 timestamp. The command prints the generated eight-character alert ID.

Inspect local state:

```bash
beacon list
beacon show <alert_id>
beacon status
```

Select one alert and start the GATT server:

```bash
beacon publish <alert_id>
beacon broadcast --verbose
```

Stop the foreground broadcaster with `Ctrl+C`.

The current broadcaster reads the selected alert once at startup. If you publish a different alert, stop and restart `beacon broadcast` to serve the new value.

Delete an alert:

```bash
beacon delete <alert_id>
```

## State directory

The default directory is `~/.beacon-cli`:

| File | Purpose |
|---|---|
| `alerts.json` | Saved alerts keyed by ID |
| `current_alert.json` | Alert selected for the next broadcast process |

Override it by placing `--state-dir` before the subcommand:

```bash
beacon --state-dir /path/to/state list
```

## Protocol behavior

The server exposes the Echo service, alert-read characteristic, and control-write characteristic. It serializes raw UTF-8 JSON into frames shaped as:

```text
[chunk index: 2 bytes BE][total chunks: 2 bytes BE][payload: up to 508 bytes]
```

The Flutter client accepts this raw JSON even though phone-originated packets are gzip-compressed. The `bless` setup in this package does not add manufacturer data, and concurrent clients share one requested chunk index in the current server instance. Exact UUIDs and compatibility notes are in [docs/protocol.md](../docs/protocol.md).

## Troubleshooting

| Symptom | Check |
|---|---|
| `No current alert` | Run `beacon publish <alert_id>` before `beacon broadcast` |
| Bluetooth permission prompt | Allow the Python host or terminal to use Bluetooth in system settings |
| Adapter unavailable | Confirm the computer supports BLE peripheral mode and Bluetooth is enabled |
| Echo does not receive in the background | Use the app's foreground scan; the current CLI has no alert ID manufacturer data |
| GATT startup fails | Re-run with `--verbose` and inspect the `bless` or platform error |

## Tests

This package currently has no committed automated tests. Local CLI parsing and state operations can be exercised without BLE by using a temporary `--state-dir`. Hardware behavior still requires a physical-device test.
