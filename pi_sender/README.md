# Echo Raspberry Pi sender

`beconnect-pi` is a Python 3.10+ utility that stores alert packets and exposes one selected packet through a BlueZ BLE advertisement and GATT server.

> **Status:** package installation, local state operations, and 9 model/protocol tests are verified. BLE advertisement and transfer require Raspberry Pi or Linux hardware and were not exercised during the documentation review. The current advertisement metadata does not use the same alert ID or severity mapping as the Flutter app. Read [the protocol compatibility notes](../docs/protocol.md#discovery-data-by-implementation) before relying on automatic relay.

## Requirements

- Linux with BlueZ and D-Bus
- A BLE adapter that supports peripheral mode
- Python 3.10 or newer
- Permission to register GATT services and LE advertisements on the system bus

On Raspberry Pi OS, the base packages are typically installed with:

```bash
sudo apt-get update
sudo apt-get install -y bluetooth bluez python3-venv
```

## Install and test

From the repository root:

```bash
cd pi_sender
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
python -m pytest -q
```

The test suite covers alert model validation, ID generation, chunk framing, and the metadata layout produced by this package. It does not start BlueZ or perform a radio transfer.

## CLI workflow

Create an alert:

```bash
beconnect-pi alert new \
  --headline "Test weather alert" \
  --severity Severe \
  --expires 1893456000 \
  --instructions "Move indoors and monitor official guidance." \
  --source-url "local://operator" \
  --verified false
```

Inspect and edit saved alerts:

```bash
beconnect-pi alert list
beconnect-pi alert show <alert_id>
beconnect-pi alert edit <alert_id> --severity Moderate
beconnect-pi alert delete <alert_id>
```

Select an alert and run the broadcaster in the foreground:

```bash
beconnect-pi publish <alert_id>
beconnect-pi broadcast start --foreground
```

Foreground mode is the clearest way to see BlueZ errors. For background operation:

```bash
beconnect-pi broadcast start
beconnect-pi status
beconnect-pi broadcast stop
```

The background process polls `current_alert.json` every 2 seconds. Publishing another alert updates the running GATT server and re-registers its advertisement.

Use `--state-dir DIR` before the subcommand to override the default state directory:

```bash
beconnect-pi --state-dir /path/to/state alert list
```

## Streamlit operator UI

The optional UI calls the same model and storage code as the CLI.

```bash
python -m pip install -e ".[ui]"
streamlit run streamlit_app.py
```

Set `BECONNECT_PI_STATE_DIR` to use a state directory other than `~/.beconnect-pi`.

## State files

| File | Purpose |
|---|---|
| `~/.beconnect-pi/alerts.json` | Saved alert list |
| `~/.beconnect-pi/current_alert.json` | Alert selected for broadcast |
| `~/.beconnect-pi/broadcaster.pid` | Background process ID |
| `~/.beconnect-pi/broadcaster.log` | Background process output |

## Protocol summary

The server registers the same service and GATT characteristic UUIDs as the Flutter app. It serializes raw UTF-8 JSON and serves indexed frames with a 4-byte big-endian header. Full details and the current interoperation gaps are in [docs/protocol.md](../docs/protocol.md).

## Troubleshooting

| Symptom | Check |
|---|---|
| No compatible adapter | Confirm the adapter exposes both `GattManager1` and `LEAdvertisingManager1` |
| D-Bus permission error | Run with an account or service policy allowed to register GATT and advertising objects |
| Background start fails | Inspect `~/.beconnect-pi/broadcaster.log` or use `--foreground` |
| Receiver repeatedly downloads the alert | The Pi advertisement hash is not the Flutter database `alertId`; see the protocol notes |
