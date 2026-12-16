# Hardware

Z80MiniFrame is a backplane computer: a core CPU/I/O board plus expansion cards for video, sound and storage. The firmware source supports two hardware configurations, selected at build time:

| Configuration | Description |
| --- | --- |
| `Z80AIO` | Z80 All-in-One board (default). Includes the 8253 PIT used for cursor/LED blinking. KiCad project in `schematics/Z80Allinone/`. |
| `Z80FRAME` | Original backplane/frame system without PIT. |

## Core system

| Component | Notes |
| --- | --- |
| Z80 CPU | 4 MHz |
| ROM/EEPROM | 32 KiB at `$0000–$7FFF` (27256 EPROM by default) |
| RAM | 32 KiB at `$8000–$FFFF` |
| 82C55 PPI | General I/O, LEDs on D1/D2, DIP switches, cassette motor relay (PC1) and cassette comparator input (PA4) |
| 16C550 UART | Serial console. Speed selected from the DIP switches at startup |
| TMS9918 VDP | Video display processor with 16 KiB VRAM |
| AY-3-8910 PSG | Sound generator; its I/O ports also scan the C64-type keyboard on `Z80AIO` |
| 8253 PIT (`Z80AIO` only) | Timer ticking every ~20 ms; drives the 0.5 s text-cursor and LED-D1 blink |
| CompactFlash | IDE task-file interface decoded at `$A0–$A7`, 8-bit PIO transfers |

## Memory map

| Address range | Use |
| --- | --- |
| `$0000–$7FFF` | Firmware ROM (32 KiB) |
| `$8000` onwards | Firmware variables: serial buffer at `$8000`, screen, keyboard, cassette and FAT32 workspaces (see `source/include/globals.inc`) |
| After firmware variables | BASIC workspace (`BASIC_WRKSPC`) and program area |
| `TEMPSTACK+1–$FDFF` | Free RAM. The monitor Intel HEX receiver only writes here |
| `$FE00–$FFFF` | 512-byte sector buffer shared by the FAT32 layer and the Intel HEX receiver |

## I/O port map

Port addresses depend on the compile-time system define:

| Device | `Z80AIO` (default) | `Z80FRAME` |
| --- | --- | --- |
| 82C55 PPI | `$00–$03` | `$00–$03` |
| 16C550 UART | `$20–$27` | `$10–$17` |
| TMS9918 VDP data/register | `$4E/$4F` | `$2E/$2F` |
| AY-3-8910 PSG control/data | `$60/$61` | `$30/$31` |
| 8253 PIT (`Z80AIO` only) | `$80–$83` | — |
| CompactFlash task file | `$A0–$A7` | `$A0–$A7` |

> Note: some standalone test programs in `source/tests/` hard-code **Z80FRAME** port addresses. Check the board variant before running them — see [[Tests and Examples]].

## Schematics and PCB files

PDF schematics are in the [`schematics/`](https://github.com/tomeucapo/z80miniframe/tree/master/schematics) directory of the repository:

- `CPU_IO_Board.pdf` — CPU and I/O board
- `VDP.pdf` — TMS9918 video board
- `PSG.pdf` — AY-3-8910 sound board
- `SIO_PIO.pdf` — serial/parallel interface board
- `Z80Allinone/Z80AllInOne/` — KiCad project for the Z80 All-in-One board (schematics, PCB and Gerber outputs)

Component libraries used by the designs are also kept under `schematics/`.
