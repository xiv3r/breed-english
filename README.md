# Breed r1338 (2021-12-16) — English Translated Pack (All 111 Binaries)

In-place English translation of all 111 bootloader binaries from:
`https://breed.hackpascal.net/r1338%20%5b2021-12-16%5d/`

## Download file 
- https://github.com/xiv3r/breed-english/tree/main/r1338-en

## Verification Summary
- **Count:** 111 / 111 binaries (all AR7161/AR724x/AR913x/AR9331/AR934x/QCA953x/QCA9558/QCA956x/TP9343 big-endian MIPS and MT7620/MT7621/MT7628/MT7688/RT305x/RT5350 little-endian MIPS images).
- **Source integrity:** Every original binary matched the official `r1338` `md5sum.txt`.
- **In-place translation:**
  - `5,622` C strings replaced (117 unique strings across the set, NUL-padded to exact original slot lengths).
  - `1,947` HTML template blocks replaced (padded back to exact original byte lengths with trailing HTML comments/spaces so every hardcoded `BE32`/`LE32` template length and pointer stays unchanged).
  - Zero remaining CJK/fullwidth characters in valid UTF-8 strings across `.rodata` of all 111 images.
  - Zero byte changes outside translated string/HTML slots in any decompressed payload.
- **Preserved byte-for-byte / identically:**
  - Bootstrap stubs (everything before container magic `0x37540178`).
  - Per-file LZMA1 parameters (`lc=0,lp=2,pb=2,dict=32MiB` on 43 images; `lc=1,lp=2,pb=2,dict=32MiB` on 68 images), `load_addr`/`entry_addr` (`0x80100000` on 108 images; `0xa0100000` on `hiwifi-hc5962`, `r6220`, and `xiaomi-r3g`), and `0xFF` trailing partition padding (`breed-ar9344-wndr4300-nand.bin` kept at exactly `0x1c000` / `114,688` bytes).
  - Serial/telnet CLI strings (already English), board/GPIO/LED/UART configs, flash offsets, form `name`/`id`/`value`/`action` attributes, template placeholders (`<%=...%>`, `<%@content%>`), printf specifiers (`%s`, `%u`, `%.*s`), and `add_flash_layout(...)` keys.
- **Offline checks passed:**
  - `111 / 111` passed `xz --format=lzma -t` and Python raw `LZMA1` round-trip decompression.
  - `1,399 / 1,399` `<script>` blocks across all HTML templates passed `node --check`.
  - All outputs stayed strictly smaller than or equal to original size (`-901 B` to `+0 B`); largest output is `breed-mt7621-r6220.bin` (`120,821` B / `0x1d7f5`, `2,059` B headroom before `0x1e000`).
- **Checksums:** See `md5sum.txt` and `sha256sum.txt` in this folder.

## Key UI Term Mapping
| Original | English UI |
| --- | --- |
| `公版 (0x50000)` | `Reference (0x50000)` |
| `精简 (0x40000)` | `Compact (0x40000)` |
| `常规固件` / `编程器固件` | `Standard Firmware` / `Full Flash Dump` |
| `Breed 内部` | `Breed Internal` |
| `保留现有 Bootloader` / `EEPROM` / `ART` | `Keep Bootloader` / `Keep EEPROM` / `Keep ART` |

## Hardware Safety Warning
All 111 images were built and verified. Always keep a full flash dump backup (including EEPROM/ART/calibration data) and an external SPI flash programmer (e.g., CH341A) available before overwriting a device bootloader (`mtd0`). When updating only Breed via the Web UI, select the **Bootloader** checkbox only and leave **Firmware** and **EEPROM/ART** unchecked.
