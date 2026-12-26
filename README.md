# FM-1 Wireless Research Bundle — Index (README)

[llms.txt](llms.txt) · [Integration Brief](FM1-M5STOPWATCH-BRIEF-LLMS.md) · [BLE Master Spec](FM1-BLE-CFW-MASTER-SPEC.md) · [Live Fleet Sweep](FM1-BLE-MIDI-FLEET-LIVE.md) · [humans.txt](humans.txt)

> A research bundle on adding wireless connectivity to the M-VAVE FM-1 pocket groovebox/synthesizer (JieLi AC791N) and pairing it with an M5Stack StopWatch C152 (ESP32-S3) wrist controller. Compiled and verified 2026-12-26 from public primary sources (GitHub repos/READMEs, the fm1-dev community wiki, M5Stack official docs, two public firmware directories). Every fact carries a tag: **[M]** = verified against a primary source on that date · **[E]** = engineering inference · **[U]** = unverified, with its verification path named. Public URLs and repo names only — no credentials, no private infrastructure, no personal data. Nothing in this bundle has been executed on hardware; every bench step requires explicit device-owner approval.

## TL;DR (10 lines for a cold-arriving LLM agent)

1. Target device: M-VAVE FM-1 — JieLi AC791N (pi32v2 dual-core, 1 MB execute-in-place flash, no external RAM), one 2.4 GHz radio shared by BLE + Wi-Fi; stock firmware uses Bluetooth only.
2. Verified wireless costs: own-stack BLE-MIDI = +41–46 KB flash / +10 KB RAM; vendor JieLi-library BLE = +124/+45 KB (+24 KB pool) and cannot coexist with Wi-Fi ("together they don't fit in RAM"); own-stack Wi-Fi (UDP-only) = +18.6 KB / +3.8 KB.
3. Transport ranking: USB-C MIDI (0 KB overhead, < 1 ms) > BLE-MIDI (measured 7.5 ms connection intervals @ 240 BPM, CRC failures 0.17–0.68%) > Wi-Fi UDP (jitter under audio load unmeasured community-wide).
4. Killer constraint: radio startup draws high current ~500 ms and flash reads inside that window can corrupt — bring BLE up at boot, hold rendering ~1 s, never write flash mid-window (one community firmware crashed doing exactly that).
5. Ecosystem reality: ≈31 of 615 hub-listed firmwares ship BLE-MIDI (~5%); full verified table in FM1-BLE-MIDI-FLEET-LIVE.md.
6. Companion path: an ESP32-S3-class box (M5Stack etc.) can bridge BLE/USB-MIDI gear into the FM-1's USB-device mode without touching FM-1 firmware — several public precedents exist.
7. Test doctrine: emulate logic first (w0ts/fm1-emulator's BLE baseband model — "nothing in it has run against hardware"), then a spare-unit bench soak under owner approval; the emulator never proves RF or audio behavior.
8. Watch side: the M5Stack StopWatch C152 (ESP32-S3R8, 16 MB flash, 8 MB PSRAM) cannot bus-power a USB peripheral — host mode needs external 5 V (OTG+charging Y-splitter or self-powered hub); its v1.0 "BAT"-labeled pin is actually 5 V IN.
9. Open questions are tagged [U] with exact probes inside each document; the largest gap is Wi-Fi-under-audio-load timing, then the watch image's BLE-MIDI provenance.
10. Reading order: integrating a watch/controller with the FM-1 → FM1-M5STOPWATCH-BRIEF-LLMS.md; building FM-1 BLE firmware → FM1-BLE-CFW-MASTER-SPEC.md; mapping the ecosystem → FM1-BLE-MIDI-FLEET-LIVE.md.

## Files in this bundle

- [FM1-M5STOPWATCH-BRIEF-LLMS.md](FM1-M5STOPWATCH-BRIEF-LLMS.md) — the one-read external brief for the FM-1 × M5Stack StopWatch integration: hardware facts, three ranked architectures (USB-host / BLE-MIDI / Wi-Fi-UDP) with recipes, latency classes and numbered gotchas, ecosystem repo directory, verified performance tables, open questions with probes, owner-gated next steps. Start here for integration work.
- [FM1-BLE-CFW-MASTER-SPEC.md](FM1-BLE-CFW-MASTER-SPEC.md) — master specification for making BLE work cleanly on ANY custom FM-1 firmware and integrating it with the watch: decision table (A)>(B)>(C)≈(D), the fm1-base `plat_ble_*` API/code map, watch-side library map, end-to-end dev/test loop, 10-item footgun checklist, 10-item open-question checklist with probes. Start here for firmware work.
- [FM1-BLE-MIDI-FLEET-LIVE.md](FM1-BLE-MIDI-FLEET-LIVE.md) — the live BLE-MIDI fleet sweep (2026-12-26): every FM-1 custom firmware that actually ships BLE-MIDI (8 deep-verified + 23 directory-verified), the Bluetooth-audio-only list, partial/unconfirmed names, checked-no-BLE names, companion (non-FM-1) bridges, the ~500 ms radio-start note with why receive-only MIDI CC stays easy, and a copy-paste emulator test recipe with assertion checklist + bench-soak gate. Start here for ecosystem/landscape work.
- [llms.txt](llms.txt) — machine-readable entry point: summary, start-here reading order, file map, and ground rules for LLM agents.
- [humans.txt](humans.txt) — curator credits and the FM-1 / StopWatch communities behind this bundle.
- [LICENSE](LICENSE) — full CC-BY-4.0 legal text.
- [SHA256SUMS](SHA256SUMS) — integrity manifest for this directory (`shasum -a 256 -c SHA256SUMS`).

## Conventions

- Tag legend [M]/[E]/[U] as defined above; every [M] claim names its public source (repo, README section, wiki page, or official doc) and the verification date 2026-12-26.
- All URLs are public; no credentials, tokens, private hostnames, or personal data appear in any bundled document.
- Hardware actions (flashing, wiring, host bring-up, bench measurement) are never executed by these documents — they are recipes gated on explicit device-owner approval, one variable at a time, with rollback paths.

## License & Contributing

Licensed **CC-BY-4.0** ([LICENSE](LICENSE)) — free to share and adapt for any purpose with attribution. Corrections welcome: open an issue or PR against public primary sources, citing the source and carrying an [M]/[E]/[U] tag.
