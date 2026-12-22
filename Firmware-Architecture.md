# Firmware Architecture

## Source modules

| File | Contents |
| --- | --- |
| `main.asm` | Reset entry, `RST` vectors, IM2 vector table, interrupt handlers, hardware init sequence |
| `svcroutine.asm` | `RST $20` firmware service dispatcher |
| `monitor.asm` | Serial monitor: commands, Intel HEX receiver, memory dump, keyboard test |
| `common.asm` | Shared helpers: pause delays, hex conversion, arithmetic utilities |
| `conio.asm` | Console I/O (`CON_*`): character output to VDP+UART, input from keyboard/serial, hex print/parse |
| `ppi.asm` | 82C55 PPI driver: LEDs, DIP switches, cassette motor/bit I/O |
| `pit.asm` | 8253 PIT driver (`Z80AIO` only): ~20 ms timer tick |
| `psg.asm` | AY-3-8910 driver: registers, beeps and the `CHIMPSOUND` welcome jingle |
| `vdp.asm` | TMS9918 driver: modes 0–4, text/graphics output, plot/line/circle, cursor |
| `buffer.asm` | 64-byte serial receive ring buffer at `$8000` |
| `serial.asm` | 16C550 UART driver (interrupt-driven RX into the ring buffer) |
| `keyboard.asm` | C64-type keyboard matrix scanner, modifiers (SHIFT/CTRL/C=), colour shortcuts |
| `casette.asm` | Dragon-format cassette save/load (`CASWRFILE`, `CASRDFILE`) |
| `cf.asm` | CompactFlash IDE PIO sector routines |
| `fat32.asm` | FAT32 mount (`F32MNT`) and root-directory listing (`F32DIR`) |
| `bas32K.asm` | 32K BASIC interpreter (NASCOM BASIC 4.7 derivative) with Z80MiniFrame extensions |

Headers in `source/include/` define the port maps (`ppi.inc`, `serial.inc`, `vdp.inc`, `psg.inc`, `pit.inc`, `cf.inc`), the firmware/BASIC workspace (`globals.inc`, `bas32k.inc`), the service numbers (`svcroutine.inc`), the keyboard maps (`keymap.inc`) and the VDP mode tables (`vdp/config.inc`).

## Startup and interrupt vectors

The ROM entry points in `main.asm`:

| Address | Use |
| --- | --- |
| `$0000` | Reset: `DI`, jump to `INIT` |
| `$0008` (`RST $08`) | `CON_PUTC` — output a character |
| `$0010` (`RST $10`) | `CON_GETCHAR` — get a character (waits if none available) |
| `$0018` (`RST $18`) | `CON_CKINCHAR` — test whether a character is available |
| `$0020` (`RST $20`) | Firmware service dispatcher (see below) |
| `$0038` | IM1 UART handler (only when built without `IM_2`) |
| `$0066` | NMI: plain `RETN` |

`INIT` sets a temporary stack at `TEMPSTACK`, initializes the PPI, reads the DIP switches and initializes the UART at that speed, sets up IM2 with `I = $01`, initializes VDP (text mode 0), PSG (playing the welcome sound), keyboard and PIT (`Z80AIO`), blinks the LEDs, prints the welcome banner and starts BASIC cold.

Interrupt mode 2 vector table at `$0170` (`I = 1`):

| Vector | Handler |
| --- | --- |
| `$70/$72/$74/$76` | User 4/3/2/1 inputs — unhandled |
| `$78` | External 1 — unhandled |
| `$7A` | VDP — unhandled |
| `$7C` | UART — fills the serial ring buffer |
| `$7E` | PIT on `Z80AIO` (free-running 20 ms tick counter for `TICKS(0)`/`GETKEY(n)`, cursor/LED blink every 25 ticks ≈ 0.5 s, and the BASIC `SOUND` tone countdown); spurious handler otherwise |

**Fail-safe:** vectors without a device handler record the vector byte in `IRQFAULT_VECTOR` and halt in a loop, so an unexpected interrupt cannot return into application code with the level-triggered source still asserted.

## `RST $20` service dispatcher

User code (including BASIC) calls firmware services with `RST $20` and the service number in `B` (`source/include/svcroutine.inc`):

| Number | Symbol | Service |
| --- | --- | --- |
| 0 | `MONMAIN` | Enter the monitor (`MON_MAIN`) |
| 10 | `VDSETCOL` | `VDP_SETCOLOR` |
| 12 | `VDSETPOS` | `VDP_LOCATE` |
| 13 | `VDMODE` | `VDP_INIT` (mode in `A`) |
| 14 | `VDPOKE` | `VDP_WRITE_VIDEO_LOC` |
| 15 | `VDPEEK` | `VDP_READ_VIDEO_LOC` (result returned in `B`) |
| 16 | `VDCURSOR` | `VDP_CURSOR` |
| 17 | `VDPLOT` | `VDP_PLOT` |
| 18 | `VDLINE` | `VDP_LINE` |
| 19 | `VDCIRCLE` | `VDP_CIRCLE` |
| 30 | `KBWAITKEY` | `KB_READKEY` (result returned in `B`) |
| 31 | `F32DIRSVC` | `F32DIR` |
| 32 | `JOYREAD` | `JOY_GETDIR`/`JOY_TRIGGER` (direction in `B`, fire in `A`) |
| 33 | `PSGSND` | `PSG_TONE` (BASIC `SOUND`: `DE` = AY period, `HL` = duration in PIT ticks, 0 = sound off) |

The dispatcher preserves the caller's `AF`/`HL` around the call (the number itself is passed through the alternate `AF`). Register conventions for each service follow the underlying routines; as used by BASIC:

- `COLOR`: `A` = foreground≪4 \| background, `B = 10`
- `LOCATE`: `A` = x, `E` = y, `B = 12`
- `LINE`: `A` = x1, `E` = y1, `D` = x2, `H` = y2, `C` = colour, `B = 18`
- `CIRCLE`: `A` = x, `E` = y, `D` = radius, `C` = colour, `B = 19`
- `PSET`: `A` = x, `E` = y, `C` = colour, `B = 17`
- `FILES` / monitor `L`: `B = 31`
- `SOUND`: `DE` = AY channel A period (1–4095), `HL` = duration in 20 ms PIT ticks (0 = `PSG_OFF`, silence all channels), `B = 33`. The PIT IRQ counts `SND_LEFT` down and calls `PSG_OFF` on expiry, so the tone is non-blocking

## Memory layout

Firmware variables start at `$8000` in RAM (`globals.inc`): serial buffer and pointers, screen state, VDP/PSG helper variables, monitor HEX state, PPI/keyboard state, cassette parser/writer workspace, CF parameters (`CF_LBA`, `CF_BUFFER`) and FAT32 workspace. The BASIC workspace (`BASIC_WRKSPC`, mapped in `bas32k.inc`) follows, and `TEMPSTACK` (top of the BASIC line-input buffer) marks the boundary below which the Intel HEX receiver will not write. The top 512 bytes (`$FE00–$FFFF`) are the shared sector buffer.

## Console data flow

- **Output:** `CON_PUTC` (via `RST $08`) writes to the VDP and to the UART
- **Input:** on `Z80AIO`, `CON_GETCHAR` polls the keyboard first, then the serial ring buffer; on `Z80FRAME` it reads only the serial buffer. The UART interrupt handler (`INT_HND_UART`) feeds the ring buffer (`buffer.asm`, 64 bytes)
- The keyboard scanner (`KB_KEYSCAN`) debounces the C64 matrix, tracks SHIFT/CTRL/C= in `KBMODSTATE`, queues characters for `KB_GETCHAR`/`KB_READKEY`, and intercepts `CTRL`/`C=` + digit as colour keys (see [[Monitor and BASIC]])

## Build-time configuration

| Define | Effect |
| --- | --- |
| `Z80AIO` / `Z80FRAME` | Selects board variant: port maps, LED pins and PIT availability (default `Z80AIO`) |
| `IM_2` | Interrupt mode 2 with vector table at `$0170` (always set by CMake; without it, IM1 at `$0038`) |
| `VDP_DISABLE` | Skips VDP init/output (serial-only console) |
| `PSG_DISABLE` | Skips PSG init/sound and, on `Z80AIO`, keyboard input in `CON_GETCHAR` |

## Licensing and attribution

Source file headers state that the code and schematics are released under GPL-3.0 terms, “as is”, for non-commercial use, asking redistributors to keep the copyright notices and attribute the original version to Tomeu Capó. Individual components carry their own notices, including:

- `bas32K.asm` updates by Grant Searle (non-commercial use, acknowledgement requested), based on NASCOM ROM BASIC 4.7 (Microsoft, 1978)
- `psg.asm` / `vdp.asm` adapted from Leonardo Milliani’s LM80C project
- Helper routines in `common.asm` partly from WikiTI / Learn@Cemetech

Check the header of any file you intend to reuse for its specific terms.
