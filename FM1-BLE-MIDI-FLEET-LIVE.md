# FM-1 BLE-MIDI FLEET — LIVE SWEEP (2026-12-26)

> Scope: every M-VAVE FM-1 custom firmware that ACTUALLY ships Bluetooth / BLE-MIDI (not roadmap), swept live from two public firmware directories — thefirmwarehub.com (615 firmwares) and fm1-editor.com/firmware (757 entries) — plus the fm1-dev community wiki (fm1-dev.github.io/wiki), targeted GitHub README fetches, and the GitHub repository-search API. Method: a systematic Bluetooth/BLE regex sweep across both directories' full page text, then per-hit context extraction so every row is card-verified, not guessed. Tags: **[M]** = verified against a primary source on 2026-12-26 · **[E]** = engineering inference from tagged facts · **[U]** = unverified. Public sources only; no credentials; nothing was cloned, built, or flashed in the course of this sweep.

**HEADLINE:** ≈31 shipping BLE-MIDI firmwares (8 deep-verified + 23 directory-verified) against 615 hub entries — roughly **5% of the ecosystem**. The stack splits cleanly: **OWN** open stacks (Henri-David lineage), **VENDOR** JieLi libraries (the only path with parallel peripheral+central), and ~23 unknowns among directory-only names. The wiki's stack-table user list ("…and others") undercounts the field — the directories show the "others" is large.

---

## A1 — CONFIRMED SHIPPING BLE-MIDI (deep-verified: README/wiki/directory cross-checked)

| # | Firmware | Repo | BLE-MIDI role | Stack | Status / version | License | Tag |
|---|---|---|---|---|---|---|---|
| 1 | Melodee | github.com/keremimo/melodee | one link, EITHER role (peripheral/central); radio + last device kept across power-on | OWN | stable 1.6.1 | GPL-3.0 | [M] |
| 2 | Saadet | github.com/keremimo/saadet | BT-MIDI in+out with program changes (role split [U]) | OWN (Melodee fork) | experimental | MPL-2.0 | [M] |
| 3 | Optimist | github.com/w0ts/optimist | flavor-dependent: top profile "BLE, bonding"; drum-machines "BLE devices at FULL"; `synths`/`synths-2` flavors carry BT-audio only, NOT BT-MIDI | OWN | 0.4.x (on fm1-base since 0.4.1); "work in progress, tested on very little hardware" | GPL-3.0-only (BT/WiFi code dual GPL-3.0-only OR MPL-2.0) | [M] |
| 4 | CTL-1 | github.com/charlesvestal/fm1-ctl | sends out over USB+Bluetooth (controller/peripheral; vendor shim also allows central); `--no-ble` build variant exists | VENDOR (JieLi libs via fm1-base shim) | shipping, web installer | **CONTESTED**: GitHub API says MPL-2.0, awesome-fm-1 says GPL-3.0 → [U-contradiction] | [M] |
| 5 | LOOM-8 | github.com/charlesvestal/fm1-loom | "MIDI over USB, Bluetooth and the TRS jack" (role split [U]) | OWN (fm1-base + felucca-bsp; wiki own-stack user) | 0.44 | mixed: GPL-3.0-only as a whole for the acid engine/909 models; most files MPL-2.0 each | [M] |
| 6 | MIDIMON | github.com/ignis32/midimonitor_fm1 | BOTH at once — "BLE peripheral and BLE central work in parallel, so the FM-1 can sit in the middle between a BLE MIDI controller and a synth"; also works as an improvised BLE-MIDI dongle; monitors TRS/USB/USB-host too | VENDOR (parallel dual-role ⇒ JieLi libs — own stacks are one-link) [E from M]; built on fm1-base | 0.5 | MPL-2.0 | [M] |
| 7 | foma | github.com/konsumer/foma | "BLE MIDI in and out"; OFF unless enabled; ON by default with `"platform": "mvave"` (which also adds audio) | DUAL — OWN opt-in / VENDOR via mvave platform (A2DP sink there too) | platform; one-C-file builds, Docker, WASM preview | GPL-3.0-only | [M] |
| 8 | FM1 Open (OFFICIAL) | github.com/m-vave/fm1_open | one link, peripheral OR central (role switch disconnects) + A2DP sink (phone plays through the FM-1) | VENDOR (JieLi stack inside libfm1_engine.a; its build REFUSES Wi-Fi) | V14 (2026-10-21); Windows-only builds; no vendor replies on issues since 2026-10-24 | GPLv3 + FM1 SDK linking exception | [M] |

## A2 — CONFIRMED SHIPPING BLE-MIDI (directory-card verified; quoted evidence; role/stack/license [U] unless quoted)

All rows verified in thefirmwarehub.com and/or fm1-editor.com card text on 2026-12-26; hub card URLs follow the pattern thefirmwarehub.com/firmware/\<slug\>/.

1. **CoralFlower 8.1** — "Play it over Bluetooth MIDI and record it over USB audio." (chord controller: 27 scales, arpeggiator, sequencer, song mode)
2. **Guru-600 1.9.0** — Prophet-600 emulation; "New in 1.9: … a Bluetooth MIDI keyboard on the FM-1"; wireless: "MIDI over Wi-Fi, Bluetooth MIDI, Ableton…"
3. **Arctic Scream 2.2.1** — "Now supports Wi-Fi! Play straight to Ableton Note on your phone, with Ableton Link and Bluetooth MIDI too." (Wi-Fi+Link+BT-MIDI added in 2.1.9 per the editor directory)
4. **Hortator (Bluetooth) 1.0.1** — github.com/deadactive/hortator (branch drum-v1.0.1) — "the same eight-track drum machine, plus Bluetooth MIDI for a BLE keyboard or clock, or the M-VAVE SMC-Mixer as a mixer for the eight tracks. Reads the plain version's projects."
5. **SIDOU 2.5.0** — C64 SID machine (two SIDs, GoatTracker 2 tracker-sequencer, Euclid, ratchets): "Bluetooth and USB keyboards, ASID out, Live Link."
6. **FMini-1 Pro 1.0.3** — Minimoog Model D emulation: "USB MIDI host and Bluetooth LE MIDI", plus patch editor and emulator.
7. **EVIL GENIUS 0.1.4** — SID-chip groovebox with SAM speech: "Bluetooth MIDI and USB audio." Early version.
8. **FIZZ 0.13.0** — ChoralRoot FM-TONE groovebox: "Bluetooth MIDI, and recording over USB audio."
9. **RemoteFM1 0.4.1** — companion firmware ("a firmware for your firmwares"): 24-bit DX7 rompler with 16 user carts + MIDI Controller when the FM-1 is used by itself. "BLE and USB supported!"
10. **GM-1 0.6.1** — "Turns the FM-1 into a General MIDI sound module: MIDI over USB, Bluetooth LE, or TRS plays the 128 GM instruments." Repo likely github.com/Bat51/gm-1 (GPL-3.0 per API) [E-match].
11. **MEDIEVAL MONSTERS SOUNDS 1.0.0** — medieval-bestiary groovebox: "an abbey of eight effects, Bluetooth MIDI and USB audio."
12. **Tangram 1.0** — generative MIDI composition sequencer: "USB/BLE MIDI bring Berlin School, ambient and minimalism to your external synths."
13. **SUM-1 0.13.1** — 4-channel USB-audio mixer & 4-port USB-MIDI controller: "bidirectional BLE/USB MIDI", self-hosted offline PWA web companion.
14. **VizardFM 1.0.2** — audio-reactive visual synth: "USB-C audio/MIDI host, 3.5 mm TRS & BLE MIDI IN", browser companion over USB Ethernet (CDC-NCM), Wi-Fi, or WebMIDI.
15. **keySTEP ONE 0.5.42** — four-track MIDI arranger/controller: "route USB and Bluetooth MIDI, and play sounds with the onboard General MIDI synth."
16. **Xchord 0.4.4** — chord/scale MIDI controller: "every key plays a chord or a note from the scale over USB and Bluetooth MIDI, with strum", 16-step chord sequencer.
17. **fm1-sf2 1.2.0** — 40-voice/16-channel SoundFont GM module: "over USB, DIN or Bluetooth MIDI. Installs over USB from a web page."
18. **PLAYA 0.1** — "built on Optimist": two synth layers, drums with step sequencer, "Bluetooth MIDI keyboards", four-knob editing screen, 5 engines.
19. **FMLarynx 0.4.2** — talking formant synth: "Bluetooth MIDI and tight clock sync."
20. **MORSE 0.8** — Morse trainer: "Keying goes out over USB or Bluetooth MIDI in the Vail format."
21. **FINGERPAINT 1.4** — MPE synth/loop pedal "played from a ROLI Lightpad over Bluetooth or USB: four parts loop every…" (Lightpad-side BLE-MIDI input [E]).
22. **Harmodin 0.38.1** — chord sequencer + synth (ChordGPT suggestions, Euclidean): "24 live PUNCH IN effects, 8 song memories, USB audio, Bluetooth MIDI, Big Screen. English or French."
23. **SEQ-1** — "USB, Bluetooth, and TRS. Its README says it has run on two flash revisions…" (fm1-editor entry; role/stack [U]).

## A-AUDIO — Ship Bluetooth AUDIO (A2DP), NOT BLE-MIDI (so you know the difference)

- **NOEL-1 0.5** — "Plays through a Bluetooth speaker or headphones too."
- **SiDJ 1.7.0** — C64 SID player: "Out of the jack, as USB audio, to a Bluetooth speaker or over ASID to a real SID."
- **Hortator (plain) 1.0.1** — "let it evolve while you listen on Bluetooth headphones."
- **Bass Something 2 (0.8.1+)** — "plays through Bluetooth headphones and…"
- **Groove OS** — "…phone over Bluetooth or USB, or from the FM1 itself, Bluetooth audio…"
- **VISCERA:TAPE 2.9.2** — four-track tape looper: "Record from Bluetooth or USB audio, overdub…"
- **FM1 Audio Router 0.7.2** — USB-audio interface + Bluetooth-audio RECEIVER with FX (DUB-BOX builds on it).
- Platform-level: fm1-base `bt_audio = true` = A2DP **SOURCE** on own stacks [M]; the M-VAVE SDK's A2DP **SINK** ships inside FM1 Open / foma-mvave [M].

## B — PARTIAL / BETA / VARIANT-ONLY / UNCONFIRMED DETAIL

- **fm1-radio (1.3 pre-release)** — Wi-Fi internet radio (Radio Garden + punch-in FX); a wiki vendor-stack USER, but BLE-MIDI shipping unconfirmed. GPL-3.0.
- **FM1-Field** — experimental alpha field-recording radio "over WiFi or USB"; vendor-stack user; BLE unconfirmed. MPL-2.0.
- **modd** — carries Optimist 0.4's BLE stack but it is "off in every shipped configuration"; its own contribution is a clean-room Wi-Fi driver. GPL-3.0-only.
- **FOMAJAM** — "made with foma"; BLE depends on that firmware's build options [U]. GPL-3.0.
- **PlayLoop FM** — "Bluetooth build links two FM1s"; mechanism/standard unconfirmed.
- **MDMA 1.2.7** — "built-in Wi-Fi, Bluetooth, live radio, sampling, FM Reader accessibility"; BT nature unconfirmed.
- **FM-ARCAVE 0.34** — open-beta game: saves load "over Bluetooth" (file transfer, not MIDI).
- **GameDude** — librarian transfers "over USB or Bluetooth" (not MIDI).
- **METRONOME 0.4** — stage metronome: web pages "play along over USB or Bluetooth"; transport unconfirmed.
- **MuseFM 1.0** — "a Muse 2 headband connects straight to the FM1 over Bluetooth"; protocol unconfirmed.
- **CLATTER Pocket / roadshow RS-VAVY / Starfish / VIRGO** — card text truncated at the Bluetooth mention (VIRGO "has a Bluetooth variant", Italian UI); nature unconfirmed.
- **clockbox-v3 (github.com/andymann/clockbox-v3-mvave-fm1)** — WATCH LIST: "clock over USB and Bluetooth MIDI. It is built from source…"; repo unverified.
- **FM-1 Firmware Ports to M5Stack Tab5 (zircothc)** — FM-1 open firmwares ported to ESP32-P4: "USB-MIDI host mode, MIDI learn"; BLE unconfirmed.
- **Gone/dead**: Cursed Chalice + DuBStatioN (repositories removed from GitHub); stanleygurvich/fm1-firmware-database (404 since 2026-11-26 per the wiki).

## C — CHECKED, NO BLE (quick mentions so the sweep is auditable)

**Felucca 1.8.6 / Fune** (READMEs: zero Bluetooth mentions; Felucca 1.x is Legacy, not actively maintained since 2026-11-24) · **SLOOP 2.8.5** (USB rescue + note-based MIDI: GLO→MIDI 3 FX CH / DR MAP / REMOTE / CLOCK OUT; 27,453 hub installs) · **Skiff 2.8** (Felucca-based; also runs on SMK-37 Pro) · **JIANT FM 10.9.62** (SLOOP song-mode lineage; "not yet tested much on a real FM-1") · **Dinghy** (minimal documented USB plumbing) · **X0X** (Felucca fork) · **OberVave** · **fm1-dock** (Dinghy-based, MIDI-deployed modules) · **stock V16** (vendor firmware — its radio IS Bluetooth-only, but for the M-VAVE app; not a custom firmware) · long tail with no Bluetooth mention in either directory: fm1-d50, setBfree-fm1, fm1-break-choppah, fm1-boardwalk, FM1-Loader-T-Embed (LilyGO T-Embed), WitchBox, Zombie FM-1, Vostok, VirtuoX, Wild, VoiceTest, fm1-nes (dormant; JieLi-SDK source integration).

## COMPANIONS — ship/bridge BLE-MIDI but do NOT run on the FM-1 (do not mix into the fleet)

- **fm1buddy** (github.com/konsumer/fm1buddy, GPL-3.0) — cheap Freenove ESP32-S3 touchscreen box: "plays it from USB and Bluetooth MIDI gear with routing, clock, arp, chords, an X/Y pad and WAVs to sample banks"; installs firmwares from SD or Wi-Fi; backup/recovery.
- **CardBuddy** (M5Burner listing) — FM-1/SMK-37 firmware manager: safe swaps, brick recovery, presets/samples/instruments, USB-MIDI keyboard + routing.
- **Fm1PunchEffect** (github.com/Shark17e/Fm1PunchEffect) — AtomS3 (ESP32-S3) as USB HOST enumerating the FM-1 directly (FM-1 stays on its battery); USB only, no BLE.
- **fm1-songbox** (github.com/raspberrypi66/fm1-songbox, MIT) — ESP32-S3 touchscreen box playing MIDI songs.
- **cardputer-fm1-sampler** (github.com/Reytian/cardputer-fm1-sampler, MIT) — 27-key sampler for M5Stack Cardputer ADV; surfaced in BLE-MIDI repo search.
- **FM1-Companion** (github.com/jimm7/FM1-Companion, MIT) — Android companion app.
- **Harbor** (github.com/markterm/harbor) — Android app playing FM-1 firmwares unchanged on the fm1-emu emulator "with USB and Bluetooth MIDI"; no licence stated.
- **fm1-agent-console** (github.com/domjancik/fm1-agent-console, MIT) — surfaced in BLE-MIDI repo search; nature [U].

---

## HONEST NOTE: THE ~500 ms RADIO-START SPIKE — AND WHY RECEIVE-ONLY MIDI CC IS STILL EASY

The fact [M — community wiki [HW] + fm1-base `device/radio.c`]: bringing the JieLi radio up draws about **500 ms of high current**, and **flash reads during that window can return corrupted data**. The ecosystem's answers: fm1-base **holds the render for the first second**; foma **pauses the sound**; and **CTL-1 crashed** when its synth read samples from flash inside that window.

Why a RECEIVE-ONLY MIDI-CC listener is still an easy build on top of those facts [E from M]:
1. **Boot-time bring-up:** raise BLE at boot, before any flash activity, and leave it up — the spike is a START event, not a steady state; connected-state operation is what the 8-minute soaks measured (7.5 ms intervals, CRC failures 0.17–0.68%, no corruption reported in steady state) [M].
2. **No flash touches during the window:** a CC-only receiver never reads samples or writes saves mid-window — that is precisely CTL-1's failure mode, and it simply isn't in the path.
3. **The ~1 s render hold covers the window:** audio keeps flowing while the radio stabilizes, so the groovebox never stutters at power-on.
4. **CC notifications are light:** no bonding needed for a permissive listener (Just Works/unbonded GATT notifications), so the pairing/bond machinery — the fiddliest part — stays optional.

Residual honesty: the mitigation covers startup and steady state, not every electrical unknown (Wi-Fi-under-audio-load remains unmeasured community-wide [U]); firmware that WRITES flash while the radio is up (live preset saves) should schedule writes outside the startup window and keep a render hold — and every claim above still ends at the bench gate below.

## COPY-PASTE EMULATOR TEST RECIPE (w0ts/fm1-emulator)

The fork (branch `feat/upstream-merge`, GPL-3.0-only; Rust; upstream = simonjohansson/fm1-emulator) carries a **behavioural model of the WL82 BLE baseband engine** (registers 0x28000–0x28054) plus virtual BLE centrals/peripherals on a virtual air interface. Its own README states the boundary plainly: **"Nothing in it has run against hardware"** — every engine behaviour is a hypothesis built from a fact sheet (optimist repo, `docs/BLE-HW-FACTS.md`, branch `feat/ble-facts`), with code comments citing sections. Upstream cannot run Felucca 1.0, Melodee, X0X, SLOOP or Optimist at all; this fork can (2.7–5.7× faster than upstream) and adds NOR erase-suspend/resume that current Optimist builds need to boot.

```bash
# 0) ONE-TIME emulator build (your machine; nothing here was run by the sweep)
git clone https://github.com/w0ts/fm1-emulator
cd fm1-emulator
mise trust && mise install rust
cargo build --manifest-path rust-emulator/Cargo.toml --locked --release --features gui --bin fm1-ui

# 1) RUN the candidate firmware (built on fm1-base with ble = true, ble_stack = "own",
#    plus ble_central / ble_pairing / ble_midi_time as the design needs; JieLi toolchain
#    SHA-256-locked via tools/setup_toolchain.sh)
./emulator /path/to/candidate.fwsc    # or rust-emulator/target/release/fm1-ui /path/to/candidate.fwsc

# 2) BLE HARNESS (verified subset; full key list: rust-emulator/README.md,
#    section "Bluetooth LE (BLE MIDI) model")
export FM1_BLE_PERIPHERALS="…"  # virtual BLE-MIDI peripherals for FM-1-AS-CENTRAL: they advertise
                               # the BLE-MIDI service, answer SCAN_REQ, take CONNECT_IND, run the
                               # slave side with their own clock (CSA #1 hops, SN/NESN, supervision),
                               # serve ATT (BLE-MIDI as the fourth service), run SMP (LE legacy
                               # Just Works with bonding; keys derive from a SEED so a second run
                               # finds the same bond; an "auth", iPhone-like peripheral does passkey
                               # entry with the passkey read from guest RAM via FM1_BLE_PASSKEY_AT),
                               # encrypt LL (AES-CCM), deliver notes as notifications once subscribed,
                               # and RECORD the MIDI the FM-1 writes — that recording is your
                               # assertion target.
export FM1_BLE_ADVERTISERS="…"  # virtual advertisers that answer the engine's SCAN_REQ
                               # (FM-1-as-scanner paths).
export FM1_BLE_MODEL="scan_rsp=auto,scan_req_irq=0,stop_adv=1"
                               # hypothesis switches where the fact sheet leaves behaviour open
                               # (flags take 0/1; defaults in brackets): scan_rsp=auto|software [auto],
                               # scan_req_irq [0], stop_adv [1] (engine stops advertising by itself
                               # on a CONNECT_IND for it) — full table in the README section.
# also verified-available: FM1_NESTED_IRQ=1 (optional nested interrupts), FM1_SD=IMAGE (SD card on
# the LCD's SPI1; sd_card_image.sh makes a raw FAT image), FM1_HOT (profiler).
```

**Assertion checklist (what an emulator pass proves — logic only):**
- MIDI byte routing both directions, checked against the virtual peripherals' recorded log of what the FM-1 wrote.
- Full 24-ppq clock streaming accepted and smoothed (never ship sparse tempo CCs and expect phase accuracy).
- Message ordering; peer-disappear / supervision-timeout handling.
- Pairing paths: Just Works and passkey entry; bond determinism across reruns (seeded keys).
- BLE-MIDI characteristic discovery → CCCD subscribe → notify flow; write-without-response paths.
- IRQ discipline (event IRQ 45 / RX IRQ 29) and advertising-stop behaviour on CONNECT_IND.
- Footprint receipt: the build's printed parts list + image-size delta with/without the BLE part.

**What a pass does NOT prove (the fork's own stated boundaries):** anything RF/electrical — "nothing ran against hardware"; the hardware AES block at 0x41200 is stubbed; no peripheral-side encryption where the virtual central doesn't pair; no radio timing below a microsecond; the ~500 ms startup window; audio dropouts under radio load; real-phone interop quirks (e.g., the fixed identity-key behaviour macOS enforces). Coverage is partial even for stock firmware (boot + some controls; other paths can stop emulation).

**Bench-soak gate (SPARE UNIT; explicit human/owner approval required before any flash):**
1. BLE up at boot WHILE the synth engine plays — listen for dropouts through the ~500 ms window.
2. 8-minute soak: measure connection interval + CRC-failure rate (community reference: 7.5 ms @ 240 BPM, 0.17–0.68%).
3. Tap-to-note latency, end to end.
4. Repeat with the peer device's Wi-Fi off (protects connection intervals).
5. Exercise live flash writes with the radio up (save/load presets) — observe, then schedule around it.
6. Report which layer proved what (simulator / emulator / real hardware). One variable per flash; rollback = reflash the previous bin.

## SOURCE NOTES (all public, fetched 2026-12-26)

thefirmwarehub.com (615 firmwares; full page text swept) · fm1-editor.com/firmware (757 entries; swept) · fm1-dev.github.io/wiki (Bluetooth-and-WiFi, Known-Projects, Hardware-Overview) · github.com/charlesvestal/fm1-base (README + docs) · github.com/charlesvestal/fm1-ctl · github.com/charlesvestal/fm1-loom · github.com/ignis32/midimonitor_fm1 · github.com/keremimo/saadet · github.com/keremimo/melodee · github.com/konsumer/foma · github.com/w0ts/optimist (README + docs/BUILDER.md) · github.com/w0ts/fm1-emulator (README + rust-emulator/README.md) · github.com/hugelton/Felucca + hugelton/Fune · github.com/isod89/sloop-fm1 · github.com/cicloid/awesome-fm-1 · GitHub repository-search API (queries: fm1 bluetooth midi / fm1-base / fm1 ble-midi).

*Prepared 2026-12-26. Every [M] figure traces to the cited public source on that date; [E] marks inference; [U] marks the unverified with its probe named in-text. No credentials, no private infrastructure, no personal data.*
