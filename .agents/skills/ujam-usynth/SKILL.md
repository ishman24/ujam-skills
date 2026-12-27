---
name: ujam-usynth
description: Master control guide and sound design skill for the entire UJAM Usynth synthesizer and keyboard ecosystem (2080, BOUNCE, CARAMEL, CORE, DELUXE, DRIVE, DUST, EUPHORIA, FLUID, GLAM, PIXEL, STRANGER, SUAVE, TURBO-XT, VORTEX, WEBCORE). Covers frame-based multi-title loading, dual-layer multi-synthesis engine (Virtual Analog, Wavetable, FM, Multisample), global VST3 parameter mapping in MorningDAW MCP (Dark/Bright, Fast/Slow, SYN Var 1-3, Finisher Effect/FX Var 1-4, Sequencer/Arpeggiator, Delay, Ambience), Sequencer Control Octave (C1-B1), Scale/Chord locking, Surprise variations, and genre-ready sonic recipes (melancholic epic pads, synthwave arps, leads, keys, basses).
---

# UJAM Usynth Master Skill

This skill guides sound design, preset curation, arrangement, automation, and MorningDAW MCP control for **all UJAM Usynth synthesizers & keyboards** (16 official titles loaded inside a single frame-based `USYNTH` VST3 plugin).

> **Key architectural difference from Beatmaker / Bassist / Guitarist:** Usynth uses **frame-based technology**. In your DAW you always load a single plugin named **`USYNTH`**, and switch between Titles inside its Global Preset Browser (`2080`, `CARAMEL`, `STRANGER`, `FLUID`, etc.). Automation and the 32 core VST3 parameters are **global** and survive switching Titles.

---

## 1. Engine Architecture Under the Hood

Every `USYNTH` instance runs a deep dual-layer synthesis engine disguised behind a streamlined musician-first interface:
- **2 independent layers per note** (polyphonic, mono/legato, and multiple glide modes).
- **1 to 7 oscillators per layer** mixing **Virtual Analog**, **Wavetable**, **FM**, and **Multisample** synthesis.
- **Voice architecture:** Multimode Filter, two 5-stage envelopes + Mod Envelope, multiple LFOs, 12-way mod matrix, parametric EQs, filter overdrive, distortion/degradation, modulation FX, and convolution modules.
- **Finisher multi-FX engine:** Up to 60–100 effect modules arranged in **Single** (1 FX × 4 controls), **Dual** (2 FX × 2 controls), and **Quad** (4 FX × 1 control) modes (~88–90 presets, identical across Titles).
- **Integrated Sequencer / Arpeggiator / Phrase Player** with **Arpeggios**, **Chords**, **Phrases**, and **Rhythms**.
- **Dedicated Delay (22 presets)** & **Ambience / Reverb (22 presets)** capable of reaching 100% wet (huge ambient clouds).

---

## 2. The Three Core Sections

### A. Synthesizer Section
- **`Dark/Bright` (hardwired macro):** Multi-wired to Lowpass Cutoff, Resonance, Waveforms, Wavetable Position, internal EQ, and internal FX. Safe musical range from darkest (without silencing) to brightest.
- **`Fast/Slow` (hardwired macro):** Multi-wired to Attack, Hold, Decay, Sustain, and Release across up to 6 envelopes simultaneously. Preset-aware (e.g., on keys/pads it adjusts release/swell gracefully instead of destroying transients).
- **`SYN Var 1–3` (Smart / "Software" Knobs):** Context-sensitive macros mapped by UJAM's sound designers per preset (e.g., *Character*, *Phasing*, *Drive*, *Animator*, *Edge*, *Identity*).

### B. Finisher Section
- **`FX On`:** Toggle Finisher engine.
- **`Effect` (hardwired macro):** Blends/drives the Finisher multi-FX chain (dry ↔ wet/intensity).
- **`FX Var 1–4`:** Context-sensitive parameters for the selected Single, Dual, or Quad Finisher preset.

### C. Sequencer Section
- **`SEQ On`:** When **Off**, full 5-octave keyboard (`C1 = 36` to `C6 = 96`) plays notes directly. When **On**, **`C1–B1` (MIDI 36–47)** becomes the **Sequencer Control Octave**:
  - **White keys (`C1` upward):** Escalating sequence complexity / variations.
  - **Black keys (`F#`, `G#`, `A#`):** Live **ratchet notes** (double, triple, quadruple resolution temporarily).
- **`Sync`:** `BEAT` (locked to DAW quarter-note grid) or `KEY` (triggers on received MIDI note).
- **`Latch`:** Keeps playing after key release until stopped.
- **`Rate`:** Tempo-synced rhythmic subdivision (`16`, `8`, etc.).
- **`Note Length`:** Extreme staccato → full pattern length (100% creates pseudo-legato arpeggios).
- **`Swing`:** Off-beat shuffle/syncopation.
- **`Octaves`:** `1` to `4` octave climb.
- **`Pattern Length`:** 10 steps from `1/16` beat up to `8` beats (2 bars).

---

## 3. Global Settings, Wheels & Surprise

- **Pitch Bend (PB):** Range configurable `0–48` semitones (`Bend Range`).
- **Modulation Wheel (CC#1):** Pre-assigned per Synthesizer preset to its most musical expression target.
- **Global Synth Settings:** `Dynamic` (velocity sensitivity, active when Sequencer is Off), `Octave` (shifts synth pitch **without** moving the Sequencer Control Octave), `Tune` (±50 cents).
- **Global Keyboard Settings:**
  - `Scale`: Forces incoming MIDI notes (and Sequencer) to a chosen scale.
  - `Chord`: 1-finger chord generator; also defines the arpeggio notes in Sequencer mode.
- **Surprise Section:** Randomizes continuous and stepped controls with **Small/Big** depth (`0–10`; below `5` presets never change, from `5→10` preset randomization scales to `100%`). Stores **8 temporary snapshots** (lost when closing the DAW). Per-section dice toggles let you freeze Synth, Sequencer, or Finisher individually.

---

## 4. Which Usynth Title to Pick (Quick Routing)

| Mood / Genre | Recommended Title(s) | Strength |
| :--- | :--- | :--- |
| **80s Synthwave / Outrun** | **`2080`**, **`STRANGER`** | Classic retro waves, nostalgic leads, arps, basses (`2080`) or dark sci-fi pads, strings & brass (`STRANGER`, w/ Sunglasses Kid presets) |
| **Deep / Melancholic / Epic Pads** | **`CARAMEL`**, **`STRANGER`**, **`FLUID`** | Buttery lush dreamy pads (`CARAMEL`), dark cinematic landscapes (`STRANGER`), emotive melodic techno pads (`FLUID`) |
| **Lo-Fi / Nostalgic / Aged** | **`DUST`**, **`SUAVE`** | Worn liminal pads & keys (`DUST`), jazzy vinyl future funk & neo-soul (`SUAVE`) |
| **Soul / Warm Keys / Pop** | **`DELUXE`**, **`GLAM`**, **`BOUNCE`** | Vintage soul keys (`DELUXE`), pristine modern pop hooks (`GLAM`), Y2K workstation keys & stabs (`BOUNCE`) |
| **All-Purpose Studio Synth** | **`CORE`** | Peter Gorges essential basses, leads, polys & arps |
| **EDM / Club / Trance / House** | **`DRIVE`**, **`EUPHORIA`**, **`VORTEX`** | House energy (`DRIVE`), festival anthems (`EUPHORIA`), Y2K trance supersaws (`VORTEX`) |
| **90s Romplers / Chiptune / Hyperpop** | **`TURBO-XT`**, **`PIXEL`**, **`WEBCORE`** | M1/JV-era rompler (`TURBO-XT`, w/ U96), 8/16-bit gaming (`PIXEL`, David Wise), glitchy hyperpop (`WEBCORE`) |

---

## 5. MorningDAW MCP Control Recipes

### Example A: Deep, Melancholic, Epic Pad (for Synthwave / Cinematic)
```json
{
  "ServerName": "morningdaw_morningdaw",
  "ToolName": "set_device",
  "Arguments": {
    "device": 2,
    "params": {
      "SEQ On": "Off",
      "Dark/Bright": 0.34,
      "Fast/Slow": 0.78,
      "Dynamic": 0.55,
      "FX On": "On",
      "Effect": 0.52,
      "Delay On": "On",
      "Delay": 0.32,
      "Delay Rate": "1/4",
      "Delay Feedback": 0.44,
      "Ambience On": "On",
      "Ambience": 0.76,
      "Volume": 0.58
    }
  }
}
```
*Why it works:* Lower `Dark/Bright` (`0.30–0.40`) carves out a moody, warm body that never clashes with leads or arps; high `Fast/Slow` (`0.72–0.85`) yields a majestic slow swell and lingering tail; heavy `Ambience` (`0.70–0.85`) + subtle `1/4` delay creates epic spatial depth. In MorningDAW's GUI you can also switch the Title to **`CARAMEL`** or **`STRANGER`** and the sound stays sculpted!

### Example B: Hypnotic Synthwave Lead (No Harshness)
```json
{
  "ServerName": "morningdaw_morningdaw",
  "ToolName": "set_device",
  "Arguments": {
    "device": 4,
    "params": {
      "SEQ On": "Off",
      "Dark/Bright": 0.68,
      "Fast/Slow": 0.14,
      "Delay On": "On",
      "Delay": 0.35,
      "Delay Rate": "1/8D",
      "Delay Feedback": 0.38,
      "Ambience On": "On",
      "Ambience": 0.45,
      "Volume": 0.75
    }
  }
}
```

### Example C: Internal Synthwave Arp (Using Usynth Sequencer)
Turn `"SEQ On": "On"`, `"Rate": "8"` (or `"16"` with high `"Note Length": 0.90–1.0` for pseudo-legato — avoids "popcorn" staccato!), `"Octaves": 2`, `"Sync": "BEAT"`, and drive chord changes from `C2–C6` while leaving `C1–B1` for complexity/ratchets.

---

## 6. Reference Files

- Complete catalog of all 16 Usynth Titles & creative pairing guide: [usynth-titles-guide.md](file:///d:/Sonido/MorningDAW/MCP-CONFIG/.agents/skills/ujam-usynth/references/usynth-titles-guide.md).
- Exact MorningDAW VST3 parameter map, automation notes & recipes: [usynth-parameters-and-mcp.md](file:///d:/Sonido/MorningDAW/MCP-CONFIG/.agents/skills/ujam-usynth/references/usynth-parameters-and-mcp.md).
