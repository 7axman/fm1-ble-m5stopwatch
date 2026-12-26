# FM-1 BLE-ON-CFW × M5Stack STOPWATCH — MASTER SPECIFICATION

**Tag legend:** `[M]` = verified against a primary source (repo, README, wiki, datasheet) on 2026-12-26 · `[E]` = engineering inference from tagged facts · `[U]` = unverified/unmeasured, verification path named in §5. Nothing here was executed on hardware; every bench step requires explicit owner approval first. Public sources only — no private infrastructure appears in this document.

**Audience:** a firmware developer making BLE work cleanly on ANY custom M-VAVE FM-1 firmware (JieLi AC791N, pi32v2 dual-core, 1 MB execute-in-place flash, integrated 2.4 GHz radio, no external RAM) and integrating it with an M5Stack StopWatch C152 (ESP32-S3R8, 16 MB flash, 8 MB PSRAM). `[M]`

---

## 1. TL;DR & QUICK DECISION TABLE

Ranking for a wrist-worn controller driving FM-1 tempo/transport/CC: **(A) > (B) > (C) ≈ (D)**. USB wins on determinism and zero FM-1 cost; BLE is the untethered default at a measured 7.5 ms; the two stripped variants buy almost nothing and each carries an open question (§5).

| | (A) Direct USB-C MIDI | (B) `fm1-base` own-stack BLE-MIDI | (C) Stripped RX-only CC BLE-MIDI | (D) Connectionless adv CC beacon |
|---|---|---|---|---|
| FM-1 flash cost | **0 KB** — USB-MIDI device mode already in every community core `[M]` | **+41–46 KB** (`ble_stack = "own"`) `[M]`; vendor-lib alt: +124 KB `[M]` | ≤ (B); no published figure `[U-1]` | near-zero protocol stack; no published figure `[U-1]` `[E]` |
| FM-1 RAM cost | **0 KB** | **+10 KB** `[M]`; vendor alt +45 KB (+24 KB pool) `[M]` | ≤ (B), unbonded `[E]` | no connection state at all `[E]` |
| Latency | **< 1 ms** transport `[M]`; CDC-NCM network option: 3.1 ms avg ping `[M]` | **7.5 ms** connection intervals @ 240 BPM `[M]` | same 7.5 ms class `[E]` | adv-interval bound; **~10–30 ms** `[E]` |
| Jitter | end-to-end dominated by watch tap quantization, unquantified `[U-6]` | CRC failures 0.17–0.68%, every notification acked, 8-min soaks `[M]` | same, minus bonding stalls `[E]` | **no ACK**; delivery depends on scan-window luck `[E]` |
| Power spike | none on FM-1 (no radio); watch-side VBUS budget applies | **~500 ms high-current radio-start window**, can corrupt flash reads mid-write; own stacks suspend render for the first second `[M]` | same window `[M]` | radio still powers up to scan; start window expected comparable, unmeasured `[U-2]` |
| FM-1 firmware change | **none** if current FW speaks USB-MIDI IN | rebuild on fm1-base template (or port equivalent); JieLi Linux toolchain + 3 AC79 SDK files `[M]` | same rebuild, smaller feature set | small scan-callback patch; raw-adv passthrough support unconfirmed `[U-1]` |
| Works with existing CFWs? | **yes** — stock and community FWs alike expose USB-MIDI | **only CFWs that ship a BLE stack**: Melodee 1.6.1 (BT MIDI, one link, either role, kept across power-on) `[M]`, CTL-1 `[M]`, Optimist-lineage builds `[M]`. Stock/vendor CFWs: no | no | no |
| Best use | desk/stage, deterministic clock master, zero-risk | untethered wrist control + clock sync | minimal attack surface, CC nudges only | fire-and-forget broadcast telemetry/beacons |

**C152 hard constraint for (A):** the watch's USB-OTG host mode **cannot bus-power a USB peripheral — 5 V must come from outside** (OTG+charging Y-splitter, or self-powered hub). The ESP32_Host_MIDI docs state the same rule generically: as host, the board must supply ~5 V (≥4.75 V) on VBUS or devices never connect `[M]`. A plain USB-A-to-C cable will not work `[E]`. Do not hang the host off the Grove port — only ONE Grove unit is powered at a time `[M]`.

---

## 2. PRIMARY-SOURCE API & CODE MAP

### FM-1 side — `charlesvestal/fm1-base` (MPL-2.0; verified against the live README today)

Build flags (`fm1.toml`) and the app calls they unlock:

- `ble = true` → Bluetooth MIDI with computer/tablet: `TO_BLE`, `PORT_BLE`; `plat_ble_state`, `plat_ble_connected`, `plat_ble_enable`.
- `ble_stack = "own"` → fm1-base's own stack instead of JieLi's libraries; links nothing of JieLi's; adds `plat_ble_stream` (SysEx-frame stream read by the radio at the link rate, screen-mirrored) and `plat_ble_link_info` (the agreed link parameters). Both radios can run together on own stacks; on JieLi vendor libs BLE and Wi-Fi are mutually exclusive — "together they don't fit in RAM" `[M]`.
- `ble_central = true` (with `ble`) → FM-1 connects OUT to keyboards/controllers: `plat_ble_scan`, `plat_ble_found`, `plat_ble_connect`, `plat_ble_disconnect`, `plat_ble_device`; `TO_BLE_HOST`, `TO_BLE_DEV`; `plat_midi_in_from` (one link at a time). `plat_ble_passkey` exists on the own stack. Companion UI: `#define APP_BTDEV` + `lib/btdev.h`.
- `ble_pairing = true` (own stack) → LE legacy pairing, bond retained. `ble_midi_time = true` (own stack) → `plat_midi_in_t24` after `plat_midi_in` (sender-time input for clock-following apps).
- `bt_audio = true` (own stack) → A2DP source: `plat_bta_*` family (sink is on the M-VAVE SDK side). Not relevant to control; listed to mark what a stripped build would drop.
- Every build prints the parts it has — use that printout, plus image sizes, as your footprint evidence (probe for §5 item 2).
- Toolchain: JieLi Linux toolchain into `~/.jieli` (`tools/get_toolchain.sh`), or SHA-256-locked `tools/setup_toolchain.sh` (three AC79 SDK files); macOS builds run in a pinned container; default-for-hardware since 2026-11-21 `[M]`.
- Radio coexistence: own stacks run the radio in IRQs 45/29 at priority **two below audio** `[M — community wiki stack table, carried through Round-2 verification]`.
- Proof points on this base: **CTL-1** (`charlesvestal/fm1-ctl`, Bluetooth MIDI) and **Radio** (`charlesvestal/fm1-radio`, Wi-Fi) `[M]`.
- Third-party precedent: **Melodee 1.6.1** (`keremimo/melodee`, GPL-3.0-only) — Bluetooth MIDI: one link, EITHER role, VISIBLE to computers/phones, radio + last device retained across power-on; its BLE stack derives from the Optimist stack (GPL-3.0 per that repo's own licence; provenance notes in Melodee's `docs/BLE_MIDI.md`) `[M]` — redistribution implications of building on a GPL-3.0 stack are flagged here as a pointer, not assessed (out of scope). Clock out on USB and Bluetooth covered by automated tests, "not yet tried with a real follower" `[M]` — treat follower-side timing as `[U]` until benched.

### Watch side — M5Stack StopWatch C152

- SoC/board: ESP32-S3R8, 16 MB flash, 8 MB PSRAM, 2.4 GHz Wi-Fi + BLE, ES8311 codec, BMI270 IMU, 450 mAh battery, two programmable buttons `[M]`.
- USB: the chip has a second full OTG controller (device OR host), **but the board cannot power a USB peripheral** — host mode needs external 5 V (documented options: OTG+charging Y-splitter, or self-powered hub) `[M]`. The today's port doubles as console/flashing via USB-Serial-JTAG `[M]`.
- **v1.0 sticker error: the pin labeled `"BAT"` is actually 5 V IN — never connect a battery** `[M]`.
- Grove/PORT.A 5 V rail is off until `M5.Power.setExtOutput(true)` (`PM_EXT_5V_EN` / `BOOST5V_EN_PP`) `[M]`.
- Factory software base: `m5stack/M5StopWatch-UserDemo` (ESP-IDF v5.5.x); community apps install into `main/apps/`, register via `apps.h` + `installApp()`, build with `idf.py -DIDF_TARGET=esp32s3`, flash the app partition only at `0x20000` `[M]`. Library layer: M5Unified (M5GFX autodetects the board; M5PM1/M5IOE1 already vendored inside it — do not double-add) `[M]`.
- **`sauloverissimo/ESP32_Host_MIDI`** (MIT): multi-transport MIDI hub for ESP32 — USB Host (< 1 ms, needs arduino-esp32 ≥ 3.0 and an OTG chip: S2/S3/P4), BLE MIDI 1.0 (3–15 ms), ESP-NOW, RTP-MIDI, Ethernet, OSC, DIN-5 — all delivering into one `MIDIHandler` event queue. Classes: `USBConnection`, `BLEConnection` (peripheral/server), `BLEClientConnection` (central/scanner). Worked FM-1 precedent on the same chip family: `Shark17e/Fm1PunchEffect` (AtomS3 as USB host enumerating the FM-1 directly; cites ESP32_Host_MIDI ≥ 7.3.0 — tag existence `[U-5]`).

### Emulator — `w0ts/fm1-emulator` (Rust, GPL-3.0-only)

Fork of the FM-1 emulator with a **behavioural model of the BLE baseband** plus virtual BLE centrals and peripherals: `FM1_BLE_MODEL`, `FM1_BLE_ADVERTISERS`, `FM1_BLE_PERIPHERALS` `[M]`. Its explicit fault list includes "the Bluetooth/RF radio below the modelled BLE engine" — i.e. it validates firmware logic against a mocked transport and **never RF**. Firmware status table: Felucca 0.9-beta partial; official `FM-1_015` partial; Baud Girl `FM-1_093` partial (factory preset payload fails integrity validation) `[M]`.

---

## 3. END-TO-END DEV & TEST LOOP

1. **Scaffold.** Clone `fm1-base --recursive`. For watch-central ↔ FM-1-peripheral: `ble = true`, `ble_stack = "own"`; add `ble_central = true` only if the FM-1 must initiate connections. Build once with defaults and once with `tools/build.py --no-ble`; record the printed parts list and image-size delta as your footprint receipt. App code taps the same MIDI queue the USB path feeds (`midi_get()`/`midi_send()` equivalents per platform layer) — do not invent AC791N BT symbol names; everything goes through the documented `plat_ble_*` surface.
2. **Emulate before flashing.** Run the candidate `.fwsc` under `w0ts/fm1-emulator` with `FM1_BLE_MODEL` / `FM1_BLE_ADVERTISERS` / `FM1_BLE_PERIPHERALS`: validate MIDI byte routing, clock handling (stream full 24-ppq clock packets; let the FM-1 smooth them — do not ship sparse tempo CCs and expect phase accuracy `[E]`), message ordering, and behaviour when the peer disappears. Gate: no flash until the emulated scenario passes. Remember the boundary — this proves logic, never RF `[M]`.
3. **Bench (owner GO, spare unit).** (a) Bring BLE up at boot and watch the **~500 ms radio-start high-current window** while the groovebox engine plays — listen for dropouts, watch for flash-read corruption; (b) measure connection interval and CRC-failure rate over an 8-minute soak against a laptop/phone BLE-MIDI host; (c) measure tap-to-note latency end to end; (d) repeat with the watch's Wi-Fi off to protect connection intervals `[E]`; (e) log anything the emulator could not see.
4. **Install path between firmwares.** Official V15 → TransitFM1 **0.1.3** → destination FW (0.1 has startup/MIDI stalls; 0.1.2 withdrawn). Large third-party images (Baud Girl-class) can exceed TransitFM1's write range — **install official V15 first** `[M]`. Leave power and USB connected throughout; close other apps sending MIDI.

---

## 4. GOTCHAS & FOOTGUNS CHECKLIST

1. **C152 v1.0 `"BAT"` sticker = 5 V IN.** Never wire a battery to it `[M]`.
2. **C152 cannot bus-power USB peripherals.** Host mode needs external 5 V (Y-splitter or self-powered hub); measure VBUS-to-GND ≥ 4.75 V if a device never connects `[M]`.
3. **Vendor BLE + Wi-Fi don't fit together in RAM** on JieLi libraries (chip has no external RAM); own stacks allow both `[M]`. Plan footprint around own stacks if you may ever want both.
4. **TransitFM1 write-range note:** Baud Girl-class images exceed its write range — install official V15 first when switching from/to those `[M]`.
5. **`VolosR/M5Stopwatch` has NO license file** (all-rights-reserved by default `[E]`). Any reuse needs the author's explicit agreement plus a `NOTICE` file — precedent: `burndown/esp32-twinmate` ports its stopwatch page exactly this way `[M]`.
6. **A2DP SBC encoder ≈ 31% of one render block** — the floor, corroborated in context; AAC/aptX rejected for CPU cost. Any higher ceiling figure is unverified — strike it from plans (`[U-VERIFY]`) `[M]/[U]`.
7. **Exactly one BLE link at a time** on the FM-1 (vendor shim: peripheral AND central simultaneously, one link each; own stack: one link, advertising stops while connected). A phone cannot co-connect while the watch holds the link `[M]`.
8. **The single USB-C port serves flashing AND host role** — no serial console while hosting; recovery via button/download mode `[E]`.
9. **Never enumerate the host while writing flash** — the ~500 ms radio-start/flash-corruption caveat applies to the whole system `[E]`.
10. **Radio-start spikes can corrupt flash reads mid-write**; own stacks hold the render for the first second, and one proof-point firmware crashed once on sample reads during start `[M]`.

---

## 5. OPEN `[U]` VERIFICATION CHECKLIST

Each item names its exact next probe. None blocks §§1–4 as written; (1) gates architecture (D), (3) gates (A)'s power story, (4) gates a no-reflash watch path.

1. **Raw-adv passthrough on the FM-1 scan path** (does `plat_ble_scan`/`plat_ble_found` deliver manufacturer-data payloads without connecting?) → read `fm1-base` `docs/bt/BLE-STACK.md` + `host/plat_host.c`; ask upstream. Gates (D).
2. **Exact flash/RAM delta of a stripped RX-only build** (C) → build with/without the dropped parts, diff the parts printout and image sizes. Also: does the adv-beacon RX path really avoid the radio-start window, or shrink it? → bench current trace.
3. **C152 USB-C host-mode VBUS/CC specifics** (does the watch source VBUS and advertise correct CC/Rp in host role?) → parse the located C152 schematic PDF (power tree SSP7615, USB_P/USB_N, Ext.Port); bench measurement under owner approval. Gates (A).
4. **Watch shipped-image BLE-MIDI provenance:** the full image is described as including "BLE MIDI etc.", but third-party notices list no BLE-MIDI library — does GATT-client (central) code exist in it? → author's repo issues / direct contact; optional read-only strings scan of the publicly distributed `.bin` under owner approval. Fallback if absent: Espressif BLE-MIDI example or a NimBLE GATT client as an ESP-IDF component `[E]`.
5. **ESP32_Host_MIDI ≥ 7.3.0 tag existence** (cited by Fm1PunchEffect) → repo tags/releases page (quick).
6. **Tap-capture latency** on the C152 (buttons vs BMI270 shake vs round touch panel) → instrumented app build + logic analyzer or audio-interface loopback.
7. **BLE version on the unit:** community wiki + datasheet say Bluetooth 5.0 dual-mode; an owner note says 5.3 → reconcile against AC79 SDK headers.
8. **SDRAM package variant** (hub claims AC7911BB = 8 MB in-package vs AC7911BA = 2 MB): the no-external-RAM arithmetic applies to base parts — check the specific unit's markings before relying on footprint ceilings.
9. **Melodee clock-out against a real follower:** automated tests cover clock output/Song Position, but "not yet tried with a real follower" → bench a watch or laptop as follower.
10. **Wi-Fi UDP jitter under FM-1 audio load** — the one number nobody has measured; only relevant if a non-BLE transport is ever pursued → bench on an fm1-base own-stack build.

---

## 6. PUBLIC PRIMARY SOURCES

- https://github.com/charlesvestal/fm1-base (template + platform layer; `plat_ble_*` surface; toolchain)
- https://github.com/charlesvestal/fm1-ctl (CTL-1 — Bluetooth-MIDI proof point)
- https://github.com/charlesvestal/fm1-radio (Wi-Fi proof point)
- https://github.com/keremimo/melodee (Melodee 1.6.1 — third-party CFW with BT MIDI; `docs/BLE_MIDI.md`)
- https://github.com/w0ts/fm1-emulator (BLE baseband behavioural model; `FM1_BLE_MODEL` etc.)
- https://github.com/w0ts/optimist (BLE stack lineage behind Melodee)
- https://github.com/sauloverissimo/ESP32_Host_MIDI (watch-side multi-transport MIDI hub)
- https://github.com/Shark17e/Fm1PunchEffect (worked M5Stack→FM-1 USB-host precedent, same chip family)
- https://github.com/m5stack/M5StopWatch-UserDemo (C152 factory firmware tree)
- https://github.com/m5stack/M5Unified · https://github.com/m5stack/M5GFX
- https://docs.m5stack.com/en/core/StopWatch (C152 official docs)
- https://github.com/jacobe603/m5stack-stopwatch-reference (hardware-verified C152 reference)
- https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1242/C152-SCH_Stopwatch_PRJ_Main_VA_20251201_2026_04_24_17_46_22.pdf (C152 schematic)
- https://fm1-dev.github.io/wiki/ (community FM-1 hardware/stack wiki: Bluetooth-and-WiFi, Hardware-Overview, Known-Projects)
- https://github.com/charlesvestal/fm1-base/blob/main/LICENSING.md
- https://github.com/charlesvestal/fm1-base/blob/main/DESIGN.md
- https://github.com/hugelton/felucca-bsp · https://github.com/hugelton/Felucca
- https://github.com/quixotic7/TransitFM1 (firmware-switch stop; 0.1.3)
- https://github.com/burndown/esp32-twinmate (reuse-with-permission + NOTICE precedent)
- https://github.com/VolosR/M5Stopwatch (no-license repo referenced in §4.5)
- https://github.com/cicloid/awesome-fm-1 (ecosystem hub)

*Prepared 2026-12-26. Verification method: every `[M]` figure checked against the cited public repo/README/wiki on the preparation date; `[E]` marks inference; `[U]` marks anything not yet measured, with its probe in §5. No credentials, no private infrastructure, no personal names appear in this document.*