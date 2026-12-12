# LaCrosse JeeLink Bridge

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![GitHub release](https://img.shields.io/github/release/Lu-Fi/ha-lacrosse-jeelink.svg)](https://github.com/Lu-Fi/ha-lacrosse-jeelink/releases)
[![Installations](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fanalytics.home-assistant.io%2Fcustom_integrations.json&query=%24.lacrosse_jeelink.total&label=installations&color=blue)](https://analytics.home-assistant.io/custom_integrations.json)
[![Validate](https://github.com/Lu-Fi/ha-lacrosse-jeelink/actions/workflows/validate.yml/badge.svg)](https://github.com/Lu-Fi/ha-lacrosse-jeelink/actions/workflows/validate.yml)
[![GitHub last commit](https://img.shields.io/github/last-commit/Lu-Fi/ha-lacrosse-jeelink.svg)](https://github.com/Lu-Fi/ha-lacrosse-jeelink/commits)
[![License](https://img.shields.io/github/license/Lu-Fi/ha-lacrosse-jeelink.svg)](https://github.com/Lu-Fi/ha-lacrosse-jeelink/blob/main/LICENSE)

Home Assistant custom integration for **LaCrosse / TX35 / IT+ temperature and humidity sensors** received via a **JeeLink USB stick** (868 MHz, LaCrosse firmware) — fully local, no cloud, no FHEM required. The protocol handling is modelled on FHEM's proven `36_LaCrosse.pm`.

## Features

- Direct serial connection to the JeeLink stick (57600 baud, `OK 9` telegrams)
- **Automatic sensor discovery**: new sensors appear as devices with temperature, humidity (if present), calculated **dew point** (Magnus formula, identical to FHEM) and a battery-low binary sensor
- **EMT7110** (LaCrosse power/energy plug) and **LevelSender** (DIY tank/cistern fill-level sender) telegrams are decoded too — the LaCrosseITPlusReader sketch already sends them over the same serial port. Each gets its own device and its own ID namespace, so they never show up mislabelled as a LaCrosse weather sensor. See [Entities](#entities) below.
- The JeeLink **internal BMP180 sensor** is decoded from `OK WS 0 2 ...` telegrams and provided as its own device with temperature and barometric pressure entities.
- Second temperature channel (`temperature2`) for sensors with an external probe
- **Outlier filtering**: absolute limits (−50…60 °C, 1…100 %) plus delta filters (10 K / 20 % jumps); a genuine jump is accepted after N consecutive readings at the same new level (configurable)
- **Discovery threshold** (like FHEM's `autoCreateThreshold`): new sensors are only created after N packets within T seconds (default 2/120 s) — one-shot decode flukes and fringe receptions never clutter the registry
- **Battery replacement mode** (like FHEM's `replaceBatteryForSec`): press the per-sensor button, swap the battery within the configured window, and the sensor's new random radio ID is mapped onto the existing device — entities and history are preserved
- Values are **restored after a restart** (RestoreSensor) until fresh packets arrive
- Robust serial handling: DTR hardware reset, automatic recovery from known firmware hangs (`drecvintr exit`, `RFM12 hang`), automatic stick reset on radio silence, automatic reconnect with configurable delay
- **Optional notifications** via a Telegram `notify` entity: connection lost/restored, new sensor discovered, battery low, battery replacement detected
- Debug switch with automatic timeout for troubleshooting reception issues
- Config UI in German and English; ships its own brand icon

## Screenshots

**Integration overview**

![Integration entry listing the LaCrosse JeeLink Bridge with 23 devices and 102 entities](https://raw.githubusercontent.com/Lu-Fi/ha-lacrosse-jeelink/main/docs/01-integration-overview.png)

**Bridge device page**

![Bridge device page with Debug-Modus/Stick-Reset controls, connection diagnostics and the list of connected sensors](https://raw.githubusercontent.com/Lu-Fi/ha-lacrosse-jeelink/main/docs/02-bridge-device-page.png)

**Sensor device page**

![Per-sensor device page with battery replacement button, temperature sensors, diagnostics and activity log](https://raw.githubusercontent.com/Lu-Fi/ha-lacrosse-jeelink/main/docs/03-sensor-device-page.png)

**Options dialog**

![Options dialog: serial port, outlier confirmation, timeouts, firmware init commands and notification settings](https://raw.githubusercontent.com/Lu-Fi/ha-lacrosse-jeelink/main/docs/04-jeelink-optionen.png)

## Hardware

Any board running the **LaCrosseITPlusReader sketch** (the firmware FHEM uses) works:

- **JeeLink v3 / v3c USB stick** — sticks sold as "FHEM JeeLink LaCrosse" are ready to go.
- **DIY Arduino clone** (e.g. Nano with CH340 + RFM69/RFM12 module) flashed with the same [LaCrosse firmware](https://svn.fhem.de/trac/browser/trunk/fhem/contrib/arduino) — this is what the integration was developed and tested on.

The serial handling covers both: 57600 baud (FHEM's default for this firmware), raw mode as a CH340 safety net, and a DTR reset that works on genuine JeeLinks (FTDI) and clones alike, since both wire DTR to the MCU reset for sketch uploads. Firmware quirks are handled identically to FHEM's `36_JeeLink.pm`: `drecvintr exit` and `RFM12 hang` trigger an automatic reset.

Sensors: LaCrosse/Technoline TX25, TX27, TX29 (IT+), TX35, TX37 and compatibles (30.3143, 30.3144, 30.3155, 30.3156, …).

On connect the integration sends the configured firmware init commands (default `7m 10t`: data-rate toggle mask 7 = cycle all three rates 17.241 / 9.579 / 8.842 kbps, toggling every 10 s), so mixed sensor generations are received without manual rate tuning — equivalent to FHEM's `initCommands` attribute and changeable in the options.

## Installation

### Via HACS (recommended)

1. In HACS search for **"LaCrosse JeeLink"**, download, restart Home Assistant
2. **Settings → Devices & Services → Add Integration** → "LaCrosse JeeLink Bridge"

If the integration does not show up in the HACS search yet, add it as a custom repository first: HACS → three-dot menu → **Custom repositories** → add `https://github.com/Lu-Fi/ha-lacrosse-jeelink` with category **Integration**, then continue with step 1.

### Manual

Copy `custom_components/lacrosse_jeelink/` into your `config/custom_components/` directory and restart Home Assistant.

## Configuration

### Setup

| Setting | Description |
|---|---|
| Serial port | The JeeLink's serial device. The dropdown lists detected ports; you can also type a path manually — a stable `/dev/serial/by-id/…` symlink is recommended over `/dev/ttyUSBx`. |
| Auto-discover sensors | When on (default), every sensor whose packet is received creates its entities automatically. Turn off once all your sensors are known to ignore neighbours' sensors. |
| Outlier confirmation count | How many consecutive readings at the same new level must arrive before a jump beyond the delta limit is accepted as real (2–20, default 5). |

### Options (gear icon → "Configure", applied immediately via reload)

| Setting | Default | Description |
|---|---|---|
| Serial port / Auto-discover / Outlier confirmation | — | Same as setup, changeable later. |
| Serial read timeout (s) | `1` | Blocking read timeout on the port — only change for troubleshooting. |
| Reconnect delay (s) | `5` | Wait time before reconnecting after a serial error (1–600 s). |
| Create new sensors after N packets / window (s) | `2` / `120` | A brand-new sensor is only created after N packets within the window (FHEM's `autoCreateThreshold`). Real IT+ sensors send every 4–8 s and pass within seconds; single decode flukes never create devices. `1` = create at the first packet (old behaviour). |
| Auto-remove silent sensors after (h) | `0` (off) | Automatically removes auto-discovered sensors that haven't sent data for this long — e.g. a neighbour's sensor that briefly reached your receiver. Only sensors you have never touched are removed: renaming the device or any of its entities, assigning an area or adding labels/aliases all mark the sensor as *yours* and protect it permanently — a known sensor with an empty battery keeps its entities and its battery-replaced button. Checked every 15 minutes. |
| Battery replacement window (s) | `120` | How long the battery-replacement mode stays armed after pressing the button. |
| Debug mode auto-off (s) | `300` | Verbose logging switches itself off after this time. |
| Radio-silence warning after (min) | `15` | Warn when no radio packet has been parsed for this long even though the serial connection is up (silent firmware hang, antenna problem). A recovery message follows when data resumes. `0` disables the watchdog. |
| Reset stick on radio silence | on | When the radio-silence warning triggers, the stick is reset (DTR) automatically — up to 3 attempts, one per warning period; the counter restarts once data flows again. Same action as the **Stick reset** button. |
| Send notifications | on | Master switch for all notifications. |
| Notify entity | empty | Target `notify.*` entity of the Telegram integration. Empty = no messages, regardless of the switches. |
| Notify: connection / radio silence / new sensor / battery low / battery replaced | all on | Each notification type can be enabled/disabled individually (in addition to the master switch). |
| Firmware init commands | `7m 10t` | Space-separated commands sent to the sketch on every connect — like FHEM's `initCommands` attribute. The default cycles all three data rates every 10 s; users with a homogeneous sensor generation can pin a fixed rate (e.g. `0m 17241r`) to save sensor battery. |

## Entities

### Bridge device ("LaCrosse JeeLink Bridge")

| Entity | Description |
|---|---|
| Connected (`binary_sensor`, diagnostic) | Serial connection to the JeeLink stick is up. Carries the detected firmware banner as a `firmware` attribute; it is also shown as the bridge device's firmware version (e.g. `LaCrosseITPlusReader.10.1s (RFM69 f:868300 r:17241)`). |
| Radio silence (`binary_sensor`, problem, diagnostic) | On while the radio-silence watchdog is triggered (no packet parsed for the configured time despite an open connection). Use it in automations; the stick is also reset automatically (see *Reset stick on radio silence*). |
| Stick reset (`button`) | Performs a DTR hardware reset of the stick (also done automatically on known firmware hangs). |
| Debug mode (`switch`) | Enables verbose logging of every received telegram and every filter decision; auto-off after the configured timeout. |

### Per sensor (one device per radio ID, linked to the bridge)

| Entity | Description |
|---|---|
| Temperature (`sensor`, °C) | Main temperature channel. |
| Temperature2 (`sensor`, °C) | Second channel, only for sensors with an external probe. |
| Humidity (`sensor`, %) | Only created if the sensor actually reports humidity. |
| Dew point (`sensor`, °C) | Calculated from temperature + humidity (Magnus formula, same coefficients as FHEM). |
| Battery (`binary_sensor`, diagnostic) | On = battery low (bit 7 of the humidity byte) in 5 consecutive packets; a single normal packet turns it off. |
| Last received (`sensor`, timestamp, diagnostic) | When the last radio packet of this sensor was received — counts every parsed packet, even ones rejected by the outlier filter. Quantized to full minutes to keep database writes low. Useful for detecting dead sensors (empty battery, out of range) in automations. |
| Battery replaced (`button`) | Arms the replacement mode: swap the battery within the window and the new radio ID is aliased to this device. The button's `replace_active` attribute shows whether the window is currently open. |

### EMT7110 device ("LaCrosse EMT7110 &lt;id&gt;")

Decoded from `OK EMT7110 …` telegrams on the same serial port. Own device, own ID namespace (`emt_<id>`) — not shown as a LaCrosse weather sensor.

| Entity | Description |
|---|---|
| Voltage (`sensor`, V) | Mains voltage. |
| Current (`sensor`, mA) | Current draw. |
| Power (`sensor`, W) | Instantaneous power. |
| Energy (`sensor`, kWh) | Accumulated energy (monotonically increasing counter). |
| Consumer connected (`binary_sensor`) | On = a consumer is drawing power through the plug. |
| Last received (`sensor`, timestamp, diagnostic) | Same semantics as for LaCrosse sensors. |

### LevelSender device ("LevelSender &lt;id&gt;")

Decoded from `OK LS …` telegrams (a DIY/community tank/cistern fill-level sender, not a LaCrosse product). Own device, own ID namespace (`ls_<id>`) — the sender's 4-bit ID would otherwise be indistinguishable from a LaCrosse IT+ radio ID.

| Entity | Description |
|---|---|
| Level (`sensor`, cm) | Fill level of the tank/cistern. |
| Temperature (`sensor`, °C) | Filtered through the same outlier check as LaCrosse temperature sensors. |
| Voltage (`sensor`, V) | Sender battery voltage. |
| Last received (`sensor`, timestamp, diagnostic) | Same semantics as for LaCrosse sensors. |

### JeeLink internal sensor ("JeeLink Internal Sensor")

Decoded from `OK WS 0 2 ...` telegrams emitted by the `InternalSensors` firmware class. Own device and own ID namespace (`internal_0`) — not shown as an external LaCrosse radio sensor.

| Entity | Description |
|---|---|
| Temperature (`sensor`, °C) | Internal BMP180 temperature. |
| Pressure (`sensor`, hPa) | Barometric pressure from the internal BMP180 sensor. |
| Last received (`sensor`, timestamp, diagnostic) | When the last internal-sensor packet was received. |

## Notifications

If a notify entity is configured (and the master switch is on), the integration sends messages for: **connection lost / restored** (serial errors), **radio silence / data resumed** (no packets parsed for the configured time despite an open serial connection; every automatic stick reset attempt is announced as well), **new sensor discovered** (with first readings), **battery low** (once per low-phase per sensor), and **battery replacement detected** (old ID → new radio ID). Every type can be switched on/off individually in the options. Message language follows the Home Assistant system language (German/English).

## Protocol notes

```
OK 9 <id> <flags> <tempMSB> <tempLSB> <hum>
        flags: bit7 = new battery, bits4-6 = type, bits0-3 = channel (2 = probe2)
        temp  = (MSB*256 + LSB − 1000) / 10 °C
        hum   : bit7 = battery low, bits0-6 = humidity (1–100; >100 = no humidity sensor)

OK EMT7110 <idMSB> <idLSB> <voltMSB> <voltLSB> <curMSB> <curLSB> <powMSB> <powLSB> <accMSB> <accLSB> <flags>
        volt  = (MSB*256 + LSB) / 10   V
        cur   =  MSB*256 + LSB         mA
        pow   =  MSB*256 + LSB         W
        acc   = (MSB*256 + LSB) / 100  kWh (accumulated energy)
        flags: bit0 = consumer connected, bit1 = pairing telegram (discarded)

OK LS <id> 0 <levelMSB> <levelLSB> <tempMSB> <tempLSB> <voltByte>
        level = (MSB*256 + LSB − 1000) / 10   cm
        temp  = (MSB*256 + LSB − 1000) / 10   °C
        volt  =  voltByte / 10                 V

OK WS 0 2 <tempMSB> <tempLSB> 255 255 255 255 255 255 255 255 255 <flags> <pressureMSB> <pressureLSB>
        temp     = (MSB*256 + LSB − 1000) / 10   °C
        pressure = MSB*256 + LSB                 hPa
```

## Troubleshooting

- **No data:** check that the stick runs the LaCrosse firmware (not RFM69/JeeLink classic sketches) and that no other process (FHEM, ser2net) holds the port — only one consumer at a time.
- **Sensor values jump:** increase the outlier confirmation count.
- **Reception debugging:** turn on the debug switch and watch the log — every raw line and filter decision is logged for the configured time.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Disclaimer

Community project, not affiliated with LaCrosse Technology or JeeLabs. Use at your own risk.
