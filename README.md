# Phineas and Ferb: Across the 2nd Dimension — 30/60 FPS CWCheat Pack (EUR + USA)

CWCheat pack that raises the frame rate of **Disney Phineas and Ferb: Across the 2nd Dimension** (PSP) from its native **20 FPS** to **30 FPS or 60 FPS**, while keeping normal game speed (1x).

Two regional builds are covered:

- **EUR** — `UCES-01564` v1.00
- **USA** — `NPUG-98775` v1.01 (PSN)

The pack was produced by reverse-engineering the decrypted ELFs (`UCES01564_EBOOT.BIN`, `NPUG98775_EBOOT.BIN`) and writing CWCheat 32-bit code-injection patches. No pre-existing cheat code for this game was copied.

---

## English Version

### What the codes do

The game runs its main loop with a fixed simulation timestep of **0.05 s**. On every frame the render path converts that timestep to milliseconds, divides it by the 60 Hz vblank period (`16.666667 ms`), rounds the result and passes it to a `sceDisplayWaitVblankStartMulti*` call:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

The patch changes the stored timestep:

- **30 FPS block:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **60 FPS block:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS

Because the simulation advances by the same timestep that controls the vblank wait, `timestep x FPS` stays equal to 1 and the game keeps its original speed.

### Regions covered

| Region | Game ID | Version | File in this repo |
|---|---|---|---|
| EUR | `UCES-01564` | v1.00 | `Phineas_Ferb_Across_2nd_Dimension/UCES01564.ini` |
| USA | `NPUG-98775` | v1.01 (PSN) | `Phineas_Ferb_Across_2nd_Dimension/NPUG98775.ini` |

Both files contain the same two blocks (`30 FPS` / `60 FPS`) with region-specific addresses.

### How it was done

1. Extracted the decrypted `EBOOT.BIN` (ELF, MIPS32 little-endian) from the EUR ISO and the USA PSN package.
2. Parsed the ELF headers and `PT_LOAD` segments to map file offsets to runtime addresses:
   - PSP user load base: `0x08804000`
   - CWCheat base: `0x08800000`
   - CWCheat address = ELF virtual address + `0x4000`
3. Scanned the import stubs by NID to locate the `sceDisplay` functions used by the present path:
   - EUR: `sceDisplayWaitVblankStartMulti` (NID `0x77ED8B3A`)
   - USA: `sceDisplayWaitVblankStartMultiCB` (NID `0x40F1469C`)
4. Disassembled the main loop and the present path with **Capstone** (MIPS32 LE). Both builds load the fixed timestep from `s4+0x38` (EUR ELF `0x2EA8`, USA ELF `0x2E98`), multiply it by `1000.0`, divide it by the double constant `16.666667`, round it and use the result as the vblank count.
5. Located the three timestep setters that write `s4+0x38` in each build:

   | Build | Setter (ELF) | Zero path | Non-zero path |
   |---|---|---|---|
   | EUR | `0x23B08` | `1/30` | `0.04` |
   | EUR | `0x23B58` | `1/60` | `0.02` |
   | EUR | `0x23BA8` | `0.05` | `0.06` |
   | USA | `0x23EB0` | `1/30` | `0.04` |
   | USA | `0x23F00` | `1/60` | `0.02` |
   | USA | `0x23F50` | `0.05` | `0.06` |

6. Generated CWCheat writes for both branches of all three setters, so the timestep is the target value regardless of which setter/branch the game uses. Every original instruction word was verified against the ELF before generating the patch.
7. Also aligned the auxiliary `0.05f` and `20.0f` data constants used by other engine subsystems with the new frame rate (same values: `1/30` / `1/60`, and `30.0f` / `60.0f`). The USA data constants were mapped to the EUR set with byte-exact context matching of the surrounding data, so both regions patch the same logical constants.

### Code injection summary

All writes are 32-bit CWCheat writes (`_L 0x20XXXXXX 0xVVVVVVVV`). Addresses below are CWCheat addresses (ELF + `0x4000`).

#### EUR — `UCES01564.ini` (timestep setters)

| CW address | 30 FPS value | 60 FPS value |
|---|---|---|
| `0x20027B20` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B24` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B28` | `0x34848889` | `0x34848889` |
| `0x20027B34` | `0x34848889` | `0x34848889` |
| `0x20027B70` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B74` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B78` | `0x34848889` | `0x34848889` |
| `0x20027B84` | `0x34848889` | `0x34848889` |
| `0x20027BC0` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC4` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC8` | `0x34848889` | `0x34848889` |
| `0x20027BD4` | `0x34848889` | `0x34848889` |

#### USA — `NPUG98775.ini` (timestep setters)

| CW address | 30 FPS value | 60 FPS value |
|---|---|---|
| `0x20027EC8` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ECC` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ED0` | `0x34848889` | `0x34848889` |
| `0x20027EDC` | `0x34848889` | `0x34848889` |
| `0x20027F18` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F1C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F20` | `0x34848889` | `0x34848889` |
| `0x20027F2C` | `0x34848889` | `0x34848889` |
| `0x20027F68` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F6C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F70` | `0x34848889` | `0x34848889` |
| `0x20027F7C` | `0x34848889` | `0x34848889` |

Each `.ini` also contains the matching `0.05f` / `20.0f` data-constant writes for its region. For reference, the injected code values are MIPS instructions that materialize the new timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

### Files

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    ├── UCES01564.ini      (EUR, UCES-01564 v1.00)
    └── NPUG98775.ini      (USA, NPUG-98775 v1.01)
```

### How to use in PPSSPP

1. Open PPSSPP and go to **Settings -> System**, then enable **"Enable cheats"**.
2. Locate your emulator directory and open the `PSP` folder.
3. Inside `PSP`, open (or create) the `Cheats` folder.
4. Copy the `.ini` for your game version into that `Cheats` folder:
   - EUR: `UCES01564.ini`
   - USA: `NPUG98775.ini`
5. Start the game, pause it, open the **Cheats** menu and enable **either** `30 FPS` **or** `60 FPS`.

### Critical notes

- **Enable only one FPS block at a time.** Enabling both will produce incorrect timing.
- The codes target the versions listed above (EUR `UCES-01564` v1.00, USA `NPUG-98775` v1.01). Other regions or revisions may have different addresses.
- 60 FPS doubles the rendering workload. If your device cannot sustain it, use the 30 FPS block.
- If a specific scene or effect behaves incorrectly at 60 FPS, switch to 30 FPS and report the issue.
- No game files are included in this repository.

### Tools used

- **PPSSPP** — decrypted EBOOT extraction and cheat testing environment
- **Python 3** — ELF parsing, NID/stub scanning, cross-reference analysis and CWCheat line generation
- **Capstone Engine** — MIPS32 little-endian disassembly
- **Git / GitHub** — version control and distribution

### Credits

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — reverse engineering, patch design and pack authoring.
- **Capstone Engine** and **PPSSPP** projects for their open-source tools.
- The PSP/PPSSPP homebrew community for documenting the CWCheat format and the `sceDisplay` NIDs.

### Disclaimer

This pack contains only cheat codes and documentation. It does not include game code, ISOs or copyrighted assets. Use it only with a copy of the game you legally own.

---

## Versión en Español

### Qué hacen los códigos

El juego ejecuta su bucle principal con un timestep de simulación fijo de **0.05 s**. En cada frame, la ruta de render convierte ese timestep a milisegundos, lo divide entre el período de vblank de 60 Hz (`16.666667 ms`), redondea el resultado y se lo pasa a una llamada `sceDisplayWaitVblankStartMulti*`:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

El parche cambia el timestep almacenado:

- **Bloque 30 FPS:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **Bloque 60 FPS:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS

Como la simulación avanza con el mismo timestep que controla la espera de vblank, `timestep x FPS` sigue siendo 1 y el juego conserva su velocidad original.

### Regiones cubiertas

| Región | ID del juego | Versión | Archivo en este repo |
|---|---|---|---|
| EUR | `UCES-01564` | v1.00 | `Phineas_Ferb_Across_2nd_Dimension/UCES01564.ini` |
| USA | `NPUG-98775` | v1.01 (PSN) | `Phineas_Ferb_Across_2nd_Dimension/NPUG98775.ini` |

Ambos archivos contienen los mismos dos bloques (`30 FPS` / `60 FPS`) con direcciones propias de cada región.

### Cómo se hizo

1. Se extrajo el `EBOOT.BIN` desencriptado (ELF, MIPS32 little-endian) de la ISO EUR y del paquete PSN USA.
2. Se parsearon las cabeceras ELF y los segmentos `PT_LOAD` para mapear offsets de archivo a direcciones de ejecución:
   - Base de carga de usuario PSP: `0x08804000`
   - Base CWCheat: `0x08800000`
   - Dirección CWCheat = dirección virtual ELF + `0x4000`
3. Se escanearon los stubs de importación por NID para localizar las funciones de `sceDisplay` usadas en la ruta de presentación:
   - EUR: `sceDisplayWaitVblankStartMulti` (NID `0x77ED8B3A`)
   - USA: `sceDisplayWaitVblankStartMultiCB` (NID `0x40F1469C`)
4. Se desensamblaron el bucle principal y la ruta de presentación con **Capstone** (MIPS32 LE). Ambas versiones cargan el timestep fijo desde `s4+0x38` (EUR ELF `0x2EA8`, USA ELF `0x2E98`), lo multiplican por `1000.0`, lo dividen entre la constante double `16.666667`, lo redondean y usan el resultado como cantidad de vblanks.
5. Se localizaron los tres setters que escriben `s4+0x38` en cada versión:

   | Versión | Setter (ELF) | Ruta cero | Ruta distinta de cero |
   |---|---|---|---|
   | EUR | `0x23B08` | `1/30` | `0.04` |
   | EUR | `0x23B58` | `1/60` | `0.02` |
   | EUR | `0x23BA8` | `0.05` | `0.06` |
   | USA | `0x23EB0` | `1/30` | `0.04` |
   | USA | `0x23F00` | `1/60` | `0.02` |
   | USA | `0x23F50` | `0.05` | `0.06` |

6. Se generaron escrituras CWCheat para ambas ramas de los tres setters, de modo que el timestep sea el valor objetivo sin importar qué setter o rama use el juego. Cada palabra de instrucción original fue verificada contra el ELF antes de generar el parche.
7. También se alinearon las constantes de datos auxiliares `0.05f` y `20.0f` usadas por otros subsistemas del motor con la nueva tasa de frames (mismos valores: `1/30` / `1/60`, y `30.0f` / `60.0f`). Las constantes de la versión USA se mapearon al conjunto de la EUR mediante coincidencia exacta de los bytes de contexto que las rodean, de modo que ambas regiones parchean las mismas constantes lógicas.

### Resumen de la inyección de código

Todas las escrituras son de 32 bits (`_L 0x20XXXXXX 0xVVVVVVVV`). Las direcciones de las tablas son direcciones CWCheat (ELF + `0x4000`).

#### EUR — `UCES01564.ini` (setters del timestep)

| Dirección CW | Valor 30 FPS | Valor 60 FPS |
|---|---|---|
| `0x20027B20` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B24` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B28` | `0x34848889` | `0x34848889` |
| `0x20027B34` | `0x34848889` | `0x34848889` |
| `0x20027B70` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B74` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B78` | `0x34848889` | `0x34848889` |
| `0x20027B84` | `0x34848889` | `0x34848889` |
| `0x20027BC0` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC4` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC8` | `0x34848889` | `0x34848889` |
| `0x20027BD4` | `0x34848889` | `0x34848889` |

#### USA — `NPUG98775.ini` (setters del timestep)

| Dirección CW | Valor 30 FPS | Valor 60 FPS |
|---|---|---|
| `0x20027EC8` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ECC` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ED0` | `0x34848889` | `0x34848889` |
| `0x20027EDC` | `0x34848889` | `0x34848889` |
| `0x20027F18` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F1C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F20` | `0x34848889` | `0x34848889` |
| `0x20027F2C` | `0x34848889` | `0x34848889` |
| `0x20027F68` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F6C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F70` | `0x34848889` | `0x34848889` |
| `0x20027F7C` | `0x34848889` | `0x34848889` |

Cada `.ini` incluye además las escrituras de las constantes de datos `0.05f` / `20.0f` correspondientes a su región. Como referencia, los valores de código inyectados son instrucciones MIPS que materializan el nuevo timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

### Archivos

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    ├── UCES01564.ini      (EUR, UCES-01564 v1.00)
    └── NPUG98775.ini      (USA, NPUG-98775 v1.01)
```

### Cómo usar en PPSSPP

1. Abre PPSSPP, ve a **Ajustes -> Sistema** y activa **"Habilitar trucos"**.
2. Localiza el directorio del emulador y abre la carpeta `PSP`.
3. Dentro de `PSP`, abre (o crea) la carpeta `Cheats`.
4. Copia el `.ini` que corresponda a tu versión del juego dentro de esa carpeta `Cheats`:
   - EUR: `UCES01564.ini`
   - USA: `NPUG98775.ini`
5. Inicia el juego, pausa la partida, abre el menú **Trucos** y activa **solamente** `30 FPS` **o** `60 FPS`.

### Notas importantes

- **Activa solo un bloque de FPS a la vez.** Activar ambos produce un ritmo de frames incorrecto.
- Los códigos están hechos para las versiones indicadas arriba (EUR `UCES-01564` v1.00, USA `NPUG-98775` v1.01). Otras regiones o revisiones pueden tener direcciones distintas.
- 60 FPS duplica la carga de renderizado. Si tu dispositivo no lo sostiene, usa el bloque de 30 FPS.
- Si una escena o efecto concreto se comporta mal a 60 FPS, cambia a 30 FPS y reporta el problema.
- Este repositorio no incluye archivos del juego.

### Herramientas usadas

- **PPSSPP** — extracción del EBOOT desencriptado y entorno de prueba de trucos
- **Python 3** — parseo ELF, escaneo de NIDs/stubs, análisis de referencias y generación de líneas CWCheat
- **Capstone Engine** — desensamblado MIPS32 little-endian
- **Git / GitHub** — control de versiones y distribución

### Créditos

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — ingeniería inversa, diseño del parche y autoría del pack.
- Proyectos **Capstone Engine** y **PPSSPP** por sus herramientas de código abierto.
- Comunidad homebrew de PSP/PPSSPP por documentar el formato CWCheat y los NIDs de `sceDisplay`.

### Aviso legal

Este pack contiene únicamente códigos de trucos y documentación. No incluye código del juego, ISOs ni recursos con derechos de autor. Úsalo solo con una copia del juego que poseas legalmente.

---

## Changelog

**v1.1 — December 2026**
- Added the USA build (`NPUG-98775` v1.01) with its own 30 FPS / 60 FPS CWCheat blocks (`NPUG98775.ini`).
- Timestep setters for USA at ELF `0x23EB0` / `0x23F00` / `0x23F50`; auxiliary `0.05f` / `20.0f` constants mapped to the EUR set by byte-exact context matching.

**v1.0 — December 2026**
- Initial release: 30 FPS and 60 FPS CWCheat blocks for `UCES-01564` v1.00 (EUR).
- Code-injection patch for the three fixed-timestep setters, plus aligned auxiliary `0.05f` / `20.0f` constants.
