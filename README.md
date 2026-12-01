# Panasonic Lumix DMC-FS42 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (5,577 functions / 237,523 lines of C)** for the **Panasonic Lumix DMC-FS42** (v1.10, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `78acfdb42ccf487380ee62573fec0afb`.
  - SHA-256: `94602d9845544bdcddd748866bf4f2f3fd2fcbfaae01bbc1fa9cdbb981a30044`.
- **Full C Decompilation Included (`decompiled/fs42_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x55be0000`** (`mn10300:LE:32:default`).
  - **5,577 functions** decompiled (**99.96% clean**, **237,523 lines of C**, ~5.73 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs42_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x55be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `FS42_110.bin` | Official v1.10 firmware image |
| `FS42_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs42_program.elf auto
```
