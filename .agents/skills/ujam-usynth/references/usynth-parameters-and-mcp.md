# USYNTH VST3 Parameters & MorningDAW MCP Reference

These are the **32 global VST3 parameters** exposed by `USYNTH` (`vst3:ABCDEF019182FAEB554A414D5553594E`) in MorningDAW. Values are normalized `0.0–1.0` (stepped parameters also accept displayed text via `set_device`).

| Section | Parameter Name | ID | Range / Steps | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Sequencer** | `SEQ On` | 48 | `Off` / `On` (1) | Off = full 5-octave keyboard (`C1–C6`); On = `C1–B1` becomes Control Octave |
| **Sequencer** | `Latch` | 49 | `Off` / `On` (1) | Holds sequence after key release |
| **Sequencer** | `Sync` | 50 | `Key` / `Beat` (1) | Lock to DAW beat grid (`Beat`) or retrigger on MIDI note (`Key`) |
| **Sequencer** | `Rate` | 51 | 9 steps | Rhythmic subdivision (e.g. `16`, `8`) |
| **Sequencer** | `Note Length` | 52 | `0.0–1.0` | Raise toward `0.90–1.0` for pseudo-legato arps (no popcorn effect) |
| **Sequencer** | `Pattern Length` | 53 | 10 steps | From `1/16` beat up to `8` beats (2 bars) |
| **Sequencer** | `Swing` | 54 | `0.0–1.0` | Off-beat shuffle |
| **Sequencer** | `Octaves` | 55 | 3 steps (`1–4`) | Octave range for repeating sequence |
| **Sequencer** | `SEQ Dynamic` | 56 | `0.0–1.0` | Velocity sensitivity of Sequencer |
| **Global KB** | `Chord` | 57 | 13 steps | 1-finger chord lock (also drives arpeggiator notes) |
| **Global KB** | `Scale` | 1567 | 36 steps | Forces incoming MIDI & Sequencer into a scale |
| **Synth** | `Dynamic` | 1568 | `0.0–1.0` | Velocity response (active when `SEQ On` = `Off`) |
| **Synth** | `Dark/Bright` | 1569 | `0.0–1.0` | Hardwired brightness/filter/tone macro |
| **Synth** | `Fast/Slow` | 1570 | `0.0–1.0` | Hardwired envelope speed macro (up to 6 envelopes simultaneously) |
| **Synth** | `SYN Var 1` | 1571 | `0.0–1.0` | Context-sensitive Smart Knob 1 (shown as `Syn Var` in DAW automation) |
| **Synth** | `SYN Var 2` | 1572 | `0.0–1.0` | Context-sensitive Smart Knob 2 |
| **Synth** | `SYN Var 3` | 1573 | `0.0–1.0` | Context-sensitive Smart Knob 3 |
| **Global** | `Octave` | 1574 | 4 steps | Transposes synth octaves **without** shifting `C1–B1` Control Octave |
| **Finisher** | `FX On` | 1575 | `Off` / `On` (1) | Finisher multi-FX bypass |
| **Finisher** | `Effect` | 1576 | `0.0–1.0` | Hardwired Finisher intensity / dry-wet macro |
| **Finisher** | `FX Var 1` | 1598 | `0.0–1.0` | Smart Finisher control 1 |
| **Finisher** | `FX Var 2` | 1599 | `0.0–1.0` | Smart Finisher control 2 |
| **Finisher** | `FX Var 3` | 1600 | `0.0–1.0` | Smart Finisher control 3 |
| **Finisher** | `FX Var 4` | 1601 | `0.0–1.0` | Smart Finisher control 4 |
| **Delay** | `Delay On` | 1602 | `Off` / `On` (1) | Built-in Delay toggle |
| **Delay** | `Delay` | 1603 | `0.0–1.0` | Dry/Wet mix (`0.5` = 50/50, `1.0` = 100% wet) |
| **Delay** | `Delay Rate` | 1604 | 12 steps | Tempo-synced rate (e.g. `1/8D`, `1/4`) |
| **Delay** | `Delay Feedback` | 1605 | `0.0–1.0` | Repeats / tail decay |
| **Ambience** | `Ambience On` | 1606 | `Off` / `On` (1) | Built-in Reverb/Ambience toggle |
| **Ambience** | `Ambience` | 1607 | `0.0–1.0` | Dry/Wet mix (`1.0` = pure ambient cloud) |
| **Output** | `Volume` | 1629 | `0.0–1.0` | Output trim (check stem LUFS; default often lands hot around `-15 LUFS`) |
| **Global** | `Bypass` | 1652125811 | `Off` / `On` (1) | Plugin bypass |

## Sound Design Cheat Sheet (Quick Starting Points)
- **Melancholic Deep Epic Pad:** `Dark/Bright: 0.30–0.40`, `Fast/Slow: 0.72–0.85`, `Effect: 0.48–0.60`, `Delay: 0.30` (`1/4` or `1/8D`), `Ambience: 0.72–0.85`. Use wide `Open` or `Pad` voicings and trim channel volume after checking stem LUFS (~`-21 LUFS` under lead/drums).
- **Flowing Synthwave Arp:** `Dark/Bright: 0.42–0.52`, `Fast/Slow: 0.35–0.50`, `Note Length: 0.90–1.0`, `Rate: 8` (or `16` legato), `Delay: 0.32` (`1/8D`), `Ambience: 0.40–0.55`.
- **Soaring Synthwave Lead:** `Dark/Bright: 0.65–0.75`, `Fast/Slow: 0.12–0.25`, `Delay: 0.35` (`1/8D`), `Ambience: 0.42–0.55`.
- **Driving Retro Bass:** `Dark/Bright: 0.38–0.48`, `Fast/Slow: 0.15–0.25`, `Delay On: Off`, `Ambience On: Off` (keep low end tight and mono).

## Tips for MorningDAW Automation & MIDI
- Automation lanes for `Dark/Bright`, `Fast/Slow`, `Effect`, `SYN Var 1–3`, and `FX Var 1–4` persist even when switching Titles inside the UI.
- Always render a 2-bar stem (`render_audio` with `track`) after loading a new `USYNTH` patch/Title because factory preset loudness varies drastically from patch to patch.
