# SubGHz Toolkit (pre-built for Flipper Zero 1.4.3)

Reverse engineer Flipper Zero SubGHz protocols and decrypt KeeLoq manufacturer codes.

**Original author**: [RocketGod](https://github.com/RocketGod-git/RocketGods-SubGHz-Toolkit)

## Pre-built .fap

`dist/tester.fap` — built against official Flipper Zero firmware **1.4.3** (API 87.1).

## Install

1. Download `dist/tester.fap`
2. Copy to Flipper SD card: `apps/SubGhz/tester.fap`
3. Open from Flipper menu: Apps → Sub-GHz → tester

## What it does

- Shows SubGHz protocol implementation details
- Decrypts KeeLoq manufacturer codes using the Flipper's hardware secure enclave
- Exports decrypted keys to SD card

## Building from source

```bash
# Clone official Flipper firmware
git clone --branch 1.4.3 https://github.com/flipperdevices/flipperzero-firmware.git
cd flipperzero-firmware
git submodule update --init

# Copy this app
mkdir -p applications_user/subghz_toolkit
cp subghz_toolkit.c application.fam subghz_toolkit.png applications_user/subghz_toolkit/

# Build
./fbt fap_tester
# Output: build/f7-firmware-D/.extapps/tester.fap
```

## License

GPL-3.0 — see [LICENSE](LICENSE)
