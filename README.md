# Phineas and Ferb: Across the 2nd Dimension (UCES-01564) — 30/60 FPS CWCheat Pack

CWCheat pack that raises the frame rate of **Disney Phineas and Ferb: Across the 2nd Dimension** (PSP, **UCES-01564**, v1.00 EUR) from its native **20 FPS** to **30 FPS or 60 FPS**, while keeping normal game speed (1x).

The pack was produced by reverse-engineering the game's decrypted ELF (`UCES01564_EBOOT.BIN`) and writing CWCheat 32-bit code-injection patches. No pre-existing cheat code for this game was copied.

---

## English Version

### What the codes do

The game runs its main loop with a fixed simulation timestep of **0.05 s**. On every frame the render path converts that timestep to milliseconds, divides it by the 60 Hz vblank period (`16.666667 ms`), rounds the result and passes it to `sceDisplayWaitVblankStartMultiCB`:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

The patch changes the stored timestep:

- **30 FPS block:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **60 FPS block:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS

Because the simulation advances by the same timestep that controls the vblank wait, `timestep x FPS` stays equal to 1 and the game keeps its original speed.

### How it was done

1. Extracted the decrypted `EBOOT.BIN` (ELF, MIPS32 little-endian) from the v1.00 EUR ISO.
2. Parsed the ELF headers and `PT_LOAD` segments to map file offsets to runtime addresses:
   - PSP user load base: `0x08804000`
   - CWCheat base: `0x08800000`
   - CWCheat address = ELF virtual address + `0x4000`
3. Scanned the import stubs by NID to locate the `sceDisplay` functions, including `sceDisplayWaitVblankStartMultiCB` (NID `0x77ED8B3A`, ELF `0x430304`).
4. Disassembled the main loop and the present path with **Capstone** (MIPS32 LE). At ELF `0x2EA8` the code loads the fixed timestep from `s4+0x38`; it is multiplied by `1000.0`, divided by the double constant `16.666667` stored at ELF `0x431CA8`, rounded, and used as the vblank count at ELF `0x2EE0`.
5. Located the three timestep setters that write `s4+0x38`:
   - ELF `0x23B08`: normal path `1/30`, alternate path `0.04`
   - ELF `0x23B58`: normal path `1/60`, alternate path `0.02`
   - ELF `0x23BA8`: normal path `0.05`, alternate path `0.06`
6. Generated CWCheat writes for both branches of all three setters, so the timestep is the target value regardless of which setter/branch the game uses. Every original instruction word was verified against the ELF before generating the patch.
7. Also aligned the auxiliary `0.05f` and `20.0f` data constants used by other engine subsystems with the new frame rate (same values: `1/30` / `1/60`, and `30.0f` / `60.0f`).

### Code injection summary

All writes are 32-bit CWCheat writes (`_L 0x20XXXXXX 0xVVVVVVVV`). Addresses below are CWCheat addresses (ELF + `0x4000`).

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

For reference, the injected values are MIPS instructions that materialize the new timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

### Files

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    └── UCES01564.ini
```

### How to use in PPSSPP

1. Open PPSSPP and go to **Settings -> System**, then enable **"Enable cheats"**.
2. Locate your emulator directory and open the `PSP` folder.
3. Inside `PSP`, open (or create) the `Cheats` folder.
4. Copy `UCES01564.ini` into that `Cheats` folder.
5. Start the game, pause it, open the **Cheats** menu and enable **either** `30 FPS` **or** `60 FPS`.

### Critical notes

- **Enable only one FPS block at a time.** Enabling both will produce incorrect timing.
- The codes target **UCES-01564 v1.00 (EUR)**. Other regions or revisions may have different addresses.
- 60 FPS doubles the rendering workload. If your device cannot sustain it, use the 30 FPS block.
- If a specific scene or effect behaves incorrectly at 60 FPS, switch to 30 FPS and report the issue.
- No game files are included in this repository.

### Tools used

- **PPSSPP** — decrypted EBOOT extraction and cheat testing environment
- **Python 3** — ELF parsing, NID/stub scanning, cross-reference analysis and CWCheat line generation
- **Capstone Engine** — MIPS32 little-endian disassembly
- **Git / GitHub** — version control and distribution

### Credits

- **Alberto Saenz ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — reverse engineering, patch design and pack authoring.
- **Capstone Engine** and **PPSSPP** projects for their open-source tools.
- The PSP/PPSSPP homebrew community for documenting the CWCheat format and the `sceDisplay` NIDs.

### Disclaimer

This pack contains only cheat codes and documentation. It does not include game code, ISOs or copyrighted assets. Use it only with a copy of the game you legally own.

---

## Versión en Español

### Qué hacen los códigos

El juego ejecuta su bucle principal con un timestep de simulación fijo de **0.05 s**. En cada frame, la ruta de render convierte ese timestep a milisegundos, lo divide entre el período de vblank de 60 Hz (`16.666667 ms`), redondea el resultado y se lo pasa a `sceDisplayWaitVblankStartMultiCB`:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

El parche cambia el timestep almacenado:

- **Bloque 30 FPS:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **Bloque 60 FPS:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS

Como la simulación avanza con el mismo timestep que controla la espera de vblank, `timestep x FPS` sigue siendo 1 y el juego conserva su velocidad original.

### Cómo se hizo

1. Se extrajo el `EBOOT.BIN` desencriptado (ELF, MIPS32 little-endian) de la ISO v1.00 EUR.
2. Se parsearon las cabeceras ELF y los segmentos `PT_LOAD` para mapear offsets de archivo a direcciones de ejecución:
   - Base de carga de usuario PSP: `0x08804000`
   - Base CWCheat: `0x08800000`
   - Dirección CWCheat = dirección virtual ELF + `0x4000`
3. Se escanearon los stubs de importación por NID para localizar las funciones de `sceDisplay`, incluida `sceDisplayWaitVblankStartMultiCB` (NID `0x77ED8B3A`, ELF `0x430304`).
4. Se desensamblaron el bucle principal y la ruta de presentación con **Capstone** (MIPS32 LE). En ELF `0x2EA8` el código carga el timestep fijo desde `s4+0x38`; lo multiplica por `1000.0`, lo divide entre la constante double `16.666667` ubicada en ELF `0x431CA8`, lo redondea y usa el resultado como cantidad de vblanks en ELF `0x2EE0`.
5. Se localizaron los tres setters que escriben `s4+0x38`:
   - ELF `0x23B08`: ruta normal `1/30`, ruta alterna `0.04`
   - ELF `0x23B58`: ruta normal `1/60`, ruta alterna `0.02`
   - ELF `0x23BA8`: ruta normal `0.05`, ruta alterna `0.06`
6. Se generaron escrituras CWCheat para ambas ramas de los tres setters, de modo que el timestep sea el valor objetivo sin importar qué setter o rama use el juego. Cada palabra de instrucción original fue verificada contra el ELF antes de generar el parche.
7. También se alinearon las constantes de datos auxiliares `0.05f` y `20.0f` usadas por otros subsistemas del motor con la nueva tasa de frames (mismos valores: `1/30` / `1/60`, y `30.0f` / `60.0f`).

### Resumen de la inyección de código

Todas las escrituras son de 32 bits (`_L 0x20XXXXXX 0xVVVVVVVV`). Las direcciones de la tabla son direcciones CWCheat (ELF + `0x4000`).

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

Como referencia, los valores inyectados son instrucciones MIPS que materializan el nuevo timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

### Archivos

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    └── UCES01564.ini
```

### Cómo usar en PPSSPP

1. Abre PPSSPP, ve a **Ajustes -> Sistema** y activa **"Habilitar trucos"**.
2. Localiza el directorio del emulador y abre la carpeta `PSP`.
3. Dentro de `PSP`, abre (o crea) la carpeta `Cheats`.
4. Copia `UCES01564.ini` dentro de esa carpeta `Cheats`.
5. Inicia el juego, pausa la partida, abre el menú **Trucos** y activa **solamente** `30 FPS` **o** `60 FPS`.

### Notas importantes

- **Activa solo un bloque de FPS a la vez.** Activar ambos produce un ritmo de frames incorrecto.
- Los códigos están hechos para **UCES-01564 v1.00 (EUR)**. Otras regiones o revisiones pueden tener direcciones distintas.
- 60 FPS duplica la carga de renderizado. Si tu dispositivo no lo sostiene, usa el bloque de 30 FPS.
- Si una escena o efecto concreto se comporta mal a 60 FPS, cambia a 30 FPS y reporta el problema.
- Este repositorio no incluye archivos del juego.

### Herramientas usadas

- **PPSSPP** — extracción del EBOOT desencriptado y entorno de prueba de trucos
- **Python 3** — parseo ELF, escaneo de NIDs/stubs, análisis de referencias y generación de líneas CWCheat
- **Capstone Engine** — desensamblado MIPS32 little-endian
- **Git / GitHub** — control de versiones y distribución

### Créditos

- **Alberto Saenz ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — ingeniería inversa, diseño del parche y autoría del pack.
- Proyectos **Capstone Engine** y **PPSSPP** por sus herramientas de código abierto.
- Comunidad homebrew de PSP/PPSSPP por documentar el formato CWCheat y los NIDs de `sceDisplay`.

### Aviso legal

Este pack contiene únicamente códigos de trucos y documentación. No incluye código del juego, ISOs ni recursos con derechos de autor. Úsalo solo con una copia del juego que poseas legalmente.

---

## Changelog

**v1.0 — December 2026**
- Initial release: 30 FPS and 60 FPS CWCheat blocks for UCES-01564 v1.00 (EUR).
- Code-injection patch for the three fixed-timestep setters, plus aligned auxiliary `0.05f` / `20.0f` constants.
