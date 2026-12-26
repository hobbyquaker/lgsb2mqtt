# Changelog

## 2.1.3

### Security

- **`ws` 8.23.4 and `ip-address` 10.7.8 in the Docker image.** The versions locked until now have
  known vulnerabilities; the one rated high is memory exhaustion in `ws` through unbounded automatic
  pong responses ([GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr)). The
  practical risk is small: both packages come in through the MQTT client, `ws` is used only
  when the broker URL is `ws://` or `wss://` and then talks to your own broker only, `ip-address` only
  behind a SOCKS proxy. A new installation from npm already resolves the fixed versions; an existing
  one gets them when it is updated to this release.

Nothing else changes: no topic, payload or option.

## 2.1.2

### Fixed

- **Home Assistant logged "Invalid option" for the Input select** on a soundbar connected to a TV
  over eARC. The soundbar reports `E-ARC` as its current input but announces only its ARC input
  (`Optical/HDMI ARC` on a DS90QY) in the list of inputs, so `E-ARC` was no option of the select.
  It is one now, whenever the list holds an ARC input.
- The Input and Sound mode selects turn any other state outside their options into `None`, so
  Home Assistant resets the select to unknown instead of logging an error and keeping the
  previous option.

## 2.1.1

### Fixed

- **Home Assistant refused every device this adapter published.** The availability entries of the
  discovery payload carried `avty_tpl`. Inside an entry of an `availability` list
  that key expands to `availability_template`, which Home Assistant's schema for such an entry does
  not allow (there the template is `val_tpl`), and the device payload is validated as a whole: HA
  logged "Invalid MQTT device discovery payload" through
  `homeassistant.components.mqtt.discovery` and created nothing of the device. Found on lgtv2mqtt
  ([#20](https://github.com/hobbyquaker/lgtv2mqtt/issues/20)), fixed in `mqtt-interfaces-core`
  0.15.2.
  **After updating**, clear the retained discovery messages once so nothing of the refused payloads
  is left behind (`mosquitto_sub -t 'homeassistant/device/#' -v` shows them; an empty retained
  message on such a topic removes it).
- The core moves from 0.9 to 0.15.2 with this release.

## 2.1.0

### Added

- **Finding the soundbar on the network**: `--discover` browses for Chromecast devices (LG
  soundbars have Chromecast built in) and keeps the ones that answer on the temescal control port
  — the name and model come from the Chromecast TXT record. `--discover-json` for JSON,
  `--discover-timeout` for how long it listens. `-a auto` runs the same scan at start and uses
  what it found; it refuses to start when none or several answer instead of bridging the wrong
  soundbar.
- `--discover-address` for a soundbar on another VLAN: name the device (`172.16.20.180`) or a
  range to sweep for the control port (`172.16.20.0/24`). An mDNS browse is link-local; an mDNS
  reflector does bridge it, but its answers arrive late and not on every attempt (verified across
  two VLANs: found in one 20 second browse, missed in the next), so a named address is the
  reliable way.

- `-a auto` takes the soundbar's dns name when it has one that round-trips; `--discover-ip` pins
  the address. `--install -a auto` persists what was found instead of scanning on every start.
- `--config-schema` marks `address` with `x-discover: "network"` for she's Add-instance flow.

### Changed

- Requires mqtt-interfaces-core ^0.9.0.

## 2.0.3 — 2026-08-29

- mqtt-interfaces-core 0.8: the instance publishes `<name>/maintenance/stats` (memory, CPU share, event loop lag) every 60 s — `--stats-interval`, 0 = off; she shows it on the Instances tab.

## 2.0.2 — 2026-08-29

- `mqttInterfaces.needs` uses the vocabulary the core documents now: `network` (was ["network-host"]) — shown as badges in she's catalog.
- Package description without the Home Assistant discovery clause (discovery is a given for adapters on the core).

## 2.0.1 — 2026-08-27

- Release workflow publishes to npm via OIDC trusted publishing (npm >= 11.5.1), no token secret.
  2.0.0 never reached npm because of this; no functional changes.

## 2.0.0

lgsb2mqtt now runs on [mqtt-interfaces-core](https://github.com/hobbyquaker/mqtt-interfaces-core)
(mqtt-smarthome spec 2.x), like the other adapters of the fleet. Friendly items and topics are
unchanged; see "Upgrading from 1.x" in the README.

### Breaking

- Status payloads are `{val, ts, lc}` JSON by default (`--no-json-payloads` for plain values).
- Raw protocol sets (`<name>/set/<MSG>/<key>`) need `--raw-set`.
- Node ^20.19, ^22.12 or >= 24; the package is an ES module.
- The systemd template unit is the core's (shared `/etc/mqtt-interfaces/broker.env`, state
  directory, `Restart=always`): re-run `--install` once per instance.

### Added

- `<name>/info`, `<name>/maintenance/set/loglevel` and `…/restart` (`--no-maintenance` disables).
- `--config-schema` (JSON Schema of the options, `x-env`/`x-secret`), `--port`,
  `--mqtt-username`/`--mqtt-password`/`--mqtt-tls-ca`, `MQTT_*` fallback variables, journald-aware
  logging, `mqttInterfaces` package field — everything she's Services page needs.

### Changed

- `lib/payload.js` and the MQTT/CLI/installer code are replaced by the core; `yalm`, `mqtt` and
  `yargs` are no longer direct dependencies.

## 1.0.1 — 2026-08-22

- Release workflow creates a GitHub release with the changelog section as notes; can be
  re-run for an existing tag. No functional changes.

## 1.0.0 — 2026-08-22

Complete rewrite of the 0.0.1 prototype.

### Breaking

- Status topics are friendly items (`soundbar/status/volume`, `status/mute`,
  `status/input`, `status/eq`, `status/woofer`, ...) instead of raw protocol fields
  (`status/SPK_LIST_VIEW_INFO/i_vol`). Raw topics are available with `--publish-raw`.
- `set/<item>` uses the same friendly names; `input` and `eq` accept names. Raw
  `set/<MSG>/<key>` still works.
- Speaker levels (`woofer`, `rear_level`, ...) are published in dB relative to their `min`/`max`
  (the protocol reports offsets from `min`).
- `--address` is required (previously defaulted to a private LAN IP).
- The MQTT broker URL option is `--mqtt-url`; `-u` and `--url` keep working as aliases.
  The default changed from `mqtt://mqtt` to `mqtt://localhost`.
- Unknown CLI options are rejected.

### Added

- Home Assistant MQTT discovery (device-based), enabled by default; `--no-ha-discovery`,
  `--ha-prefix`.
- `--install` / `--uninstall`: run as systemd template service `lgsb2mqtt@<name>` with the
  config in `/etc/lgsb2mqtt/<name>.env`.
- All options can be set via environment variables (`LGSB2MQTT_ADDRESS`, `LGSB2MQTT_MQTT_URL`,
  `LGSB2MQTT_NAME`, `LGSB2MQTT_VERBOSITY`, ...).
- `--json-payloads`: status as `{"val", "ts", "lc"}` JSON.
- `set` topics accept mqtt-smarthome style JSON payloads (`{"val": 12}`) in addition to plain values.
- Device info topics: `model`, `firmware`, `uuid`, `name`, `ip`, `power`, `audio_source`,
  `input_list`, `eq_list`, play info.
- Graceful shutdown on SIGINT/SIGTERM: publishes `connected: 0` and closes the MQTT connection.
- `bin` entry (`lgsb2mqtt` command), Dockerfile, README, LICENSE, eslint + prettier, CI,
  release workflow.
- `scripts/dump.js` for protocol exploration, `scripts/live.sh` for checks against a real device.
- Unit tests (node:test).

### Changed

- The soundbar protocol implementation moved from the `lg-soundbar` npm module into this repo
  (`lib/soundbar.js`): correct TCP framing (multiple/partial packets per chunk), reconnect with
  exponential backoff (1 s → 30 s), per-request timeouts that reject with a proper `Error`,
  no more mis-removal of pending requests, listeners are wired before connecting.

### Fixed

- Crash when the soundbar did not answer a `get`/`set` (timeout) — errors are now logged.
- `connected` now drops from `2` to `1` when the soundbar connection is lost.
- Malformed `set` topics (wrong depth) are ignored with a warning instead of sending broken commands.
- Empty payloads are no longer coerced to `0`.

## 0.0.1

- Initial release.
