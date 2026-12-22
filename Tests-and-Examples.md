# Tests and Examples

Test programs live in [`source/tests/`](https://github.com/tomeucapo/z80miniframe/tree/master/source/tests). They are **not** part of the CMake firmware build; run them on hardware via the monitor (see below) or by programming them as standalone ROM images.

## Built-in firmware tests

- **Keyboard test** — monitor command `T`: echoes every key pressed; exit with `ESC` (RUN-STOP) or `Ctrl+C`
- **Joystick test** — hardware test menu (`T`) option `J`: continuously polls the `$E0` port and shows the raw byte, direction name and fire state whenever they change; `ESC`/`Q` returns to the hardware menu
- **Startup checks** — power-on runs the PPI LED blink, the PSG welcome sound (`CHIMPSOUND`), the VDP/PIT initialization and shows the monitor banner

## Loading standalone HEX programs

For `ledtest.hex` / `ctctest.hex`:

1. At the monitor prompt press `R` and send the `.hex` file over the serial console
2. Press `G`, enter the entry address (`0000` for both tests) and confirm

Records are checksum-validated and only written to free RAM — see [[Monitor and BASIC]].

## Assembly tests

| File | Purpose |
| --- | --- |
| `ledtest.asm` / `ledtest.hex` | Minimal standalone program that alternately lights the PPI port-B LEDs (values 4 and 8) with software delays at 4 MHz |
| `ctctest.asm` / `ctctest.hex` | Legacy Z80 CTC timer test: chains CTC channels to produce a ~1 s tick displayed on the PPI LEDs (CTC at `$0100`, PIO at `$0120`). Kept for reference; the current firmware uses IM2 + PIT/UART interrupts instead |

## BASIC test programs

| File | Purpose |
| --- | --- |
| `graphtest.bas` | Collection of early VDP experiments: direct register/VRAM writes, screen fills, borders with `LOCATE`, and keyboard-matrix polling with `INP`/`OUT` |
| `graphtest2.bas` | Sprite animation experiment: builds a small sprite and bounces 32 sprites using direct VDP sprite-attribute writes |
| `soundtest.bas` | Tests the BASIC `SOUND` statement ([[Monitor and BASIC]]): frequency sweep, non-blocking playback, stopping a long tone with duration 0, and a short melody spaced with `TICKS(0)` waits |

> **Board-variant warning:** these BASIC programs write directly to I/O ports with addresses hardcoded from earlier board revisions (for example the VDP data/register ports at `$2E/$2F` in `graphtest.bas`/`graphtest2.bas`, which match the current **Z80FRAME** map). On a `Z80AIO` board the VDP is at `$4E/$4F` and the PSG at `$60/$61`, so adjust the port numbers before expecting output. They are hardware experiments from the project’s early days, not maintained demos — the supported graphics path is `SCREEN`/`COLOR`/`LINE`/`CIRCLE`/`PSET` (see [[Monitor and BASIC]]).

## Pre-built firmware images

The [`firmware/`](https://github.com/tomeucapo/z80miniframe/tree/master/firmware) directory contains HEX images built between 2020 and 2022 (v1, v1 CTC, v10, v11, v12). They predate the current monitor/BASIC/CF support; prefer building from source as described in [[Building and Programming]].
