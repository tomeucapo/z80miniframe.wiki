# CompactFlash and FAT32

Firmware support lives in `source/cf.asm` (raw sector access) and `source/fat32.asm` (volume mounting and directory listing).

## Hardware interface

The backplane decodes IOCS6 (inverted) and maps the CompactFlash IDE task-file registers at `$A0–$A7`:

| Port | Register |
| --- | --- |
| `$A0` | Data |
| `$A1` | Error (read) / Features (write) |
| `$A2` | Sector count |
| `$A3` | LBA low |
| `$A4` | LBA mid |
| `$A5` | LBA high |
| `$A6` | Device/head |
| `$A7` | Status (read) / Command (write) |

## Raw sector API (`cf.asm`)

| Routine | Purpose |
| --- | --- |
| `CF_INIT` | Selects the master in LBA mode and enables 8-bit PIO transfers (`SET FEATURES $EF`, feature `$01`) |
| `CF_READ_SECTOR` | Reads one 512-byte sector |
| `CF_WRITE_SECTOR` | Writes one 512-byte sector |

Calling convention:

1. Call `CF_INIT` once before the first transfer
2. Set `CF_LBA` — four-byte little-endian LBA28 address (a firmware variable in `globals.inc`)
3. Set `CF_BUFFER` — two-byte little-endian pointer to a contiguous 512-byte RAM buffer
4. Call `CF_READ_SECTOR` or `CF_WRITE_SECTOR`

Return: carry clear on success; carry set with `A` = ATA status byte on device errors, or `CF_ERR_TIMEOUT` (`$FF`) / `CF_ERR_LBA` (`$FE`) for local errors. `AF`, `BC`, `DE` and `HL` are clobbered.

Example:

```asm
        CALL    CF_INIT
        JR      C,error
        LD      HL,sector_number
        LD      (CF_LBA),HL
        XOR     A
        LD      (CF_LBA+2),A
        LD      (CF_LBA+3),A
        LD      HL,my_buffer
        LD      (CF_BUFFER),HL
        CALL    CF_READ_SECTOR
```

These routines provide **raw sector access only** — they do not implement a filesystem.

## FAT32 layer (`fat32.asm`)

| Routine | Purpose |
| --- | --- |
| `F32MNT` | Discovers and mounts a FAT32 volume (requires `CF_INIT` first) |
| `F32DIR` | Lists the FAT32 root directory |

### Mounting

`F32MNT` tries, in order:

1. **Superfloppy**: sector 0 is tested directly as a FAT32 BPB
2. **MBR**: if the `$55AA` signature is present, the four primary partition entries are scanned for FAT32 partition types `0B`, `0C`, `1B` or `1C`; the first matching partition boot sector is then validated

BPB validation requires: 512-byte sectors, FAT32 layout (zero FAT16 size/root-entry fields), non-zero reserved-sector count, sectors-per-cluster non-zero and a power of two, and at least one FAT. On success it records the volume geometry (partition start LBA, first FAT/data sectors, sectors per FAT, root-directory cluster, sectors per cluster and number of FATs) in the firmware workspace.

### Using it

- Monitor: `C` initializes the card, `F` initializes and mounts, `L` lists the root directory
- BASIC: `FILES` initializes the card if needed, mounts the volume and lists the root directory. It calls the `F32DIR` service (`31`) through the firmware `RST $20` dispatcher

Directory names are displayed in **8.3 format**.

### Error codes

Carry set with `A` = code:

| Code | Meaning (`fat32.inc`) |
| --- | --- |
| `$F1` | `FAT32_ERR_IO` — sector I/O error |
| `$F2` | `FAT32_ERR_FORMAT` — invalid BPB/format |
| `$F3` | `FAT32_ERR_NOTFOUND` — no FAT32 volume/partition found |
| `$F4` | `FAT32_ERR_RANGE` — out-of-range value |
| `$F5` | `FAT32_ERR_CHAIN` — broken cluster chain |

### Sector buffer

The FAT32 layer uses a 512-byte buffer at `$FE00–$FFFF` (`FAT32_SECTOR_BUFFER`). The same area is reused as the Intel HEX receive buffer by the monitor, and the monitor's HEX receiver refuses to write into it (see [[Monitor and BASIC]]).

## Current limitations

- File read/write operations are **not implemented yet** — the FAT32 support currently validates/mounts a volume and lists its root directory
- Only the root directory is listed; there is no navigation into subdirectories from BASIC/monitor
- The CF layer is sector-based; anything beyond that must be built on `CF_READ_SECTOR` / `CF_WRITE_SECTOR`
