# Echo BLE protocol

This document describes the protocol implemented in the current source tree. It also records the differences between the four advertiser implementations so that compatibility work starts from observed code rather than an intended design.

## Scope

Echo uses a connectable BLE advertisement for discovery and a custom GATT service for transferring one alert at a time. The Flutter app can be a client and a server. The two Python packages are servers only.

| Implementation | Role | Transport code |
|---|---|---|
| Flutter app | scanner, GATT client, GATT server | Dart plus Kotlin or Swift |
| `pi_sender` | GATT server | BlueZ D-Bus |
| `beacon_cli` | GATT server | `bless` |

## UUIDs

| Attribute | UUID |
|---|---|
| Primary service | `0000BCBC-0000-1000-8000-00805F9B34FB` |
| Alert characteristic, read | `0000BCB1-0000-1000-8000-00805F9B34FB` |
| Control characteristic, write | `0000BCB2-0000-1000-8000-00805F9B34FB` |
| Manufacturer ID | `0x1234` |

## Alert object

The Flutter model accepts the following JSON fields:

| Field | Type | Required on decode | Notes |
|---|---|---:|---|
| `alertId` | string | yes | NWS parser uses the first 8 hex characters of SHA-1 over `headline + expires` |
| `severity` | string | yes | `Extreme`, `Severe`, `Moderate`, `Minor`, or `Unknown` |
| `headline` | string | yes | Display title |
| `expires` | integer | yes | Unix seconds |
| `instructions` | string | yes | Alert instructions |
| `sourceUrl` | string | yes | Source metadata, not necessarily an HTTP URL |
| `verified` | boolean | yes | Unauthenticated payload metadata |
| `fetchedAt` | integer | yes | Unix seconds |
| `pinned` | boolean | no | Defaults to `false` |
| `hopCount` | integer | no | Defaults to `0`; Flutter increments after a BLE receive |
| `sentAt` | integer or null | no | NWS issue time in Unix seconds |

The Python models send only the eight required fields. Flutter's defaults make those payloads decodable.

## GATT transfer

The client requests an Android MTU of 512, discovers the service, and then repeats this exchange:

1. Write the desired zero-based index as two big-endian bytes to the control characteristic.
2. Read one frame from the alert characteristic.
3. Continue until every index reported by the first frame has been read.

Each frame is:

```text
+------------------+------------------+-------------------------+
| index, 2 bytes BE| total, 2 bytes BE| payload, up to 508 bytes|
+------------------+------------------+-------------------------+
```

The Flutter phone server gzip-compresses the UTF-8 JSON before framing. Both Python servers frame raw UTF-8 JSON. `GattClient` checks for gzip magic bytes `1f 8b` and accepts either representation.

There is no checksum, message authentication code, signature, protocol version, payload length, or retransmission request. A read or decode failure aborts that download. The Android connection path retries once after a failed initial connection.

The fixed 508-byte payload assumes a 512-byte MTU. That assumption has not been validated across every server and client combination in this repository.

## Discovery data by implementation

The scanner accepts either the service UUID or the local name `BeConnect`. If manufacturer data under `0x1234` is present, it interprets the first byte using the Flutter severity mapping and bytes 1 through 4 as an 8-character hexadecimal alert ID.

| Advertiser | Service UUID | Local name | Manufacturer bytes | Effect in current Flutter scanner |
|---|---:|---:|---|---|
| Android app | yes | not requested | severity only | Discoverable, but no pre-download alert ID |
| iOS app | yes | `BeConnect` | none | Discoverable, but no pre-download alert ID |
| `pi_sender` | yes | `BeConnect` | severity + Java hash of `alertId` + `fetchedAt` | Discoverable, but decoded hash does not equal the stored `alertId` |
| `beacon_cli` | service exposed through `bless` | `BeConnect` | none configured | Expected to be discoverable by service or name; no pre-download alert ID |

### Severity mappings

Flutter uses:

| Severity | Byte |
|---|---:|
| Extreme | 0 |
| Severe | 1 |
| Moderate | 2 |
| Minor | 3 |
| Unknown | 4 |

`pi_sender` currently uses:

| Severity | Byte |
|---|---:|
| Extreme | 4 |
| Severe | 3 |
| Moderate | 2 |
| Minor | 1 |
| Unknown | 0 |

The JSON payload retains the severity string, so this mismatch affects discovery metadata rather than the downloaded alert value.

## Foreground and background behavior

The foreground scan downloads a discovered alert when it has no advertisement ID, or when the advertised ID is not already stored. After a successful download it inserts the alert, notifies the background service, and restarts the phone's GATT server.

The background loop is stricter. It skips any advertisement without at least four alert ID bytes after the severity byte. As a result:

- phone and `beacon_cli` advertisements are skipped by the background receive path;
- the Pi advertisement passes the presence check, but its Java hash is not the database `alertId`, so the pre-download deduplication check cannot match it;
- periodic autonomous phone-to-phone propagation is not interoperable as currently encoded.

This is the main gap between the intended gossip design and current implementation. A protocol fix should define one canonical four-byte identifier, one severity mapping, and test vectors shared by Dart, Kotlin, Swift, and Python before changing any sender.

## Trust and safety properties

The protocol provides transport, not authenticity:

- any device that can advertise the UUID and serve the characteristics can supply an alert;
- `verified` is a boolean in the payload and can be set by Python CLI users;
- the shortened SHA-1 value is an identifier, not a signature;
- payloads are neither encrypted nor signed.

Clients using this protocol should display source and provenance carefully and should not interpret the current `verified` field as proof that an alert came from the National Weather Service.

## Existing automated coverage

`pi_sender/tests` covers:

- model validation and deterministic ID generation;
- chunk splitting, reassembly, and frame fields;
- Pi advertisement metadata layout.

The repository does not contain cross-language test vectors or automated tests that connect a BLE client to any server implementation. The Flutter `ChunkUtils`, gzip compatibility, advertisement parsing, and multi-hop flow currently have no committed unit or integration tests.
