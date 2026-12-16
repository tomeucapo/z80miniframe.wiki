# Building and Programming

## Required tools

- [CMake](https://cmake.org/) 3.16 or newer
- [ZMAC](http://48k.ca/zmac.html) Z80 macro assembler
- LD80 linker (part of the ZMAC package)
- `dos2unix` (optional; used to normalise line endings of the generated HEX file when available)
- `epromng` (optional; only needed for the `burn` target)

## Build the firmware

From the repository root:

```sh
cmake -S . -B build
cmake --build build
```

This assembles all firmware modules with ZMAC and links them with LD80, producing:

- `build/bin/firmware.hex` — Intel HEX image for the EPROM
- `build/bin/symbols.sym` — linker symbol table

## CMake options

| Option | Default | Meaning |
| --- | --- | --- |
| `FIRMWARE_SYSTEM` | `Z80AIO` | System define passed to ZMAC (`Z80AIO` or `Z80FRAME`) |
| `EPROM_MEMTYPE` | `27256` | EPROM type used by `epromng` |
| `EPROM_COM_PORT` | `COM6` | Serial port of the programmer used by `epromng` |
| `ZMAC_EXECUTABLE` | auto-detected | Path to `zmac` |
| `LD80_EXECUTABLE` | auto-detected | Path to `ld80` |

Example for the original frame hardware on a different programmer port:

```sh
cmake -S . -B build -DFIRMWARE_SYSTEM=Z80FRAME -DEPROM_MEMTYPE=27256 -DEPROM_COM_PORT=COM6
cmake --build build
```

Configuration fails with a clear error if `zmac` or `ld80` cannot be found; install them or point CMake at them with `ZMAC_EXECUTABLE` / `LD80_EXECUTABLE`.

## How the build works

CMake assembles each module in `source/` with:

```sh
zmac <module>.asm -I source/include --rel7 -D<system> -DIM_2 -o build/bin/<module>.rel
```

and links them with LD80 in this order (the original Makefile order):

`main`, `svcroutine`, `monitor`, `common`, `conio`, `ppi`, `pit`, `psg`, `vdp`, `buffer`, `serial`, `keyboard`, `casette`, `cf`, `fat32`, `bas32K`

## Programming the EPROM

With `epromng` installed:

```sh
cmake --build build --target burn
```

This runs `epromng -mem <EPROM_MEMTYPE> -spi y -auto y build/bin/firmware.hex <EPROM_COM_PORT>`. Adjust `EPROM_MEMTYPE` and `EPROM_COM_PORT` to match your programmer and port before using it. If `epromng` is not found at configure time, CMake simply skips the `burn` target.

You can also program `build/bin/firmware.hex` with any compatible EPROM programmer configured for the ROM fitted to your board.

## Pre-built images

The [`firmware/`](https://github.com/tomeucapo/z80miniframe/tree/master/firmware) directory contains HEX images from earlier releases (2020–2022, firmware v1 to v12). They are kept for reference; building from source is recommended so you get the current monitor, BASIC, cassette and FAT32 support.
