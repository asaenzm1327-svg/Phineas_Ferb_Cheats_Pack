# Phineas and Ferb: Across the 2nd Dimension — CWCheat Pack (20/30/60 FPS + Gameplay, EUR + USA)

CWCheat pack for **Disney Phineas and Ferb: Across the 2nd Dimension** (PSP), for use with PPSSPP.

It contains two kinds of codes, for both regional builds:

- **20 FPS (default) / 30 FPS / 60 FPS** — raises the frame rate from the native **20 FPS** while keeping normal game speed (1x), and can restore the original 20 FPS at any time.
- **Gameplay extras** — 1 Hit Kill, Invulnerable, Jump In Mid-Air, Max Tickets, Unlimited Ammo, Max Component and Play With Zero Coins.

Two regional builds are covered:

- **EUR** — `UCES-01564` v1.00
- **USA** — `NPUG-98775` v1.01 (PSN)

Each region has an **English** and a **Spanish** label version (same codes, translated cheat names only). The FPS codes were produced by reverse-engineering the decrypted ELFs (`UCES01564_EBOOT.BIN`, `NPUG98775_EBOOT.BIN`) and writing CWCheat 32-bit code-injection patches. The gameplay extras are adapted from the community **CWCheat Database Plus** set (see Credits).

---

## English Version

### What is included

| Region | Game ID | Version | English file | Spanish file |
|---|---|---|---|---|
| EUR | `UCES-01564` | v1.00 | `PF_English/UCES01564.ini` | `PF_Spanish/UCES01564.ini` |
| USA | `NPUG-98775` | v1.01 (PSN) | `PF_English/NPUG98775.ini` | `PF_Spanish/NPUG98775.ini` |

Every INI contains the same three FPS blocks (`20 FPS [Default]` / `30 FPS` / `60 FPS`) plus the same set of gameplay codes. Only the addresses change between regions; only the cheat names change between languages.

### Language versions

The game stores all of its text in the same executable and the codes patch fixed instructions, so the addresses do **not** depend on the in-game language. `PF_English` and `PF_Spanish` are provided only so the PPSSPP cheat menu can be read in your preferred language, following the same organization as the other packs in this account: **one language, one INI**.

### FPS codes — how they work

The game runs its main loop with a fixed simulation timestep of **0.05 s**. On every frame the render path converts that timestep to milliseconds, divides it by the 60 Hz vblank period (`16.666667 ms`), rounds the result and passes it to a `sceDisplayWaitVblankStartMulti*` call:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

The patch changes the stored timestep:

- **30 FPS block:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **60 FPS block:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS
- **20 FPS [Default] block:** writes the original `0.05 s` timestep (`0x3D4CCCCD`) and the original instruction words back -> 3 vblanks -> 20 FPS

Because the simulation advances by the same timestep that controls the vblank wait, `timestep x FPS` stays equal to 1 and the game keeps its original speed.

The blocks also align the auxiliary `0.05f` and `20.0f` data constants used by other engine subsystems (same values: `1/30` / `1/60`, and `30.0f` / `60.0f`). The USA data constants were mapped to the EUR set with byte-exact context matching of the surrounding data, so both regions patch the same logical constants.

**About the 20 FPS block:** in PPSSPP, disabling a cheat does **not** undo the values it already wrote to memory. If you used 30 FPS or 60 FPS and want to go back to the native 20 FPS, enable `20 FPS [Default]`: it rewrites the original data constants and the exact original instructions at every patched address. Do not enable it together with the 30 FPS or 60 FPS block.

### Gameplay codes

| Code | What it does | Notes |
|---|---|---|
| **1 Hit Kill [Turn Off In Bees Level]** | Skips the four damage checks so enemies die in one hit. | Turn it **off** in the level with bees: let the honeycomb kill the first enemy, then activate it. |
| **1 Hit Kill [De-Activate]** | Writes the original instructions back. | Use it to restore normal damage without restarting. Do not enable it together with `1 Hit Kill`. |
| **Invulnerable** | Makes the player ignore damage. | Two branch patches. |
| **Jump In Mid-Air (Except Some Levels)** | Allows a second jump in the air. | Some scripted levels force the jump state and ignore the code. |
| **Play Game For Max Tickets** | Keeps the ticket/arcade counter at its maximum. | |
| **Shoot-Balls Unlimited Ammo** | Stops the Shoot-Balls ammo from being consumed. | |
| **Take Component To Max Quantity** | Keeps the current component quantity at maximum. | |
| **Use Coins To Play Even If They Are Zero** | Lets you play the coin mini-games even with 0 coins. | |

The gameplay section is independent from the FPS blocks: you can enable any combination of one FPS block plus any gameplay codes.

### Gameplay addresses (CWCheat)

All writes are 32-bit (`_L 0x20XXXXXX 0xVVVVVVVV`).

| Code | EUR address | USA address | Write |
|---|---|---|---|
| 1 Hit Kill — A | `0x200D4120` | `0x200D330C` | `0x00000000` |
| 1 Hit Kill — B | `0x201C5548` | `0x201C4C5C` | `0x00000000` |
| 1 Hit Kill — C | `0x201C4EDC` | `0x201C45F0` | `0x00000000` |
| 1 Hit Kill — D | `0x201764B8` | `0x20175AA4` | `0x00000000` |
| Invulnerable — A | `0x201A0A88` | `0x201A0074` | `0x10000003` |
| Invulnerable — B | `0x201ABD3C` | `0x201AB328` | `0x10000006` |
| Jump In Mid-Air | `0x200D7200` | `0x200D63EC` | `0x34050000` |
| Play Game For Max Tickets | `0x2020AC10` | `0x2020A324` | `0x00000000` |
| Shoot-Balls Unlimited Ammo | `0x2015C284` | `0x2015B870` | `0x00000000` |
| Take Component To Max Quantity | `0x2020A934` | `0x2020A048` | `0x00000000` |
| Use Coins Even If Zero | `0x201B24E8` | `0x201B1BFC` | `0x00000000` |

The `1 Hit Kill [De-Activate]` block writes the original words back at the same four addresses: `0x4500000A`, `0x45030001`, `0x4500000C`, `0x4500005E` (the original words are identical in both regions).

### FPS addresses (CWCheat)

#### EUR — `UCES01564.ini` (timestep setters)

| CW address | 20 FPS (default) | 30 FPS value | 60 FPS value |
|---|---|---|---|
| `0x20027B20` | `0x3C043D08` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B24` | `0x3C043D23` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B28` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027B34` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027B70` | `0x3C043C88` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B74` | `0x3C043CA3` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B78` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027B84` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027BC0` | `0x3C043D4C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC4` | `0x3C043D75` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC8` | `0x3484C28F` | `0x34848889` | `0x34848889` |
| `0x20027BD4` | `0x3484CCCD` | `0x34848889` | `0x34848889` |

The `20 FPS (default)` column contains the exact original instruction words read from the EUR EBOOT.BIN.

#### USA — `NPUG98775.ini` (timestep setters)

| CW address | 20 FPS (default) | 30 FPS value | 60 FPS value |
|---|---|---|---|
| `0x20027EC8` | `0x3C043D08` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ECC` | `0x3C043D23` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ED0` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027EDC` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027F18` | `0x3C043C88` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F1C` | `0x3C043CA3` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F20` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027F2C` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027F68` | `0x3C043D4C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F6C` | `0x3C043D75` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F70` | `0x3484C28F` | `0x34848889` | `0x34848889` |
| `0x20027F7C` | `0x3484CCCD` | `0x34848889` | `0x34848889` |

The `20 FPS (default)` column contains the exact original instruction words read from the USA EBOOT.BIN.

For reference, the injected code values are MIPS instructions that materialize the new timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

The `20 FPS [Default]` block writes the exact original words back (`0x3C043D08`, `0x3C043D23`, `0x3484D70A`, `0x34848889`, `0x3C043C88`, `0x3C043CA3`, `0x3484D70A`, `0x34848889`, `0x3C043D4C`, `0x3C043D75`, `0x3484C28F`, `0x3484CCCD`) plus the original data constants `0x3D4CCCCD` (`0.05f`) and `0x41A00000` (`20.0f`).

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

6. Generated CWCheat writes for both branches of all three setters, so the timestep is the target value regardless of which setter/branch the game uses. Every original instruction word was verified against the ELF before generating the patch, and those verified originals are reused to build the `20 FPS [Default]` restore block (together with the original `0.05f` / `20.0f` data constants).
7. Aligned the auxiliary `0.05f` and `20.0f` data constants used by other engine subsystems with the new frame rate. The USA data constants were mapped to the EUR set with byte-exact context matching of the surrounding data, so both regions patch the same logical constants.
8. For the gameplay extras, the EUR set from **CWCheat Database Plus** was taken as the reference. Each EUR site was re-verified against the EUR ELF (the original instruction word at every address matches), and each site was then located in the USA ELF by searching for the **byte-exact surrounding instruction window**, not by applying a fixed offset. Two identical clamp routines exist in both ELFs; the correct USA copy was chosen by the longest identical surrounding window (27 words before / 19 after) and by preserving the unique `0x2DC` distance to the Max Tickets routine. Every original word in the USA set was verified against `NPUG98775_EBOOT.BIN` before writing the INI.
9. Split the final codes into English and Spanish label versions, following the organization of the other cheat packs in this account.

### Files

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    ├── PF_English/
    │   ├── UCES01564.ini      (EUR, English labels)
    │   └── NPUG98775.ini      (USA, English labels)
    └── PF_Spanish/
        ├── UCES01564.ini      (EUR, Spanish labels)
        └── NPUG98775.ini      (USA, Spanish labels)
```

### How to use in PPSSPP

1. Open PPSSPP and go to **Settings -> System**, then enable **"Enable cheats"**.
2. Locate your emulator directory and open the `PSP` folder.
3. Inside `PSP`, open (or create) the `Cheats` folder.
4. Copy **one** `.ini` for your game version into that `Cheats` folder, choosing the language you want:
   - EUR, English labels: `PF_English/UCES01564.ini`
   - EUR, Spanish labels: `PF_Spanish/UCES01564.ini`
   - USA, English labels: `PF_English/NPUG98775.ini`
   - USA, Spanish labels: `PF_Spanish/NPUG98775.ini`
5. Start the game, pause it, open the **Cheats** menu and enable **one** of the FPS blocks: `20 FPS [Default]`, `30 FPS` or `60 FPS` (only one at a time), then enable any gameplay codes you want.

### Critical notes

- **Enable only one FPS block at a time.** Enabling more than one produces incorrect timing. `20 FPS [Default]` is not a neutral placeholder: it writes the original values back, so use it alone when returning to native speed.
- **Disabling a cheat does not undo it.** PPSSPP only stops applying the code; values already written stay in memory. To go back to 20 FPS after using 30/60 FPS, enable `20 FPS [Default]`, not just turn the other block off.
- Do **not** enable `1 Hit Kill [Turn Off In Bees Level]` and `1 Hit Kill [De-Activate]` together. Use the de-activate block only to restore normal damage after disabling the kill code.
- In the level with bees, keep the kill code disabled until the honeycomb has killed the first enemy.
- Because the English and Spanish INIs share the same file name per region, keep only **one** of them in the `Cheats` folder at a time (they overwrite each other).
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

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — reverse engineering of the FPS patch, USA porting and verification of the gameplay codes, Spanish/English label versions and pack authoring.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), also mirrored by [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — original EUR gameplay code set that served as the reference for the extras.
- **Capstone Engine** and **PPSSPP** projects for their open-source tools.
- The PSP/PPSSPP homebrew community for documenting the CWCheat format and the `sceDisplay` NIDs.

### Disclaimer

This pack contains only cheat codes and documentation. It does not include game code, ISOs or copyrighted assets. Use it only with a copy of the game you legally own.

---

## Versión en Español

### Qué incluye

Pack CWCheat para **Disney Phineas y Ferb: Across the 2nd Dimension** (PSP), para usar con PPSSPP.

Contiene dos tipos de códigos, para las dos versiones regionales:

- **20 FPS (predeterminado) / 30 FPS / 60 FPS** — sube la tasa de frames desde los **20 FPS** nativos manteniendo la velocidad normal del juego (1x), y permite restaurar los 20 FPS originales en cualquier momento.
- **Extras de jugabilidad** — Matar de un Golpe, Invulnerable, Saltar en el Aire, Tickets al Máximo, Munición Ilimitada, Componente al Máximo y Jugar con Monedas en Cero.

Se cubren dos versiones regionales:

- **EUR** — `UCES-01564` v1.00
- **USA** — `NPUG-98775` v1.01 (PSN)

Cada región tiene una versión de etiquetas en **inglés** y otra en **español** (los mismos códigos, solo cambian los nombres de los trucos). Los códigos de FPS se obtuvieron por ingeniería inversa de los ELF desencriptados (`UCES01564_EBOOT.BIN`, `NPUG98775_EBOOT.BIN`) y con parches de inyección de código CWCheat de 32 bits. Los extras de jugabilidad se adaptaron del conjunto comunitario **CWCheat Database Plus** (ver Créditos).

### Qué incluye cada archivo

| Región | ID del juego | Versión | Archivo en inglés | Archivo en español |
|---|---|---|---|---|
| EUR | `UCES-01564` | v1.00 | `PF_English/UCES01564.ini` | `PF_Spanish/UCES01564.ini` |
| USA | `NPUG-98775` | v1.01 (PSN) | `PF_English/NPUG98775.ini` | `PF_Spanish/NPUG98775.ini` |

Todos los INI contienen los mismos tres bloques de FPS (`20 FPS [Predeterminado]` / `30 FPS` / `60 FPS`) y el mismo conjunto de códigos de jugabilidad. Solo cambian las direcciones entre regiones; solo cambian los nombres de los trucos entre idiomas.

### Versiones de idioma

El juego guarda todos sus textos en el mismo ejecutable y los códigos parchean instrucciones fijas, por lo que las direcciones **no** dependen del idioma del juego. `PF_English` y `PF_Spanish` existen solo para que el menú de trucos de PPSSPP se pueda leer en el idioma que prefieras, siguiendo la misma organización que los demás packs de esta cuenta: **un idioma, un INI**.

### Códigos de FPS — cómo funcionan

El juego ejecuta su bucle principal con un timestep de simulación fijo de **0.05 s**. En cada frame, la ruta de render convierte ese timestep a milisegundos, lo divide entre el período de vblank de 60 Hz (`16.666667 ms`), redondea el resultado y se lo pasa a una llamada `sceDisplayWaitVblankStartMulti*`:

```
n = round(0.05 s * 1000 / 16.666667 ms) = 3 vblanks  ->  60 / 3 = 20 FPS
```

El parche cambia el timestep almacenado:

- **Bloque 30 FPS:** timestep = `1/30 s` (`0x3D088889`) -> 2 vblanks -> 30 FPS
- **Bloque 60 FPS:** timestep = `1/60 s` (`0x3C888889`) -> 1 vblank -> 60 FPS
- **Bloque 20 FPS [Predeterminado]:** vuelve a escribir el timestep original de `0.05 s` (`0x3D4CCCCD`) y las instrucciones originales -> 3 vblanks -> 20 FPS

Como la simulación avanza con el mismo timestep que controla la espera de vblank, `timestep x FPS` sigue siendo 1 y el juego conserva su velocidad original.

Los bloques también alinean las constantes de datos auxiliares `0.05f` y `20.0f` usadas por otros subsistemas del motor (mismos valores: `1/30` / `1/60`, y `30.0f` / `60.0f`). Las constantes de la versión USA se mapearon al conjunto de la EUR mediante coincidencia exacta de los bytes de contexto que las rodean, de modo que ambas regiones parchean las mismas constantes lógicas.

**Sobre el bloque de 20 FPS:** en PPSSPP, desactivar un truco **no** deshace los valores que ya escribió en memoria. Si usaste 30 FPS o 60 FPS y quieres volver a los 20 FPS nativos, activa `20 FPS [Predeterminado]`: vuelve a escribir las constantes de datos originales y las instrucciones originales exactas en cada dirección parcheada. No lo actives junto con el bloque de 30 FPS ni el de 60 FPS.

### Códigos de jugabilidad

| Código | Qué hace | Notas |
|---|---|---|
| **Matar de un Golpe [Desactivar en Nivel de Abejas]** | Omite las cuatro comprobaciones de daño para que los enemigos mueran de un golpe. | Desactívalo en el nivel de las abejas: deja que el panal mate al primer enemigo y luego actívalo. |
| **Matar de un Golpe [Desactivar]** | Vuelve a escribir las instrucciones originales. | Úsalo para restaurar el daño normal sin reiniciar. No lo actives junto con `Matar de un Golpe`. |
| **Invulnerable** | Hace que el jugador ignore el daño. | Dos parches de salto condicional. |
| **Saltar en el Aire (Excepto Algunos Niveles)** | Permite un segundo salto en el aire. | Algunos niveles con scripts fuerzan el estado de salto e ignoran el código. |
| **Jugar Partida con Tickets al Máximo** | Mantiene el contador de tickets/arcade al máximo. | |
| **Munición Ilimitada de Pelotas** | Evita que se consuma la munición de las Shoot-Balls. | |
| **Llevar Componente a Cantidad Máxima** | Mantiene la cantidad del componente actual al máximo. | |
| **Usar Monedas para Jugar Aunque sean Cero** | Permite jugar los minijuegos de monedas incluso con 0 monedas. | |

La sección de jugabilidad es independiente de los bloques de FPS: puedes activar cualquier combinación de un bloque de FPS más los códigos de jugabilidad que quieras.

### Direcciones de jugabilidad (CWCheat)

Todas las escrituras son de 32 bits (`_L 0x20XXXXXX 0xVVVVVVVV`).

| Código | Dirección EUR | Dirección USA | Escritura |
|---|---|---|---|
| Matar de un Golpe — A | `0x200D4120` | `0x200D330C` | `0x00000000` |
| Matar de un Golpe — B | `0x201C5548` | `0x201C4C5C` | `0x00000000` |
| Matar de un Golpe — C | `0x201C4EDC` | `0x201C45F0` | `0x00000000` |
| Matar de un Golpe — D | `0x201764B8` | `0x20175AA4` | `0x00000000` |
| Invulnerable — A | `0x201A0A88` | `0x201A0074` | `0x10000003` |
| Invulnerable — B | `0x201ABD3C` | `0x201AB328` | `0x10000006` |
| Saltar en el Aire | `0x200D7200` | `0x200D63EC` | `0x34050000` |
| Jugar Partida con Tickets al Máximo | `0x2020AC10` | `0x2020A324` | `0x00000000` |
| Munición Ilimitada de Pelotas | `0x2015C284` | `0x2015B870` | `0x00000000` |
| Llevar Componente a Cantidad Máxima | `0x2020A934` | `0x2020A048` | `0x00000000` |
| Usar Monedas Aunque sean Cero | `0x201B24E8` | `0x201B1BFC` | `0x00000000` |

El bloque `Matar de un Golpe [Desactivar]` vuelve a escribir las palabras originales en las mismas cuatro direcciones: `0x4500000A`, `0x45030001`, `0x4500000C`, `0x4500005E` (las palabras originales son idénticas en ambas regiones).

### Direcciones de FPS (CWCheat)

#### EUR — `UCES01564.ini` (setters del timestep)

| Dirección CW | 20 FPS (predeterminado) | Valor 30 FPS | Valor 60 FPS |
|---|---|---|---|
| `0x20027B20` | `0x3C043D08` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B24` | `0x3C043D23` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B28` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027B34` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027B70` | `0x3C043C88` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B74` | `0x3C043CA3` | `0x3C043D08` | `0x3C043C88` |
| `0x20027B78` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027B84` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027BC0` | `0x3C043D4C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC4` | `0x3C043D75` | `0x3C043D08` | `0x3C043C88` |
| `0x20027BC8` | `0x3484C28F` | `0x34848889` | `0x34848889` |
| `0x20027BD4` | `0x3484CCCD` | `0x34848889` | `0x34848889` |

La columna `20 FPS (predeterminado)` contiene las instrucciones originales exactas leídas del EBOOT.BIN de EUR.

#### USA — `NPUG98775.ini` (setters del timestep)

| Dirección CW | 20 FPS (predeterminado) | Valor 30 FPS | Valor 60 FPS |
|---|---|---|---|
| `0x20027EC8` | `0x3C043D08` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ECC` | `0x3C043D23` | `0x3C043D08` | `0x3C043C88` |
| `0x20027ED0` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027EDC` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027F18` | `0x3C043C88` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F1C` | `0x3C043CA3` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F20` | `0x3484D70A` | `0x34848889` | `0x34848889` |
| `0x20027F2C` | `0x34848889` | `0x34848889` | `0x34848889` |
| `0x20027F68` | `0x3C043D4C` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F6C` | `0x3C043D75` | `0x3C043D08` | `0x3C043C88` |
| `0x20027F70` | `0x3484C28F` | `0x34848889` | `0x34848889` |
| `0x20027F7C` | `0x3484CCCD` | `0x34848889` | `0x34848889` |

La columna `20 FPS (predeterminado)` contiene las instrucciones originales exactas leídas del EBOOT.BIN de USA.

Como referencia, los valores de código inyectados son instrucciones MIPS que materializan el nuevo timestep:

- `0x3C043D08` = `lui $a0, 0x3D08`
- `0x3C043C88` = `lui $a0, 0x3C88`
- `0x34848889` = `ori $a0, $a0, 0x8889`

El bloque `20 FPS [Predeterminado]` vuelve a escribir las palabras originales exactas (`0x3C043D08`, `0x3C043D23`, `0x3484D70A`, `0x34848889`, `0x3C043C88`, `0x3C043CA3`, `0x3484D70A`, `0x34848889`, `0x3C043D4C`, `0x3C043D75`, `0x3484C28F`, `0x3484CCCD`) más las constantes de datos originales `0x3D4CCCCD` (`0.05f`) y `0x41A00000` (`20.0f`).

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

6. Se generaron escrituras CWCheat para ambas ramas de los tres setters, de modo que el timestep sea el valor objetivo sin importar qué setter o rama use el juego. Cada palabra de instrucción original fue verificada contra el ELF antes de generar el parche, y esas palabras originales verificadas se reutilizaron para construir el bloque de restauración `20 FPS [Predeterminado]` (junto con las constantes de datos originales `0.05f` / `20.0f`).
7. Se alinearon las constantes de datos auxiliares `0.05f` y `20.0f` usadas por otros subsistemas del motor con la nueva tasa de frames. Las constantes de la versión USA se mapearon al conjunto de la EUR mediante coincidencia exacta de los bytes de contexto que las rodean, de modo que ambas regiones parchean las mismas constantes lógicas.
8. Para los extras de jugabilidad se tomó como referencia el conjunto EUR de **CWCheat Database Plus**. Cada sitio EUR se re-verificó contra el ELF EUR (la palabra de instrucción original coincide en todas las direcciones) y luego cada sitio se localizó en el ELF USA buscando la **ventana de instrucciones de contexto byte a byte**, sin aplicar un offset fijo. En ambos ELF existen dos rutinas de limitación idénticas; la copia correcta de USA se eligió por la ventana idéntica más larga (27 palabras antes / 19 después) y por conservar la distancia única de `0x2DC` hasta la rutina de Tickets al Máximo. Cada palabra original del conjunto USA se verificó contra `NPUG98775_EBOOT.BIN` antes de escribir el INI.
9. Los códigos finales se dividieron en versiones de etiquetas en inglés y español, siguiendo la organización de los otros packs de trucos de esta cuenta.

### Archivos

```
Phineas_Ferb_Cheats_Pack/
├── README.md
└── Phineas_Ferb_Across_2nd_Dimension/
    ├── PF_English/
    │   ├── UCES01564.ini      (EUR, etiquetas en inglés)
    │   └── NPUG98775.ini      (USA, etiquetas en inglés)
    └── PF_Spanish/
        ├── UCES01564.ini      (EUR, etiquetas en español)
        └── NPUG98775.ini      (USA, etiquetas en español)
```

### Cómo usar en PPSSPP

1. Abre PPSSPP, ve a **Ajustes -> Sistema** y activa **"Habilitar trucos"**.
2. Localiza el directorio del emulador y abre la carpeta `PSP`.
3. Dentro de `PSP`, abre (o crea) la carpeta `Cheats`.
4. Copia **un** `.ini` que corresponda a tu versión del juego dentro de esa carpeta `Cheats`, eligiendo el idioma que quieras:
   - EUR, etiquetas en inglés: `PF_English/UCES01564.ini`
   - EUR, etiquetas en español: `PF_Spanish/UCES01564.ini`
   - USA, etiquetas en inglés: `PF_English/NPUG98775.ini`
   - USA, etiquetas en español: `PF_Spanish/NPUG98775.ini`
5. Inicia el juego, pausa la partida, abre el menú **Trucos** y activa **uno** de los bloques de FPS: `20 FPS [Predeterminado]`, `30 FPS` o `60 FPS` (solo uno a la vez), luego activa los códigos de jugabilidad que quieras.

### Notas importantes

- **Activa solo un bloque de FPS a la vez.** Activar más de uno produce un ritmo de frames incorrecto. `20 FPS [Predeterminado]` no es un relleno neutro: vuelve a escribir los valores originales, así que úsalo solo al volver a la velocidad nativa.
- **Desactivar un truco no lo deshace.** PPSSPP solo deja de aplicar el código; los valores ya escritos permanecen en memoria. Para volver a 20 FPS después de usar 30/60 FPS, activa `20 FPS [Predeterminado]`, no basta con desactivar el otro bloque.
- **No** actives `Matar de un Golpe [Desactivar en Nivel de Abejas]` y `Matar de un Golpe [Desactivar]` a la vez. Usa el bloque de desactivar solo para restaurar el daño normal después de desactivar el código de matar.
- En el nivel de las abejas, mantén el código de matar desactivado hasta que el panal haya matado al primer enemigo.
- Como los INI en inglés y español comparten el mismo nombre de archivo por región, mantén solo **uno** de ellos en la carpeta `Cheats` a la vez (se sobrescriben entre sí).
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

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — ingeniería inversa del parche de FPS, port a USA y verificación de los códigos de jugabilidad, versiones de etiquetas en español/inglés y autoría del pack.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), también espejado en [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — conjunto original de códigos de jugabilidad EUR que sirvió de referencia para los extras.
- Proyectos **Capstone Engine** y **PPSSPP** por sus herramientas de código abierto.
- Comunidad homebrew de PSP/PPSSPP por documentar el formato CWCheat y los NIDs de `sceDisplay`.

### Aviso legal

Este pack contiene únicamente códigos de trucos y documentación. No incluye código del juego, ISOs ni recursos con derechos de autor. Úsalo solo con una copia del juego que poseas legalmente.

---

## Changelog

**v1.3 — December 2026**
- Added a `20 FPS [Default]` / `20 FPS [Predeterminado]` block to all four INIs. It writes the original timestep instructions and the original `0.05f` / `20.0f` data constants, so the user can return to the native 20 FPS after using 30/60 FPS (disabling a PPSSPP cheat does not restore patched memory).
- Documented the restore block in both README languages, including its exact values and usage notes.

**v1.2 — December 2026**
- Added gameplay extras to both regions: 1 Hit Kill (+ de-activate), Invulnerable, Jump In Mid-Air, Max Tickets, Unlimited Ammo, Max Component and Play With Zero Coins.
- Added English and Spanish label versions (`PF_English`, `PF_Spanish`); same codes, translated cheat names only.
- Ported every gameplay code from EUR to USA with byte-exact context matching and verified all original instruction words against both ELFs.

**v1.1 — December 2026**
- Added the USA build (`NPUG-98775` v1.01) with its own 30 FPS / 60 FPS CWCheat blocks (`NPUG98775.ini`).
- Timestep setters for USA at ELF `0x23EB0` / `0x23F00` / `0x23F50`; auxiliary `0.05f` / `20.0f` constants mapped to the EUR set by byte-exact context matching.

**v1.0 — December 2026**
- Initial release: 30 FPS and 60 FPS CWCheat blocks for `UCES-01564` v1.00 (EUR).
- Code-injection patch for the three fixed-timestep setters, plus aligned auxiliary `0.05f` / `20.0f` constants.
