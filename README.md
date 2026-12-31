# AtomS3 GAOMON Mini Split IR Controller

Local Home Assistant control of a GAOMON 18,000 BTU mini split (L Panel indoor unit, IR remote only, no Wi-Fi) using an M5Stack AtomS3 Lite running ESPHome. No cloud, no app.

The result is a normal Home Assistant thermostat entity with Off, Auto, Cool, Heat, Fan and Dry modes, target temperature, fan speed and vertical swing. An IR receiver keeps Home Assistant in sync when someone uses the physical remote.

## The protocol

The GAOMON remote sends **TCL112** frames: 14 bytes starting `23 CB 26 01 00`, with TCL's byte layout and checksum (sum of the first 13 bytes). ESPHome's log doesn't name the protocol because TCL112 has no dumper, so it only shows raw Pronto codes.

The catch is the timing. GAOMON uses much longer bit spaces than stock TCL:

| | Stock TCL112 (ESPHome) | GAOMON remote (measured) |
|---|---|---|
| Header mark / space | 3100 / 1650 µs | 3000 / 1600 µs |
| Bit mark | 500 µs | 500 µs |
| Zero space | 350 µs | 1050 µs |
| One space | 1100 µs | 2100 µs |

It also differs in two default bits: byte 8 is `0x00` (stock TCL sends `0x40`) and byte 12 always has `0x80` set.

So `esphome/components/tcl112/` is a copy of ESPHome's built-in `tcl112` climate component (from 2026.12.2), changed only in those timings and two bits. It overrides the built-in component through `external_components`.

## Hardware

- **M5Stack AtomS3 Lite** (ESP32-S3)
- **38 kHz IR receiver** (TSOP38238, VS1838B or a KY-022 board)
- Male-to-female Dupont jumpers
- USB-C power near the indoor unit

| Receiver pin | AtomS3 Lite header |
|---|---|
| VCC | **3V3** (not 5V: the signal goes straight into the ESP32) |
| GND | GND |
| OUT | **G7** |

IR is sent from the Atom's built-in LED on GPIO4. It's weak, so mount the Atom within a few meters of the indoor unit with a clear line of sight. Point the receiver into the room, toward where people use the remote.

### Optional: stronger transmitter

If the built-in LED can't reach the unit, add a transistor-driven IR LED and switch `remote_transmitter` to `GPIO8` (the line is already in the YAML, commented out):

```
G8 --[1k]--> base of 2N2222 / 2N3904
emitter -> GND
5V --[39 ohm]--> IR LED anode (long leg); LED cathode -> collector
LED: 940 nm 5 mm, e.g. Vishay TSAL6200
```

## Install

1. Copy `esphome/components/` into your ESPHome config folder so it sits at `/config/esphome/components/tcl112/`.
2. Copy `esphome/shop-mini-split.yaml` into `/config/esphome/`.
3. Add the secrets from `esphome/secrets.yaml.example` to your ESPHome secrets. Generate the API key with `openssl rand -base64 32`.
4. Flash it over USB the first time, then over the air after that.
5. Adopt the device in Home Assistant with the same API key.

If the link step fails with `undefined reference to vtable for esphome::tcl112::Tcl112Climate`, `tcl112.cpp` didn't get into the build. Check that it's in the folder (about 6 KB, not renamed to `.txt`), then run **Clean Build Files** and install again.

## Home Assistant

`home-assistant/` has the dashboard card and the automations I use. The entity IDs are from my setup, so change them to match yours.

| Automation | What it does |
|---|---|
| `off-while-shop-door-open.yaml` | Saves the current settings and turns the unit off after the big door has been open 5 minutes, then restores them 1 minute after it closes. |
| `off-when-leaving-shop.yaml` | Turns it off when Alarmo arms away, or when the shop deadbolt has been locked 15 minutes with no person on the shop cameras. |
| `freeze-protection.yaml` | Below 40°F outside, with the unit off and the door closed: Heat at 61°F (the unit's minimum). Off again after 30 minutes above 45°F. |
| `heat-protection.yaml` | Above 90°F outside, with the unit off and the door closed: Cool at 82°F. Off again after 30 minutes below 85°F. |

The two protection automations only act when the unit is off, so they never override a setting someone chose. They do come back on about a minute after it's turned off by hand while it's that cold or hot outside.

IR is one-way, so Home Assistant's state is what it last sent, or what the receiver last heard from the remote.
