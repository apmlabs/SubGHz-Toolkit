# SubGHz Toolkit (pre-built for Flipper Zero)

Reverse engineer Flipper Zero SubGHz protocols and decrypt KeeLoq manufacturer codes.

**Original author**: [RocketGod](https://github.com/RocketGod-git/RocketGods-SubGHz-Toolkit)

## Pre-built .fap files

| File | Firmware | API |
|------|----------|-----|
| `dist/tester.fap` | Official 1.4.3 | 87.1 |
| `dist/tester_unleashed.fap` | Unleashed unlshd-086 | 87.6 |

## Install

1. Download the correct .fap for your firmware
2. Copy to Flipper SD card: `apps/SubGhz/tester.fap`
3. Open from Flipper menu: Apps → Sub-GHz → tester

## What it does

- Shows SubGHz protocol implementation details
- Decrypts KeeLoq manufacturer codes using the Flipper's hardware secure enclave
- Exports decrypted keys to SD card as `keeloq_mfcodes_user`

## License

GPL-3.0 — see [LICENSE](LICENSE)


## Codex development

Start Codex in this directory. [AGENTS.md](AGENTS.md) defines the project role; [PROGRESS.md](PROGRESS.md) is the current handover and work log; [.codex/knowledge/INDEX.md](.codex/knowledge/INDEX.md) indexes detailed inherited knowledge. Original history and Kiro skills remain preserved.
