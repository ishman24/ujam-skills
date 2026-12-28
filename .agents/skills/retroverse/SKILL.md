---
name: retroverse
description: Control guide, preset library map, and Nota MCP workflow for ESL RetroVerse (Maize Sampler-based VST3 instrument). Covers the 4 .mse instrument categories (01-PADS, 02-KEYS, 03-BASS, 04-DRUMS), VST3 parameter mapping (2174 params: global filter/LFO/FX, 10 per-group ADSR/mix blocks, MIDI CCs), safe native instantiation in Nota without corrupting GUI preset selection or crashing the host via set_plugin_state, and synthwave/retrowave song-building recipes.
---

# ESL RetroVerse Skill (Nota MCP)

Guía técnica y flujo de trabajo para usar **ESL RetroVerse** (VST3 basado en motor **Maize Sampler**) en **Nota** vía MCP para componer temas completos de estilo **synthwave / retrowave**.

---

## 1. Identidad del plugin y ubicación en disco

- **Binario VST3:** `C:\Program Files\Common Files\VST3\RetroVerse.vst3` (~6.3 MB)
- **Biblioteca de instrumentos (`.mse`):** `D:\Sonido\VST\Retroverse\RetroVerse.instruments\`
- **IDs vistos en `list_plugins` de Nota:**
  - `VST3-RetroVerse-e478ca07-fa8d0c06` (`catalogIndex: 169` — **referencia usada en este proyecto**)
  - `VST3-RetroVerse-25dca187-fa8d0c06` (`catalogIndex: 77` — entrada duplicada en el catálogo; comprobar siempre con `describe_device` cuál está cargada en la pista existente)

### Categorías de presets (`.mse`)

| Carpeta | Cantidad | Uso principal |
| :--- | ---: | :--- |
| `01-PADS\` | **30** (`PADS 01.mse` – `PADS 30.mse`) | Colchones analógicos, atmósferas y acordes anchos |
| `02-KEYS\` | **50** (`KEYS 01.mse` – `KEYS 50.mse`) | Arpegios, teclas retro y leads melódicos |
| `03-BASS\` | **19** (`BASS 01.mse` – `BASS 19.mse`) | Bajos driving en corcheas y sub/octave basses |
| `04-DRUMS\` | **16** (`DRUMS 01.mse` – `DRUMS 16.mse`) | Kits de batería retro / synthwave (multi-grupo) |

*(También existe `01-AAA111.mse` en la raíz de `RetroVerse.instruments\`.)*

---

## 2. Regla crítica de estabilidad (NO usar `set_plugin_state` para cambiar presets)

> [!CAUTION]
> **Nunca clones ni modifiques el bloque binario `VST3PluginState` de RetroVerse mediante `set_plugin_state` para inyectar otro archivo `.mse`.**

### Por qué (aprendido en pruebas reales)
- El estado `get_plugin_state` de Nota envuelve un bloque XML de JUCE (`VC2!` + longitud uint32 LE + `<VST3PluginState><IComponent>size.base64juce</IComponent></VST3PluginState>`).
- Dentro de `<IComponent>`, RetroVerse guarda la **ruta UTF-8 terminada en `\0` en el offset `0`**, seguida de un struct binario propio de Maize Sampler cuyo tamaño **depende del tipo de instrumento**:
  - Kit multi-grupo (`04-DRUMS\DRUMS 01.mse` / `07.mse`): **`5370` bytes**
  - Instrumentos de un grupo (`03-BASS`, `01-PADS`, `02-KEYS`): **`1308` bytes**
- Si se copia la cola binaria de una pista (p. ej. batería) hacia otra pista cambiando solo la ruta del `.mse`, el plugin re-serializa el bloque a `1308` bytes pero **su selector manual de presets en la GUI puede desincronizarse, dejar de responder e incluso provocar un crash en Nota**.

### Flujo seguro recomendado
1. Crear o reutilizar pistas con instancias **nativas y limpias** usando `add_plugin_instrument` o `set_track_instrument_plugin` con el `catalogIndex` del plugin (`169`).
2. Dejar la selección final del archivo `.mse` al usuario desde la **interfaz gráfica de RetroVerse** (indicándole claramente la carpeta y sugerencia por pista).
3. Recordar al usuario **guardar el proyecto en Nota** una vez elegidos los presets.

---

## 3. Mapa de parámetros VST3 (`describe_device`)

RetroVerse expone **`2174` parámetros** totales (inspeccionables con `describe_device` por páginas usando `offset` y `limit`):

### Globales y FX (`0–22`)
| Índice | ID | Nombre | Notas |
| ---: | :--- | :--- | :--- |
| `0` | `50` | `Gain` | `0.90909094` ≈ `0.0 dB` |
| `1` | `51` | `Pan` | `0.5` = centro |
| `2` | `49` | `Glide Time` | segundos |
| `3` | `1567` | `Filter Cutoff Frequency` | `0..1` |
| `4` | `52` | `LFO Rate` | Hz |
| `5` | `53` | `LFO Depth` | `0..1` |
| `6–9` | `49586`, `51508–51510` | `Distortion` | `Enable`, `Drive`, `Gain`, `Mix` |
| `10–13` | `49587`, `51513–51515` | `Delay` | `Enable`, `Time`, `Feedback`, `Mix` |
| `14–17` | `49588`, `51517`, `51516`, `51539` | `Chorus` | `Enable`, `Mod`, `Frequency`, `Mix` |
| `18–22` | `49589`, `51540–51543` | `Reverb` | `Enable`, `Size`, `Damping`, `Width`, `Mix` |

### Bloques por grupo (`23–92`)
- **Grupos 1 a 10** (`7` parámetros por grupo, en este orden exacto):
  1. `Gain`
  2. `Pan`
  3. `Tune` (`semitone`, `0.5` = `0`)
  4. `Attack`
  5. `Decay`
  6. `Sustain`
  7. `Release`

### Control y MIDI (`93–2173`)
- `93` (`1652125811`): `Bypass`
- `94–2173`: `MIDI CC 0|0` … (mapeo completo de CCs)

---

## 4. Receta estándar de canción Synthwave / Retrowave en Nota

1. **Inspeccionar estado actual:** `get_engine_info` + `get_overview` + `list_plugins` (confirmar `catalogIndex` de `RetroVerse`).
2. **Configurar proyecto (~1 minuto):**
   - `set_tempo`: `112–118 BPM`
     - `112 BPM` × `28 compases` (`112 beats`) = **`60.0 s`** exactos
     - `118 BPM` × `30 compases` (`120 beats`) = **`61.0 s`**
   - `set_project_key`: tonalidades clásicas como `Am` (`Am – F – C – G`) o `Fm` (`Fm – Db – Ab – Eb`).
   - `set_loop`: activar de `0` al beat final.
   - `set_sections`: `Intro`, `Verse / Drive A`, `Chorus / Hook`, `Break / Breakdown`, `Outro / Finale`.
3. **Crear 5 pistas limpias de RetroVerse** (con `set_track_instrument_plugin` / `add_plugin_instrument`, **sin `set_plugin_state`**):
   - **Drums** → categoría `04-DRUMS` (`vol ~0.85`, `pan 0.0`, `Reverb ~0.18–0.20`, `Delay 0.0`)
   - **Bass** → categoría `03-BASS` (`vol ~0.82`, `pan 0.0`, `Reverb ~0.05–0.06`, `Delay 0.0`)
   - **Pad** → categoría `01-PADS` (`vol ~0.56–0.58`, `pan 0.0`, `Reverb ~0.42–0.44`, `Delay ~0.18–0.20`)
   - **Arp** → categoría `02-KEYS` (`vol ~0.52`, `pan +0.18..+0.22`, `Reverb ~0.28`, `Delay ~0.35–0.36`)
   - **Lead** → categoría `02-KEYS` (`vol ~0.72–0.74`, `pan -0.12..-0.14`, `Reverb ~0.35–0.36`, `Delay ~0.38–0.40`)
4. **Escribir notas MIDI en Nota** (recordar: `velocity` en Nota es **`0..1`**, no `0..127`):
   - **Drums (mapa GM):** Kick `36`, Snare `38`, Closed Hat `42`, Open Hat `46`, Crash `49`, Toms `48 / 45 / 43`.
   - **Bass:** Corcheas constantes con salto de octava (`+12`) en la última corchea del compás.
   - **Pad:** Acordes sostenidos de compás completo (`length ~3.92` beats) en registro medio (`MIDI 49–67`).
   - **Arp:** Patrones de 8 corcheas ascendentes/descendentes (`MIDI 49–72`, `length ~0.34–0.36`).
   - **Lead:** Melodía de 8 compases reservada para `Chorus / Hook` y reprise en `Outro / Finale` (`MIDI 72–87`).
5. **Verificación final:** llamar a `get_overview` y comprobar que **ninguna pista quede en `muted: true` ni `soloed: true`** antes de avisar al usuario.

---

## 5. Solución rápida de problemas

- **No deja cambiar presets manualmente en una pista:**
  - Reemplazar esa instancia con `set_track_instrument_plugin(trackId, 169)` sin llamar a `set_plugin_state`. Todas las notas, nombres, colores, volúmenes, panorámicas y envíos se conservan.
- **Al pulsar Play solo se escucha una pista:**
  - Revisar `soloed` y `muted` en `get_overview` y desactivar *Solo*/*Mute*.
- **Un cambio de preset vía `set_plugin_state` parece devolver ruta vacía al instante:**
  - Algunos `.mse` pesan ~22 MB y cargan de forma asíncrona, pero de todos modos el método seguro es cargar presets desde la GUI de RetroVerse.
