# FM-1 × M5Stack StopWatch — Integration Brief

> One-read engineering brief for linking an M-VAVE FM-1 groovebox/synthesizer (JieLi AC791N) with an M5Stack StopWatch C152 smartwatch (ESP32-S3) over USB-MIDI, BLE-MIDI, or Wi-Fi/UDP. Every fact carries a tag: **[M]** = verified against primary/public sources on 2026-12-26 · **[E]** = engineering inference · **[U]** = unverified/unmeasured, with the verification path named. Public sources only; no private infrastructure appears in this document. Nothing here has been executed on hardware — all steps are recipe-level and require the device owners' approval before any flash, wiring, or bring-up.

## Quick-Start (read in this order)

1. Hardware facts table → the three ranked architectures → gotchas → open questions.
2. If you retain only three lines: **(a)** USB-MIDI with the watch as host is the lowest-risk path — sub-millisecond transport, zero added footprint on the FM-1, and a live public precedent on the same ESP32-S3 chip family [M]; **(b)** BLE-MIDI is the untethered wrist-worn option at a measured 7.5 ms connection interval, gated by one open question about the watch firmware image's BLE-MIDI provenance [U]; **(c)** Wi-Fi/UDP works as a control/telemetry channel now, but stays demo-only as a clock until someone measures its jitter under audio load — nobody has yet [U].
3. Tempo source of choice: the watch's metronome app already implements tap-tempo by button and by IMU shake [M] — that is the natural clock master input for FM-1 sync.

## Verified Hardware Facts

| Item | Facts | Tag |
|---|---|---|
| M5Stack StopWatch C152 | ESP32-S3R8, 16 MB flash, 8 MB PSRAM, 1.75" round 466×466 AMOLED (CO5300/QSPI), BMI270 IMU, CST820 touch, ES8311 codec + microphone, Wi-Fi 2.4 GHz + BLE, RTC, vibration motor, 450 mAh battery, two programmable buttons | [M] |
| Watch Grove port | Only ONE Grove unit powered at a time (per-app power switching); digital/I2C-oriented | [M] |
| Watch framework | m5stack/M5StopWatch-UserDemo (factory source, ESP-IDF v5.5.x, "MCUI"/mooncake-ui app shell); apps install into `main/apps/`, register via `apps.h` + `installApp()`, build with `idf.py -DIDF_TARGET=esp32s3`, flash app partition only at `0x20000` (bootloader/partition-table/NVS untouched) | [M] |
| Watch libraries | M5Unified is the practical library (M5GFX autodetects `board_M5StopWatch`); M5PM1 and M5IOE1 are already vendored inside M5Unified — do not add them to `lib_deps` alongside; M5_Hardware = mechanical files | [M] |
| M-VAVE FM-1 | JieLi AC791N, pi32v2 dual-core, 1 MB flash (execute-in-place), single 2.4 GHz radio shared by BLE + Wi-Fi; stock firmware uses Bluetooth only | [M] |
| FM-1 MIDI plumbing | USB-MIDI device mode documented; community core bases expose MIDI over USB + TRS in one queue (`midi_get()`/`midi_send()`), clock/start/stop/continue delivered to app code, tick-accurate clock helpers with tap-tempo and master-sync modes | [M] |
| FM-1 BLE constraint | Exactly one BLE link at a time (vendor shim: peripheral AND central simultaneously, one link each; own stack: one link, advertising stops while connected) | [M] |

## Architecture 1 — USB-MIDI, watch as USB host (RANK 1)

- **Data path:** metronome app (BPM from tap/shake/buttons) → watch-side clock generator (MIDI timing clock 0xF8 at 24 ppq, plus 0xFA start / 0xFC stop [E]) → ESP32-S3 USB-OTG host class driver → USB-C cable → FM-1 USB-MIDI IN → FM-1 firmware MIDI queue → clock-sync helper (master-sync mode) or app note handler.
- **Repos/libraries — watch side:** M5StopWatch-UserDemo + the metronome app; host pattern precedent: Shark17e/Fm1PunchEffect (M5Stack AtomS3 as USB host enumerating the FM-1 directly, FM-1 left on its own battery; libraries M5Unified + ESP32_Host_MIDI ≥ 7.3.0) [M]. **FM-1 side:** subsubl/fm-1-subcore or charlesvestal/fm1-base — no extra library needed; direct USB-MIDI costs 0 KB overhead on the FM-1 [M].
- **Recipe (not executed):** build the watch app via the UserDemo tree (`idf.py -DIDF_TARGET=esp32s3 build`), flash the app partition at `0x20000` with esptool; the FM-1 needs no reflash if its current firmware already speaks USB-MIDI IN [M].
- **Latency class:** sub-millisecond transport [M]; end-to-end jitter dominated by watch-side tap quantization and RTOS scheduling [E] (unquantified — see Open Questions).
- **Gotchas:**
  1. The single USB-C port serves flashing AND host role — no serial console while hosting; recovery via button/download mode [E].
  2. Power direction is settled: the C152 cannot bus-power a USB peripheral — host mode requires external 5 V on VBUS via an OTG+charging Y-splitter or a self-powered hub [M], and a host that never presents ≥4.75 V on VBUS sees devices fail to connect (ESP32_Host_MIDI rule) [M]. The Fm1PunchEffect precedent still leaves the FM-1 on its own battery [M]. A USB-A-to-C cable will not work [E].
  3. Do not hang the host off the Grove port — one Grove unit powered at a time [M].
  4. Never enumerate the host while writing flash (see the ~500 ms radio-start/flash-corruption caveat below) [E].

## Architecture 2 — BLE-MIDI, watch central ↔ FM-1 peripheral (RANK 2)

- **Data path:** same tempo generator → BLE-MIDI GATT notify packets (standard BLE-MIDI 1.0 service UUID 03B80E5A-EDE8-4B33-A751-6CE34EC4C700 [E]) → FM-1 BLE stack → FM-1 MIDI queue → clock-sync helper.
- **Roles:** watch = central/GATT client; FM-1 = peripheral. Matches fm1-base `ble = true` (own stack: +41–46 KB flash, +10 KB RAM [M]) or the vendor JieLi BLE-MIDI path (+124 KB flash, +45 KB RAM, +24 KB pool [M]). An inverted variant uses `ble_central` on the FM-1 [M]. FM-1 builds need the JieLi Linux toolchain plus three AC79 SDK files, SHA-256-locked setup, default for hardware builds since 2026-11-21 [M].
- **Latency class:** measured 7.5 ms connection intervals @ 240 BPM, CRC failures 0.17–0.68%, 8-minute soaks [M]. That is the clock-packet quantum: stream full 24-ppq clock packets and let the FM-1 smooth them (its clock helper has a five-minute odd-tempo no-drift test); do not ship sparse tempo CCs and expect phase accuracy [E].
- **Gotchas:**
  1. The watch's shipped full firmware image is described as including "BLE MIDI etc." [M], but its third-party notices list no BLE-MIDI library [M] — the implementation's provenance and whether GATT-client (central) code exists is [U]. Verification paths: the author's repository issues / direct contact, or a read-only strings scan of the publicly distributed .bin under owner approval. Fallback if absent: add Espressif's BLE-MIDI example or a NimBLE GATT client as an ESP-IDF component [E].
  2. The FM-1 allows exactly one link — a phone cannot co-connect while the watch holds it [M].
  3. On vendor libraries, BLE and Wi-Fi are mutually exclusive ("together they don't fit in RAM"); own stacks allow both [M].
  4. The ~500 ms radio-start current spike can corrupt flash reads mid-write — bring BLE up at boot, away from flash writes [M]/[E].
  5. Keep the watch's Wi-Fi off during BLE sessions to protect connection intervals [E].

## Architecture 3 — Wi-Fi/UDP (RANK 3)

- **Data path:** watch app hosts or joins a 2.4 GHz SoftAP (precedent: the sensors app raises an open SoftAP named "M5LIVE" and serves a web dashboard at the watch's documented default gateway address, with a port-81 audio stream [M]) → small UDP datagrams (tempo / transport / tap timestamps) → FM-1 own-stack Wi-Fi receiver (WPA2 station, UDP-only; bench modes: access-point and router-less group) → clock-sync helper.
- **Latency class:** the nearest measured datum is USB-network CDC-NCM ping at 3.1 ms average [M]; Wi-Fi timing under audio load is unmeasured community-wide [U] → treat as control/telemetry channel; demo-only as a clock until measured.
- **Gotchas:**
  1. Vendor JieLi Wi-Fi leaves only ~170 KB application headroom and excludes BLE [M] — prefer the own stack (+18.6 KB flash / +3.8 KB RAM for UDP-only station [M]).
  2. ESP32-S3 radio coexistence on the watch side (Wi-Fi + BLE + audio simultaneously) [E].
  3. Open SoftAP / router-less group modes are not a shipping security posture — bench/demo use [E].

## Ranking Rationale and Rejected Alternatives

USB wins on determinism (sub-ms), zero FM-1 footprint cost, and a live public precedent on the same chip family [M]. BLE ranks second because it genuinely serves the wrist-worn goal at a measured 7.5 ms and fits the one-link limit — gated only by the watch-side provenance question [U]. UDP ranks third because its timing under audio load is the one number nobody has measured [U]. Rejected: a laptop/phone BLE bridge (extra hop, pairing failure mode, no gain over direct) [E]; Grove/TRS MIDI paths (the watch's Grove is digital/I2C-oriented with one-unit power rules; the FM-1's real DIN/TRS community mods demand extra hardware with no benefit over USB/BLE for this use case) [M]/[E].

## Special Interest: Tap→Clock Mapping, Role Symmetry, Precedent Transfer

- **Tap → clock:** do not invent a tempo CC on the FM-1. The only [M] note-mapping precedent (Fm1PunchEffect) uses FX-channel notes that require the FM-1 configured IN=NOTES or IN=CH n — and those are mutually exclusive with IN=CLOCK configurations. Cleanest design: the watch is the clock master (0xF8 stream), the FM-1 runs master-sync (SYNC AUTO). Remotely triggering the FM-1's own local TAP TEMPO would need a small firmware patch (a CC handler in the FM-1-side base) [E]. For tap capture, the metronome app already implements both programmatic buttons and BMI270 shake over the round touch panel [M]; touch latency/quantization is unquantified [U].
- **BLE role symmetry:** BLE-MIDI is role-symmetric (central = GATT client), and the FM-1-side bases ship both peripheral and central options — so watch-central ↔ FM-1-peripheral is structurally supported [M]. The single blocker is whether the watch image actually contains GATT-client code [U].
- **Fm1PunchEffect transfer to the C152:** the same ESP32-S3 family means M5Unified + ESP32_Host_MIDI ≥ 7.3.0 port directly [M]. Changes: no potentiometer unit (buttons/IMU instead), a single USB-C carrying CC role negotiation with no debug console, host power that cannot come from the watch's own 450 mAh battery — external 5 V via OTG+charging Y-splitter or self-powered hub is required [M] — and no dedicated USB-A host receptacle.

## Ecosystem Repository Directory (all public)

| Repository | What it is | Why it matters here |
|---|---|---|
| github.com/stefpappas (8 MIT repos, pushed 2026-12-26) | The StopWatch app ecosystem: site + NFC Card, Sensors, ToF-90, Theremin, Metronome, Tuner, Wi-Fi Test apps for C152 | The watch-side software base; metronome = tap/shake tempo source; sensors = watch-hosted Wi-Fi service precedent |
| m5stopwatch-apps.web.app (+ GitHub Pages mirror) | Promotional site, app docs, engineering articles (NTAG forensics; live-sensor dashboard RAM/socket traps; theremin IMU; five causes of stuttering mic streams); the site even serves its own llms.txt | Docs + install patterns + debugging prior art |
| github.com/m5stack/M5StopWatch-UserDemo | Factory firmware source (ESP-IDF v5.5.4) | Ground truth for driving C152 peripherals; the tree all community apps install into |
| github.com/m5stack/M5Unified, M5GFX | Display/input/power libraries | Practical library layer; board autodetect included |
| github.com/Shark17e/Fm1PunchEffect | USB-host MIDI controller (AtomS3) driving the FM-1's SLOOP punch-in effects via MIDI notes | The worked M5Stack→FM-1 USB-host precedent; same chip family as the C152 |
| github.com/isod89/sloop-fm1 | SLOOP firmware for FM-1 (27 punch-in effects playable from MIDI notes) | FM-1-side note/FX mapping precedent (FX-channel notes; IN=NOTES/CH vs CLOCK exclusivity) |
| github.com/subsubl/fm-1-subcore | FM-1 core firmware base: unified USB+TRS MIDI queue, clock helpers (tick 24×/quarter in the audio ISR, tap tempo, master-sync with a 5-minute no-drift test), USB audio, screen-idle discipline | FM-1-side clock-sync target for any of the three architectures |
| github.com/charlesvestal/fm1-base (+ hugelton/felucca-bsp) | MPL-2.0 FM-1 base/template with host simulator + browser emulator; BLE/Wi-Fi/A2DP/USB-audio options; proof-point firmwares CTL-1 (Bluetooth MIDI) and fm1-radio (Wi-Fi) | FM-1-side build platform; wireless option costs are measured here |
| github.com/fabiomorena/fm1-custom-fw-hub (mirrors: TexasRADIO/fm1-custom-fw, aroum/fm1-custom-fw) | Curated FM-1 directory: community firmwares, SysEx protocol docs, macOS flasher; hardware-mods page (fm1buddy Cardputer/T-Deck USB-host bridge; FM1 CardBuddy manager; FM-1 ports to M5Stack Tab5/ESP32-P4 with USB-MIDI host + MIDI learn; DIN MIDI-Out mod on pin 39 with 74LVC1G07 buffer; Arduino sustain-footswitch → CC64 over TRS; multi-device USB+BLE MIDI hub) | Ecosystem map + bridge precedents + flasher/SysEx tooling |
| github.com/jacobe603/m5stack-stopwatch-reference | Hardware-verified StopWatch development reference, structured for LLM-assisted firmware work | Library caveats (vendored M5PM1/M5IOE1), reference-link curation |
| fm1-dev.github.io/wiki | Community FM-1 hardware/stack wiki (radio facts, stack table, open questions) | FM-1-side ground reference for radio/stack behavior |

## Verified Performance Numbers (FM-1 side, primary-source verified 2026-12-26)

| Metric | Value | Tag |
|---|---|---|
| Vendor JieLi Wi-Fi stack cost | ≈300 KB flash + 100 KB RAM + 276 KB pool → ~170 KB app headroom left | [M] |
| Vendor BLE-MIDI cost | +124 KB flash / +45 KB RAM / +24 KB pool | [M] |
| Own-stack BLE-MIDI cost | +41–46 KB flash / +10 KB RAM | [M] |
| Own-stack Wi-Fi (WPA2 station, UDP-only) | +18.6 KB flash / +3.8 KB RAM | [M] |
| Vendor-library radio exclusivity | BLE and Wi-Fi mutually exclusive ("together they don't fit in RAM"); own stacks run both | [M] |
| USB-MIDI direct | 0 KB overhead, < 1 ms | [M] |
| USB-network (CDC-NCM) | ping 3.1 ms average | [M] |
| BLE-MIDI measured timing | 7.5 ms connection intervals @ 240 BPM; CRC failures 0.17–0.68%; 8-minute soaks | [M] |
| A2DP SBC encoder load | ≈31% of one render block (floor, corroborated in context); AAC/aptX rejected for CPU cost; any higher ceiling figure is unverified [U] | [M]/[U] |
| A2DP latency | ~150–300 ms end-to-end (listening-class, not playing-class); community-typical range, not primary-source-measured here → confirm by on-device measurement | [U] |
| Radio startup | ~500 ms high-current window; can corrupt flash reads mid-write; own stacks suspend rendering for the first second | [M] |
| Radio IRQ priority | Own stacks run the radio in interrupts at priority below audio | [M] |
| Wi-Fi under audio load | Dropouts/timing: UNMEASURED community-wide | [U] |

## Open Questions [U] — with verification paths

1. **C152 USB host power/role — hard constraint settled [M]:** the watch cannot bus-power a USB peripheral; host mode requires external 5 V via OTG+charging Y-splitter or self-powered hub. The remaining sub-question is the CC/Rp advertising specifics in host role (and whether a Y-splitter-fed port measures ≥4.75 V at VBUS) → parse the public C152 schematic PDF (power tree SSP7615, USB_P/USB_N, Ext.Port); bench measurement under owner approval.
2. **Watch BLE-MIDI provenance:** the shipped full image claims BLE MIDI, but third-party notices list no such library — does GATT-client (central) code exist in it? → author's repo issues / contact; read-only strings scan of the public .bin under owner approval.
3. **FM-1 clock-slave target choice:** subsubl/fm-1-subcore clock helper vs fm1-base BLE path — governs toolchain and flashing route. → compare the two repos' clock documentation; bench test.
4. **Tap capture latency:** buttons vs BMI270 shake vs touch on the round panel — tap-to-first-clock-packet latency unquantified. → bench measurement with a logic analyzer or audio-interface loopback.
5. **Wi-Fi UDP jitter under FM-1 audio load:** the missing number that would promote Architecture 3 from telemetry to clock. → bench measurement on an fm1-base own-stack build.
6. **Touch quantization on the 466×466 round panel** for tempo tapping. → instrumented app build.

## Next Steps (each requires the device owners' approval before execution)

1. Parse the public C152 schematic for host-mode VBUS/CC specifics and bench-confirm the Y-splitter / self-powered-hub recipe (hard power constraint already settled [M]; gates Architecture 1 bring-up details).
2. Settle watch BLE-MIDI provenance (author contact + optional read-only .bin strings scan) — gates Architecture 2.
3. Choose the FM-1 clock-slave firmware target (SubCore vs fm1-base) — determines toolchain + flashing route.
4. Decide the tap source (buttons vs IMU vs touch); measure tap-to-clock latency on a bench.
5. If Architecture 3 stays alive: bench-measure Wi-Fi UDP jitter under audio load — fills the largest [U] gap.
6. Any flashing, USB-host bring-up, or firmware patch waits for an explicit owner GO.

## Citations (all public)

- https://m5stopwatch-apps.web.app (site; serves /llms.txt)
- https://github.com/stefpappas — repos: m5stopwatch-apps-site, m5stopwatch-app-nfc, m5stopwatch-app-sensors, m5stopwatch-app-tof, m5stopwatch-app-theremin, m5stopwatch-app-metronome, m5stopwatch-app-tuner, m5stopwatch-app-wifitest (all MIT)
- https://github.com/m5stack/M5StopWatch-UserDemo · https://github.com/m5stack/M5Unified · https://github.com/m5stack/M5GFX
- https://github.com/Shark17e/Fm1PunchEffect · https://github.com/isod89/sloop-fm1
- https://github.com/subsubl/fm-1-subcore
- https://github.com/charlesvestal/fm1-base · https://github.com/hugelton/felucca-bsp
- https://github.com/fabiomorena/fm1-custom-fw-hub (mirrors: github.com/TexasRADIO/fm1-custom-fw, github.com/aroum/fm1-custom-fw)
- https://github.com/jacobe603/m5stack-stopwatch-reference
- https://fm1-dev.github.io/wiki/
- https://github.com/espressif/esp-idf (BLE-MIDI example; general knowledge)

*Prepared 2026-12-26. Verification method: every [M] figure was checked against the cited public repository, README, or wiki page on the preparation date; [E] marks inference; [U] marks anything not yet measured, with its verification path. This document contains no private infrastructure references and no credentials.*
