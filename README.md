# Dead Man's Switch

Dead Man's Switch adds an anti-forensic boot check to ESP32 security firmware.
It can wipe data on failure. The default build runs in SAFE_MODE.

[![Release](https://img.shields.io/github/v/release/LxveAce/deadmans-switch?sort=semver)](https://github.com/LxveAce/deadmans-switch/releases)
[![Gate: firmware-agnostic](https://img.shields.io/badge/gate-firmware--agnostic-blue)](docs/FIRMWARE-SUPPORT.md)
![Platform: ESP32](https://img.shields.io/badge/platform-ESP32-blue)
[![License](https://img.shields.io/github/license/LxveAce/deadmans-switch)](LICENSE)
[![Stars](https://img.shields.io/github/stars/LxveAce/deadmans-switch?style=social)](https://github.com/LxveAce/deadmans-switch/stargazers)

**[Releases](https://github.com/LxveAce/deadmans-switch/releases)** · **[Docs](docs/SPEC.md)** · **[Changelog](CHANGELOG.md)** · **[Cyber Controller](https://cybercontroller.org)** · **[Discord](https://discord.gg/lxvelabs)**

Successor to [Suicide Marauder](https://github.com/LxveAce/Suicide-Marauder), the original ESP32 anti-forensic wipe system.

> ⚠️ **Authorized, lawful use only.** This is a security-research tool. Use it only on devices you own or have explicit permission to test. It permanently destroys data by design. Provided as-is, no warranty; you assume all risk. See [DISCLAIMER.md](DISCLAIMER.md).

---

<!-- STATUS-ROADMAP:START -->
## Status

**Latest release: [v1.0.0](https://github.com/LxveAce/deadmans-switch/releases)**: cross-platform
provisioner binaries plus a green release pipeline. The boot-gate firmware is complete and ships through
[Cyber Controller](https://github.com/LxveAce/cyber-controller).

I validated live erasure on two classic ESP32 boards in June 2026. Tests on sacrificial S2, S3,
C3, C5 and C6 boards are still pending.

The standalone firmware build fails at the link stage with arduino-esp32 3.x.
That job uses `continue-on-error`, so a green release pipeline doesn't mean the firmware
built. See [the CI diagnosis](docs/CI-STATUS.md).

I plan to test more boards and firmware, bring the serial commands under
[one specification](docs/SPEC.md) and add a physical key that fails closed. The planned
host flasher for Tails images will check signatures and checksums and accept only removable
targets. See the [changelog](CHANGELOG.md) for past releases.
<!-- STATUS-ROADMAP:END -->

---

## What it does

A firmware-agnostic **dead-man gate** that sits between power-on and your security firmware. If the operator cannot authenticate, or the hardware kill line is cut, the device obliterates its own flash, SD card, and (optionally) its boot chain before anything can be recovered.

Dead Man's Switch is not tied to any single firmware. The **Guardian** variant works with any ESP32-based firmware: Marauder, GhostESP, Bruce, HaleHound, Meshtastic, or anything else. The **Fork** variant integrates directly into ESP32 Marauder for tighter coupling (and fits all flash sizes, including 4 MB).

> **This is a DEFENSIVE, owner-only tool**, in the same category as Kali's LUKS Nuke, GrapheneOS's duress PIN, and BusKill. It is for protecting hardware you own, not for evading lawful process. Read [`docs/SAFETY.md`](docs/SAFETY.md) and [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md) before flashing or arming anything.

---

## How it gates

The gate runs once, early in boot, before the host firmware's UI loads. Its behavior is fail-safe by design:

- **Unprovisioned → can never wipe.** A board with no `guardcfg` config behaves like plain firmware. Destruction is physically impossible.
- **Master-disarmed (default) → can never wipe.** The `armed` flag defaults to `0`. Destruct is impossible unless explicitly armed.
- **Correct password always boots and never wipes**, regardless of switch state (after the dead-man pre-check).
- **Wrong password ×N → wipe.** A power-cycle-safe attempt counter is persisted *before* responding, so a mid-attempt reset cannot reset it. The default threshold is **2**.
- **Dead-man line cut → wipe (when armed).** A hardware arming GPIO must read the "armed" level. Cut, unplug, or tamper with the wire and the board wipes.

The full state machine, NVS schema, and invariants are defined in [`docs/SPEC.md`](docs/SPEC.md), the canonical contract that firmware, host tooling, and partition tables all conform to.

---

## Features

- **ROM SPI bypass brick.** Bypasses the IDF flash protection layer via the ESP32's ROM SPI driver to erase the running application from within itself. Hardware-validated on a CYD 2432S028 during development.
- **Overwrite-then-erase + verify.** A forensic-grade wipe of internal partitions: random overwrite, then erase, then a **raw-read** verification (`esp_flash_read`) that every byte is `0xFF`, so an erased sector verifies correctly even under Flash Encryption (T2).
- **SD full-LBA raw wipe.** Raw sector-level erasure of the entire SD card (LBA 0 through last sector) via the SDMMC host driver, bypassing the filesystem. Multi-pass support with secure-erase patterns, and a file-level overwrite fallback when raw access is unavailable.
- **Guardian dead-man gate.** A standalone, firmware-agnostic factory partition that gates boot, then jumps to an unmodified firmware in OTA. Works with any ESP32-based firmware, not just Marauder.
- **Password parity validation.** A PBKDF2-HMAC-SHA256 password challenge at boot, constant-time compared. Plaintext is never stored, logged, or transmitted. Host-side provisioning only.
- **2-fail wipe.** A power-cycle-safe attempt counter persisted before responding. Two wrong passwords and everything wipes. Fails closed: if the counter cannot persist, the gate never degrades to unlimited guesses.
- **GPIO dead-man switch.** A hardware arming line tied to a GPIO pin. Cut the wire, unplug it, or tamper with it and the board wipes. Host tooling rejects non-fail-safe pull/level combinations.
- **Brownout hardening.** Hardware brownout detection, ADC voltage monitoring, brownout event logging to NVS, and fast-wipe prioritization. A low-voltage boot **suppresses destruction but still requires the correct password**, so there is no free gate skip.
- **Fast wipe mode.** Skip the SD wipe and go straight to flash erase plus boot brick in seconds. Meant for battery-powered or brownout-prone deployments.
- **Dashboard hooks.** A serial command interface for remote management by [Cyber Controller](https://github.com/LxveAce/cyber-controller) or any host tool. `SM_STATUS` and `SM_INFO` are read-only queries; `SM_WIPE` routes into the password-authenticated wipe flow. `SM_ARM` / `SM_DISARM` / `SM_SET_PASSWORD` are recognized but reply that they require re-provisioning from the host, because the `armed` flag and password hash live in the `guardcfg` NVS image and are not modifiable at runtime. There is no `SM_FW_VERSION` command; the firmware version is a field inside the `SM_INFO` response. See [`docs/SPEC.md`](docs/SPEC.md) §6.1 for the canonical command table.
- **Multiple input backends.** Serial (default, headless), on-screen touch keypad, M5StickC buttons, M5Cardputer QWERTY, and Marauder Mini joystick gate-input drivers.

---

## Supported boards

| Board | Status | Notes |
|-------|--------|-------|
| ESP32 classic (Gold, CYD, DevKit) | **Hardware-validated** | Live erase on the CYD 2432S028 and a blank ESP32 dev board. The Gold ran in `SAFE_MODE` only. |

I tested both builds in June 2026 while developing Suicide Marauder, the project that became Dead Man's Switch.

- **CYD 2432S028.** The dead-man trigger erased the entire flash. The esptool read-back showed `0xFF` throughout the bootloader, partition table, app, NVS, storage and gate configuration.
- **Blank classic ESP32.** The [standalone Guardian build](firmware/guardian/README.md#status) erased the whole flash after two wrong passwords. The entire flash read back as `0xFF`.

Neither live test log is committed here. [`docs/HARDWARE-TEST.md`](docs/HARDWARE-TEST.md) records a later test on a Lonely Binary ESP32 Gold in `SAFE_MODE`. That run erased no data.

---

## Board & firmware support

The [firmware support table](docs/FIRMWARE-SUPPORT.md) covers each Cyber Controller
profile. It separates the boards tested on hardware from those still awaiting validation
and those outside this project's scope.

| | Status |
|---|---|
| **Shipped + hardware-validated** | Marauder **FORK** on the CYD 2432S028. I tested **GUARDIAN** separately on a blank classic ESP32, standalone only. |
| **Provisionable, not yet HW-validated** | ESP32-S2 / S3 / C3 / C5 / C6 (the stage-3 self-brick falls back to `esp_flash` off classic ESP32). C5 is host-provisionable now (0x2000 bootloader); its firmware build waits on the upstream Marauder C5 port. |
| **Architecturally supported (GUARDIAN), not yet wired** | *Any* ESP32 firmware in `ota_0`: GhostESP, Bruce, HaleHound, Meshtastic, ESP32-DIV, … (needs 8 MB+). |
| **Out of scope (not an ESP32 boot-gate problem)** | Non-ESP32 targets: RTL8720/BW16 (Realtek AmebaD), Flipper Zero (STM32), Raspberry Pi SD images, Orbic/ADB. |

The **Guardian** variant is firmware-agnostic: it gates boot at the `factory` partition and jumps to whatever
firmware lives in `ota_0`, so adding a new *ESP32* firmware needs no source changes (see the matrix doc §4).
The **Fork** variant integrates directly into ESP32 Marauder for tighter coupling and fits 4 MB. Adding a new
*chip* means adding its ROM-SPI entry points + partition offsets; adding a non-ESP32 *platform* means a
separate, platform-native mechanism, not a port of this gate.

---

## Variants

### Fork *(default, all flash sizes including 4 MB)*
The gate is compiled **into** a fork of ESP32Marauder and called early from `setup()`, reusing Marauder's own display/keyboard/SD drivers so the password prompt works on every hardware class with almost no new UI code. Self-destruct erases every other partition, the SD, and finally its own boot chain.

### Guardian *(firmware-agnostic, 8 MB+ only)*
A separate tiny **factory** app gates boot, then sets the boot partition and restarts into an **unmodified** firmware in `ota_0`. This gives a cleaner GPL boundary and a cleaner brick (the gate is not erasing its own running region until the very end, and can re-assert via factory fallback). It does not fit in 4 MB: 8 MB minimum, 16 MB preferred.

---

## Tiers

### T1 (default)
No Secure Boot / Flash Encryption. The board is data-wiped but **reflashable**. Good for dev/demo and most threat models.

### T2 (opt-in, IRREVERSIBLE)
Secure Boot v2 + Flash Encryption release mode + `brick=1`. The gate cannot be reflashed past and the erased ciphertext is meaningless. eFuse burns are **permanent**.

---

## Safety: SAFE_MODE by default

Every build script and CI job defaults to `SUICIDE_SAFE_MODE=1`. In SAFE_MODE the entire detect → arm → trigger → erase chain runs against a dedicated **scratch** partition with a dummy key and only **logs** the simulated destruction. It never touches a live partition. If a SAFE_MODE build's partition table has no `scratch` partition, the firmware refuses to simulate (it logs an error and performs **zero** erases).

A real destruct chain requires explicitly passing `--no-safe-mode`, and a live-brick build requires `--allow-live-brick` on top of that. **CI never produces a live-brick build.** I tested live erasure only on the two classic ESP32 boards listed above. Live tests are manual and use sacrificial hardware (see [`docs/SPIKE-PLAN.md`](docs/SPIKE-PLAN.md)).

---

## Quickstart

1. **Read the safety docs first:** [`docs/SAFETY.md`](docs/SAFETY.md), [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md).
2. **Understand the contract.** [`docs/SPEC.md`](docs/SPEC.md) is the single source of truth for names, NVS keys, offsets, build flags, and the state machine.
3. **Build in SAFE MODE.** Use `scripts/build.ps1` (Windows) or `scripts/build.sh` (Linux/macOS), which default to `SUICIDE_SAFE_MODE=1`:
   ```sh
   ./scripts/build.sh --board esp32 --variant fork --tier T1
   ```
   Options: `--board {esp32|esp32s2|esp32s3|esp32c3|esp32c6}`, `--variant {fork|guardian}`, `--tier {T1|T2}`, `--input {serial|touch|mini_kb|cardputer|buttons}`, `--backend {arduino-cli|pio}`.
4. **Provision a device.** `host/provision.py` (password via stdin/getpass, **never argv**) produces a `guardcfg.bin` NVS image, a `bundle.json` flash manifest, and (Guardian only) a blank `otadata.bin`.
5. **Flash.** Either via CI bundle artifacts, or through [Cyber Controller](https://github.com/LxveAce/cyber-controller), the host that carries the provisioned bundle to the board.

The host provisioner needs only the Python 3.9+ standard library for everything security-relevant; its one external dependency is the NVS partition image generator (`esp-idf-nvs-partition-gen`, pinned in [`host/requirements.txt`](host/requirements.txt)).

---

## Cyber Controller integration

Dead Man's Switch is built to be vendored into [Cyber Controller](https://github.com/LxveAce/cyber-controller) as a **git submodule**. Cyber Controller imports `host/provision.py` directly. Through it you get:

- Remote status monitoring via the serial dashboard (arm/disarm is applied by re-provisioning, not a runtime toggle).
- Host-side password provisioning (plaintext never touches the device).
- One-click flash of Dead Man's Switch builds to connected boards.

The plain-Marauder flash path stays unchanged, and every duress control is behind an opt-in that is **off** by default. See [`flasher-integration/PLAN.md`](flasher-integration/PLAN.md) for the shipped integration contract.

---

## Related projects

| Project | What it is |
|---|---|
| **[Cyber Controller](https://github.com/LxveAce/cyber-controller)** | This app uses Dead Man's Switch as a submodule for host provisioning and one-click flashing. See [cybercontroller.org](https://cybercontroller.org). |
| **[Headless Marauder GUI](https://github.com/LxveAce/headless-marauder-gui)** | This standalone Marauder controller flashes several kinds of firmware. It doesn't use Dead Man's Switch. |
| **[Suicide Marauder](https://github.com/LxveAce/Suicide-Marauder)** | I kept the original project online for reference. Dead Man's Switch replaces it. |

---

## Security

Found a way past the gate, or a way to pull the password? Email **lxveace@proton.me**. Please don't open a public issue for anything security-sensitive. The reporting process, scope (gate bypass, password extraction, incomplete wipe), and what's explicitly out of scope are in [`SECURITY.md`](SECURITY.md).

Unprovisioned or disarmed boards can never wipe, plaintext passwords are hashed host-side and never stored or transmitted, and the attempt counter fails closed. Read the threat model in [`docs/THREAT-MODEL.md`](docs/THREAT-MODEL.md).

---

## Contributing

Host-side tests are plain `pytest`:

```sh
cd host
pip install -r requirements.txt
pytest
```

The tests check that passwords stay off the command line, provisioning fails closed, and
the provisioner selects the right bootloader offset for each chip. Keep firmware changes
consistent with [the shared specification](docs/SPEC.md). See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Layout

```
deadmans-switch/
├── README.md                      <- you are here
├── CHANGELOG.md / SECURITY.md / CONTRIBUTING.md / DISCLAIMER.md / LICENSE
├── .github/workflows/             <- CI matrix -> per-board SAFE_MODE bundles
├── docs/
│   ├── SPEC.md                    <- canonical interface contract (source of truth)
│   ├── SAFETY.md                  <- read before flashing / arming / testing
│   ├── THREAT-MODEL.md
│   ├── FIRMWARE-SUPPORT.md        <- gate-support matrix (per firmware/chip)
│   ├── ARCHITECTURE.md
│   ├── HARDWARE.md                <- wiring guides
│   ├── PROVISIONING.md
│   ├── RESEARCH-DIGEST.md
│   ├── SPIKE-PLAN.md              <- manual test plan for sacrificial boards
│   ├── HARDWARE-TEST.md           <- validation log (classic ESP32)
│   ├── CI-STATUS.md               <- firmware-build CI diagnosis
│   └── LICENSING.md               <- GPL/LGPL distribution notes
├── firmware/
│   ├── bootgate/                  <- gate headers + impl + input drivers
│   ├── guardian/                  <- standalone firmware-agnostic gate
│   ├── integration/               <- Marauder fork hook point
│   ├── partitions/                <- 4 MB / 8 MB / 16 MB / Guardian partition CSVs
│   └── test_harness/              <- SAFE_MODE bench
├── host/
│   ├── provision.py               <- builds guardcfg.bin + bundle.json
│   └── tests/                     <- pytest suite for the provisioner
├── scripts/
│   ├── build.ps1 / build.sh       <- parameterized build (board/variant/tier/input)
│   └── build_test_harness.{ps1,sh}
└── flasher-integration/
    └── PLAN.md                    <- shipped Cyber Controller integration contract
```

---

## Credits & license

Thanks to **justcallmekoko** for [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder).
The base firmware and the display, keyboard and SD drivers all come from that project. I added
an owner-only defensive layer. The Fork variant uses a pinned checkout of ESP32Marauder.
This repository doesn't include a copy of the upstream source.

I started with **[Suicide Marauder](https://github.com/LxveAce/Suicide-Marauder)**, the first ESP32 anti-forensic wipe system with boot password gating, automatic wipe on failed attempts, and a hardware dead-man switch. Dead Man's Switch supports more boards and firmware.

Dead Man's Switch and ESP32Marauder both use the [MIT License](LICENSE).
Thanks to me-no-dev for ESPAsyncWebServer (LGPL-3.0) and Espressif for the host's
NVS partition generator (Apache-2.0). Before you redistribute binaries, read the
[distribution notes](docs/LICENSING.md) for statically linked LGPL components,
including ESPAsyncWebServer.

### Libraries and build tools

The Arduino build pulls in several other people's work. Thanks to the maintainers
who make it possible to build for these boards.

| Project | Maintainer or author | Upstream license |
|---|---|---|
| Arduino core for ESP32 and ESP-IDF | Espressif Systems | LGPL-2.1 and Apache-2.0, respectively |
| Mbed TLS | Mbed TLS contributors | Apache-2.0 or GPL-2.0-or-later for dual-licensed files |
| M5Cardputer | M5Stack | MIT |
| ArduinoJson | Benoit Blanchon | MIT |
| LinkedList | Ivan Seidel | MIT |
| GFX and SSD1306 | Adafruit Industries | BSD |
| BusIO | Adafruit Industries | MIT |
| NeoPixel | Adafruit Industries | LGPL-3.0 |
| TFT_eSPI | Bodmer and contributors | Mixed. See the [original notices and font terms](https://github.com/Bodmer/TFT_eSPI/blob/master/license.txt) |
| TinyGPSPlus | Mikal Hart | LGPL-2.1-or-later |
| Arduino CLI | Arduino | GPL-3.0 |
| PlatformIO Core | PlatformIO | Apache-2.0 |

The flasher uses esptool by Fredrik Ahlberg, Angus Gratton and Espressif Systems
(GPL-2.0-or-later). Thanks to Holger Krekel and the pytest contributors for the
host test runner (MIT), and to the PyInstaller maintainers for packaging the
provisioner (GPL-2.0-or-later with the PyInstaller exception).

---

## Connect

**Discord:** [discord.gg/lxvelabs](https://discord.gg/lxvelabs) · **GitHub:** [@LxveAce](https://github.com/LxveAce) · **Email:** LxveLabs@proton.me (business) · lxveace@proton.me (direct) · **Sites:** [lxvelabs.com](https://lxvelabs.com) · [cybercontroller.org](https://cybercontroller.org)

---

Built by LxveAce · a LxveLabs project

Hardware supported by PCBWay. LxveLabs is developing a board in collaboration with [PCBWay](https://www.pcbway.com).
