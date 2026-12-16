# Z80MiniFrame

![Z80MiniFrame hardware](https://cdn.hackaday.io/images/9041991566431402353.jpg)

Z80MiniFrame is a small microcomputer based on the Z80 microprocessor, designed in backplane style so that different cards can expand its capabilities.

The core system contains:

- Z80 CPU @ 4 MHz
- 32 KiB ROM/EEPROM and 32 KiB RAM
- TMS9918 video display processor (VDP)
- AY-3-8910 programmable sound generator (PSG)
- 82C55 PPI and 16C550 UART
- Serial console and a C64-type keyboard interface

The firmware provides a serial/video monitor, a Z80 BASIC interpreter with graphics support, cassette routines and CompactFlash (IDE PIO) access with FAT32 volume mounting and root-directory listing.

## Quick start

Build the firmware from source (see [[Building and Programming]]):

```sh
cmake -S . -B build
cmake --build build
# produces build/bin/firmware.hex
```

Program the EPROM with the `burn` target (requires `epromng`) or with any compatible programmer, then power on. The monitor prompt offers:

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

See [[Monitor and BASIC]] for the full reference.

## Wiki contents

- [[Hardware]] — boards, memory map and I/O port map
- [[Building and Programming]] — tools, CMake options and EPROM programming
- [[Monitor and BASIC]] — monitor commands, BASIC extensions, keyboard and cassette
- [[CompactFlash and FAT32]] — raw sector API, FAT32 mounting and limitations
- [[Firmware Architecture]] — source modules, `RST $20` services, interrupts and memory layout
- [[Tests and Examples]] — built-in, assembly and BASIC test programs

## Repository contents

| Path | Contents |
| --- | --- |
| `source/` | Firmware assembly source, includes and tests |
| `source/include/` | Hardware and firmware definitions |
| `source/tests/` | Assembly and BASIC test programs |
| `firmware/` | Checked-in firmware images from earlier releases |
| `schematics/` | Hardware schematics (PDF), PCB files and component libraries |

Code and schematics are in the [z80miniframe repository](https://github.com/tomeucapo/z80miniframe). Source headers state GPL-3.0 terms with additional attribution requirements — see the licensing note in [[Firmware Architecture]] before reusing code.
