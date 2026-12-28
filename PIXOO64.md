# WLED for Divoom Pixoo 64

Mainline [WLED](https://github.com/Aircoookie/WLED) running on the **Divoom
Pixoo 64** (64×64 RGB LED matrix) via a custom bus driver (`BusPixoo`) that
speaks the panel's internal SPI packet protocol. ~30 fps DDP streaming, full
WLED feature set (220 effects, 2D matrix, playlists, Home Assistant, E1.31 /
ArtNet / DDP), OTA updates — no Divoom cloud, no Divoom app.

Stock firmware was: 1 fps over its HTTP API and a mandatory vendor app.
This port: ~30 fps realtime streaming and the entire WLED ecosystem.

There are two MainBoard revisions and **one firmware per revision** — check
[which board you have](#which-board-do-i-have) first. Don't want to build?
Grab the matching binary from
[Releases](https://github.com/acidmiku/pixoo64-wled/releases) and skip to
[Flash](#flash).

![Main board, front](pixoo64/board_front.jpg)
![Main board, back](pixoo64/board_back.jpg)

## Hardware

- **ESP32-WROVER-IE** (ESP32-D0WD-V3 rev 3.1), 8 MB flash (DIO/40 MHz),
  4 MB PSRAM. USB-C is power-only. Two MainBoard revisions exist, see below;
  the photos above show a REV1-2.
- The ESP32 talks to a **separate LED-driver board** over internal SPI:
  **CLK=GPIO25, MOSI=GPIO33, CS=GPIO26**, no MISO, mode 0, MSB first, 8 MHz.
  On REV1-2 no panel-enable GPIO exists — three wires drive everything.
  REV1-1 boards additionally switch the panel's 5V supply via GPIO22, see
  [MainBoard REV1-1](#mainboard-rev1-1-sd-card-slot).
- eFuses (read via `espefuse summary`): secure boot **off**, flash encryption
  **off**, anti-rollback counter 0, UART download **enabled**. The stock
  bootloader has no app-rollback support.

### Which board do I have?

The main board's silkscreen names the revision (`Pixoo64-wifi MainBoard
REV1-x`; on REV1-1 it is on the board's underside). Quicker: a microSD slot on
the board's ESP32 side means REV1-1. Both are visible once the back cover is
off — which you need anyway for the UART connection.

| Silkscreen | Recognize by | Build env | Release name / binary |
|---|---|---|---|
| `Pixoo64-wifi MainBoard REV1-2` | no SD card slot | `pixoo64` | `PIXOO64` / `WLED_<version>_PIXOO64.bin` |
| `Pixoo64-wifi MainBoard REV1-1` | microSD card slot | `pixoo64_rev11` | `PIXOO64_REV11` / `WLED_<version>_PIXOO64_REV11.bin` |

The firmware cannot detect the revision itself, so the choice is made at
build/flash time. The running firmware reports it as `release` on the Info
page and in `/json/info`. WLED's OTA update refuses a binary whose release
name differs from the running one, so OTA cannot cross-flash the other
revision's firmware by accident (UART flashing has no such check).

- REV1-2 firmware on a REV1-1 board: runs, but the panel stays dark (its
  supply is never switched on).
- REV1-1 firmware on a REV1-2 board: avoid — it drives GPIO22, whose function
  on REV1-2 is unknown.

### MainBoard REV1-1 (SD card slot)

On this revision the LED-driver board's 5V supply (connector CN1) is switched by
**GPIO22** (R2 → Q3 → high-side MOSFET). Until GPIO22 goes high the panel stays
dark. Switching it on hard charges the driver board's capacitors all at once;
the inrush pulls the 5V rail down and the ESP32 brownout-resets (WLED error
`E91`, [issue #1](https://github.com/acidmiku/pixoo64-wled/issues/1)).

Build env **`pixoo64_rev11`** handles this in firmware (`-D PIXOO64_PWR_PIN=22`):
once per boot, before WiFi starts, `BusPixoo` soft-starts GPIO22 with a 20 kHz
PWM ramp (400 ms; 4× slower if the previous reset was a brownout), waits 300 ms
for the driver board to boot, then sends the LED-current and brightness
commands. No hardware modification is needed. Verified on an unmodified REV1-1:
cold boots, full-white load and LED-settings saves without brownout.

- **Do not** assign GPIO22 as WLED relay pin — the bus owns it; if the relay
  holds it, the panel never powers up.
- Tuning flags if your unit still browns out: `PIXOO64_PWR_RAMP_MS` (default
  400), `PIXOO64_PWR_PWM_FREQ` (default 20000 Hz), `PIXOO64_PWR_SETTLE_MS`
  (default 300).
- Already did the hardware workaround from issue #1 (R2 lifted, wire from the
  AMS1117 5V to CN1)? Then the panel is always powered and either firmware
  works; `pixoo64_rev11` can only switch the panel after the mod is undone.
- Coming from a REV1-1 that runs the `PIXOO64` build: OTA to
  `PIXOO64_REV11` is refused once because of the release-name change — tick
  **Ignore firmware validation** on the update page, or flash via UART. Later updates work normally.

## LED board packet protocol

Every SPI message is a packet:

```
0xAA | len_lo | len_hi | cmd | payload(len bytes) | 0xBB
```

`len` counts payload bytes only (excludes the 4-byte header and the tail).

| cmd  | meaning | payload |
|---|---|---|
| `0x00` | frame data | `width*height*3` bytes RGB888, pixel `y*64+x`, R,G,B order, top-left origin |
| `0x01` | brightness | 1 byte, 0–100 |
| `0x21` | padding | zeros (see below) |
| `0x22` | LED current | 3 bytes `{75,75,75}`, sent once at boot |

A full frame is the DATA packet (`4 + 12288 + 1` bytes) **immediately followed
by a 240-byte UNUSED padding packet** (`AA EB 00 21 <235 zeros> BB`) — the
driver board's SPI DMA chunk is 240 bytes and it ignores the tail of a frame
without it. The whole 12533-byte frame is one SPI transfer (one CS assertion):
~12.5 ms at 8 MHz, theoretically ~75 fps.

Protocol reference: the [ESPHome `pixoo` component](https://esphome.io/components/display/pixoo/)
([PR #16974](https://github.com/esphome/esphome/pull/16974), proven on real
hardware) — `BusPixoo` is a line-faithful port of it into WLED's bus API.

## Build

```
git clone https://github.com/acidmiku/pixoo64-wled.git
cd pixoo64-wled             # lands on the pixoo64 branch (repo default)
pip install platformio      # skip if you already have PlatformIO Core
pio run                     # builds both envs (~1.34 MB each):
                            #   .pio/build/pixoo64/firmware.bin        (REV1-2)
                            #   .pio/build/pixoo64_rev11/firmware.bin  (REV1-1)
```

`pio run -e pixoo64` or `pio run -e pixoo64_rev11` builds just one. Each build
also copies its image to `build_output/release/WLED_<version>_<release name>.bin`
(+ `.gz`) — the files to attach to a GitHub release. Platform/toolchain and
libraries download automatically on first build.

- Envs `pixoo64` and `pixoo64_rev11` in `platformio_override.ini` share
  `[pixoo64_common]`: `esp-wrover-kit`, flash 8 MB DIO/40 MHz, PSRAM, partition
  table `tools/pixoo64_partitions.csv`. They differ only in release name and
  `PIXOO64_PWR_PIN`.
- The partition CSV preserves the **stock Divoom offsets** (dual 2560 KB OTA
  slots + 3008 KB FS) so the stock bootloader keeps working and stock restore
  stays a single full-dump write. The FS partition **must be labeled `spiffs`**
  — WLED mounts LittleFS by that label; anything else silently fails and no
  config persists.
- Driver code: `wled00/bus_manager.{h,cpp}` (`TYPE_PIXOO64 = 72`, guarded by
  `WLED_ENABLE_PIXOO64`), default bus/pins via build flags.

## Flash

You need one UART session (USB-UART adapter, 3.3 V): GND/TX/RX, and **strap
IO0 to GND** to enter download mode (remove the strap to run). **Back up the
stock firmware first** — it's your restore path:

```
esptool --port COMx --baud 921600 read-flash 0x0 0x800000 stock_backup.bin
```

Then flash WLED into both OTA slots, the fixed partition table, and erased
otadata (deterministic boot). `firmware.bin` is the image for **your** board
revision ([which one?](#which-board-do-i-have)): `.pio/build/pixoo64/` (REV1-2)
or `.pio/build/pixoo64_rev11/` (REV1-1), or the matching
`WLED_<version>_PIXOO64[_REV11].bin` from Releases:

```
esptool --port COMx --baud 921600 write-flash \
  0x10000 firmware.bin 0x290000 firmware.bin \
  0x8000 partitions.bin \
  0xD000 pixoo64/otadata_erased.bin
```

- **`partitions.bin` is required** (`.pio/build/<env>/partitions.bin` after
  building — identical for both envs — or from Releases): the stock Divoom table labels the
  filesystem partition `storage`, but WLED mounts LittleFS by the label
  `spiffs`. Without it the panel runs but **persists nothing** — WiFi and
  config are lost on every reboot (`fs.t: 0` in `/json/info`). Offsets and
  sizes are otherwise identical to stock, so stock restore stays a single
  full-dump write. (Early release notes omitted this file — if you flashed
  without it, re-flash just `0x8000 partitions.bin`; no need to redo the rest.)
- `pixoo64/otadata_erased.bin` is in this repo — 8192 bytes of 0xFF, i.e. an
  erased otadata partition.

**Panel already closed with no UART and a broken FS?** A community member
repaired theirs over WiFi: an OTA-flashed intermediate firmware that rewrites
only the 0x8000 partition sector, then reboots — afterwards normal OTA works.
See the r/WLED thread linked from the repo discussions if you need that path.

First boot: `WLED-AP` (password `wled1234`) → http://4.3.2.1 → set your WiFi.

**From then on, OTA over WiFi:** WLED UI → Security & Updates, or
`curl -F "update=@firmware.bin" http://<ip>/update`. Verified working. OTA only
accepts firmware with the same release name (`PIXOO64` or `PIXOO64_REV11`) as
the running one.

**Restore stock:** `esptool write-flash 0x0 stock_backup.bin`. Stock images
are unsigned and the bootloader does no rollback, so this always works.

## Recommended first-boot config

- **2D matrix** (applies after a reboot): Config → 2D Configuration → one
  64×64 panel, top-left origin, no serpentine. JSON equivalent:
  ```json
  {"hw":{"led":{"matrix":{"mpc":1,"panels":[{"b":0,"r":0,"v":0,"s":0,"x":0,"y":0,"w":64,"h":64}]}}}}
  ```
  The bus is already plain row-major, so this maps 1:1.
- **Streaming:** DDP to UDP port 4048 (PUSH flag on the last packet of a
  frame). Example sender: [`pixoo64/soak_ddp.py`](pixoo64/soak_ddp.py) —
  measured ~29 fps sustained. Avoid WLED's legacy realtime UDP (DNRGB) for
  full frames: it flushes per packet.

## Gotchas (all hit in practice)

- JSON API POSTs require `Content-Type: application/json`, else HTTP 413.
- `fs:{t:0}` in `/json/info` = LittleFS not mounted = wrong FS partition label.
- Silent UART + orange panel never appearing = IO0 still strapped to GND.
- Detached antenna pigtail = -82 dBm and UDP hiccups.
- REV1-1: WiFi/UI fine but panel dark = `PIXOO64` (REV1-2) firmware, or GPIO22
  still assigned as relay pin. Error `E91` (brownout) = panel supply switched
  on hard, e.g. via the relay pin — use `pixoo64_rev11` instead.
- OTA error "Firmware release name mismatch" = binary for the other board
  revision (or the one-time `PIXOO64` → `PIXOO64_REV11` switch on REV1-1).

## Credits

- [Aircoookie/WLED](https://github.com/Aircoookie/WLED) (v16.0.1, `Niji`)
- [ESPHome pixoo component](https://github.com/esphome/esphome/pull/16974) —
  protocol reference implementation
- [amnemonic/Pixoo64](https://github.com/amnemonic/Pixoo64) — stock firmware
  dumps used during recon
