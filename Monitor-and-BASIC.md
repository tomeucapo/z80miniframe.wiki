# Monitor and BASIC

At startup the firmware prints:

```text
Z80MiniFrame 32K
Firmware v2.0 by Tomeu Capo
```

and enters the monitor with the `>` prompt. The built-in help (`?`) shows the same command list.

## Monitor commands

| Key | Function |
| --- | --- |
| `B` | Start BASIC |
| `M` | Dump memory |
| `R` | Receive Intel HEX records |
| `G` | Jump to an address |
| `T` | Run the keyboard test |
| `C` | Initialize the CompactFlash card |
| `F` | Initialize the CF and mount a FAT32 volume |
| `L` | Initialize the CF and list the FAT32 root directory |
| `?` | Show help |

Unknown keys are echoed back followed by `?`.

### `B` — Start BASIC

On first boot BASIC starts cold automatically. When returning to BASIC from the monitor after BASIC has run (for example with the BASIC `MONITOR` statement), you are asked:

```text
(C)old or (W)arm start?
```

- `C` discards the current program and variables (cold start)
- `W` keeps the program in memory (warm start)

### `M` — Dump memory

Prompts `Address (in hex):`, then dumps 10 rows of 8 bytes starting at that address, with the row address in hex.

### `R` — Receive Intel HEX

Receives an Intel HEX file **over the UART** and loads it into RAM:

- Each record's checksum is validated before any byte is written; a bad record writes nothing
- Accepted record types: data (`00`), end-of-file (`01`), extended segment address (`02`, segment must be below `$10` so the result fits the 16-bit space) and extended linear address (`04`, only the zero upper word is accepted)
- Start-address records (`03`/`05`) are checksum-validated and then ignored; any other type is an error
- Data is written only to free RAM (`TEMPSTACK+1` through `$FDFF`). Records that would overflow 16 bits or touch the reserved sector buffer at `$FE00–$FFFF` are rejected as out of range
- Pressing `ESC` while waiting for the next record aborts the reception (an `ESC` inside a record is treated as a format error)

Typical workflow for the standalone test programs: press `R`, send the `.hex` file from a terminal program, then `G` to the program entry point (usually `0000`).

### `G` — Go

Reads a four-digit hexadecimal address (`GETHEXWORD`, digits are echoed as typed) and jumps to it. `ESC` aborts.

### `T` — Keyboard test

Displays every key pressed (handling `CR` as carriage return + line feed). Exit with `ESC` or `Ctrl+C`. See [[Tests and Examples]].

### `C`, `F`, `L` — CompactFlash / FAT32

- `C` initializes the card for 8-bit PIO transfers and reports the ATA status and error registers on failure
- `F` initializes the card and mounts a FAT32 volume
- `L` goes through the same `RST $20` service as BASIC `FILES` and lists the FAT32 root directory

See [[CompactFlash and FAT32]].

## BASIC interpreter

BASIC is a 32K BASIC derived from the NASCOM ROM BASIC 4.7 (Microsoft, 1978) as adapted by Grant Searle — see the licensing note in [[Firmware Architecture]]. Standard operations such as `PRINT`, `FOR/NEXT`, `IF/THEN`, `GOSUB`, `DIM`, strings (`LEFT$`, `MID$`, `RIGHT$`, `CHR$`, `STR$`, `VAL`, `ASC`), floating-point math and `POKE`/`PEEK` work as in that BASIC. Firmware-specific additions:

### Extensions

| Statement / function | Syntax | Notes |
| --- | --- | --- |
| `SCREEN` | `SCREEN mode` | Selects the video mode (see table below) |
| `COLOR` | `COLOR fg,bg` (text) or `COLOR fg,bg,backdrop` (graphics) | Colours 1–15; 0 or above 15 raises a syntax error. The backdrop argument is only present in non-text modes |
| `LOCATE` | `LOCATE x,y` | Moves the text cursor |
| `PSET` | `PSET x,y[,color]` | Plots a pixel; graphics mode 2 only |
| `LINE` | `LINE x1,y1,x2,y2[,color]` | Draws a line; graphics mode 2 only, Y must be 0–191 |
| `CIRCLE` | `CIRCLE x,y,radius[,color]` | Draws a circle; graphics mode 2 only |
| `CLS` | `CLS` | Clears the text screen |
| `WIDTH` | `WIDTH n` | Sets the terminal width |
| `LINES` | `LINES n` | Sets the lines counter/number |
| `MONITOR` | `MONITOR` | Returns to the firmware monitor |
| `VPOKE` / `VPEEK` | `VPOKE addr,value` / `VPEEK(addr)` | Reads/writes TMS9918 VRAM |
| `INP` / `OUT` | `INP(port)` / `OUT port,value` | General-purpose port I/O |
| `DOKE` | `DOKE addr,value` | Stores a 16-bit word (`DEEK(addr)` reads one) |
| `HEX$` / `BIN$` | `HEX$(n)`, `BIN$(n)` | Hex/binary string conversion; `&Hxxxx` and `&Bxxxx` literals are also accepted |
| `GETKEY` | `GETKEY` | Waits for a keyboard key through the `RST $20` service and returns its code |
| `SOUND` | `SOUND freq,duration` | PSG tone on channel A, non-blocking; duration in seconds (fractions allowed), rounded to 20 ms PIT ticks; `duration=0` turns all sound off (see below) |
| `FILES` | `FILES` | Initializes the CF card, mounts FAT32 and lists the root directory (8.3 names) |
| `CSAVE` / `CLOAD` | `CSAVE "name"` / `CLOAD["name"]` | Cassette save/load (see below) |

Example:

```basic
10 SCREEN 2
20 COLOR 15,1,5
30 LINE 0,0,255,191,14
40 CIRCLE 128,96,60,10
50 PSET 128,96,15
```

`LINE`, `CIRCLE` and `PSET` raise a graphics-mode error (`?GM`) outside mode 2.

### Sound (`SOUND`)

`SOUND freq,duration` starts a tone on AY-3-8910 channel A **without blocking**: the PSG generates the tone in hardware while BASIC keeps running, and the PIT interrupt counts the duration down in 20 ms ticks (`SND_LEFT`) and silences the PSG when it expires. To play a melody you space the notes yourself (a wait loop on `TICKS(0)`, `GETKEY`, …); a new `SOUND` replaces the tone that is still playing.

- `freq` is in Hz. The AY period is `125000/freq` (2 MHz PSG clock, `f = CLK/(16·period)`), clamped to 1–4095, so the lowest tone is about 31 Hz and very high frequencies clamp to a period of 1
- `duration` is in seconds and fractions are allowed (`SOUND 440,0.5`), rounded to the nearest 20 ms tick; a non-zero duration lasts at least one tick
- `duration=0` turns **all** sound off immediately (every channel volume to 0, mixer tones/noise off, keyboard I/O directions preserved) and ignores `freq`, so `SOUND 440,0` or `SOUND 0,0` cuts a tone that is still playing
- Negative values, `freq=0` with a non-zero duration, and durations over about 655 seconds raise `?FC`
- On `Z80FRAME` there is no PIT tick, so a tone plays until stopped with `SOUND freq,0`

```basic
10 SOUND 880,3
20 PRINT "SOUNDING FOR 3 S WHILE BASIC RUNS"
30 SOUND 880,0
```

See `soundtest.bas` in [[Tests and Examples]] for a runnable test (frequency sweep, non-blocking playback, stopping with duration 0 and a short melody).

### Video modes

| `SCREEN` value | Mode | Size |
| --- | --- | --- |
| 0 | Text mode 0 | 40 × 24 |
| 1 | Graphics 1 | 32 × 24 |
| 2 | Graphics 2 | 256 × 192 |
| 3 | Multicolour | 64 × 48 |
| 4 | Extended Graphics 2 | 32 × 24 |

### Keyboard and console

- Console output goes to the VDP **and** the UART simultaneously; on `Z80AIO` the keyboard has priority over the serial buffer for input (`Z80FRAME` input is serial only — see `conio.asm`)
- **Colour shortcuts (C64 keyboard):** `CTRL+1`…`CTRL+8` and `C=+1`…`C=+8` select the global text foreground colour (like BASIC `COLOR`) without typing the digit, in text modes 0 and 1 only. `CTRL+1` is black, followed by white, red, cyan, purple, green, blue and yellow. The Commodore key selects the second series (codes 10, 6, 9, 1, 14, 3, 5, 15), where `C=+1` is orange approximated with TMS9918 dark yellow (code 10) because the TMS9918 palette has no exact orange. If both modifiers are held, `C=` takes precedence
- **`C=` + alphabetic key** types the left-side C64 graphic symbol printed on that keycap, mapped to the closest glyph in the built-in charset (with `SHIFT` it still gives uppercase). The resulting graphic codes can be used in BASIC strings and are displayed correctly by `LIST`
- **CLR/HOME** clears the text screen, homes the cursor and discards the input line currently being typed
- The text cursor blinks every 0.5 s on `Z80AIO` (25 PIT ticks of ~20 ms), mirrored on LED D1 except while the cassette motor is running

### Cassette (`CSAVE` / `CLOAD`)

The cassette routines implement the **Dragon Data** cassette format (same block format as documented in *Inside the Dragon Book*):

- 128-byte leader of `$55` bytes before the name file and before every data block; `$3C` is the sync byte
- 15-byte name file (8-character space-padded name + 7 metadata bytes; names are capped at 8 characters), then data blocks of up to 255 bytes, then an EOF block
- `CSAVE "name"` saves the tokenised BASIC program currently in memory; the motor relay is driven through PPI PC1 and the input comparator is on PPI PA4
- `CLOAD` loads the first file found; `CLOAD "name"` only accepts a file whose name matches (comparison uses the 8-character padded field)
- Only tokenised (binary) BASIC files are accepted on load: ASCII-text files are rejected. On an I/O error the partially loaded program is discarded and BASIC reports `?IO`

See [[Firmware Architecture]] for the internal routines (`CASWRFILE`, `CASRDFILE`).
