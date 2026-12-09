# RealTimeAudioLab ORBITRON

### Orbital Vector & Wavetable Synthesizer · V1.0.0 FINAL

![Version](https://img.shields.io/badge/version-1.0.0_FINAL-087E88) ![License](https://img.shields.io/badge/license-GPL--3.0-blue) ![Platform](https://img.shields.io/badge/platform-ESP32--S3-142438)

[Deutsch](README_DE.md) · **English**

![ORBITRON Enclosure](assets/hardware/ORBITRON_Enclosure.jpg)

**Four planets. Eight generators per voice. An evolving sound space.** ORBITRON combines orbital vector synthesis with a standalone touch interface, editable wavetables, path recording, MIDI control and SD persistence. It is an independent GPLv3 adaptation with extensive hardware and real-time engineering.

[Documentation and media revision](MEDIA_REVISION.md)

## Downloads and documentation

| Package / document | Format | Purpose |
|---|---|---|
| [Firmware V1.0.0 FINAL](release/RTAL_ORBITRON_V1_0_0_FINAL.zip) | ZIP | Arduino source code |
| [Firmware README DE](firmware/README.md) · [EN](firmware/README_EN.md) | MD | Install and reference configuration |
| [SD card ZIP](release/RTAL_ORBITRON_SD_CARD_V1_0_0.zip) | ZIP | Optional WAV examples, README |
| [SD card files](sdcard_content/README.md) | MD | Copyable layout and formats |
| [Benutzerhandbuch DE](docs/ORBITRON_User_Manual_DE.pdf) | PDF | German user manual |
| [User Manual EN](docs/ORBITRON_User_Manual_EN.pdf) | PDF | English user manual |
| [DSP Architecture DE](docs/ORBITRON_DSP_Architecture_Performance_DE.pdf) | PDF | DSP and development measurements |
| [DSP Architecture EN](docs/ORBITRON_DSP_Architecture_Performance_EN.pdf) | PDF | DSP and development measurements |
| [MIDI Implementation](docs/ORBITRON_MIDI_Implementation.xlsx) | XLSX | 32 CC rows and functions, DE/EN |
| [MIDI Implementation PDF](docs/ORBITRON_MIDI_Implementation.pdf) | PDF | Printable reference, DE/EN |

Editable DOCX versions: [User_Manual DE](docs/ORBITRON_User_Manual_DE.docx) · [User_Manual EN](docs/ORBITRON_User_Manual_EN.docx) · [DSP_Architecture_Performance DE](docs/ORBITRON_DSP_Architecture_Performance_DE.docx) · [DSP_Architecture_Performance EN](docs/ORBITRON_DSP_Architecture_Performance_EN.docx)

### Sound demo

[![ORBITRON Sound Demo – play MP4](assets/gui/ORBITRON_UNIVERSE.jpg)](assets/media/RTAL_ORBITRON_Sound_Demo_GitHub.mp4)

[**Play / download sound demo (MP4)**](assets/media/RTAL_ORBITRON_Sound_Demo_GitHub.mp4) — 71 seconds, original supplied video and audio. GitHub may open the file view or download instead of playing inline.

## UNIVERSE and first sound

![ORBITRON UNIVERSE](assets/gui/ORBITRON_UNIVERSE.jpg)

*UNIVERSE main screen: P000 NEBULA PAD.*

After startup, UNIVERSE shows the active patch, planets A–D, sun, moon, motion path and waveform panels. Percentages reflect the planets’ contributions, not four independent volume faders. Sun and moon move through the sound space while each voice evaluates its own trajectory. The display focuses on the selected or newest active state; it is not a full visualization of every voice.

Open PRESETS, select FACTORY and load P000 NEBULA PAD. Play one note, then a four-note chord. Hold the chord to hear the evolving spectrum and stereo position. UNIVERSE arrows browse the active bank and skip empty USER slots. Tap a planet to open its editor. AMP ENV, MIDI MAP, ORBIT LAB and LIVE VECTOR are separate function pages.

Graphics quality adapts to audio load. Waveforms may temporarily stop updating under high load; audio has priority. Graphics modes can be selected in a diagnostic build using 0 ECO, 1 HQ, 2 ULTRA or 3 AUTO; AUTO is the default.

## Planets and generators

| PLANET GEN MIX | PLANET FILTER WT |
| --- | --- |
| ![PLANET GEN MIX](assets/gui/PLANET_GEN_MIX.jpg) | ![PLANET FILTER WT](assets/gui/PLANET_FILTER_WT.jpg) |

*GEN / MIX and FILTER / WT.*

Select A, B, C or D by tapping the large planet or using the editor selector. GEN 1 and GEN 2 offer A–F (overtone patterns), N (noise), W1–W8 (factory wavetables) and U1–U8 (user wavetables). TUNE selects ratios 1, 1/2, 1/3, 1/4 or 1/5. LEVEL and MUTE control the planet contribution; display brightness and motion do not directly set absolute level.

| Parameter | Effect |
|---|---|
| BLEND | 0: G1 only; negative: additive overtone blend; positive: selected modulation mode. |
| MODE | AM, PM, PM+AM, PD+AM, RPD+AM; noise uses signal-dependent special paths. |
| FILTER | LP12, LP24, BP, HP, VOX, OFF. |
| CUTOFF / RESO / TRACK | Cutoff, resonance and key tracking. Filter coefficients follow the orbit blend. |
| WT POS / WT ORBIT | Base frame position and signed position-dependent motion. |

Try P010 SPIRO PAD: set one planet’s GEN 1 to W1 and GEN 2 to W2. Move BLEND around the midpoint, then switch MODE. Start WT ORBIT 1 at 0 and increase gradually. Compare a static frame with orbital modulation. Edits are initially in the edit buffer; use SAVE AS to keep them.

## WT LAB – wavetable design

![WT LAB](assets/gui/WT_LAB.jpg)

*WT LAB: bank, frame and harmonic editor.*

The eight factory banks are SCAN, PULSE, VOWEL, ORGAN, SYNC, FM, STEPS and WARP. Eight USER banks start as factory copies unless valid OWT files are loaded. Each bank holds 32 frames. The harmonic editor changes the amplitudes of the first 16 harmonics on two pages while preserving existing phases and unedited higher components. BUILD regenerates the six band-limited levels; DISCARD abandons the draft.

Import: place a single complete cycle in signed 16-bit mono PCM, 16–4096 samples (128–1024 recommended), at /RTAL_ORBITRON/WAVETABLES/U01.WAV through U08.WAV. Select the USER bank and frame; confirm WAV. One file imports one frame, not an entire 32-frame bank. The WAV sample rate does not set oscillator pitch. Multi-cycle, stereo and float files are not supported formats.

GEN1/GEN2 ASSIGN assigns bank and frame to the selected planet. COPY → U copies a factory bank; MORPH generates intermediate frames from 01 and 32. For a custom morph pair, build both endpoints then confirm MORPH. SAVE writes the whole USER bank; LOAD restores it. Release notes and wait for voice tails before SD operations. Save referenced modified banks before saving patches. Other presets referencing the same bank change when that bank is overwritten.

## ORBIT LAB – motion and paths

| ORBIT LAB SHAPE | ORBIT LAB RECORDER |
| --- | --- |
| ![ORBIT LAB SHAPE](assets/gui/ORBIT_LAB_SHAPE.jpg) | ![ORBIT LAB RECORDER](assets/gui/ORBIT_LAB_RECORDER.jpg) |

*ORBIT LAB: path shape and recorded draft.*

SHAPE sets FAMILY, WARP, MORPH and geometry. FAMILY runs through Lissajous (0), Spiro (31), Star (62), Pulse (93), ADSR (124) with intermediate morphs. Lissajous generates periodic curves, Spiro epicycles, Star radial paths, Pulse a smoothed diagonal transition; ADSR ties motion to note progression. WARP and MORPH have family-dependent effects.

MOTION covers speed, BPM, RESTART, SPIN, moon distance/speed, CONTRAST and WIDTH. O ENV controls timing along the envelope path; AMP ENV controls loudness separately. Higher CONTRAST concentrates weights near planets; WIDTH affects orbital stereo position.

RECORDER: select REC / ARM, draw a line or closed shape with a finger, then release. Up to about five seconds or 128 samples are captured; the recording is resampled to 128 path points with a transition back to the start. PLAY PATH activates the draft, FORMULA/STOP restores the analytical path. CLEAR DRAFT clears only the draft. The active path, not an unconfirmed drawing, is stored in a preset. Speed, BPM, restart, contrast and width still act on recorded paths; formula-only parameters do not replace the recording.

## LIVE VECTOR and AMP ENV

| LIVE VECTOR corner | AMP ENV |
| --- | --- |
| ![LIVE VECTOR corner](assets/gui/LIVE_VECTOR_corner.jpg) | ![AMP ENV](assets/gui/AMP_ENV.jpg) |

*LIVE VECTOR and AMP ENV.*

LIVE VECTOR changes position while notes are held. SUN shifts the primary orbit before moon motion; MOON overrides the resulting moon position. HOLD keeps manual position after release. SNAP quantizes new positions to the four corners. BLEND sets manual influence; SMOOTH adjusts smoothing. RETURN hands motion back to the automatic path.

| Setting | Values / behavior |
|---|---|
| HOLD / SNAP | ON/OFF; SNAP applies to the next coordinate. |
| SMOOTH | 0, 4, 8, 16, 32, 64, 128, 256 ms nominal. |
| RETURN TIME | 0 / 50 / 100 / 200 / 400 / 800 / 1600 / 3200 ms |
| MIDI XY / GATE | CC28/52 set X/Y; CC29 ≥64 activates, <64 releases. HOLD is respected. |

![LIVE VECTOR mix](assets/gui/LIVE_VECTOR_mix.jpg)

REC / ARM in LIVE VECTOR records SUN motion only. Then choose RETURN and PLAY PATH in ORBIT LAB. AMP ENV: attack builds loudness, decay approaches sustain level, release fades after note-off. A/D/S/R are 0–127 parameter values, not direct milliseconds. Short attack/decay creates percussive sounds; longer attack and release suit flowing pads. MIDI CC118/119/75/76 control these four parameters. Loading a preset or all-off resets manual override.

## PRESETS – patch management

![PRESETS FACTORY](assets/gui/PRESETS_FACTORY.jpg)

*FACTORY preset browser; USER via the bank tab.*

32 FACTORY sounds are built into firmware. 128 USER slots are loaded from SD and held in a PSRAM cache. A browser entry is initially only highlighted; LOAD recalls it. Factory is read-only. In USER, SAVE overwrites the active USER patch; SAVE AS writes the current sound to the highlighted slot. Confirm overwrites. SAVE AS alone does not make the destination active; use LOAD afterward.



RENAME changes a stored USER name; COPY transfers a stored factory or USER sound into a USER slot. INIT creates a temporary initial sound. Names support up to 16 ASCII characters. Unsaved edits are lost on LOAD; held notes end on patch changes. A preset stores 64 planet parameters, 46 global parameters, live settings, name and active path, not effect tails or instantaneous XY positions. USER banks are references. LAST RECALL saves the last loaded selection after a stable interval; it is not edit-buffer autosave.

## USB/DIN MIDI and MIDI MAP

![MIDI MAP](assets/gui/MIDI_MAP.jpg)

*MIDI MAP with APPLY, LEARN and SAVE.*

Both inputs operate on MIDI channel 1. Note On/Off, velocity, 14-bit pitch bend and program change are implemented; note-on velocity 0 means note-off. The USB MIDI interface is RTAL ORBITRON. Other MIDI channels and USB cable numbers are ignored. USB MIDI is Device IN; MIDI OUT/Thru, USB host, USB audio and external clock sync are not implemented.

| Message | Result |
|---|---|
| CC32=0; PC=10 | FACTORY P010 SPIRO PAD |
| CC32=1; PC=2 | USER U002 if populated |
| CC14 | 0–31 A, 32–63 B, 64–95 C, 96–127 D |
| CC120 / CC123 | Release-based all-off, instantaneous zero not guaranteed |

MIDI MAP: select the target, set CC and MIN/MAX and press APPLY, or arm LEARN and move the desired controller. Duplicate CC assignments are rejected; CC32 and 120–127 remain reserved. CLEAR CC removes a mapping; press RESET DEFAULT CCS twice. Only SAVE persists the global configuration as MIDI.OMC. Leaving the page or changing patches can cancel learning. Send CC32 before program change; GUI load and last recall also set the bank. PC is zero-based; empty slots are ignored. The accompanying MIDI reference lists all 29 configurable and three fixed CCs.

## System architecture and reference platform

32,000 samples/s × 8 ms = 256 stereo frames. One I²S block contains eight internal CTL blocks of 32 frames = 1 ms each. The control tick updates orbit, pitch, envelopes, weights and filter coefficients. Audio sample loops interpolate state across these 32 frames. Block boundaries coordinate MIDI events and patch/wavetable changes. Expensive Fourier operations, file-system access and GUI drawing stay outside the audio path.

Arduino IDE 2.3.10, ESP32 core 3.3.11, ESP32S3 Dev Module, CPU 240 MHz, flash 4 MB, Huge APP, OPI PSRAM. Libraries: Arduino_GFX 1.6.7, TAMC_GT911 1.0.2 and LVGL 8.4.0 (build dependency). Full pins are in PINS_JC4827W543.h; the optional reset path assumes the documented board wiring. Schematics are supplied separately.

Extract the complete firmware archive, open the INO in its matching sketch folder, build and upload. For USB MIDI use USB-OTG (TinyUSB) and the confirmed automatic CDC-on-boot configuration (Enabled); disable MSC/DFU. If MIDI works, do not switch to the unverified optional manual USB start. Insert the SD card before powering up. Start with low monitoring volume.

![Dual-core architecture](assets/analysis/Dual_Core_Architecture.png)

## Development work and release history

The source baseline is v0.3.2, commit 08742a4198f99e2db2846b00b70ed6808239c447. ORBITRON inherits the fixed-point synthesis core, four corners, generator relationships, paths, envelopes, filters, effects and built-in factory patches. The development contribution is not to claim these algorithms anew, but to integrate and extend them on a standalone resource-constrained real-time platform.

| Stage | RealTimeAudioLab contribution |
|---|---|
| V0.1A | Port, I²S, 32 kHz, fixed-point profiling and efficiency work. |
| V0.3A–C | Universe graphics, particles, waveform snapshots, delta transfers, SRAM optimization. |
| V0.4A | Planet/generator editor and parameter mailbox. |
| V0.5A | USER wavetables, spectral editor, import, morph, SD format. |
| V0.6A / V0.7A | Orbit designer/recorder, live XY, ownership and return logic. |
| V0.8A FIX1 | MIDI mapping, learn, AMP ENV, CC14 selection indicator. |
| V0.9A–FIX3 | 128 USER slots, last recall, SD retry/index, early tank reservation, realtime guard. |
| V0.9B | Stability audit, TMP recovery, USB branding and release mode. |
| V0.9C FIX1 | USB packet/raw CIN F decoder, program-change diagnostics; fix confirmed. |
| V1.0.0 | Version/license package, DEBUG=0; 37/38 production files unchanged. |



## Measured performance and validation

All table values in µs; FIX2 is the retest of 8 Dec 2026 (one miss). FIX3: 12/12 passed, 0 misses, 7,439 µs peak, 7.01% headroom. Mean peak 7,035 vs 7,450 µs (−5.56%). Manual P014 AUTO: 7,839 µs, only 2.01% headroom, no observed misses. HQ 16.31 vs 19.83 FPS; AUTO 16.72 vs 18.55 FPS. Valid waveform stale up to 12.74 s during benchmark and 17.37 s in manual playing; user accepted the display. Improved peaks support the guard strategy, but do not establish any individual causal PSRAM conflict.

V1.0.0 native regression against V0.9C FIX1: 4,096 FX, 5,120 factory, 5,120 USER blocks per version, identical PCM hashes; 320-block MIDI comparisons for parsed/raw USB and debug modes match. 4,096 PC decoder cases per debug configuration, 160 populated PC slots, 4,608 MIDI endpoints, 99 CRC error cases. Evidence: firmware/…/tests/HOST_V1_0_0_VALIDATION.txt. Tests simulate hardware; no new ESP32 target build or final hardware acceptance.

![Hardware benchmark peaks](assets/analysis/Benchmark_Peaks.png)

[Benchmark data & original log excerpts](docs/validation/README.md)

The release uses `ORB_SERIAL_DEBUG=0`; set it to `1` for `h` and `j`. The separately compiled final hardware release mode remains unverified. Limits: 4 voices, no hard deadline guarantee, no external clock sync, no USB/DIN output, no full FAT power-loss guarantee, no runtime remount. CC120/123 are release-based; the inner 64-entry note-event ring can lose events during extreme bursts without all drops appearing in outer counters. Final package with DEBUG=0 needs target hardware verification. No new performance promises. GNU GPL v3.0; original notices are separate. See release/SHA256SUMS.txt and firmware tests for source state and evidence.

## License and acknowledgment

Special thanks to genkigenki (M. Geisler, makkuro) for releasing Vector37 under the GNU General Public License v3.0. His work provides the synthesis foundation. RealTimeAudioLab built the standalone hardware integration, touch workflow, real-time optimization, wavetable tools, MIDI integration and SD management on that foundation. Original copyright and license notices are preserved.

[Vector37 upstream](https://github.com/genkigenki/Vector37) · [LICENSE](LICENSE) · [CREDITS](CREDITS.md) · [Original notices](LICENSE_NOTICES/) · [Font license](FONT_LICENSE.txt).

No affiliation or endorsement implied. Separate original notices remain intact.
