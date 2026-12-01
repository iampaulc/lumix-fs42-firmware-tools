# Panasonic Lumix DMC-FS42 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FS42_110.bin` (v1.10, 6161920 bytes)
- **MD5**: `78acfdb42ccf487380ee62573fec0afb` (verified)
- **SHA-256**: `94602d9845544bdcddd748866bf4f2f3fd2fcbfaae01bbc1fa9cdbb981a30044`
- **SDRAM VMA**: `0x55be0000`
- **Ghidra 12.2 C**: **5,577 functions** (99.96% clean, 237,523 lines, 5.73 MB)

## Partitions (10)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FS42 v1.10 ===
Partitions: 10
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x216bac..0x2bffff (677.1 KB)
  DMC-          -> 0xff10:"DMC-FS42"
  .upd          -> 0x1c6d75:"A:\\FS42e.upd", 0x1c6d81:"A:\\FS42.upd"
  .AHX          -> 0x1d2a75:"U\\FS42.AHX", 0x1d2a80:"\\FS42E.AHX"
  FIRMWARE.BIN  -> 0x1e9381:"B:\\FIRMWARE.BIN", 0x1e9391:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x1e9363:"B:\\ROMDATA.BIN", 0x1e9372:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x1e9157:"B:\\SETUP.ADJ", 0x1e9165:"A:\\SETUP.ADJ", 0x1e9347:"UB:\\SETUP.ADJ"
  .RW2          -> 0x1e9440:".RW2", 0x1ea77f:".RW2"
  .RAW          -> 0x1e943a:".RAW", 0x1ea785:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x96308
```
