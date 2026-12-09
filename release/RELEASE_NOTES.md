# ORBITRON V1.0.0 FINAL

**Standalone Orbital Vector & Wavetable Synthesizer | GNU General Public License v3.0**

## Release highlights

- Four voices, eight generators per voice, 32 kHz stereo output; orbital vector synthesis, six filter modes, integrated stereo effects.
- Planet editor, eight factory/eight user wavetable banks, harmonic editing, single-cycle import and morphing.
- Orbit recorder, live XY control, amplifier envelope, 29 configurable MIDI CCs, MIDI Learn and shared DIN/USB program change.
- 32 factory sounds and 128 USER slots, SD recovery, last recall, boot optimization and adaptive display scheduling.
- USB-MIDI name RTAL ORBITRON; regular and raw CIN F reception, Program Change fix confirmed by the user on V0.9C FIX1.
- FINAL defaults to `ORB_SERIAL_DEBUG=0`; existing SD layout unchanged. Native regression: 14,336 blocks per version with identical PCM hashes against FIX1. Separate final target build and silent-mode hardware check remain outstanding.

## Sound demo

[ORBITRON Sound Demo (MP4, 71 s)](../assets/media/RTAL_ORBITRON_Sound_Demo_GitHub.mp4) — original supplied video/audio. In the published GitHub Release, attach the MP4 separately for direct access.

## Assets

- `RTAL_ORBITRON_V1_0_0_FINAL.zip`: Arduino source release; no BIN.
- `RTAL_ORBITRON_SD_CARD_V1_0_0.zip`: copy-ready SD examples, README.
- Documentation under `docs/`: DE/EN manuals and DSP reports as PDF/DOCX; bilingual MIDI spreadsheet and PDF.

## Deutsche Release-Hinweise

V1.0.0 FINAL basiert auf der bestätigten USB-Program-Change-Korrektur. Keine neuen DSP-Algorithmen. Der Release-Standard deaktiviert eigene serielle Meldungen; interne Zeitmessung bleibt aktiv. Bestehende SD-Karten unverändert weiterverwenden. Bekannte Grenzen: vier Stimmen, Waveform-Holds unter Last, synchrone SD-GUI-Pausen, kein MIDI OUT/Thru/Host/USB-Audio/externer Clock-Sync. Die gemessenen Reserven sind keine universelle Garantie. Die finale Hardwareprüfung mit DEBUG=0 ist noch offen.

Special thanks to genkigenki (M. Geisler, makkuro) for releasing Vector37 under the GNU General Public License v3.0. His work provides the synthesis foundation. RealTimeAudioLab built the standalone hardware integration, touch workflow, real-time optimization, wavetable tools, MIDI integration and SD management on that foundation. Original copyright and license notices are preserved.

Ein besonderer Dank gilt genkigenki (M. Geisler, makkuro) für die Veröffentlichung von Vector37 unter der GNU General Public License v3.0. Seine Arbeit bildet die Grundlage der Klangerzeugung. RealTimeAudioLab hat die eigenständige Hardwareintegration, Touch-Bedienung, Echtzeitoptimierung, Wavetable-Werkzeuge, MIDI-Anbindung und SD-Verwaltung darauf aufgebaut. Die ursprünglichen Urheber- und Lizenzvermerke bleiben erhalten.

See [LICENSE](../LICENSE) and [CREDITS](../CREDITS.md).
