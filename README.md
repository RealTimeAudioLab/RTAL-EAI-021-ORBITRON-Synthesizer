# RealTimeAudioLab ORBITRON

### Orbital Vector & Wavetable Synthesizer · V1.0.0 FINAL

![Version](https://img.shields.io/badge/version-1.0.0_FINAL-087E88) ![License](https://img.shields.io/badge/license-GPL--3.0-blue) ![Platform](https://img.shields.io/badge/platform-ESP32--S3-142438)

**Deutsch** · [English](README_EN.md)

![ORBITRON Enclosure](assets/hardware/ORBITRON_Enclosure.jpg)

**Vier Planeten. Acht Generatoren pro Stimme. Ein lebendiger Klangraum.** ORBITRON verbindet orbitale Vektorsynthese mit eigenständiger Touch-Bedienung, editierbaren Wavetables, Pfadaufzeichnung, MIDI-Steuerung und SD-Verwaltung. Die GPLv3-Portierung umfasst umfassende Hardware- und Echtzeitentwicklung.

[Dokumentationsrevision / Medienupdate](MEDIA_REVISION.md)

## Downloads und Dokumentation

| Paket / Dokument | Format | Inhalt |
|---|---|---|
| [Firmware V1.0.0 FINAL](release/RTAL_ORBITRON_V1_0_0_FINAL.zip) | ZIP | Arduino-Quellcode |
| [Firmware README DE](firmware/README.md) · [EN](firmware/README_EN.md) | MD | Installation und Referenzkonfiguration |
| [SD card ZIP](release/RTAL_ORBITRON_SD_CARD_V1_0_0.zip) | ZIP | Optionale WAV-Beispiele, README |
| [SD card files](sdcard_content/README.md) | MD | Kopierbare Ordnerstruktur und Speicherformate |
| [Benutzerhandbuch DE](docs/ORBITRON_User_Manual_DE.pdf) | PDF | Bedienung in Deutsch |
| [User Manual EN](docs/ORBITRON_User_Manual_EN.pdf) | PDF | Bedienung in Englisch |
| [DSP Architecture DE](docs/ORBITRON_DSP_Architecture_Performance_DE.pdf) | PDF | DSP und Entwicklungsmessungen |
| [DSP Architecture EN](docs/ORBITRON_DSP_Architecture_Performance_EN.pdf) | PDF | DSP und Entwicklungsmessungen |
| [MIDI Implementation](docs/ORBITRON_MIDI_Implementation.xlsx) | XLSX | 32 CC-Zeilen und Funktionen, DE/EN |
| [MIDI Implementation PDF](docs/ORBITRON_MIDI_Implementation.pdf) | PDF | Druckreferenz, DE/EN |

Editierbare DOCX-Versionen: [User_Manual DE](docs/ORBITRON_User_Manual_DE.docx) · [User_Manual EN](docs/ORBITRON_User_Manual_EN.docx) · [DSP_Architecture_Performance DE](docs/ORBITRON_DSP_Architecture_Performance_DE.docx) · [DSP_Architecture_Performance EN](docs/ORBITRON_DSP_Architecture_Performance_EN.docx)

### Sound-Demo

[![ORBITRON Sound Demo – play MP4](assets/gui/ORBITRON_UNIVERSE.jpg)](assets/media/RTAL_ORBITRON_Sound_Demo_GitHub.mp4)

[**Sound-Demo abspielen / herunterladen (MP4)**](assets/media/RTAL_ORBITRON_Sound_Demo_GitHub.mp4) — 71 Sekunden, unveränderte Video- und Audiodatei. GitHub kann die Datei in einer eigenen Ansicht öffnen oder zum Download anbieten.

## UNIVERSE und erster Klang

![ORBITRON UNIVERSE](assets/gui/ORBITRON_UNIVERSE.jpg)

*UNIVERSE-Hauptansicht: P000 NEBULA PAD.*

Nach dem Start zeigt UNIVERSE den aktiven Klang, die vier Planeten A–D, Sonne, Mond, Bewegungsbahn und Wellenformfelder. Die Prozentanzeigen spiegeln die Klangbeiträge der Planeten wider; sie sind keine vier unabhängigen Lautstärkefader. Sonne und Mond bewegen sich im Klangraum, während pro Stimme eine eigene Bahn ausgewertet wird. Die grafische Darstellung fokussiert auf den ausgewählten bzw. jüngsten aktiven Klangzustand; sie ist keine vollständige Visualisierung aller Stimmen.

Öffne PRESETS, wähle FACTORY und lade P000 NEBULA PAD. Spiele zunächst eine Note, danach einen Akkord aus vier Noten. Halte den Akkord, um die Veränderung des Spektrums und der Stereoposition zu hören. Die Pfeile in UNIVERSE blättern in der aktuell geladenen Bank und überspringen leere USER-Slots. Das Antippen eines Planeten öffnet dessen Editor. AMP ENV, MIDI MAP, ORBIT LAB und LIVE VECTOR sind separate Funktionsseiten.

Grafikqualität passt sich der Audiolast an. Wenn Wellenformen kurz stehen bleiben, ist dies bei hoher Last gewollt. Audio hat Vorrang. Ein Grafikmodus kann nur im Diagnose-Build über 0 ECO, 1 HQ, 2 ULTRA oder 3 AUTO gewählt werden; AUTO ist Standard.

## Planeten und Generatoren

| PLANET GEN MIX | PLANET FILTER WT |
| --- | --- |
| ![PLANET GEN MIX](assets/gui/PLANET_GEN_MIX.jpg) | ![PLANET FILTER WT](assets/gui/PLANET_FILTER_WT.jpg) |

*GEN / MIX und FILTER / WT.*

Wähle A, B, C oder D durch Antippen des großen Planeten oder über die Editor-Auswahl. GEN 1 und GEN 2 bieten A–F (Obertonmuster), N (Rauschen), W1–W8 (Factory-Wavetables) und U1–U8 (User-Wavetables). TUNE legt das Frequenzverhältnis 1, 1/2, 1/3, 1/4 oder 1/5 fest. LEVEL und MUTE steuern den Beitrag des Planeten; die Helligkeit und die Bewegung bestimmen nicht direkt dessen absoluten Pegel.

| Parameter | Wirkung |
|---|---|
| BLEND | 0: G1 allein; negativ: additive Obertonmischung; positiv: gewählter Modulationsmodus. |
| MODE | AM, PM, PM+AM, PD+AM, RPD+AM; bei Rauschen gelten signalabhängige Sonderpfade. |
| FILTER | LP12, LP24, BP, HP, VOX, OFF. |
| CUTOFF / RESO / TRACK | Grenzfrequenz, Resonanz und Tonhöhenbezug. Filterkoeffizienten folgen der Orbit-Mischung. |
| WT POS / WT ORBIT | Grundposition im Frame-Verlauf und positionsabhängige Bewegung mit Vorzeichen. |

Praxis: P010 SPIRO PAD laden; für einen Planeten GEN 1 auf W1 und GEN 2 auf W2 setzen. BLEND um die Mittelstellung verändern, dann MODE wechseln. Setze WT ORBIT 1 zunächst auf 0 und erhöhe es langsam. Der Vergleich zeigt den Unterschied zwischen fester Frame-Position und orbitaler Modulation. Änderungen sind zunächst im Edit-Puffer; zum Erhalt SAVE AS verwenden.

## WT LAB – Wavetable-Design

![WT LAB](assets/gui/WT_LAB.jpg)

*WT LAB: Bank, Frame und Harmonic Editor.*

Die acht Factory-Bänke sind SCAN, PULSE, VOWEL, ORGAN, SYNC, FM, STEPS und WARP. Acht USER-Bänke starten als Kopien der Factory-Bänke, sofern keine gültigen OWT-Dateien geladen wurden. Jede Bank enthält 32 Frames. Der Harmonic Editor bearbeitet die Amplituden der ersten 16 Harmonischen auf zwei Seiten, erhält vorhandene Phasen sowie nicht bearbeitete höhere Anteile. BUILD erzeugt die sechs bandbegrenzten Stufen neu; DISCARD verwirft den Entwurf.

Import: Datei mit genau einem vollständigen Zyklus als PCM signed 16-bit mono, 16–4096 Samples (128–1024 empfohlen), in /RTAL_ORBITRON/WAVETABLES/U01.WAV bis U08.WAV ablegen. Gewünschte USER-Bank und Frame wählen; WAV bestätigen. Eine Datei ist ein Frame-Import, keine komplette 32-Frame-Bank. Die nominelle WAV-Samplerate legt nicht die Oszillatorfrequenz fest. Mehrzyklus-, Stereo- und Float-Dateien werden nicht als unterstütztes Format behandelt.

GEN1/GEN2 ASSIGN weist Bank und Frame dem gewählten Planeten zu. COPY → U kopiert eine Factory-Bank; MORPH erzeugt Zwischenframes aus Frame 01 und 32. Für ein eigenes Morph-Paar erst beide Endpunkte bauen, dann MORPH bestätigen. SAVE schreibt die ganze USER-Bank; LOAD lädt sie erneut. Für SD-Operationen Noten loslassen und die Ausklingphase abwarten. Speichere referenzierte geänderte Bänke vor dem Preset. Andere Presets, die dieselbe Bank referenzieren, ändern sich bei späterem Überschreiben der Bank ebenfalls.

## ORBIT LAB – Bewegung und Pfade

| ORBIT LAB SHAPE | ORBIT LAB RECORDER |
| --- | --- |
| ![ORBIT LAB SHAPE](assets/gui/ORBIT_LAB_SHAPE.jpg) | ![ORBIT LAB RECORDER](assets/gui/ORBIT_LAB_RECORDER.jpg) |

*ORBIT LAB: Bahnform und aufgezeichneter Entwurf.*

SHAPE stellt FAMILY, WARP, MORPH und geometrische Eigenschaften ein. FAMILY läuft über Lissajous (0), Spiro (31), Star (62), Pulse (93), ADSR (124) mit Übergängen. Lissajous erzeugt periodische Kurven, Spiro Epizyklen, Star radial geformte Bahnen, Pulse einen geglätteten Übergang entlang einer Diagonalen; ADSR bindet die Bewegung an den Notenverlauf. WARP und MORPH wirken je nach Familie unterschiedlich.

MOTION umfasst Geschwindigkeit, BPM, RESTART, SPIN, Mondabstand/-geschwindigkeit, CONTRAST und WIDTH. O ENV steuert die zeitliche Bahnbewegung für die Hüllkurvenform; AMP ENV regelt separat die Lautstärke. Höherer CONTRAST konzentriert Gewichte auf nahe Planeten; WIDTH beeinflusst die orbitale Stereoposition.

RECORDER: REC / ARM wählen, eine Linie oder geschlossene Figur mit dem Finger zeichnen, loslassen. Bis etwa fünf Sekunden bzw. 128 Messpunkte werden erfasst; die Aufzeichnung wird auf 128 Pfadpunkte mit Übergang zum Start resampelt. PLAY PATH aktiviert den Entwurf, FORMULA/STOP stellt die Formelbahn wieder her. CLEAR DRAFT löscht nur den Entwurf. Die aktive Bahn wird im Preset gespeichert, nicht die unbestätigte Zeichnung. Geschwindigkeit, BPM, Restart, Contrast und Width bleiben bei aufgezeichneten Pfaden wirksam; reine Formelparameter ersetzen die Aufnahme nicht.

## LIVE VECTOR und AMP ENV

| LIVE VECTOR corner | AMP ENV |
| --- | --- |
| ![LIVE VECTOR corner](assets/gui/LIVE_VECTOR_corner.jpg) | ![AMP ENV](assets/gui/AMP_ENV.jpg) |

*LIVE VECTOR und AMP ENV.*

In LIVE VECTOR lässt sich die Position während gehaltener Noten verändern. SUN verschiebt die Hauptbahn vor der Mondbewegung; MOON übersteuert die resultierende Mondposition. HOLD speichert die manuelle Position auch nach dem Loslassen. SNAP quantisiert neu eingehende Positionen auf die vier Ecken. BLEND dosiert den manuellen Einfluss; SMOOTH stellt die Glättung ein. RETURN übergibt die Bewegung wieder an die automatische Bahn.

| Einstellung | Werte / Verhalten |
|---|---|
| HOLD / SNAP | ON/OFF, SNAP wirkt auf nächste Koordinate. |
| SMOOTH | 0, 4, 8, 16, 32, 64, 128, 256 ms nominell. |
| RETURN TIME | 0 / 50 / 100 / 200 / 400 / 800 / 1600 / 3200 ms |
| MIDI XY / GATE | CC28/52 setzen X/Y; CC29 ≥64 aktiviert, <64 löst. HOLD wird berücksichtigt. |

![LIVE VECTOR mix](assets/gui/LIVE_VECTOR_mix.jpg)

REC / ARM im LIVE VECTOR zeichnet nur SUN-Bewegungen auf. Anschließend RETURN und in ORBIT LAB PLAY PATH wählen. AMP ENV: Attack baut Lautstärke auf, Decay geht zum Sustain-Pegel, Release klingt nach Note Off aus. A/D/S/R sind 0–127 Parameterwerte, keine direkten Millisekunden. Ein kurzer Attack/Decay erzeugt perkussive Klänge; längerer Attack und Release unterstützen fließende Flächen. MIDI CC118/119/75/76 steuern die vier Parameter. Preset-Laden und All-Off setzen die manuelle Übersteuerung zurück.

## PRESETS – Klänge verwalten

![PRESETS FACTORY](assets/gui/PRESETS_FACTORY.jpg)

*FACTORY-Preset-Browser; USER über den Bank-Reiter.*

32 FACTORY-Klänge sind in der Firmware eingebaut. 128 USER-Slots werden von SD geladen und im PSRAM-Cache gehalten. Ein Browser-Eintrag ist zunächst nur markiert; erst LOAD lädt den Klang. Factory ist schreibgeschützt. Im USER-Bereich kann SAVE das aktive USER-Preset überschreiben; SAVE AS schreibt den aktuellen Klang in den markierten Slot. Überschreiben muss bestätigt werden. SAVE AS allein wählt den Zielslot nicht als aktives Preset; LOAD danach ausführen.



RENAME ändert einen gespeicherten USER-Namen; COPY übernimmt einen gespeicherten Factory- oder USER-Klang in einen USER-Slot. INIT erzeugt einen temporären Initialklang. Die Namenseingabe unterstützt bis zu 16 ASCII-Zeichen. Nicht gespeicherte Änderungen gehen beim LOAD verloren; gehaltene Noten werden beim Presetwechsel beendet. Ein Preset speichert 64 Planetenparameter, 46 globale Parameter, Live-Einstellungen, Name und aktiven Pfad, aber keine Effekt-Tails oder momentanen XY-Positionen. USER-Bänke sind Referenzen. LAST RECALL speichert nach stabiler Auswahl die zuletzt geladene Position; es ist kein Autosave des Edit-Puffers.

## USB/DIN MIDI und MIDI MAP

![MIDI MAP](assets/gui/MIDI_MAP.jpg)

*MIDI MAP mit APPLY, LEARN und SAVE.*

Beide Eingänge arbeiten auf MIDI-Kanal 1. Note On/Off, Velocity, 14-bit Pitch Bend und Program Change sind implementiert; Note On Velocity 0 gilt als Note Off. Das USB-MIDI-Interface heißt RTAL ORBITRON. Andere MIDI-Kanäle und USB-Kabelnummern werden ignoriert. USB-MIDI ist Device IN; MIDI OUT/Thru, USB-Host, USB-Audio und externer Clock-Sync sind nicht implementiert.

| Befehl | Ergebnis |
|---|---|
| CC32=0; PC=10 | FACTORY P010 SPIRO PAD |
| CC32=1; PC=2 | USER U002, falls gespeichert |
| CC14 | 0–31 A, 32–63 B, 64–95 C, 96–127 D |
| CC120 / CC123 | Release-basiertes All-Off, keine sofortige Nullausgabe garantiert |

MIDI MAP: Zielparameter auswählen, CC und MIN/MAX einstellen und APPLY drücken, oder LEARN aktivieren und den gewünschten Controller bewegen. Doppelte CC-Zuweisungen werden abgelehnt; CC32 und 120–127 bleiben reserviert. CLEAR CC entfernt eine Zuordnung; RESET DEFAULT CCS zweimal betätigen. Erst SAVE speichert die globale Konfiguration als MIDI.OMC. Lernmodus kann bei Seitenwechsel/Presetwechsel beendet werden. Bei Program Change zuerst CC32 senden; GUI-Load und Last Recall ändern die Bank ebenfalls. PC ist nullbasiert; leere Slots werden ignoriert. Die beiliegende MIDI-Referenz enthält alle 29 konfigurierbaren und drei festen CCs.

## Systemarchitektur und Referenzplattform

32.000 Samples/s × 8 ms = 256 Stereo-Frames. Ein I²S-Block enthält acht interne CTL-Blöcke mit je 32 Frames = 1 ms. Der Steuer-Takt aktualisiert Orbit, Pitch, Envelope, Gewichte und Filterkoeffizienten. Audio-Sample-Schleifen interpolieren Zustände über diese 32 Frames. Blockgrenzen koordinieren MIDI-Events, Preset- und Wavetable-Wechsel. Dadurch bleiben rechenintensive Fourier-Operationen, Dateisystemzugriffe und GUI-Zeichnung außerhalb des Audio-Pfades.

Arduino-IDE 2.3.10, ESP32-Core 3.3.11, Board ESP32S3 Dev Module, CPU 240 MHz, Flash 4 MB, Huge APP, OPI PSRAM. Bibliotheken: Arduino_GFX 1.6.7, TAMC_GT911 1.0.2 und LVGL 8.4.0 (Build-Abhängigkeit). Die vollständige Pinbelegung steht in PINS_JC4827W543.h; der optionale Resetpfad setzt den dokumentierten Board-Aufbau voraus. Schaltpläne werden getrennt bereitgestellt.

Entpacke das Firmwarearchiv vollständig, öffne die INO im gleichnamigen Sketch-Ordner, kompiliere und übertrage sie. Für USB-MIDI USB-OTG (TinyUSB) und die bestätigte automatische CDC-On-Boot-Konfiguration (Enabled) verwenden; MSC/DFU deaktiviert. Bei funktionierendem MIDI nicht auf den ungetesteten optionalen manuellen USB-Start wechseln. SD vor dem Einschalten einsetzen. Abhörlautstärke zunächst niedrig einstellen.

![Dual-core architecture](assets/analysis/Dual_Core_Architecture.png)

## Entwicklungsarbeiten und Release-Historie

Die Quellbasis ist der Snapshot v0.3.2, Commit 08742a4198f99e2db2846b00b70ed6808239c447. ORBITRON übernimmt den Fixed-Point-Klangkern, die vier Ecken, Generatorrelationen, Pfade, Hüllkurven, Filter, Effekte und integrierte Factory-Patches. Die Entwicklungsleistung besteht nicht darin, diese Algorithmen neu zu beanspruchen, sondern sie in einer eigenständigen, ressourcenbegrenzten Echtzeitplattform zu integrieren und zu erweitern.

| Stufe | RealTimeAudioLab-Beitrag |
|---|---|
| V0.1A | Portierung, I²S, 32 kHz, Fixed-Point-Profiling und Effizienzschritte. |
| V0.3A–C | Universe-Grafik, Partikel, Waveform-Snapshots, Delta-Transfer, SRAM-Optimierung. |
| V0.4A | Planet-/Generator-Editor und Parameter-Mailbox. |
| V0.5A | USER-Wavetables, Spektraleditor, Import, Morph, SD-Format. |
| V0.6A / V0.7A | Orbit Designer/Recorder, Live XY, Besitz- und Rückkehrlogik. |
| V0.8A FIX1 | MIDI-Mapping, Learn, AMP ENV, CC14-Auswahlanzeige. |
| V0.9A–FIX3 | 128 USER-Slots, Last Recall, SD-Retry/Index, frühe Tankreservierung, Realtime Guard. |
| V0.9B | Stabilitätsaudit, TMP-Recovery, USB-Branding und Release Mode. |
| V0.9C FIX1 | USB-Paket-/Raw-CIN-F-Decoder, Program-Change-Diagnose; Fehlerbehebung bestätigt. |
| V1.0.0 | Versions-/Lizenzpaket, DEBUG=0; 37/38 Produktionsdateien unverändert. |



## Gemessene Performance und Validierung

Alle Tabellenwerte in µs; FIX2 ist der Kontrolltest vom 08.12.2026 (ein Miss). FIX3: 12/12 bestanden, 0 Misses, 7.439 µs Spitze, 7,01 % Reserve. Mittlere Spitzenzeit 7.035 statt 7.450 µs (−5,56 %). Manuell P014 AUTO: 7.839 µs, nur 2,01 % Reserve, keine beobachteten Misses. HQ 16,31 statt 19,83 FPS; AUTO 16,72 statt 18,55 FPS. Gültige Waveform bis 12,74 s im Benchmark bzw. 17,37 s beim Spielen nicht erneuert; Anwender akzeptierte die Darstellung. Verbesserte Spitzenwerte stützen die Schutzstrategie, belegen aber keinen einzelnen kausalen PSRAM-Konflikt.

V1.0.0 native Regression gegen V0.9C FIX1: 4.096 FX-, 5.120 Factory-, 5.120 USER-Blöcke je Version, identische PCM-Prüfsummen; 320-Block-MIDI-Vergleiche für reguläre/raw USB und Debug-Modi identisch. 4.096 PC-Decoderfälle je Debugkonfiguration, 160 befüllte PC-Slots, 4.608 MIDI-Endpunkte, 99 CRC-Fehlerfälle. Nachweis: firmware/…/tests/HOST_V1_0_0_VALIDATION.txt. Tests simulieren Hardware; keine neue ESP32-Zielkompilierung oder Final-Hardwareabnahme.

![Hardware benchmark peaks](assets/analysis/Benchmark_Peaks.png)

[Benchmark data & original log excerpts](docs/validation/README.md)

Das Release verwendet `ORB_SERIAL_DEBUG=0`; für `h` und `j` auf `1` setzen. Die separate Hardwareabnahme des Final-Release-Modes steht noch aus. Grenzen: 4 Stimmen, keine harte Deadline-Garantie, kein externer Clock-Sync, kein USB/DIN-Ausgang, keine vollständige FAT-Stromausfallgarantie, kein Runtime-Remount. CC120/123 sind releasebasiert; der interne 64er Note-Event-Ring kann bei extremen Bursts Daten verlieren, ohne dass alle Drops im äußeren Zähler erscheinen. Final-Paket mit DEBUG=0 muss auf Zielhardware geprüft werden. Keine neuen Performanceversprechen. Lizenz GNU GPL v3.0; Originalvermerke separat. Quellstand und Nachweise siehe release/SHA256SUMS.txt und Firmwaretests.

## Lizenz und Danksagung

Ein besonderer Dank gilt genkigenki (M. Geisler, makkuro) für die Veröffentlichung von Vector37 unter der GNU General Public License v3.0. Seine Arbeit bildet die Grundlage der Klangerzeugung. RealTimeAudioLab hat die eigenständige Hardwareintegration, Touch-Bedienung, Echtzeitoptimierung, Wavetable-Werkzeuge, MIDI-Anbindung und SD-Verwaltung darauf aufgebaut. Die ursprünglichen Urheber- und Lizenzvermerke bleiben erhalten.

[Vector37 upstream](https://github.com/genkigenki/Vector37) · [LICENSE](LICENSE) · [CREDITS](CREDITS.md) · [Original notices](LICENSE_NOTICES/) · [Font license](FONT_LICENSE.txt).

Keine Zugehörigkeit oder Empfehlung durch den ursprünglichen Autor wird behauptet. Die ursprünglichen Hinweise bleiben unverändert erhalten.
